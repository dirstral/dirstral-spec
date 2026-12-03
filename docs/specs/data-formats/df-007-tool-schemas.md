# df-007: Tool input/output JSON schemas

- **ID:** df-007
- **Version:** 0.13.0
- **Status:** Draft
- **Supersedes:** —
- **Superseded-by:** —
- **Source:** SPEC.md §15.2–§15.13 + `spec/tools/schemas/*.json`

## Scope

The canonical machine-readable JSON Schemas for every MCP tool's `inputSchema`
and `outputSchema`, and the shared `definitions` they build on. The schema
**files** under [`spec/tools/schemas/`](../../../spec/tools/schemas/) are the
source of truth; this document catalogs them, maps each to its tool, and states
the conformance contract. Shared shapes — [df-005 `Span`](df-005-span.md) and
[df-006 `Hit`/`Citation`](df-006-hit-citation.md) — live in `common.json` and are
`$ref`-ed by the per-tool files.

## Specification (normative)

### Schema files

| Tool (SPEC §) | Schema file | Notes |
|---------------|-------------|-------|
| shared types | `common.json` | `Span` (df-005), `Hit` + `Citation` (df-006). |
| `dir2mcp_search` (§15.2) | `search.json` | `outputSchema.hits[]` `$ref`s `common.json#/definitions/Hit`. |
| `dir2mcp_ask` (§15.3) | `ask.json` | `citations[]` `$ref`s `Citation`; `hits[]` `$ref`s `Hit`. |
| `dir2mcp_open_file` (§15.4) | `open_file.json` | Returns `content` + a df-005 `Span` (incl. the `document` variant). |
| `dir2mcp_list_files` (§15.5) | `list_files.json` | |
| `dir2mcp_stats` (§15.6) | `stats.json` | SHOULD carry `format_version` (df-000). Optional additive `skip_reasons` coverage array (reason→count; closed reason enum), `indexing.failed_chunks` standing failure counts (open category vocabulary), and `evidence` (thresholds in effect and the null baseline, §9.4.3). |
| `dir2mcp_transcribe` (§15.7) | `transcribe.json` | recommended tool. |
| `dir2mcp_annotate` (§15.8) | `annotate.json` | recommended tool. |
| `dir2mcp_transcribe_and_ask` (§15.9) | `transcribe_and_ask.json` | recommended tool. |
| `dir2mcp_ask_audio` (§15.10) | `ask_audio.json` | optional extension. |
| `dir2mcp_open_media_clip` (§15.11) | `open_media_clip.json` | `CLIP_TOO_LARGE`/`MEDIA_CLIP_FAILED` (df-008). |
| `dir2mcp_related` (§15.12) | `related.json` | Query-by-example; `hits[]` `$ref`s `Hit`. One of `chunk_id`/`rel_path` (`INVALID_FIELD` otherwise). Optional extension. |
| `dir2mcp_recheck_path` (§15.13) | `recheck_path.json` | Input `rel_path` + `recursive`; output `rel_path`, `kind` (`file`, `directory`, `missing` or `excluded`), `queued`, `pending`, nothing else. No shared shape. Optional extension; served only with the file watcher on and not read-only (`TOOL_UNAVAILABLE` otherwise, df-008). |

### Single source of truth

Each shared shape is defined **once** in `common.json` and `$ref`-ed everywhere
else; a per-tool file MUST NOT inline a divergent copy of `Hit`, `Citation`, or
`Span`. The published schema is what an independent implementation validates
against, so it MUST equal the server's served `outputSchema` for the same tool.

