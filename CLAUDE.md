# CLAUDE.md

A Bluesky feed generator for posts that mention `kodamachi` in their text or image alt text, on
Tempest and libphpsky. README.md covers setup, the console commands, the endpoints and the
environment variables.

## Commands

```bash
vendor/bin/phpunit                                                # the whole suite
vendor/bin/phpunit --filter ServiceAuthVerifierTest               # one class
find app tests public -name '*.php' -print0 | xargs -0 -n1 php -l # syntax, faster than booting Tempest
php tempest migrate:up --force                                    # --force where there is no TTY
php tempest feed:stats                                            # what is indexed, and where the cursor is
```

- **PHP 8.5 is required**: `composer install` fails outright on 8.4. The Dockerfile pins an exact
  FrankenPHP patch version, in both stages, for a PHP security fix. Raise it, but don't go back to a floating tag.
- **`ext-openssl` is required.** ATProto publishes signing keys as compressed curve points, and
  `php-atproto-identity` hands them to OpenSSL to recover the full point. Without it every
  authenticated request fails.
- **`ext-gmp` is a test dependency.** `Tests\Support\TestKey` encodes base58 with it so the round trip
  crosses an implementation other than the package's own.

## Two processes, one container

The web server and the Jetstream collector (`posts:collect`) are separate processes because PHP cannot
hold a WebSocket open across requests. They share a container because they share a SQLite file and a
platform volume attaches to one service. `docker/supervisord.conf` runs both; `docker/entrypoint.sh`
migrates first.

- `FEEDGEN_SQLITE_LOCATION` must point at a mounted volume in production. Railway's filesystem is wiped
  on each deploy, and the index and the cursor would go with it.
- Any FrankenPHP worker may serve any request, so state that has to be shared goes in the database:
  `did_documents` and `rate_limits` are tables for that reason, and there is no in-process feed cache.
- The collector sets `journal_mode = WAL`. The mode is stored in the file, so web workers can read while
  the collector writes.

### Collector

- **Don't hydrate events.** The loop sees every post on the network, several hundred a second, and matches
  a handful. It decodes the JSON once and matches the raw array; `Post::fromArray()` would do that work on
  records about to be discarded.
- **Silence means a dead socket.** A half-open connection raises no error, but Jetstream filtered to posts
  is never quiet, so 60 s without an event is a stall. `ConnectionTimeoutException` on the 15 s read is not
  an error: it is how the loop gets a turn to save the cursor, report health and check for a stall.
- **The health line is logged every 5 minutes even when both counts are zero.** Matching posts are rare, so
  "no posts indexed today" is not evidence of a broken subscription. Read the `jetstream:` line first.
- `FeedMaintenance::runDue()` returns how long it blocked the loop, and the stall clock is advanced by
  exactly that, or a backfill would trip the watchdog.
- Subscription and backfill both save through `AuthorCap`. Matching is by keyword alone, so without it one
  account could fill the feed.

### Two cursors, two units

| Cursor                   | Unit                     | Where                                                    |
| ------------------------ | ------------------------ | -------------------------------------------------------- |
| Jetstream subscription   | microseconds (`time_us`) | `sub_state.cursor`                                       |
| Feed skeleton pagination | milliseconds             | returned to the client, compared with `posts.indexed_at` |

Read `time_us` straight off the raw JSON as an int. libphpsky's `CommitEvent::timeUs` is a
`DateTimeInterface` built from a float division, so it isn't exact at microsecond precision.

## libphpsky

- Output and input classes are flat: `DescribeFeedGenerator\DescribeFeedGeneratorOutput`, not
  `DescribeFeedGenerator\Output`. The published libphpsky-feed example uses the nested names and doesn't
  compile against `dev-main`.
- Build the meta client with `ATProtoMetaClient::default($client)`. The constructor triggers a deprecation
  even when you pass a client, and Tempest turns deprecations into exceptions outside production.
- **Every action defaults to `https://bsky.social`.** Anything that touches the publisher's repo needs
  `withEndpoint($config->pdsUrl)`, or an account on a third-party PDS gets its writes sent to the wrong
  server. `ATProtoClientBuilder` has the same default for session creation, so
  `ATProtoMetaClientInitializer` assembles `AuthAwareClient` by hand.
