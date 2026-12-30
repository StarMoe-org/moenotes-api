# API Stability

Starting with `0.1.0-alpha.2`, HTTP `/v1` has an explicit compatibility baseline,
independent of the game's evolving protocol. Package versions use MAJOR.MINOR.PATCH
with SemVer prerelease suffixes. This is still a prerelease, not a production SLA.

## Contract

The twenty-one GET query paths, documented query names, repeated-key array encoding, integer
precision, authentication, error categories, cache/correlation headers, public
field policy and no-store behavior form the v1 baseline. Operator command names,
configuration keys and snapshot formats are also compatibility-controlled.

Compatible additions may introduce optional parameters/endpoints/diagnostic fields
or explicitly reviewed response fields. Consumers must ignore unknown response
fields and preserve unknown upstream enum values. Required parameters, renames,
removals, type changes or semantic reinterpretations require a new HTTP major
namespace and migration notes. Security fixes may narrow disclosure immediately,
with a changelog notice.

Raw responses and generated protobuf types track the upstream, not a stable public
projection. New upstream fields do not enter public mode without explicit review.
Rust libraries remain experimental in 0.x: breaking library changes require an
explicit changelog entry and a new minor version after the current alpha series.

## Migration

`response_mode="public"` is now the default. It filters account-specific and
unapproved fields, omits myRank/myScore/isSentFavorite, and rejects personalized
circle recommendations with 403. It does not anonymize public player data or prove
all responses independent of the operator. Bearer authentication remains required.

`response_mode="raw"` is for trusted operators. Legacy
`enable_experimental_raw=true` aliases raw; conflicting settings fail validation.
`response_mode="disabled"` leaves only support/diagnostic routes. Review existing
callers that consumed private fields when migrating to public mode.

alpha.1 POST `/experimental/v1/...` routes are removed, not redirected. Use the GET
paths in [HTTP API](http-api.md). Contract tests pin routes, parameters and public
schemas in `server/tests/fixtures/v1-openapi.json`; CI never regenerates the fixture.
Changes to that snapshot require explicit compatibility review. Package-version
metadata is excluded to avoid irrelevant version-update churn.

alpha.6 adds readable path aliases and explicit-region paths without changing the
established query endpoints. The baseline test compares every original path and
schema to the existing snapshot; additive paths have separate routing/OpenAPI
tests. Automatic profile-region inference is limited to the new profile path.

### 1.1.0 protocol snapshot (unreleased)

The bundled descriptor moved from the 1.0.1 to the 1.1.0 sample: 125 files,
57 services and 276 unary methods (previously 123/56/261). Every change is
additive except two methods the 1.1.0 client no longer declares, which are
retained deliberately (see below). Reviewed public-contract effects:

- New route `GET /v1/event/challenge-total-ranking?eventId=...` and its readable
  alias `/v1/event/{eventId}/challenge-total-ranking`, including region prefixes.
  It is a new endpoint, not a reinterpretation of an existing one.
- `/v1/arena/deck-trend` gains the optional `bandId` int64 parameter, because the
  1.1.0 `DeckTrendRequest` adds field 3. The gateway forwards it unchanged and
  still accepts requests without it; omitting it is not the same as sending 0.
- The same request marks `musicId` as deprecated in the descriptor, so the
  generated OpenAPI parameter now reports `deprecated: true`. As of alpha.15,
  callers may provide a positive `bandId`, a positive `musicId`, or both.
- `entity.Announcement` gains `platform` in 1.1.0. It is **not** in the public
  allowlist, so it is pruned from the public OpenAPI schema and never returned in
  public mode. Raw mode may expose it.
- `app.player.PlayerService/Whoami` and `app.membercard.MemberCardService/LinkSkillLevelUp`
  are absent from the 1.1.0 client descriptors. The snapshot retains both
  definitions (plus `WhoamiRequest`/`WhoamiResponse`) from 1.0.1 so the existing
  `whoami` client operation and identity-probe callers keep compiling and their
  wire contract does not change. Whether a 1.1.0 server still answers `Whoami`
  is **unverified**; treat a failure as an upstream error, not as a local bug.
  `LinkSkillLevelUp` has no gateway route and no client operation.

The 1.1.0 APK sample is a third-party re-signed build; its client descriptors are
used as protocol evidence, not as proof of official binary equivalence.

### JP event-service refresh from 1.4.0 (unreleased)

`proto/jp-descriptors.pb` keeps its JP 1.0.3 base (117 files, 50 services) and
refreshes `entity/event.proto` and `app/event/event_service.proto` from the JP
1.4.0 sample (versionCode 10075), bringing the JP pool to 253 unary methods
(was 249). The change is additive: `GetChallengeMusicTotalRanking`,
`GetTryEvent`, `VisitTop` and `ReceiveEventGlobalAchievementReward` join
`app.event.EventService`, together with `entity.ChallengeMusicScore`,
`entity.EventGlobalAchievementReward` and the try-event messages. No existing
JP service, method or field is removed or altered. JP therefore accepts the
existing `challenge-total-ranking` query and its readable path alias; the HTTP
response schema is unchanged because it already used the 1.1.0 schema. Live JP
responses remain unverified.

### JP arena-service refresh and Arena read queries (unreleased)

`app/arena/arena_service.proto` in `proto/jp-descriptors.pb` is also refreshed
from the JP 1.4.0 sample, bringing the JP pool to 255 unary methods (was 253;
117 files, 50 services). The refreshed file adds `ReportSeasonResultShown`,
`ReceivePromotionReward`, `DeckTrendRequest.band_id` (field 3, int64, with
`music_id` marked deprecated), `ArenaTopResponse` fields 11-14 and
`ReportPenaltyResponse` fields 1-9. It is byte-equivalent to the international
1.1.0 `app/arena/arena_service.proto`; every existing JP service, method and
field is retained.

The gateway adds five read-only Arena queries as compatible additions:

- `GET /v1/arena/rewards?arenaSeasonId=...` (path alias
  `/v1/arena/{arenaSeasonId}/rewards`) is available in both public and raw
  modes. Public mode uses a fail-closed whitelist that keeps only
  `masterRanking.maxRank` and `bandRankings[].{bandId, maxRank}`, stripping
  `myRank`, `season` and promotion reward lists.
- `GET /v1/arena/top?arenaSeasonId=...`,
  `GET /v1/arena/my-rank?arenaSeasonId=...`,
  `GET /v1/arena/consecutive-wins?arenaSeasonId=...` (with readable
  `/v1/arena/{arenaSeasonId}/{top,my-rank,consecutive-wins}` aliases) and
  `GET /v1/arena/matching-histories` return 403 `response_policy` in public
  mode and are available only in raw mode. They expose account-specific state.

No Arena write RPC (`ReportPenalty`, `SaveDedicatedDecks`,
`ReportSeasonResultShown`, `ReceivePromotionReward`) is exposed.

`deck-trend` validation is relaxed to accept a positive `bandId`, a positive
`musicId`, or both, with only `arenaSeasonId` required at query-parameter parse
time; a request with neither positive key is rejected locally. Existing
`musicId` query and path callers remain compatible. The new readable alias
`/v1/arena/{arenaSeasonId}/band/{bandId}/deck-trend` is additive. In OpenAPI,
`musicId` is no longer marked required (it remains deprecated) and `bandId`
remains an optional query parameter.
