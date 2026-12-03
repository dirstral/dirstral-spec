# df-008: Error taxonomy (canonical codes)

- **ID:** df-008
- **Version:** 0.11.0
- **Status:** Draft
- **Supersedes:** —
- **Superseded-by:** —
- **Source:** SPEC.md §14 (migrated verbatim; conformance note added — see Changelog)

## Scope

The canonical machine-readable error codes a conforming dir2mcp implementation
returns. A tool error is delivered as a normal tool result with `isError: true`
and a `structuredContent.error` object (see the result contract below), **not**
as a JSON-RPC protocol error.

## Specification (normative)

### Error result shape

Each tool error returns an object with:

| Field | Type | Meaning |
|-------|------|---------|
| `code` | string | One of the canonical codes below. Implementations **MUST** emit the canonical code, never an ad-hoc string. |
| `message` | string | Human-readable detail. **MUST NOT** contain secrets or raw sensitive payloads. |
| `retryable` | boolean | Whether retrying the same call may succeed (e.g. after indexing completes or a rate-limit window passes). |

### 14.1 Auth / transport

- `UNAUTHORIZED` — missing/invalid token.
- `FORBIDDEN_ORIGIN` — Origin not allowed.
- `SESSION_NOT_FOUND` — invalid `MCP-Session-Id`.
- `BIND_FAILED` — cannot bind host/port.
- `TLS_CONFIG_INVALID`.

### 14.2 Input validation

- `MISSING_FIELD`
- `INVALID_FIELD`
- `INVALID_RANGE`
- `CLIP_TOO_LARGE` — `dir2mcp_open_media_clip` when the requested time span
  exceeds the configured maximum clip duration/size bound. **Non-retryable** —
  the caller must request a shorter span.
- `FORBIDDEN` — path/content blocked by policy.
- `PATH_OUTSIDE_ROOT`
- `FILE_NOT_FOUND`
- `DOC_TYPE_UNSUPPORTED`
- `OCR_NOT_READY` — `dir2mcp_open_file` for a binary doc type (PDF, audio) when
  no OCR/transcript representation is cached yet. **Retryable** once ingestion
  completes.
- `MEDIA_NO_TEXT` — `dir2mcp_open_file` for a `replace`-mode multimodal media
  chunk (td-002) with **no** text representation. **Non-retryable** — the gap is
  permanent (unlike `OCR_NOT_READY`); the hit can still be cited. Also returned
  for a document skipped as `no_speech` (td-003 §8.6.6, §8.6.13): it has no transcript,
  and no scan produces one while the content and the STT derivation identity
  are unchanged.

### 14.3 Index / state

- `CONFIG_INVALID`
- `STORE_CORRUPT`
- `INDEX_VERSION_MISMATCH` — the on-disk index/schema version is incompatible
  with the running binary (see the `format_version` / `PRAGMA user_version`
  fence in [df-000](df-000-base.md)).
- `INDEX_NOT_READY` — should be rare; prefer partial results.
- `TOOL_UNAVAILABLE`: the named tool is defined by the spec, but the running
  server does not serve it in its current mode (for example
  `dir2mcp_recheck_path` without the file watcher or under `--read-only`;
  see [bs-007](../behavior/bs-007-tool-specifications.md)). Such a tool is
  also absent from `tools/list` ([bs-006](../behavior/bs-006-mcp-tools-list-call.md)).
  **Non-retryable** for the lifetime of the process.
- `QUEUE_FULL`: a bounded request queue is full. First used by
  `dir2mcp_recheck_path` for a call that would add a new pending request
  ([bs-007](../behavior/bs-007-tool-specifications.md)). **Retryable** once the
  worker drains the queue.

### 14.4 Ingestion / extraction

- `EXTRACT_FAILED`
- `OCR_FAILED` — also covers an OCR output **rejected by the degenerate-output
  quality gate** (td-003), not only a provider/transport failure.
- `TRANSCRIBE_FAILED` — also covers a transcript output rejected by the
  quality gate (empty / repetition / low density).
- `TRANSLATE_FAILED` — translation failed, including output rejected by the
  quality gate.
- `SUBTITLE_WRITE_FAILED` — a subtitle write-back artifact (td-003 §8.6.14)
  could not be written (directory not writable, temporary file or rename
  failed). Non-fatal per document; the transcript stays indexed. Retryable.
- `SMIL_INVALID` — a SMIL caption patch (SPEC §8.6.14) found no usable SMIL
  beside the media; it is left untouched. Non-fatal; not retryable
  (`retryable: false`) until the SMIL is fixed.
- `SMIL_PATCH_FAILED` — a SMIL caption patch could not be written. Non-fatal;
  retryable.
- `MEDIA_CLIP_FAILED` — clip extraction failed (`dir2mcp_open_media_clip`): the
  media is unreadable, the extraction tool (e.g. `ffmpeg`) is unavailable, or
  segment extraction errored. Distinct from `CLIP_TOO_LARGE` (a bounds rejection)
  and `MEDIA_NO_TEXT` (a missing-text condition on `open_file`).
