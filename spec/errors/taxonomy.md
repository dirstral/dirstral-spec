# Error Taxonomy

**Last changed in spec version:** `0.109.0`  
**Current spec version:** see [`spec/versioning.md`](../versioning.md), the single source (this file does not track it).

Canonical error codes for all dir2mcp MCP tools and session operations.

## MCP tool errors

These are returned as JSON-RPC error objects (`{"error": {"code": ..., "message": ..., "data": {"code": ..., "retryable": ...}}}`).

<!-- spec-gap: The JSON-RPC numeric codes in the original spec (-32001 through -32006) do not match the implementation. The Go server uses -32000 for UNAUTHORIZED and -32001 for SESSION_NOT_FOUND. The implementation does not define unique numeric codes for INDEX_NOT_READY, FILE_NOT_FOUND, PERMISSION_DENIED, or RATE_LIMIT_EXCEEDED — these all use -32000 as the JSON-RPC code. The canonical code is carried in error.data.code, not in error.code. -->

### Session/auth/request errors

| Code string | JSON-RPC code | HTTP status | Retryable | Description |
|-------------|--------------|-------------|-----------|-------------|
| `UNAUTHORIZED` | -32000 | 401 | No | Missing or invalid bearer token |
| `SESSION_NOT_FOUND` | -32001 | 404 | Yes (after re-initialize) | Session ID not recognised; client should re-initialize, then retry the request |
| `RATE_LIMIT_EXCEEDED` | -32000 | 429 | Yes | Request rate exceeded; back off and retry |
| `FORBIDDEN_ORIGIN` | -32000 | 403 | No | Origin header not in the server's allowed-origins list |
| `MISSING_FIELD` | -32600 | 400 | No | Required field absent in request body |
| `INVALID_FIELD` | -32600 | 400 | No | Field present but invalid type or value |
| `METHOD_NOT_FOUND` | -32601 | 200 | No | Unknown JSON-RPC method in this transport profile |

`Retryable` indicates whether the operation may succeed after the documented client recovery step, if any. For example, `SESSION_NOT_FOUND` is retryable only after the client re-initializes the session.
### Tool execution errors (carried in toolCallResult.structuredContent.error)

These are returned with HTTP 200. The `isError: true` flag is set on the result. The error shape is `{"code": "<CODE>", "message": "...", "retryable": <bool>}` in `structuredContent.error`.

| Code string | Retryable | Description |
|-------------|-----------|-------------|
| `INDEX_NOT_READY` | Yes | Index is still building or retriever not configured |
| `FILE_NOT_FOUND` | No | Requested file path does not exist in the corpus |
| `OCR_NOT_READY` | Yes | `dir2mcp_open_file` on a binary doc type (PDF, audio) before its OCR/transcript representation is cached; retry once ingestion completes |
| `MEDIA_NO_TEXT` | No | `dir2mcp_open_file` on a `replace`-mode multimodal media chunk (SPEC §8.1.7) that has no text representation; permanent (non-retryable); the hit can still be cited. Also `dir2mcp_open_file` on a document skipped as `no_speech` (SPEC §8.6.6, §8.6.13) |
| `PATH_OUTSIDE_ROOT` | No | `rel_path` resolves outside the corpus root (root isolation, SPEC §17), for every tool that takes a path. One exception: `dir2mcp_recheck_path` checks the exclusion path rules first and reports an excluded path (an excluded symlink that points outside the root included) as `kind: excluded`, without resolving it (bs-007) |
| `FORBIDDEN` | No | Path or content blocked by policy (SPEC §14, df-008). A path outside the root is `PATH_OUTSIDE_ROOT`, not this code |
| `MISSING_FIELD` | No | Required tool argument absent |
| `INVALID_FIELD` | No | Tool argument present but invalid type or value |
| `INVALID_RANGE` | No | Numeric argument outside allowed bounds |
| `STORE_CORRUPT` | No | Store read failed with unexpected error |
| `INTERNAL_ERROR` | Yes | Unexpected server-side error |
| `TOOL_UNAVAILABLE` | No | The named tool is defined by the spec, but the running server does not serve it in its current mode (e.g. `dir2mcp_recheck_path` without the file watcher or under `--read-only`, bs-007); such a tool is also absent from `tools/list` (bs-006) |
| `QUEUE_FULL` | Yes | A bounded request queue is full; `dir2mcp_recheck_path` returns it for a call that would add a new pending request (a call for an already-pending path still deduplicates). Retry once the worker drains the queue |

## Ingestion / extraction errors