Because the wire payload is `structuredContent` validated by strict MCP clients
against `outputSchema`, every object schema that a tool can emit is
`additionalProperties: false`, and **every field the serializer can produce MUST
be declared** — an undeclared field fails the whole tool call ("Failed to call
tool"). This is the df-006 `modality`/`media_ref` lesson (dir2mcp #387) and the
df-005 non-empty-`kind` lesson (dir2mcp #397).

## Conformance

Per dirstral-spec#26, two checks keep prose, schema, and code in agreement:

1. **Fixture validates against schema** — each shared shape ships an example
   payload (an example `Hit`/`Citation`/`Span`) that MUST validate against its
   `common.json` definition in CI.
2. **Serializer output validates against schema** — the implementation's served
   `outputSchema` and emitted `structuredContent` MUST validate against the
   published `common.json`/per-tool schemas. dir2mcp's dependency-free
   conformance test (dir2mcp #428, PR #467) performs the code side of this over
   all tools; it is the regression guard for the #387/#423 drift classes.

## Reconciliation note (dir2mcp #423)

`common.json`'s `Hit`/`Citation` previously diverged from the implementation
(`chunk_id` as **string**; `rep`/`text`/`quote` instead of `rep_type`/`snippet`;
missing `title`/`modality`/`media_ref`; a `Citation` with phantom
`doc_type`/`rep`/`score`/`quote`). A client validating a real response against
the published schema failed on every hit. This document's migration **rewrote
`common.json`'s `Hit` and `Citation`** to match the served `outputSchema`
(`hitDefinitionSchema` / `askOutputSchema` in `internal/mcp/tools.go`) verbatim;
the `Span` definition was already correct. `search.json`/`ask.json` `$ref`
`common.json`, so the fix propagates without further edits.

## Changelog

- **0.13.0**: spec 0.108.0: `common.json` `Span`: the `document` variant gains the optional `derivation` (`generated` on a synopsis chunk, SPEC.md §8.13.6), and the `time` and `document` field descriptions name synopsis annotations. The `search.json` and `ask.json` descriptions of `entities`, `events`, `attributes` and `sources` name synopsis hits. Additive.
- **0.12.0**: spec 0.101.0: `common.json` `Span`: the `document` variant gains the optional `entities`, `attributes`, `event` and `sources` (an `editorial` annotation with whole-document scope, SPEC.md §7.11), and the `time` field descriptions name `editorial` annotations. `search.json` and `ask.json` gain the optional `sources` filter (SPEC.md §9.11), and their `entities`, `events` and `attributes` descriptions name `editorial` annotations. Additive.
- **0.11.0**: `stats.json` `skip_reasons[].reason` enum gains `no_speech` (spec 0.98.0, td-003 §8.6.6): audio or video whose STT answered with no speech, or which has no audio track. Additive and closed-per-minor as before, so a client MAY receive it from a newer server and SHOULD render it verbatim.
- **0.10.0**: added `recheck_path.json` (`dir2mcp_recheck_path`, SPEC §15.13,
  spec 0.92.0): input `rel_path` (required) and `recursive` (default `true`);
  output `rel_path`, `kind`, `queued`, `pending`, all required,
  `additionalProperties: false`. It `$ref`s no shared shape.
- **0.9.0**: `stats.json` gains the optional additive top-level `evidence` object (`cosine_threshold`, `cosine_threshold_source`, `rerank_threshold`, `null_baseline{probes, probe_set, p50, p90, max, chunks, embed_model, computed_at}`): the abstention thresholds in effect and the null baseline they were derived from. Mirrors spec 0.80.0. dir2mcp #1081.
- **0.8.0** — `stats.json` `skip_reasons[].reason` enum gains `transcript_partial`:
  media whose windowed decode covered less of the recording than
  `media.stt.min_coverage` requires, dropped under
  `media.stt.on_partial_transcript=skip` (td-003 §8.6.13) instead of indexed as a
  complete transcript. Additive and closed-per-minor as before, so a client MAY
  receive it from a newer server and SHOULD render it verbatim. Mirrors spec
  0.63.0. dir2mcp #961.
- **0.7.0** — `stats.json` `indexing` gains the optional additive `failed_chunks` object (`total`, `retryable`, `by_category[]` of `{category, count, retryable}`), the standing corpus-wide count of terminally embed-failed chunks; `count` has minimum 1 so zero-count categories are omitted, and unlike `skip_reasons[].reason` the `category` vocabulary is OPEN (rendered verbatim when unrecognised). `errors` gains a description distinguishing it as the current-run counter. Mirrors spec 0.60.0. dir2mcp #939.
- **0.6.0** — `stats.json` `skip_reasons[].reason` enum gains `symlink_ignored`
  (additive; SPEC §15.2, dir2mcp #781): a discovered entry is a symbolic link and
  `ingest.follow_symlinks` is false, so the walker does not follow the link and
  does not index the target. Before this value the skip had no reason to report,
  so an all-symlink corpus reported `scanned: 0, skipped: 0, errors: 0` and a
  healthy daemon. The same forward-extensible rule applies: a client validates
  against the server-advertised schema and renders an unknown value verbatim.

- **0.5.0** — Added `related.json` (dir2mcp_related §15.12, dir2mcp #324): the
  query-by-example 'more like this' tool, cataloged in the tool map; its `hits[]`
  `$ref` `common.json#/definitions/Hit`, so no shared-shape change.
- **0.4.0** — `stats.json` `skip_reasons[].reason` enum gains `language_uncovered`
  (additive; SPEC §8.2.1/§15.2, dir2mcp #566): media skipped under
  `media.stt.on_uncovered_language=skip` because its source language is outside
  the STT model's declared coverage. This is a forward-extensible enum: a
  conformant client validates against the **server-advertised** schema (which
  carries the new value, per SPEC §1.3) and, per the enum's own rule, SHOULD render
  an unrecognized `reason` verbatim rather than reject — so a client on this spec
  or newer accepts it. Strict-validating `reason` against a stale, out-of-band copy
  of an older closed enum is the non-conformant case the render-verbatim rule
  exists to prevent.
- **0.3.0** — `stats.json` now declares the optional top-level `format_version`
  string (the df-000 cross-version signal; SHOULD, additive), matching the prose
  contract in this document and SPEC §1.3/§15.6 (dir2mcp #468).
- **0.1.0** — Cataloged the `spec/tools/schemas/*.json` files and the tool map;
  stated the single-source-of-truth + conformance contract; recorded the
  `common.json` `Hit`/`Citation` reconciliation (dir2mcp #423).