- Don't use its Jetstream client or its native `subscribeRepos` subscription. Neither reconnects nor has a
  read timeout, the first picks a host at random, and the second decodes CBOR for every commit on the network.
- Hydrating a `PostView` drops the record's `embed`, where alt text lives. `BackfillService` uses
  `rawQuery()` for that reason.
- `uploadBlob` takes no request body, so `FeedService` uploads the avatar as a raw PSR-7 request through
  `$metaClient->getClient()`, which still attaches the session.

## Tempest

- `updateOrCreate()` needs a model with a primary column. Against a bare table name, use an existence check
  plus `insert()` or `update()`.
- Config paths resolve against the working directory: the project root for the console, `public/` for the
  web server. `app/Config/db.config.php` resolves the SQLite path explicitly, or there would be two databases.
- `composer.json` must be in the runtime image. Tempest reads it at boot to find discovery locations.
- Tempest pins `nette/php-generator` to exactly 4.2.3, which has a security advisory. `composer.json` installs 4.2.5
  under that number with an inline alias (`4.2.5 as 4.2.3`). Drop the requirement once a Tempest release allows 4.2.5.
- Outside `ENVIRONMENT=production`, any non-2xx response is replaced by the HTML debug page. Test error
  responses with `ENVIRONMENT=production`.
- Production needs the discovery cache that the Dockerfile builds; without one Tempest reflects over every
  class on every request (~200 ms of CPU against ~20 ms). Don't set `DISCOVERY_CACHE` on Railway: any value
  other than the one the cache was built with invalidates it.
- Tempest reads a request body whole, even on a GET, so `docker/Caddyfile` caps bodies at 1 KB.
- Session, cookie and previous-URL middleware are removed on purpose (`DisableFrameworkMiddleware`).

`supervisor.rpcinterface_factory` must be written with a colon. The documented dotted form fails at boot
with `cannot be resolved`, and without that section `supervisorctl status` can't tell you whether the
collector is alive.

## Rate limiting

- The client address is the _last_ `X-Forwarded-For` entry, the one Railway's edge appended. Everything
  before it is caller-supplied, and trusting it lets a caller choose a fresh bucket per request.
- The AppView calls `getFeedSkeleton` server-side, so an address bucket is shared by every viewer behind it.
  Keep the limits well above real traffic: a tripped limit looks to the user like a feed that stopped updating.
- Don't add a slow-down layer. The AppView times out a slow feed generator, so added latency produces an
  empty feed, not backpressure.

## Auth

`App\ServiceAuth` holds the protocol half of ATProto service auth: the claim checks and the key-rotation
handling. DID resolution and key decoding come from `karanshukla/php-atproto-identity`. Keep the verifier
free of Tempest and application types, so it can go into libphpsky; Tempest-specific implementations live in
`app/Framework`. Identity failures are wrapped in `ServiceAuthException`, so callers catch one type.

- **Auth stays optional** (`FEEDGEN_REQUIRE_AUTH=false`) unless something makes the response depend on the
  requester. The skeleton is the same for every caller, so requiring auth adds no privacy, and a client that
  gets a 401 shows its users a permanently empty feed.
- **While auth is optional, only `did:plc` tokens are verified.** Verifying `did:web` fetches a document from
  a host the caller names, before the signature is checked. Those requesters get the anonymous bucket.
- **`lxm`**: tolerate an absent claim, reject a present and wrong one. The claim is newer than the original
  spec, so a token without it comes from an older implementation.
- **`aud`** must equal the service DID, derived from `FEEDGEN_HOSTNAME` as `did:web:$hostname`. A service DID
  that changes on each boot fails every authenticated request after it.
- **Key rotation**: when a signature fails against every cached key, refetch the document once and retry. Only
  a signature mismatch earns the refetch, and `RefreshCooldownResolver` skips it while the cached document is
  under 60 s old, so bad signatures can't drive directory traffic.
- Auth failures log the JWT's claimed issuer, decoded without verification, so an account-specific failure
  shows in the logs instead of looking like a stale feed.