Per-document, non-fatal (§7.7). Recorded against `documents.status='error'`; the
degenerate-output quality gate (SPEC §8.6.6) also surfaces through these codes.

In this table, `Retryable` applies only where a tool call returns the code: it
says whether the same call can succeed after the documented recovery step. It
does not describe ingestion. A document recorded with `status='error'` is
processed again on a later scan (§7.7), whatever this column says.

| Code string | Retryable | Description |
|-------------|-----------|-------------|
| `EXTRACT_FAILED` | No | Document extraction (e.g. docling) failed |
| `OCR_FAILED` | No | OCR failed, **or** OCR output rejected by the degenerate-output quality gate (SPEC §8.6.6) |
| `TRANSCRIBE_FAILED` | No | Transcription failed, **or** transcript rejected by the degenerate-output quality gate (empty/repetition/low-density, SPEC §8.6.6) |
| `TRANSLATE_FAILED` | No | Translation failed, **or** translated output rejected by the degenerate-output quality gate (SPEC §8.6.6) |
| `ANNOTATE_FAILED` | No | Structured annotation/extraction failed |
| `RECOGNIZE_FAILED` | No | Recognition failed: local copy, transport, a status other than 200, an undecodable body, or the expired call bound (SPEC §8.9.6). The document error only when the document has no active representation. No tool call returns it; a later scan retries the document |
| `SHOTS_FAILED` | No | Shot detection failed (SPEC §8.10.7). Never the document error, because shots are not searchable; recorded on the run manifest record when a batch run is active, and the next scan retries shot detection alone |
| `CAPTIONS_FAILED` | No | The caption of a shot failed: frame decode, an image over the vision bound, or a vision provider error (SPEC §8.11.6). Never the document error; recorded on the run manifest record when a batch run is active, and the next scan requests the failed shots again |
| `ONSCREEN_TEXT_FAILED` | No | The on-screen text request of a video failed: local copy, transport, a status other than 200, an undecodable body, a response over the size bound, or the expired call bound (SPEC §8.12.8). Never the document error; recorded on the run manifest record when a batch run is active, and the next scan requests the video again |
| `SYNOPSIS_FAILED` | No | A synopsis request of a document failed: a provider error of the synopsis binding (SPEC §8.13.8). Never the document error; recorded on the run manifest record when a batch run is active, and the next scan sends the failed request again |
| `FACES_FAILED` | No | The face detection request of a video failed: local copy, transport, a status other than 200, an undecodable body, a response over the size bound, or the expired call bound (SPEC §8.14.7). Never the document error, because faces are not searchable; recorded on the run manifest record when a batch run is active, and the next scan requests the video again |
| `FILE_TOO_LARGE` | No | File exceeds the configured per-type size limit |
| `BINARY_SKIPPED` | No | File classified as binary and skipped |

## x402 payment errors

Returned when x402 mode is `on` or `required`. See `spec/x402/extension.md`.

| Code string | Description |
|-------------|-------------|
| `PAYMENT_REQUIRED` | No payment proof provided; 402 response with `PAYMENT-REQUIRED` header |
| `PAYMENT_INVALID` | Payment proof provided but verification failed |
| `PAYMENT_FACILITATOR_UNAVAILABLE` | Facilitator unreachable; fail-open (`on`) or fail-closed (`required`) |
| `PAYMENT_SETTLEMENT_FAILED` | Settlement call to facilitator failed |
| `PAYMENT_SETTLEMENT_UNAVAILABLE` | Settlement endpoint unreachable |
| `PAYMENT_CONFIG_INVALID` | x402 config is incomplete or invalid |

## Error shape contract

### Session/auth/request errors (transport semantics)

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32000,
    "message": "missing or invalid bearer token",
    "data": {
      "code": "UNAUTHORIZED",
      "retryable": false
    }
  }
}
```

The `error.data.code` field carries the canonical string error code. The `error.code` is a standard JSON-RPC numeric code. The `error.message` field is human-readable. Status is usually 4xx for session/auth/request validation failures, except `METHOD_NOT_FOUND`, which is returned as HTTP 200 in this implementation profile.

### Tool execution errors (HTTP 200 with isError: true)

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "isError": true,
    "content": [{"type": "text", "text": "ERROR: INDEX_NOT_READY: retriever not configured"}],
    "structuredContent": {
      "error": {
        "code": "INDEX_NOT_READY",
        "message": "retriever not configured",
        "retryable": true
      }
    }
  }
}
```

Tool execution errors are always returned with HTTP 200. The `content[0].text` field prefixes the error with `ERROR: <code>: `.
