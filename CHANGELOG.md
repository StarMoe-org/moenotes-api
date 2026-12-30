# Changelog

Version numbers follow MAJOR.MINOR.PATCH. Pre-release APIs are experimental.

## Unreleased

## 0.1.0-alpha.15 - 2026-12-30

- Refresh `app/arena/arena_service.proto` in the JP protocol snapshot from the
  JP 1.4.0 sample (versionCode 10075), bringing the JP pool to 117 files,
  50 services and 255 unary methods. The refreshed file adds
  `DeckTrendRequest.band_id`, `ArenaTopResponse` fields 11-14,
  `ReportSeasonResultShown` and `ReceivePromotionReward`; no existing JP
  service, method or field is removed.
- Add five read-only Arena queries: `arena-rewards` (public mode keeps only
  global `masterRanking.maxRank` and `bandRankings[].{bandId, maxRank}`),
  plus `arena-top`, `arena-my-rank`, `arena-consecutive-wins` and
  `arena-matching-histories`, which are raw mode only and return 403 in public
  mode. Each has a query route and, except matching histories, a readable path
  alias; no write operations are exposed.
- Accept `bandId` or `musicId` (or both) for `deck-trend`; only `arenaSeasonId`
  is required at query parsing. Add `/v1/arena/{arenaSeasonId}/band/{bandId}/deck-trend`
  alongside the existing music path alias and keep `musicId` callers working.

## 0.1.0-alpha.14 - 2026-12-30

- Refresh `entity/event.proto` and `app/event/event_service.proto` in the JP
  protocol snapshot from the JP 1.4.0 sample (versionCode 10075). The JP pool
  keeps its 1.0.3 base and all existing services, methods and fields, and gains
  `GetChallengeMusicTotalRanking` and the related event messages (117 files,
  50 services, 253 unary methods).
- Accept `challenge-total-ranking` for `jp` instead of rejecting it locally,
  enabling `GET /v1/event/challenge-total-ranking?eventId=...` and its readable
  path alias on JP backends. Live JP board responses remain unverified.
- Update the JP configuration example and documentation to client version 1.4.0.

## 0.1.0-alpha.13 - 2026-10-28

- Refresh the bundled protocol snapshot to the Android 1.1.0 sample: 125 files,
  57 services and 276 unary methods. Keep the 1.0.1 `PlayerService/Whoami` and
  `MemberCardService/LinkSkillLevelUp` definitions, which 1.1.0 no longer
  declares, so the existing client surface is unchanged; record the retention in
  `proto/NOTICE.md`.
- Add the audited `challenge-total-ranking` query and
  `GET /v1/event/challenge-total-ranking?eventId=...` plus the readable alias
  `/v1/event/{eventId}/challenge-total-ranking`. It is the 1.1.0 per-event
  total-score board (`GetChallengeMusicTotalRanking`), not a per-song board.
  Public mode keeps `players[].playerData/score/highScoreDeck` and removes
  `myRank`/`myScore`; `jp` rejects the query locally because the JP 1.0.3
  snapshot has no such RPC.
- Accept the new optional `bandId` on `/v1/arena/deck-trend`, report `musicId` as
  deprecated as the 1.1.0 descriptor does, and prune the new
  `entity.Announcement.platform` field from the public schema. These follow from
  the snapshot refresh; see `docs/api-stability.md` for the compatibility review.

## 0.1.0-alpha.12 - 2026-10-28

- Prefer each region's newer client version from
  `https://metadata.bdon.moe/current_version.json` when opt-in client release
  following receives `CLIENT_UPDATE_REQUIRED`. Validate the candidate with the
  official anonymous Version RPC before atomically adopting it and its returned
  data versions; retain bounded patch probing as a fallback. Share bounded,
  credential-free metadata fetches across pool members and log the update source.
- Before that metadata lookup, also follow the release the game names in
  `x-client-recommended-version`, which is the most direct and credential-free
  signal for a minor/major update (`1.0.6` -> `1.1.0`). Only a strictly newer
  `MAJOR.MINOR.PATCH` value is used; older, equal or unparseable values are ignored,
  and a maintenance answer stops the search. `ClientError::recommended_client_version`
  exposes it; `Debug` still redacts it. Patch guessing stays as the last fallback,
  and `client_version_update` now reports `recommended`, `metadata` or `patch_probe`.
- Add `moenotes_client::is_newer_release` and `normalize_release` for comparing and
  deduplicating `MAJOR.MINOR.PATCH` candidates without treating formatting
  differences (`1.0.06` vs `1.0.6`) as distinct releases.

## 0.1.0-alpha.11 - 2026-09-30

- Add authenticated TW/EN/KR profile-card PNG routes alongside the unchanged JP
  route: `/v1/{region}/profile/{profileId}/card/{page}`. Keep profile/session and
  image caches region-isolated; international downloads use no CDN credentials.
- Return `X-Moenotes-Card-File` for downstream immutable-cache identity checks.
  Document website integration through starmoe-api instead of the ranking service.

