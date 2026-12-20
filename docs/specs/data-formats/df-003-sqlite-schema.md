# df-003: SQLite metadata schema

- **ID:** df-003
- **Version:** 0.17.0
- **Status:** Draft
- **Supersedes:** —
- **Superseded-by:** —
- **Source:** SPEC.md §5 (migrated; minimum semantics)

## Scope

The metadata store `meta.sqlite` (df-002 layout): the `documents`,
`representations`, `chunks`, `spans`, and `settings` tables. The exact SQL types
MAY vary; the **semantics below are normative**. The `chunks.chunk_id` integer is
the same identifier surfaced in [df-006](df-006-hit-citation.md) and used as the
ANN label (bs-008); the `spans` row is the at-rest form of the
[df-005](df-005-span.md) `Span`.

## Specification (normative)

### 5.1 `documents`

- `doc_id` (PK)
- `rel_path` (unique, normalized `/`)
- `source_type` (`file | archive_member`)
- `doc_type` (`code | text | md | pdf | image | audio | video | data | html | archive | binary_ignored | …`)
- `size_bytes`
- `mtime_unix`
- `content_hash` (stable, e.g. blake3/sha256)
- `status` (`ok | skipped | error`, plus any implementation state below)
- `error` (nullable)
- `deleted` (boolean; tombstone)
- `canonical_doc_id` (optional; `0`/self when canonical, otherwise the `doc_id`
  of the canonical document this row is an **alias** of — bs-002 dedup)
- `is_alias` (optional boolean; `true` for a non-canonical member of a duplicate
  group). Alias rows share the canonical `content_hash` and hold **no**
  representations, chunks, or embeddings.

**The persisted `status` vocabulary MAY be wider than the published one
(normative).** The three states above are the minimum. A store MAY persist
further states where it needs to record WHY a row is not indexed, and two are
common enough to name here:

- a **secret-withheld** state, for a document deliberately not indexed because
  it matched secret detection;
- a **not-yet-indexed** state, for a row the store knows about and has not
  finished processing.

These are storage detail, not contract. What a client sees is the projection
`SPEC.md §15.5` defines, and a store that persists an extra state MUST publish
it through that table: secret-withheld projects to `skipped` with skip reason
`secret_excluded`, and not-yet-indexed projects to `pending`. A store MUST NOT
publish a persisted state directly if the projection names a different value,
and it MUST NOT report a not-yet-indexed row as `ok`.

This resolves the `status` half of the df-003 / reference-implementation
conflict: the two contracts disagreed because one described storage and the
other described the wire, without saying which was which.

### 5.2 `representations`

- `rep_id` (PK)
- `doc_id` (FK)
- `rep_type` (`raw_text | extracted_markdown | transcript | annotation_text | annotation_json | summary | editorial | recognition | caption | onscreen_text | synopsis`)
- `rep_hash` (stable; changes when the rep changes)
- `created_unix`
- `meta_json` (MUST include provider/model for OCR/transcription/annotation when applicable)
- `deleted` (boolean; tombstone)

**`representation_texts` (additive companion table; SPEC §8.1.9).** Keyed by
`rep_id` (FK; deleted with its representation), it holds the representation's
**document text**: the string the chunk rune spans (§5.3) index into. It is
written only while late chunking (`ingest.late_chunking`, bs-011) is enabled, and
only for representations whose chunks are text; a missing row means "not
persisted". It is never displayed or cited: `chunks.text` remains the cited text.
Its content is deterministic from the representation (td-001 §8.1.9).

**Transcript `meta_json`** — `provider` (string; the enumeration is **not closed**
to `mistral|elevenlabs` — any STT-capable provider per td-001 is valid), `model`,
optional `model_version` (part of the derivation identity, td-003), `timestamps`
(bool), optional `timing` (`provider` default | `estimated` fallback), optional
`words` (per-word timing captured), optional `language` (source language),
optional `source` (`stt` | `sidecar`), optional `decoded_by`
(`<profile>|<model>`, the STT profile and model that decoded the text, recorded
on a machine STT transcript when one profile decoded the whole transcript; a reader
that names the engine uses it before `provider`/`model`; not part of the
derivation identity; absent = no assertion; SPEC.md §8.2.4), optional
`duration_ms`, conditional
`coverage` (REQUIRED on every transcript decoded in two or more windows, absent on
a single-request decode and on a sidecar; which part of the recording it covered:
`windows_attempted`, `windows_decoded`, coalesced `ranges`, `decoded_ms`,
`duration_ms`; td-003 §8.6.13. Absent = no assertion, never "complete").

