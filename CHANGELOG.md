# Changelog

All notable changes to the canonical OpenAPI specification are documented
here. The version follows Semantic Versioning; a breaking change to the
wire format is a MAJOR bump.

## v4.5.0 — 2026-12-02

- Wire contract from `tastile-core` `release-2-1-0` @ `315bb74a`
  (core#665 schedule-drafts OpenAPI coverage via PR #666).
- Adds 3 paths: `POST /v1/schedule-drafts`,
  `GET /v1/schedule-drafts/{id}`,
  `POST /v1/schedule-drafts/{id}/operations` — the schedule composition
  draft endpoints that were mounted but undocumented (previously in
  the router-parity `UNDOCUMENTED_BASELINE`).
- Adds 4 schemas: `ScheduleDefinitionDraftSchema`, `SetBaseDraftSchema`,
  `DraftOperationSchema`, `AppendDraftOperationRequestSchema`.
- Additive only: no path, method, or schema removed or narrowed;
  verified by semantic diff against v4.4.0 (3 new operations, 4 new
  schemas, zero changed lines).

MINOR — backward-compatible additions only. Unblocks typed client
generation for tastile-web#188.

## v4.4.0 — 2026-12-02

- Wire contract from `tastile-core` `release-2-1-0` @ `95889da7`
  (core#657 typed Window read schemas via PR #660).
- `GET /v1/windows` and `GET /v1/windows/{id}` 200 bodies change from
  `schema: {}` (untyped) to `array[WindowReadSchema]` /
  `WindowReadSchema`; adds `WindowReadSchema` and
  `WindowRuleReadSchema` (flat read row: position_no / weekday_mask /
  time_*_min / holiday_kind / date_range_* / offset_min /
  label_placement / parent_placement / gap_*), distinct from the
  command write shape `WindowRuleSchema`.
- Wire format unchanged: same paths, methods, and JSON shapes; only
  the spec gains concrete schemas where `unknown` was emitted.
  Verified by semantic diff against v4.3.0 (2 operations retyped, 2
  schemas added, zero removed or narrowed).

MINOR — backward-compatible; generated client types improve from
`unknown` to concrete shapes.

## v4.3.0 — 2026-12-02

- Wire contract from `tastile-core` `release-2-1-0` @ `631da936`
  (core#645 `GET /v1/windows` catalog read via PR #647; also carries
  core#650 reflow fix PR #651 which does not touch the API surface).
- Adds 1 path: `GET /v1/windows` — owner-scoped Window catalog list
  read for `scope_window` picker authoring (v1/14 §18-2), with an
  optional `kind` filter.
- Additive only: no path, method, or schema removed or narrowed;
  verified by diff against v4.2.0 (1 new operation, 32 added lines,
  zero changed lines).

MINOR — backward-compatible additions only.

## v4.2.0 — 2026-12-01

- Wire contract from `tastile-core` `release-2-1-0` @ `6ebf72a7`
  (core#617 authoring/read contract via PR #639, core#607 QS-08 scope /
  condition capability).
- `SourceScheduleDefinitionSchema.active_condition` widens from
  `string | null` (persisted ConditionId only) to `oneOf`
  `null | uuid | ConditionSchema`: write payloads accept an inline
  Condition AST which the server persists (v1/14 §18-1); reads still
  return the persisted id only. Backward compatible — existing uuid
  payloads are unchanged.
- Adds 4 paths: `POST /v1/windows` (create Window, returns the
  WindowRefId), `POST /v1/windows/{id}/rules` (append WindowRule),
  `GET /v1/windows/{id}` and `GET /v1/conditions/{id}` read models
  (v1/14 §18-2 canonical scope_window authoring path).
- Additive only: no path, method, or schema removed or narrowed;
  verified by semantic diff against v4.1.0 (4 new operations, 1 widened
  member, supporting schemas).

MINOR — backward-compatible additions only.

## v4.1.0 — 2026-11-30

- Wire contract from `tastile-core` `release-2-1-0` @ `b45a007c`
  (core#587 relations presence contract via PR #611, core#607 scope
  window / active condition via PR #609, plus the runtime read/command
  surface merged earlier on the release line).
- Adds 16 paths covering the runtime surface: `GET /v1/tiles/{id}` and
  `/detail`, `PATCH`/`DELETE /v1/tiles/{id}`, tile lifecycle commands
  (`update`, `plan`, `complete`, `defer`, `extend-phase`, `start`,
  `memos`), `GET /v1/placements/{id}`, placement commands (`changes`,
  `close`, `detach`), `GET /v1/executions/{id}` and `/basis`,
  `GET /v1/change-sets/{id}`.
- `SourceScheduleDefinitionSchema` gains optional `scope_window` and
  `active_condition` (`uuid | null`): persisted WindowRef of a
  LABEL_SPAN / PARENT_SPAN window and the generation-time active
  condition (v1/02 §Source scope window, storage V1_091).
- Source-tile command payloads document the `relations` member
  semantics: `null` or omitted means "keep the current set", an array
  is the authored set (core#587 / v1/14 §17).
- Additive only: no path, method, or schema removed; `/v1/timeline`
  relocates in document order and several descriptions are updated
  (verified by diff against v4.0.0).

MINOR — backward-compatible additions only.

## v4.0.0 — 2026-11-24

- Wire contract from `tastile-core` `release-2-1-0` @ `b0d706e0` (core#558 /
  core#559 / core#560 / core#572, merged via PR #568 / #569 / #570 / #577:
  sync contract v2 snapshot/delta/SSE + offline command `observedAt` +
  `CommandResponse.received_at`/`accepted_at`).
- Adds `GET /v1/sync/snapshot` (`get_sync_snapshot`) returning
  `SyncSnapshotResponseSchema` (`snapshot_cursor` + `SyncEntitySchema`
  pages) and `GET /v1/sync/stream` (`get_sync_stream`), the SSE
  change-notification doorbell (`text/event-stream`, `Last-Event-ID`
  resume, heartbeat/`retry:` hints, per-owner/global connection caps,
  429 `ApiError` body).
- `SyncChangeSchema` is replaced by the entity-oriented v2 shape
  (`change_kind` 0=UPSERT / 1=TOMBSTONE, `entity_kind`, `entity_id`,
  `occurred_at`, `state`); `SyncEntityKind` registry is 0=TILE /
  1=SOURCE_TILE / 2=PLACEMENT / 3=EXECUTION / 4=SESSION
  (v1/14 §6-1..§6-4).
- `GET /v1/sync` `limit` is now `1..=1000` (default 100) with out-of-range
  `422`; the `400` malformed-cursor response is removed in favor of `422`.
- All command request schemas gain optional `observed_at`
  (v1/14 §1-1 `observedAt`); `occurred_at` remains on the wire as the
  deprecated alias the server ignores (core#560).
- `CommandResponse` gains required `received_at` (server receipt time)
  and `accepted_at` is now documented as the commit-confirmed time
  (core#572, v1/14 §1-1 "Received at" / "Committed at").
- 2 added paths, 2 added schemas, 1 removed schema, 18 changed schemas,
  1 changed operation (verified by full-document semantic diff against
  v3.10.0).

MAJOR (`SyncChangeSchema` field set replaced and `SyncAggregateRefSchema`
removed — generated client types for sync consumers break; `observed_at`
additions and the two new endpoints are otherwise additive).

## v3.10.0 — 2026-11-23

- Wire contract from `tastile-core` `release-2-1-0` @ `a88bd3d1` (core#504 /
  core PR #533 + #534: publish `GET /v1/sync`, standardize `CURSOR_EXPIRED`).
- Adds `GET /v1/sync` (`get_sync`) with `SyncResponseSchema` /
  `SyncChangeSchema` / `SyncAggregateRefSchema`, and `ApiErrorSchema` as the
  machine-processable body for the HTTP 410 response.
- `ApiErrorKind` gains value `8` = `CURSOR_EXPIRED`; the 410 body is now the
  standard `ApiError` envelope (`{kind, message, current_revision,
  violations}`) instead of a bespoke `error.code` object.
- 1 added path, 4 added schemas, 0 removed/changed operations or schemas
  (verified by full-document diff against v3.9.0).

MINOR (backward-compatible addition; `DOMAIN_EVENT_RETENTION_ENABLED`
remains OFF until consumer resync support ships).

## v3.9.0 — 2026-11-20

- Wire contract from `tastile-core` `release-2-0-0` @ `bf4422d9` (core#413 /
  core PR #415: faithful reflow preview endpoint).
- Adds `POST /v1/source-tiles/{id}/reflow/preview`
  (`preview_source_tile_reflow`): runs the same reflow code path inside a
  rolled-back transaction and returns the `CommandResponse` apply would
  produce. Requires the `tastile.write` scope and `expected_revision`,
  enforced identically to apply (stale → 409).
- 1 added operation, 0 removed/changed operations or schemas (verified by
  full-document semantic diff against v3.8.1).

MINOR (backward-compatible addition).

## v3.8.1 — 2026-11-20

- Wire contract from `tastile-core` `release-2-0-0` @ `0e6ecb2f` (core PR #401:
  restore doc-comment-derived summaries, add doc comments to the 11
  operations that lacked one).
- Summary text only — 0 added/removed/changed operations or schemas.
  The v3.8.0 summaries were generic replacements that overwrote richer
  doc-comment summaries; this release restores them (e.g.
  `list_access_grants` is again "Grants visible to the actor (as owner
  or grantee), newest first.").

PATCH (doc-metadata only; generated client types unchanged except
comment text).

## v3.8.0 — 2026-11-20

- Wire contract from `tastile-core` `release-2-0-0` @ `e8219616` (core#399 /
  core PR #400: OpenAPI security schemes, operation summaries, servers,
  pinned `info.version`).
- 36 paths, 196 component schemas — path/schema set unchanged; the diff is
  contract metadata only (0 added/removed/changed operations or schemas,
  verified by full-document semantic diff).
- `openapi.yaml` `info.version` `1.1.0` → `1.2.0` (additive contract
  metadata; the axis stays independent of the Core product version 2.0.0
  per `docs/compatibility.md`).
- Redocly lint (`redocly/cli` 1.25.5, CI gate): **0 errors** — was 58
  errors on v3.7.0 (`security-defined` 46, `operation-summary` 11,
  `operation-4xx-response` 1, `no-empty-servers` 1). Remaining: 1 warning,
  `operation-4xx-response` on `signout`, which is intentional — the
  endpoint is contractually idempotent and returns 204 for absent or
  unresolvable credentials.

Additive contract metadata (MINOR bump — no wire-format change):

- `components.securitySchemes`: `bearerAuth` (HTTP bearer; `tastile_api_token`
  cookie is a documented fallback), `webAssertion`
  (`x-tastile-web-assertion`), `webBridgeSecret` + `webBridgeSessionUser`
  (ANDed pair for the web BFF bridge), `apiTokenCookie`.
- Root `security`: the four credential alternatives as OR requirements,
  matching `authenticate_v2` precedence in `tastile-core`.
- `GET /v1/owners/{kind}/{id}/profile` declares an anonymous `{}`
  alternative plus credentials — unauthenticated callers intentionally
  receive a minimal projection.
- `servers: [{url: "/"}]` (the document is served same-origin at
  `/v1/openapi.json`).
- `summary` on all 46 documented operations.
- `x-tastile-required-scope` extensions are unchanged and remain the
  authoritative per-operation scope metadata.

## v3.7.0 — 2026-11-18

- Wire contract from `tastile-core` `release-1-1-0` @ `1380ec30` (core#368
  command POST registrations merged via core PR #382; verified byte-identical
  to the earlier generation from branch `368` @ `baf72742` pre-merge — the
  derivation chain cites the released SHA).
- 36 paths, 196 component schemas (was 35 / 180).
- Generated from `tastile-core`'s `dump_openapi` binary;
  YAML regenerated with PyYAML `sort_keys=False` (v1.0.1+ file style).

Backward-compatible additions (MINOR bump — purely additive, verified by
full-document diff: 0 changed paths/schemas, 0 removed operations):

- Newly documented operations on existing paths (core#368):
  - `POST /v1/tiles` (`create_tile`)
  - `POST /v1/placements` (`create_placement`)
  - `POST /v1/sessions` (`create_session`)
  - `POST /v1/sessions/{id}/deliveries` (`enqueue_delivery`)
  - `POST /v1/endpoints` (`create_endpoint`)
  - `POST /v1/api-tokens` (`create_api_token`)
- Newly documented paths/operations merged into core since v3.6.0:
  - `GET /v1/owners/{kind}/{id}/profile` (`get_owner_profile`) — closes
    the v3.6.0 known-gap note
  - `GET /v1/runtime/paths`, `POST /v1/runtime/paths`
- Newly documented schemas:
  - `ApiTokenCreatedSchema`, `CreateEndpointRequest`,
    `CreatePlacementPayloadSchema`, `CreatePlacementRequest`,
    `CreateSessionPayloadSchema`, `CreateSessionRequest`,
    `CreateTilePayloadSchema`, `CreateTileRequest`,
    `EnqueueDeliveryPayloadSchema`, `EnqueueDeliveryRequest`,
    `OwnerProfileReadResponse`, `PlacementSourceRefSchema`,
    `RuntimePathRowSchema`, `RuntimePathUpsertSchema`, `StampSchema`,
    `TileMetaMinSchema`

## v3.6.0 — 2026-11-19

- Wire contract from `tastile-core` `release-1-1-0` @ `58f92992` (post-#339
  merges: core#341 cursor variant scoping, core#342 grant audit authz, and
  test-only PRs #355/#357/#358 — none change the wire surface; the
  `main` → `release-1-1-0` merge `2cc3694c` for PR #207 carried the
  `patch_owner_profile` utoipa registration into the release line).
- 35 paths, 180 component schemas (was 34 / 178).
- Generated from `tastile-core`'s `dump_openapi` binary at that SHA;
  YAML regenerated with PyYAML `sort_keys=False` (v1.0.1+ file style).

Backward-compatible additions (MINOR bump — purely additive, verified by
full-document diff: 0 changed paths/schemas):

- Newly documented paths:
  - `PATCH /v1/owners/{kind}/{id}/profile` (`patch_owner_profile`)
- Newly documented schemas:
  - `PatchOwnerProfileRequest`
  - `OwnerProfileWriteResponse`

Known remaining gap (tracked separately): `GET /v1/owners/{kind}/{id}/profile`
is routed but has no utoipa registration, so it does not appear in this
contract.

## v3.5.0 — 2026-11-17

- Wire contract from `tastile-core` `release-1-1-0` @ `d148241d` (Core PR #339 /
  issue #338 — previously undocumented endpoints registered in the utoipa
  `paths(...)` set; Core PR #343 / issue #340 does not change the wire
  surface).
- 34 paths, 178 component schemas (was 27 / 165).
- Generated from `tastile-core`'s `dump_openapi` binary at that SHA;
  YAML regenerated with PyYAML `sort_keys=False` (v1.0.1+ file style).

Backward-compatible additions (MINOR bump — purely additive, no existing
path or schema changed):

- Newly documented paths:
  - `GET /v1/access/grants` (`list_access_grants`)
  - `GET /v1/access/grants/pending-for-me` (`list_pending_access_grants`)
  - `GET /v1/access/grants/{id}/audit` (`list_access_grant_audit`)
  - `GET /v1/access/notifications` (`list_access_notifications`)
  - `GET /v1/api-tokens` (`list_api_tokens`)
  - `GET /v1/endpoints` (`list_endpoints`)
  - `GET /v1/schedule-reference-catalog` (`list_schedule_reference_catalog`)
- These endpoints already migrated to the v1/14 §15 list contract
  (`items` / `count` / `next_cursor` with `limit` / `cursor` / `offset`)
  in v3.4.0's wire but were not yet documented; this release records the
  already-live wire shape, it does not introduce a new contract.
- New component schemas include `AccessGrantSchema`,
  `AccessGrantListResponse`, `AccessAuditEventSchema`,
  `AccessAuditListResponse`, `AccessNotificationSchema`,
  `AccessNotificationListResponse`, `ApiTokenViewSchema`,
  `ApiTokenListResponse`, `EndpointViewSchema`, `EndpointListResponse`,
  `EndpointCapabilitySchema`, `ScheduleReferenceCatalogItemSchema`, and
  `ScheduleReferenceCatalogListResponse`.

## v3.4.0 — 2026-11-17

- Wire contract from `tastile-core` `release-1-1-0` @ `0e89b271` (Core PRs
  #336 / issue #333 and #337 / issue #334, list reads migrated to the
  v1/14 §15 list contract).
- 27 paths, 165 component schemas (was 26 / 162).
- Generated from `tastile-core`'s `dump_openapi` binary at that SHA;
  YAML regenerated with PyYAML `sort_keys=False` (v1.0.1+ file style).

Backward-compatible additions (MINOR bump):

- Newly documented path: `GET /v1/recurring/{id}/instances`
  (`list_recurring_instances`), returning `RecurringInstanceListResponse`
  (`items` / `count` / `next_cursor`, v1/14 §15-1) with `limit` /
  `cursor` / `offset` query parameters.
- `GET /v1/prompts/pending` (`list_pending_prompts`) now returns
  `PromptListResponse` (`items` / `count` / `next_cursor`) instead of a
  bare `PromptView` array, with the same `limit` / `cursor` / `offset`
  parameters; `offset` is retired and any value is rejected (422).
- New component schemas: `PromptListResponse`,
  `RecurringInstanceListResponse`, `RecurringInstanceSchema`.
- Note: `GET /v1/endpoints`, `/v1/api-tokens`,
  `/v1/schedule-reference-catalog`, `/v1/access/grants*` and
  `/v1/access/notifications` also migrated on the wire (core#334) but
  remain undocumented in this spec — they are not registered in the
  utoipa `paths(...)` set, unchanged from previous versions.

## v3.3.0 — 2026-11-17

- Wire contract from `tastile-core` `release-1-1-0` @ `23630864` (Core PR #335 /
  issue #332, delivery list reads migrated to the v1/14 §15 list contract).
- 26 paths, 162 component schemas (was 24 / 160).
- Generated from `tastile-core`'s `dump_openapi` binary at that SHA;
  YAML regenerated with PyYAML `sort_keys=False` (v1.0.1+ file style).

Backward-compatible additions (MINOR bump):

- Newly documented paths: `GET /v1/sessions/{id}/deliveries`
  (`list_session_deliveries`) and `GET /v1/endpoints/{id}/deliveries`
  (`list_endpoint_deliveries`), returning `DeliveryListResponse`
  (`items` / `count` / `next_cursor`, v1/14 §15-1) with `limit` /
  `cursor` / `state` query parameters.
- `offset` remains accepted on the wire shape but is retired: any value
  is rejected by the server.
- New component schemas: `DeliveryListItemSchema` (public projection of
  a `v1_delivery` row) and `DeliveryListResponse`.

## v3.2.0 — 2026-11-17

- Wire contract from `tastile-core` `release-1-1-0` @ `ce00fab` (Core PR #329 /
  issue #326, definition read-back for lossless CLI editing).
- 24 paths, 160 component schemas (was 24 / 159).
- Generated from `tastile-core`'s `dump_openapi` binary at that SHA;
  YAML regenerated with PyYAML `sort_keys=False` (v1.0.1+ file style).

Backward-compatible addition (MINOR bump):

- `SourceTileDetailRead.definition` (`SourceTileDefinitionSchema`,
  v1/14 §17): the write-shaped definition (`tile` / `plan` / `flows` /
  `relations` / `source_client_local_id`) read back from normalized
  persisted state. `schedule` stays on `SourceTileRead.schedule`;
  `horizon` is never persisted and never returned; relation refs are
  emitted as `Existing` (v1/14 §17-2). Enables merge-or-replace edits
  (tastile-cli #12).
- `subject_source_ref` description on relation payload schemas now
  documents that read-back always emits `Existing` and clients must
  rewrite to `Local` bound to a fresh `source_client_local_id`.

## v3.1.0 — 2026-11-17

- Wire contract from `tastile-core` `release-1-1-0` @ `28b2b3c5`
  (Core PR #327 / issue #300 plus the already-integrated monthly
  contract of core #322–#325, on top of the v3.0.0 base `0c130c5`).
- 24 paths, 159 component schemas (was 23 / 146).
- Generated from `tastile-core`'s `dump_openapi` binary at that SHA;
  YAML regenerated with PyYAML `sort_keys=False` (v1.0.1+ file style).

Backward-compatible additions (MINOR bump):

- Newly documented path: `GET /v1/timeline` (`get_timeline`, v1/14 §4).
  The endpoint was already served by the API — including the
  `include_labels` opt-in that returns the non-blocking LABEL
  (`role = 1`) placements — but absent from the published contract, so
  typed consumers could not call it (core #300 / PR #327).
- New component schemas: `TimelineItemSchema` and its nested view
  schemas (`TimelineSpanSchema`, `TimelineContentSchema`,
  `TimelineVisualSchema`, `TimelineInsideSchema`,
  `TimelineSourceSchema`, `TimelineChangeKeySchema`,
  `TimelineViolationSchema`, `TimelineResolutionSchema`,
  `TimelineOwnerRefSchema`, `TimelineOwnerProfileSchema`,
  `TimelineOwnerEmbedSchema`). All discriminators are the stable
  numeric constants of v1/10 §2.
- Monthly source generation is now contractual (core #322–#325,
  integrated on `release-1-1-0` but unpublished until now):
  `SourceGenerationSchema.kind` documents `3 = monthly` and adds
  `monthly_rule` (`MonthlyRuleSchema`, required iff `kind = 3`;
  `kind` 0 = by_day / 1 = by_weekday with `day_of_month`,
  `week_of_month`, `weekday` bounds).

## v3.0.0 — 2026-11-16

- Wire contract from `tastile-core` `release-1-1-0` @
  `2a349aa1` (Core PR #313 / issue #307 on top of the v2.0.0 base
  `d3146d38`).
- 23 paths, 146 component schemas (was 20 / 140).
- Generated from `tastile-core`'s `dump_openapi` binary at that SHA;
  YAML regenerated with PyYAML `sort_keys=False` (v1.0.1+ file style).

Breaking changes (MAJOR bump):

- `GET /v1/tiles` now returns `TileListResponse`
  (`{items, count, next_cursor}`) instead of a bare array. `limit`
  default 500 -> 100, range 1..=1000 (out-of-range `422`, was silent
  clamp); `offset` -> `422`; `cursor` added. Post-projection filters
  (`lifecycle`, `search`, `exclude_future`, `range` start,
  `owner_ids`) are applied while scanning keyset batches
  (core #307 / PR #313).
- `GET /v1/candidates` now returns `CandidateListResponse` envelope
  instead of a bare array with implicit `LIMIT 500`. Ordering gains a
  `placement_id` tiebreak (core #307 / PR #313).
- `GET /v1/labels` now returns `LabelListResponse` envelope instead of
  a bare array. `limit` default 200 -> 100, clamp -> `422`; ordering
  `label ASC` via opaque text cursor (core #307 / PR #313).
- `GET /v1/sessions` now returns `SessionListResponse` envelope instead
  of a bare array with implicit `LIMIT 200`. Ordering
  `created_at DESC, id DESC` (core #307 / PR #313).
- `GET /v1/source-tiles/{id}/completion` keeps its bare-array
  complete-set shape, but all paging parameters (`limit`, `cursor`,
  `offset`, `occurrence_*`, `placement_*`) are now rejected `422`
  instead of silently ignored (core #307 / PR #313).
- Newly documented paths (previously absent from the spec):
  `GET /v1/candidates` (`list_candidates`), `GET /v1/labels`
  (`list_labels`), `GET /v1/sessions` (`list_sessions`).

Contract clarifications (non-breaking):

- Non-numeric paging params surface as axum `400` at deserialize;
  numeric out-of-range / `offset` / corrupt or foreign cursor remain
  `422` `VALIDATION` (v1/14 §15-2 note).
- `/v1/tiles` `view_mode`/`granularity` are accepted but ignored;
  `range` uses only its start bound (v1/14 §15-3 note).
- Remaining uncontracted list surfaces (deliveries, recurring
  instances, endpoints, access/*, api-tokens, prompts/pending,
  schedule-reference-catalog, calendar/*) are explicitly out of §15
  scope pending core#315 (v1/14 §15-5).

## v2.0.0 — 2026-11-16

- Wire contract from `tastile-core` `release-1-1-0` @
  `d3146d38305c8bc27074195c24f642ca25b02212` (Core PRs #302–#306 plus
  the #310/#311 CI-trigger change; issues #294–#298).
- 20 paths, 140 component schemas (was 19 / 133).
- Generated from `tastile-core`'s `dump_openapi` binary
  (`crates-v1/api/src/bin/dump_openapi.rs`); YAML regenerated with
  PyYAML `sort_keys=False` to match the v1.0.1 file style.

Breaking changes (MAJOR bump):

- `ReflowSourceTileRequest.expected_revision` is now **required**
  (non-null `int64`). Requests that omit it are rejected `422`;
  a stale revision is rejected `409` (core #298 / PR #302).
- `GET /v1/source-tiles` now returns `SourceTileListResponse`
  (`{items, count, next_cursor}`) instead of a bare array. Supports
  `limit` (default 100, max 1000) and an opaque `cursor`; `offset`
  is rejected `422` (core #297 / PR #305).
- `GET /v1/source-tiles/{id}/placements` now returns
  `PlacementTileListResponse` (same envelope) instead of a bare array.
- `SourceTileDetailRead.occurrences` and `.placements` are now paged
  `{items, count, next_cursor}` objects instead of arrays. Occurrence
  and placement cursors are independent (core #297 / PR #305).

Added (backward-compatible):

- `GET /v1/placements` (`list_placements`) → `PlacementListResponse`.
- `SourceOccurrenceRead.blocked` → `SourceOccurrenceBlockedRead`
  exposing the numeric unplaced reason (`0` INSUFFICIENT_CAPACITY,
  `1` LIMIT_CONFLICT, `2` PRIORITY_TIE_CONFLICT),
  `conflicting_source_tile_id`, and `blocked_at` (core #295 / PR #304).
- `AggregateMetaSchema.unplaced_occurrences` listing occurrences that
  could not be placed, with reasons (core #295 / PR #304).
- `limit`/`cursor` query parameters and `422` validation responses on
  the migrated list endpoints.

Non-wire behavioral notes for consumers: same-priority conflicts now
resolve deterministically (`priority DESC, source_tile_id ASC`) and the
loser stays visible as a blocked occurrence; source-tile update/reflow
is scoped to the target source so unrelated placements are preserved
(core #294 / PR #306). Cursor pagination replaces the previous silent
caps, so clients must follow `next_cursor` to retrieve complete lists.

## v1.0.1 — 2026-09-27

- Issue #153 wire contract refresh for the 2026-09-27 production release
  train (Core 1.0.1, Web 1.0.2, CLI 1.0.0).
- 19 paths, 133 component schemas (path / schema count unchanged from
  v1.0.0; 153 work in Core is internal — `AuthContext`, `ScopeSet`,
  central `require()` middleware — not exposed as new endpoints on the
  Core surface).
- Generated from `tastile-core`'s `dump_openapi` binary
  (`crates-v1/api/src/bin/dump_openapi.rs`) at core `release-1-0-1`
  `8beacd06497ee81e49cdb5f1a0ca0eaf4fb410cd` (3 cherry-picked 153
  commits: `30ab141` granular API-token scope + AuthContext central
  pattern, `f729831` complete central `require()` pattern across
  handler inventory, `8beacd0` `Scope::All` acts as wildcard +
  parse rejects empty input).
- Added (backward-compatible):
  - `ScopeSchema` (`tastile.read` | `tastile.write` | `tastile.all` —
    enum-style three-state scope type surfaced to clients that mint
    API tokens via the new granular path).
  - `x-tastile-required-scope` extension attribute on existing
    endpoint operations (e.g. `signout`: `none`). Lets clients and
    Code generators enforce per-route scope checks without parsing
    prose descriptions.
- Note: Web-side `/cli/authorize` and `/api/cli/token` (the PKCE flow
  for tastile-cli) live in `tastile-web`, not Core, and are not part
  of this spec. Their wire contract is documented in
  `docs/cli/issue-153.md` of `tastile-web`.

## v1.0.0 — 2026-09-12

- Release frozen contract for the 2026-09-19 free release (C07;
  core #132 merged, final regen from the integrated SHA verified
  zero-diff).
- 19 paths, 133 component schemas.
- Generated from `tastile-core`'s `dump_openapi` binary
  (`crates-v1/api/src/bin/dump_openapi.rs`) at core
  `release-0-6-0` `3fa63fa59afd4cabcf2a5dca2fddbe1bb2e79539`
  (Merge PR #132, review fixes + C04F snapshot-key fix; spec output
  verified zero-diff against this revision).
- Added (backward-compatible):
  - `POST /v1/auth/signout` (credential revoke, idempotent 204 only).
  - `DELETE /v1/owners/{kind}/{id}` + `OwnerDeleteResponseSchema`
    (logical delete, 30-day retention; `kind = 0` only, `1..4` → 404).
  - `GET /v1/owners/{kind}/{id}/export` (`application/x-ndjson`,
    one `{ table, row }` object per line; `kind = 0` only).
    No metadata component by design — the operation documents the
    line contract inline.
  - `ApiTokenCreateRequestSchema` (`POST /v1/api-tokens`, explicit
    `expires_at` per ADR-0010 §D-1.1).
- Removed (dead endpoints, routes no longer in the router; MAJOR bump
  per this repo's versioning rule):
  - `/v1/executions/{id}/facts`, `/v1/executions/{id}/tasks`,
    `/v1/plans/{id}/completion-result`, `/v1/sessions/{id}/close`.
- Kept: `RequestKindSchema::MarkTask` (server-implemented,
  `decision_runtime_repo`, kind 5).

## v0.1.0 — 2026-08-29

- First published canonical OpenAPI 3.1 spec for the Tastile v1 API.
- 20 paths, 137 component schemas.
- Generated from `tastile-core`'s `dump_openapi` binary
  (`crates-v1/api/src/bin/dump_openapi.rs`).
- README documents the consumer wiring per repo (core, web, android,
  desktop).
- OpenAPI contract invariants enforced by
  `tastile-core/crates-v1/api/tests/openapi_schema.rs` and
  `openapi_router_parity.rs`:
  - No `serde_json::Value` schemas anywhere in the doc.
  - No `semantic_role` field anywhere (v1/10 §10 ban on
    "is this a break?" discriminator).
  - `TileListView` exposes the visible wire set: `id`, `title`,
    `lifecycle`, `worked_minutes`, `break_minutes`, `temporal`,
    `recurrence` (plus implementation-added `done_definition`,
    `done_rule`, `labels`, `next_action`, `objective_mode`, `plan_id`,
    `projected_next_start_at`, `resume_note`, `source`,
    `target_rest_min`, `target_work_min`).
  - `SourceTileRead.source_state`, `SourceGenerationSchema.weekday_mask`,
    and the `excluded_dates` default of `[]` are present.