## 0.1.0-alpha.10 - 2026-09-30

- Add authenticated `GET /v1/jp/profile/{profileId}/card/{page}` for 1-based JP
  profile-card PNG pages. Resolve URLs through the JP pool; preserve profile JSON.
  Keep anonymous Version/CDN authorization in memory, refresh once on rejection,
  reject off-origin URLs/redirects and bound image size, time and cache memory.
- Add `RegionClients::enable_profile_images` for library embedders. The CLI
  enables it for the official JP origin using the current effective client version.

## 0.1.0-alpha.9 - 2026-09-29

- Add opt-in `[version_sync] follow_client_updates`. When the anonymous Version
  call reports the configured client version as outdated, the poller tries the
  next three patch releases (`1.0.3` -> `1.0.4`...) with the same anonymous call
  and adopts the first one the game accepts, together with the versions it
  returns, clearing the version block. A candidate answered with maintenance (a
  release still rolling out) stops the search until the next check. Minor/major
  releases are never guessed; the adopted version lives in memory only.
- `version_sync` status gains `client_version`, `follow_client_updates` and
  `client_updates`; a followed release logs `client_version_update`.
- Add `moenotes_client::patch_successors` and `Client::adopt_client_version`, and
  `follow_client_updates` to the experimental Rust `VersionSyncConfig` struct.
- Restrict automatic client probes to explicit `CLIENT_UPDATE_REQUIRED` responses;
  `MASTER_VERSION_MISMATCH` never starts or advances the candidate search.
- After adopting a client release, allow the next protected request to retry an
  initialization/recovery worker explicitly rejected for its old client version.
  Preserve recovery cooldowns and all other exhausted attempts; never replay the
  failed query or start a login from the version poller.

## 0.1.0-alpha.8 - 2026-09-29

- Add opt-in `accounts.strategy = "round_robin"` within each region, with an
  independent client, session, queue and cache per account. Preserve single-account
  selection by default. Skip blocked sessions and cool down transient failures
  without replaying failed queries. Add sanitized per-session dispatch counters.
- Pool membership is discovered at startup (maximum 32 accounts per region);
  SIGHUP reloads existing members independently. Readiness accepts any ready
  member; multi-session status uses `pool.members` with the legacy `session` null.
- Add `strategy` to the experimental Rust `AccountsConfig` struct; direct
  literals must supply `AccountStrategy::Single` to preserve previous behavior.
  HTTP query paths, public projection and session snapshot formats are unchanged.

## 0.1.0-alpha.7 - 2026-09-29

- Add JP credential import under `/accounts/jp`, and organize new international
  account-password defaults under `/accounts/international` (explicit legacy paths
  stay compatible). JP never invokes SDK login or automatic account recovery.
- Add JP protocol isolation, version response-header handling, request-header
  policy, profiles service mapping and explicit `/v1/jp/` routes.
- Add explicit `jp-register`, local registration-response import, `jp-check` and
  `init-accounts` operator commands. No public account-creation endpoint.

## 0.1.0-alpha.6 - 2026-09-28

- Add readable path aliases for the query API, comma-separated path lists and
  explicit `/v1/tw|en|kr/...` selection. Preserve existing query routes and fields.
- Route the new 11-digit profile path by observed prefixes 2/3/4. Reject unknown
  ranges, explicit-region mismatches and missing regional configuration without
  falling back or sending credentials to another region.
- Support independent regional sessions, credentials, lazy login, version polling,
  recovery, caches and SIGHUP reload in one private config. HTTP auth and response
  policy stay global. Expose per-region diagnostics and extend OpenAPI/docs.
- Add `regions` to the experimental Rust `Config`; direct struct literals must
  include the field. Existing session snapshot and HTTP query contracts stay intact.

## 0.1.0-alpha.5 - 2026-09-28

- Discover master/resource versions anonymously at startup and every 60 seconds
  in configured servers. Atomically update the pair, preserve credentials, reject
  stale cache/work and clear only explicit master-version mismatches. Retain
  authentication retry budgets and expose sanitized version-sync diagnostics.
- Generate private configuration templates on first startup, add `init-config`
  and `config-path`, and support `MOENOTES_CONFIG`. New containers default to
  persistent `/var/lib/moenotes/config.toml`; existing legacy mounts still work.
- Include the template in images and add a Compose example and Zeabur operations
  instructions. Account passwords remain separate; no automatic SDK renewal.
- Add `version_sync` to the experimental Rust `Config` and diagnostic `Status`
  types; direct struct literals must include the new field. HTTP v1 query and
  snapshot formats are unchanged. `MOENOTES_BOOTSTRAP_LISTEN` now takes precedence
  over a partial config's listen address in health-only mode.

## 0.1.0-alpha.4 - 2026-09-25

- Support inline `api_key`, `[login.context]` and `[login.sdk_http]` in one private
  config file; preserve legacy file sources and reject conflicting sources.
- Keep passwords in `/accounts` and persisted session state separate. Require
  private permissions for populated inline secrets, with redacted secret wrappers.