A **translated** transcript also records `source_language`, `translate_provider`,
`translate_model`. A **diarized** transcript (td-003) also records `diarized`
(bool), optional `diarize_provider` / `diarize_model` (part of the derivation
identity), and optional `speakers` (the distinct speaker ids, each optionally
with a `label`; per-segment attribution lives on the span's
`extra_json.speaker`).

**Recognition `meta_json`** (SPEC.md §5.2, §8.9): a `recognition` representation
holds the annotations that the recognition backend returned for one video. It is
model-derived. Its `meta_json` records `source: recognize`, `provider`, `model`
(the backend's `recognizer.name`), `model_version` (`recognizer.version`) and,
when a persisted annotation references a defined id, the entity dictionary
`entities` (`[{id, label, aliases?}]`). The per-annotation attribution lives on
each chunk's `time` span (df-005).

**Editorial `meta_json`** (SPEC.md §7.11.4): an `editorial` representation holds
the imported annotations of one source for one document. It records `source`,
`key_kind`, `key`, optional `match`, `record_hash`, `imported_unix`,
`name_folds` (the folds that built its person ids) and the
detected-language fields, and no provider or model: it is authored data, not
model-derived (td-003 §8.6.7).

**Summary `meta_json`** — the `summary` `rep_type` and the full `meta_json`
contract (`summary_level`, generator identity, `prompt_version` / optional
`prompt_hash`, the `coverage` parent→child linkage — `source_rep_id` + an inclusive
`document` / `ordinals` / `time` range — the same-document invariant, the time-range
overlap predicate, the tile-without-overlap rule, and the text-axis / identity-based
expansion) are defined **normatively in SPEC §5.2** ("Summary meta_json
requirements") and SPEC §9.7 (hierarchical retrieval); the derivation identity is
SPEC §8.6.7. SPEC.md is authoritative — this Draft schema doc records only that a
`summary` row is a normal `representations` row whose `meta_json` follows that
contract; it does **not** restate the rules. A `summary` is an **additive**
`index_kind=text` representation, **not** an embed-identity change (SPEC §8.1.4).

**Detected-language metadata (any representation).** Any representation MAY record
the natural language of its content in `meta_json`, independent of rep type, to
enable multilingual filtering and per-language retrieval (bs-003). Fields are
**optional and additive**; a representation that records none is **unknown
language** (never an error); detection is **best-effort** and MUST degrade
gracefully (td-001/td-003):

- `language` — the **effective** language as a BCP-47 tag (e.g. `en`, `pt-BR`);
  the value matched by the retrieval language filter. Absent ⇒ unknown.
- `language_source` — how `language` was obtained: `detected` (best-effort),
  `configured` (operator pin), or `declared` (asserted by the source, e.g. a
  sidecar suffix or an OCR provider's reported language). Absent ⇒ unspecified.
- `language_confidence` — detector confidence in `[0,1]` for a `detected`
  language; informational only and MUST NOT by itself mark a representation
  unknown.

When a configured (expected) language and a detected language disagree, the
recorded `language` is the **effective** value indexed under, and
`language_source` records which won. A translated transcript's `language` is its
**target** language; `source_language` records what it was translated *from* —
both are matchable per-language values (bs-003).

### 5.3 `chunks`

- `chunk_id` (PK; integer; used as the ANN label)
- `rep_id` (FK)
- `ordinal`
- `text` (or compressed blob)
- `text_hash`
- `tokens_est` (approx)
- `index_kind` (`text | code`) — routes to `vectors_text` or `vectors_code`
- `embedding_status` (`ok | pending | error`)
- `embedding_error` (nullable)
- `chunk_context` (nullable) — the generated document-aware context string for
  contextual retrieval (SPEC §8.1.8); prepended to the **embed** input only
  (`context + "\n\n" + text`), **never** to `text`. NULL when contextual
  retrieval is off, or when the chunk fell back to raw embedding.
- `embedding_mode` (`disabled | contextualized | fallback`) — per-chunk
  contextualization state (SPEC §8.1.8). Disambiguates a NULL `chunk_context`
  (feature off vs. context generated vs. generation failed → embedded raw). The
  re-embed gate reads it to retry `fallback` chunks while contextualization is on,
  and to drive honest coverage. **Not** part of the embed identity (SPEC §8.1.4).
- `rune_start`, `rune_end` (integers; `-1` = unknown) — the chunk's half-open rune
  span `[rune_start, rune_end)` in its representation's document text (§5.2
  `representation_texts`; SPEC §8.1.9). Unicode code points, not bytes. Written for
  every text chunk this edition persists, whether or not late chunking is on; a
  pre-feature row and a media chunk (td-002) have `-1`.
- `deleted` (boolean; tombstone)

> **Migration (late chunking; SPEC §8.1.9).** `rune_start` / `rune_end` and the
> `representation_texts` table (§5.2) are **additive**. An implementation MUST
> migrate an existing index in place, in order: (1) **accept** a database at the
> immediately-prior schema version (never `INDEX_VERSION_MISMATCH`,
> [df-008](df-008-error-taxonomy.md)); (2) **add** `chunks.rune_start` and
> `chunks.rune_end` with the default `-1`, **backfilling** every existing row with
> `-1` (unknown); a `NULL` read from either column MUST be treated as `-1`;
> (3) **create** `representation_texts` empty: no existing representation gains a
> row, and a missing row means "not persisted" (never an error by itself);
> (4) **advance** the schema fence (§5.6 / [df-000](df-000-base.md)) to the new
> value; and (5) **preserve every existing vector**: the embed identity is
> unchanged (its `late_chunking` component has been recorded since it was
> introduced, td-001 §8.1.4), so nothing re-embeds. The unknown value is consulted
> only when late chunking is enabled AND the embedder exposes token embeddings;
> there it is a per-chunk `error` with a `dir2mcp reindex` remediation, never a
> silent chunk-then-embed vector inside a pooled corpus.

> `embedding_status` is the retrieval-eligibility gate: a chunk with status
> `error` MUST be excluded from BM25/lexical results as well as vector results
> (dir2mcp #443), and the embed worker's transient-vs-permanent classification
> governs whether a failed chunk stays `pending` or becomes `error`
> (dir2mcp #412).

> `chunk_context` and `embedding_mode` are **additive** columns for contextual
> retrieval (SPEC §8.1.8; dir2mcp #330). `text` (the persisted, displayed, and
> **cited** chunk text) is **never** the contextualized text: the context lives
> only in `chunk_context` and in the transient embed input, preserving citation
> faithfulness (#403).
>
> **Migration (in-place, no re-embed).** These columns bump this document's schema
> version, and adding them advances the on-disk schema/`index_format_version` fence
> (§5.5 / [df-000](df-000-base.md)). Because they are purely additive and
> back-compatible, an implementation MUST perform this as an **in-place additive
> migration**, in order: (1) **accept** a database at the immediately-prior schema
> version — it MUST NOT reject it with `INDEX_VERSION_MISMATCH`
> ([df-008](df-008-error-taxonomy.md)); (2) **add** the nullable `chunk_context`
> and `embedding_mode` columns and the `embed_contextual` `settings` key (§5.5),
> **backfilling** the pre-feature defaults (`chunk_context = NULL`,
> `embedding_mode = disabled`, `embed_contextual = off`); (3) **advance** the
> `index_format_version` / `PRAGMA user_version` fence to the new value; and
> (4) **preserve all existing vectors** — the embed identity now reads `…|off`
> (SPEC §8.1.4), which compares equal to what the corpus already recorded, so
> nothing re-embeds. `INDEX_VERSION_MISMATCH` is reserved for a version the
> implementation has **no** migration path for, not for this additive step.

### 5.4 `spans` (provenance for citations)

- `chunk_id` (FK)
- `span_kind` (`lines | page | time | region | document`)
- `start` (integer) — `start_line` / `page` / `start_ms` / first page (region)
- `end` (integer) — `end_line` / `page` / `end_ms` / last page (region)
- `extra_json` (nullable) — speaker, confidence, section breadcrumb, bbox, etc.

This is the at-rest form of the [df-005](df-005-span.md) `Span`. A chunk with no
span row is served as a `document` span (df-005), and `open_file` synthesizes
one when no finer provenance exists. A `document` row (`start` and `end` are
`0`) is written for an `editorial` chunk with whole-document scope, so that its
`extra_json` can carry `entities`, `event`, `attributes` and `sources` (SPEC.md
§7.11.4).

For `time` spans on a **diarized** transcript (td-003), `extra_json` MAY carry a
`speaker` (stable per-transcript id) and `speaker_label`; both are
optional/additive — consumers that don't recognize them MUST degrade to a flat
transcript citation. Diarization is **off by default** and provider-dependent.

For `region` spans (structured extraction, td-004), `start`/`end` carry the first
and last page (equal when single-page), and `extra_json` **MUST** carry the
bounding box and **SHOULD** carry the section breadcrumb:

```jsonc
{
  "bbox": { "page": 1, "l": 72.0, "t": 90.5, "r": 523.0, "b": 410.2, "coord_origin": "TOPLEFT" },
  "section": ["Chapter 2", "2.1 Background"],   // heading breadcrumb, outermost first
  "label": "paragraph",                          // a single value (enum below)
  "charspan": [120, 884]                          // optional char offsets into the source element
}
```

- `label` is a **single** discrete value (not pipe-delimited), one of:
  `paragraph`, `section_header`, `list_item`, `table`, `caption`, `code`,
  `formula`, `picture`. For a mixed-label chunk, the dominant (first/longest)
  element's label is used.
- `bbox` coordinates are in the source's point space; `coord_origin` is
  `TOPLEFT` or `BOTTOMLEFT`; implementations SHOULD normalize to `TOPLEFT` and
  record the origin stored.
- `bbox.page` is the **primary page** (first source element in reading order) and
  MUST satisfy `start ≤ bbox.page ≤ end` (single-page ⇒ `start == end == bbox.page`).
- For a multi-element chunk, `bbox` is the union of only the elements **on the
  primary page**; a single bounding box never spans pages.

### 5.5 `settings`

`key`/`value` for at least:

- `protocol_version` = `2025-11-25`
- `corpus_id`
- `index_format_version` — the schema/index version fence; see
  [df-000](df-000-base.md) (also surfaced as `PRAGMA user_version`) and the
  `INDEX_VERSION_MISMATCH` code ([df-008](df-008-error-taxonomy.md)).
- `embed_provider`, `embed_base_url` — `embed_base_url` normalized per
  SPEC §8.1.4 / td-001; `""` is a valid value (pre-existing indexes,
  non-meaningful/default endpoints)
- `embed_text_model`, `embed_text_dim`
- `embed_code_model`, `embed_code_dim`
- `embed_contextual` — the `contextual` component of the embed identity (SPEC
  §8.1.4 / §8.1.8): `off` when contextual retrieval is disabled or falls open to
  off, else `ctx:<hash>` over the canonical generator identity (provider +
  normalized endpoint, model, max_tokens, prompt_version, effective prompt, the
  profile's `chat_reasoning_effort` when it is set and its
  `chat_reasoning_tokens` when it is not `0`, td-001 §8.1.11).
  Absent on a pre-feature index ⇒ treated as `off`.
- `ocr_model`
- `stt_provider`, `stt_model`
- `chat_model`

### 5.6 `emitted_artifacts` (subtitle write-back ownership)

One row per subtitle file the implementation wrote under td-003 §8.6.14. The
table exists so a file the pipeline wrote is never mistaken for an authored
sidecar (td-003 §8.6.4): discovery and the sidecar fingerprint skip a row whose
on-disk `size_bytes` and `mtime_unix` still match (a stat, so discovery never
reads subtitle bytes), and a rewrite under the `refresh` policy first verifies
the on-disk hash against `content_sha256`, dropping the row instead of writing
when it differs (SPEC §8.6.14). The rows apply whether or not write-back is
currently enabled.

- `rel_path` (PK) — corpus-relative path of the written file (bs-002 §7.8)
- `output_root` — the `media.subtitles.emit.dir` the file was written under,
  `""` for beside-the-media. A row applies only under the same root: rows from
  a previous root are ignored, so a later change of `dir` cannot make a stale
  row mis-own an in-corpus file that shares its `rel_path`
- `doc_id` — the media document it was derived from (FK → `documents`)
- `format` — `vtt | srt | ttml`
- `lang` — the transcript language written (`""` for a TTML, which carries its
  languages inline)
- `size_bytes`, `mtime_unix` — as observed immediately after the write; the
  ownership test
- `content_sha256` — hash of the bytes written; the `refresh` policy compares the
  current render against it, and verifies the on-disk bytes still match it before
  any rewrite
- `emitted_unix` — when it was written

A row is deleted when its file is found changed (the file became authored) or
when its document is tombstoned. Additive table; a pre-feature index has no rows
and behaves exactly as before.

## Changelog

- **0.17.0**: mirrors spec 0.115.0: the transcript `meta_json` gains the optional `decoded_by` (`<profile>|<model>`, SPEC.md §5.2, §8.2.4). `provider` and `model` keep their meaning. No schema change; no `user_version` bump.
- **0.16.0**: mirrors spec 0.110.0: the `embed_contextual` `settings` key (§5.5) hashes the generator profile's `chat_reasoning_effort` too, only when it is set, and its `chat_reasoning_tokens`, only when it is not `0` (td-001 §8.1.11), so a recorded value with neither key is unchanged. The `synopsis` `meta_json` (SPEC.md §5.2) gains `reasoning_effort`, only when it is set, and `reasoning_tokens`, only when it is not `0`. No schema change; no `user_version` bump.
- **0.15.0**: mirrors spec 0.109.0: the additive tables `media_faces` (`doc_id` as the key, `content_hash`, `request_hash`, `engine_json`, `response` in the normalized form, `rules_json`, `created_unix`, optional `failed_unix`; one row per document) and `media_shot_faces` (`doc_id`, `start_ms`, `end_ms`, `frames`, `face_frames`, `face_count`, `face_frame_share`, `largest_face_share`; unique per document and shot start), SPEC.md §5.11 and §8.14. No column holds a face embedding, an identity or an inferred attribute. Not searched; no new `rep_type`; no `user_version` bump.
- **0.14.0**: mirrors spec 0.108.0: the `synopsis` `rep_type` and its `meta_json` (SPEC.md §5.2, §8.13), and the additive table `media_synopses` (`doc_id`, `content_hash`, `identity_hash`, `input_hash`, `request_index`, `parts`, `answer`, `created_unix`; unique per document, content, identity, input and request index; a failed request has no row), SPEC.md §5.10. The table is not searched; no `user_version` bump.
- **0.13.0**: mirrors spec 0.106.0: the `onscreen_text` `rep_type` and its `meta_json` (SPEC.md §5.2, §8.12), and the additive table `media_onscreen_text` (`doc_id` as the key, `content_hash`, `request_hash`, `engine_json`, `response`, `created_unix`, optional `failed_unix`; one row per document), SPEC.md §5.9. The table is not searched; no `user_version` bump.
- **0.12.0**: mirrors spec 0.105.0: the `caption` `rep_type` and its `meta_json` (SPEC.md §5.2, §8.11), and the additive table `media_shot_captions` (`doc_id`, `start_ms`, `end_ms`, `content_hash`, `identity_hash`, `answer`, `created_unix`; unique per document, time range, content and identity), SPEC.md §5.8. The table is not searched; no `user_version` bump.
- **0.11.0**: mirrors spec 0.103.0: the additive tables `media_shot_sets` (one row per document with a detection: `detector`, `identity_json`, `content_hash`, `created_unix`, optional `failed_unix`) and `media_shots` (`doc_id`, `shot_index`, `start_ms`, `end_ms`; unique per document and index), SPEC.md §5.7 and §8.10. Not searched; no `user_version` bump.
- **0.10.0**: mirrors spec 0.102.0: the `recognition` `rep_type` and its `meta_json` (SPEC.md §5.2, §8.9). The reference implementation has written this type since design 0004; the enum now lists it. Additive.
- **0.9.0**: mirrors spec 0.101.0: the `editorial` `rep_type` and its `meta_json` (SPEC.md §7.11), and the `document` `span_kind`, written for an `editorial` chunk with whole-document scope so that it can carry the annotation fields. Additive; an index with no import is unchanged.
- **0.8.0** — Added the additive `emitted_artifacts` table (§5.6) that records
  every subtitle file written by td-003 §8.6.14 write-back, so an owned output
  is never re-ingested as an authored sidecar. No change to existing tables;
  a pre-feature index is unaffected (spec 0.78.0).
- **0.7.0** — Transcript `meta_json` gains the optional `coverage` object: which
  part of the recording a multi-window decode actually covered (td-003 §8.6.13).
  Additive; absent means no assertion, so a single-request decode and a sidecar
  are unchanged. Distinct from the `summary` `meta_json` `coverage` linkage, which
  is a parent→child chunk range (dir2mcp #961).
- **0.6.0** — Added the additive `representation_texts` companion table (§5.2)
  and the additive `chunks.rune_start` / `chunks.rune_end` columns (§5.3) that the
  late-chunking pooling step needs (SPEC §8.1.9; td-001 §8.1.9; dir2mcp #565/#446).
  The document text is written only while `ingest.late_chunking` is on; the rune
  spans are written for every text chunk. In-place migration, no re-embed: `-1`
  means unknown, and unknown is only an error under an active token embedder.
- **0.5.0**: stated that the persisted `documents.status` vocabulary MAY be
  wider than the published one, named the secret-withheld and not-yet-indexed
  states, and pointed both at the normative storage-to-public projection added
  in SPEC §15.5. Resolves the `status` half of dirstral-spec #63; the
  `source_type` half and the canonical error/skip-reason field names stay open.
  Unblocks dir2mcp #676.
- **0.4.0** — Added the `summary` value to the `representations.rep_type` enum for
  hierarchical / multi-resolution retrieval (dir2mcp #329). The `summary`
  `meta_json` contract, its `coverage` linkage, and the derivation identity are
  defined **normatively in SPEC §5.2/§9.7/§8.6.7**; this doc points to them rather
  than restating (SPEC.md is authoritative, this doc is Draft). A `summary` is an
  additive `index_kind=text` representation, off by default, and **not** an
  embed-identity change (SPEC §8.1.4).
- **0.3.0** — Added the additive `chunks.chunk_context` (nullable) and
  `chunks.embedding_mode` (`disabled|contextualized|fallback`) columns and the
  `embed_contextual` persisted `settings` key for contextual retrieval (SPEC
  §8.1.8 / §8.1.4; dir2mcp #330). `chunk_context`/embed input never enter `text`
  (citation faithfulness, #443/#403); `embedding_mode` is per-chunk state, not
  part of the embed identity. Backward-compatible additive migration: a
  pre-feature index accepts the new nullable columns / `embed_contextual` key,
  backfills their pre-feature defaults (`embedding_mode = disabled`,
  `chunk_context = NULL`, `embed_contextual = off`) in place, advances the schema
  fence without an `INDEX_VERSION_MISMATCH` rejection, and **preserves existing
  vectors** — the embed identity still compares equal (`…|off`), so nothing
  re-embeds. Unblocks dir2mcp #330.
- **0.2.0** — Added the `embed_provider` and `embed_base_url` persisted
  `settings` keys mirroring the embed-identity amendment in SPEC §8.1.4 /
  td-001 §8.1.4 and the §6.4 / bs-008 tuple. `embed_base_url` is normalized per
  td-001 §8.1.4 and `""` is a valid value (pre-existing indexes and
  non-meaningful/default endpoints stay valid on reload). Unblocks dir2mcp #560.
- **0.1.0** — Migrated from SPEC.md §5. Cross-references rewired to doc IDs
  (bs-002/bs-003/bs-008, td-001/td-003/td-004, df-000/df-005/df-006/df-008).
  Added the `embedding_status` retrieval-eligibility note (dir2mcp #443/#412) and
  tied `index_format_version` to the df-000 version fence (dir2mcp #405).