- `ANNOTATE_FAILED`
- `RECOGNIZE_FAILED`: recognition failed (SPEC.md §8.9.6). It is the document
  error only when the document has no active representation; otherwise it is
  recorded on the run manifest record and the document stays searchable. The
  next scan retries the document.
- `SHOTS_FAILED`: shot detection failed (SPEC.md §8.10.7). Never the document
  error: shots are not searchable. Recorded on the run manifest record when a
  batch run is active; the next scan retries shot detection alone.
- `CAPTIONS_FAILED`: the caption of a shot failed (SPEC.md §8.11.6). Never the
  document error. Recorded on the run manifest record when a batch run is
  active; the next scan requests the failed shots again.
- `ONSCREEN_TEXT_FAILED`: the on-screen text request of a video failed
  (SPEC.md §8.12.8). Never the document error. Recorded on the run manifest
  record when a batch run is active; the next scan requests the video again.
- `SYNOPSIS_FAILED`: a synopsis request of a document failed (SPEC.md
  §8.13.8). Never the document error. Recorded on the run manifest record when
  a batch run is active; the next scan sends the failed request again.
- `FACES_FAILED`: the face detection request of a video failed (SPEC.md
  §8.14.7). Never the document error, because faces are not searchable.
  Recorded on the run manifest record when a batch run is active; the next
  scan requests the video again.
- `FILE_TOO_LARGE`
- `BINARY_SKIPPED`

### 14.5 Provider / API

- `MISTRAL_AUTH`, `MISTRAL_RATE_LIMIT`, `MISTRAL_FAILED`
- `ELEVENLABS_AUTH`, `ELEVENLABS_RATE_LIMIT`, `ELEVENLABS_FAILED`

> Provider codes are namespaced per adapter. An adapter for another provider
> (OpenAI, Cohere, Gemini, omniembed) returns its own `<PROVIDER>_AUTH` /
> `_RATE_LIMIT` / `_FAILED` triad; the `retryable` flag distinguishes transient
> (rate-limit / network / 5xx) from permanent (auth / bad-request) failures.

## Conformance

Every canonical code above is normative: an implementation that hits one of
these conditions **MUST** emit the canonical code, not an ad-hoc Go error string.
*(The dir2mcp spec-conformance audit found several codes with no producer —
`OCR_FAILED`, `TRANSLATE_FAILED`, `FILE_TOO_LARGE`, `BINARY_SKIPPED`,
`INDEX_VERSION_MISMATCH`, `FORBIDDEN`, `BIND_FAILED`, `TLS_CONFIG_INVALID` —
those ingestion/state failures currently surface as ad-hoc strings or no machine
code. Wiring them to these canonical codes is the implementation side of this
document.)* The `retryable` boolean is part of the contract and MUST be set for
every error.

## Example

```json
{
  "isError": true,
  "content": [{ "type": "text", "text": "ocr payload too large" }],
  "structuredContent": {
    "error": { "code": "FILE_TOO_LARGE", "message": "document exceeds the OCR payload limit", "retryable": false }
  }
}
```

## Changelog

- **0.11.0**: spec 0.109.0: added `FACES_FAILED` (ingestion/extraction), SPEC.md §8.14.7.
- **0.10.0**: spec 0.108.0: added `SYNOPSIS_FAILED` (ingestion/extraction), SPEC.md §8.13.8.
- **0.9.0**: spec 0.106.0: added `ONSCREEN_TEXT_FAILED` (ingestion/extraction), SPEC.md §8.12.8.
- **0.8.0**: spec 0.105.0: added `CAPTIONS_FAILED` (ingestion/extraction), SPEC.md §8.11.6.
- **0.7.0**: spec 0.103.0: added `SHOTS_FAILED` (ingestion/extraction), SPEC.md §8.10.7.
- **0.6.0**: spec 0.102.0: added `RECOGNIZE_FAILED` (ingestion/extraction), which the reference implementation already writes (SPEC.md §8.9.6).
- **0.5.0**: spec 0.99.0: `MEDIA_NO_TEXT` is also the `dir2mcp_open_file`
  outcome for a document skipped as `no_speech` (td-003 §8.6.6, §8.6.13). No new code.
- **0.4.0**: added `TOOL_UNAVAILABLE` (index/state) for a tool the running
  server does not serve in its current mode, and `QUEUE_FULL` (retryable) for
  a bounded request queue that is full; both first used by
  `dir2mcp_recheck_path` ([bs-007](../behavior/bs-007-tool-specifications.md);
  SPEC §14.3; spec 0.92.0).
- **0.3.0** — Added `SMIL_INVALID` and `SMIL_PATCH_FAILED` for the SMIL caption patch of SPEC §8.6.14 (spec 0.86.0).
- **0.2.0** — Added `SUBTITLE_WRITE_FAILED` (ingestion/extraction) for td-003
  §8.6.14 subtitle write-back (spec 0.78.0).
- **0.1.0** — Migrated from SPEC.md §14. Added the error-result-shape table and
  the conformance note (implementations MUST emit the canonical code; flags the
  currently-unimplemented codes). Updated cross-references (`§8.6.6` → td-003;
  `§8.1.7` → td-002; `INDEX_VERSION_MISMATCH` → df-000 version fence).