- Add explicit SDK `omit_common` for TOML null semantics without changing wire
  encoding. Extend health-only startup to missing inline fields and blank templates.
- Add fields to experimental Rust `Config`/`LoginConfig`; direct struct literals
  must provide the new optional fields. HTTP v1 and snapshot formats are unchanged.

## 0.1.0-alpha.3 - 2026-09-25

- Add an opt-in lazy `/accounts` email/password JSON source. Health/status and
  startup never load account passwords or trigger login. Missing files remain live;
  protected queries initialize one selected account/region with single-flight.
- Check regional role existence before login; automatically create only missing
  roles by default, with an option to disable creation. Require SDK-readiness
  confirmation, isolate persisted state, reuse saved sessions and never replay the
  triggering query or loop on unchanged failed inputs. Add SIGHUP rearming.
- Validate account-file schema, private permissions, selection and size bounds;
  keep passwords outside logs/snapshots and reject implicit account switching.

- Keep an unconfigured server/container alive in health-only mode. `/health` and
  `/healthz` return 200 without initializing or probing upstream clients. Log all
  missing required fields/files by name; business and readiness routes return 503.
- Preserve strict `check-config` validation and reject malformed configuration or
  unsafe API-key files. Add empty-container startup and graceful-shutdown checks.
- Reject dangling/nonregular session pointers before any login, and preserve the
  initialization failure category across repeated queries with unchanged inputs.
- Keep the existing HTTP `/v1` routes, query parameters and response contract.

## 0.1.0-alpha.2 - 2026-09-24

- Add operator `sdk-login`, `game-login`, `auth-status` commands, private login
  configuration, explicit SDK-readiness/account-creation flags and scoped snapshots.
- Add opt-in bounded game credential recovery from approved SDK authorization,
  single-flight/cooldown, no original-query replay, account identity checks and
  fail-closed persistence. SDK expiry requires explicit operator login.
- Add SIGHUP credential reload, authenticated readiness/status, correlation IDs
  and sanitized JSON diagnostics. Reject old authenticated cache after local blocks.
- Default HTTP responses to a recursive public-field whitelist; retain explicit raw
  mode and disable personalized recommendations in public mode.
- Establish the `/v1` compatibility baseline and pin its public OpenAPI contract.

- **Breaking HTTP change:** replace POST `/experimental/v1/...` queries with short
  GET `/v1/...` resource routes and URL parameters; remove old routes without redirects.
  Arrays use repeated keys and nested filters use dotted names. Preserve upstream
  gRPC, bearer authentication, protobuf JSON responses and no-store/cache behavior.
- Generate GET query parameters in OpenAPI and reject ambiguous parameters,
  invalid encoding, oversized URLs and GET request bodies before upstream work.

- Accept SDK RSA public keys with nonstandard Base64 line widths and no final
  newline, while preserving strict SPKI decoding and key-size limits.
- Decode integer SDK user IDs losslessly, including values above the JavaScript
  safe-integer range; reject fractional and overflowing numeric IDs.
- Add explicit private SDK authorization persistence and generation-checked game
  session export, compatible with static credential loading; no automatic saves.

## 0.1.0-alpha.1 - 2026-09-23

- Add descriptor-based protocol generation and protobuf JSON reflection.
- Add allowlisted read-query client with static credential injection and session isolation.
- Add opt-in raw HTTP queries, API key access, bounded cache and OpenAPI.
- Add offline protocol, loopback gRPC, session and HTTP/cache tests.
- Add redacted, origin/region-bound Android OneSDK callback import and explicit
  pre-login/game-login methods, outside the query allowlist and HTTP routes.
- Preserve native probe/login field differences and atomically rotate session
  generations only after validated login responses; never force device override.
- Add offline auth mapping, malformed-response, binding, cancellation and race tests.
- Add explicit SDK HTTP RSA, password and cached-key login primitives with
  recovered POST encoding/signing, instance-bound RSA challenges, bounded HTTPS
  transport and redacted pending results. No automatic game-session conversion.
- Add same-version OkHttp form vectors and loopback SDK HTTP regression tests.
- Fix Docker build inputs to include embedded SDK documentation; check the
  actual Docker context with an offline build before building the runtime image.
- Reject excessive scheduling intervals and cache lifetimes/capacities through
  direct Rust APIs, preventing duration-overflow panics and failed cache flights.
- Document security boundaries and the remaining RSA dependency advisory.
- Add native Linux amd64/arm64 container builds, offline container smoke tests,
  public GHCR publication and automated GitHub prereleases after CI passes.
- Cache Rust test artifacts and export cargo-chef dependency layers through
  architecture-scoped GitHub Actions BuildKit caches.
- Add matching manifest/lockfile/tag/changelog checks, OCI metadata, immutable
  digest release assets and a `moenotes-server --version` command.

No live API compatibility, complete SDK login flow, automatic renewal or stable public API is
claimed. No official `0.1.0` release has been made.
