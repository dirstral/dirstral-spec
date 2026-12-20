# Versioning Policy

## Spec versioning

The spec uses [SemVer](https://semver.org/): `MAJOR.MINOR.PATCH`

| Change type | Version bump |
|-------------|-------------|
| Breaking wire/schema behavior | Major |
| New optional fields, new optional tools | Minor |
| Clarifications, doc fixes | Patch |

**Pre-1.0 (beta) policy.** While the spec is `0.x` the project is pre-institutional and treated as **beta**: the `MAJOR` component stays `0`; **both** breaking wire/schema changes **and** new optional fields/tools bump the `MINOR` (e.g. `0.4.0 → 0.5.0`); only clarifications/doc-fixes bump the `PATCH`. (The SemVer table above describes post-`1.0` semantics — breaking → `MAJOR`, new optional → `MINOR` — and takes effect at `1.0.0`. The "Non-breaking additions" section below remains accurate: new optional surface is a `MINOR` bump in either regime.)

**Current spec version:** `0.115.1`

This file is the **single source** for the current spec version. Every other
document points here. An artifact under `spec/` carries a **Last changed in
spec version** header instead, which records when that artifact last changed
and is not the global version. A numbered document under `docs/specs/` carries
its own independent `Version` field, per the restructure.

**The changelog below is incomplete, and this states it rather than hides it.**
Entries run from `0.5.0` to `0.22.0` and resume at `0.47.1`. Versions `0.23.0`
through `0.47.0` were applied to `docs/SPEC.md` without an entry here, so the
release history for that range lives in the git log and in the pull requests,
not in this file. The missing entries are NOT reconstructed here: to write 25
summaries after the fact would invent a record rather than report one. Issues
#58 and #73 track the backfill.

Going forward, a change that bumps the version MUST add its entry here in the
same pull request.

**MCP protocol target:** `2025-11-25`

## Implementation compatibility

Each implementation declares the spec version(s) it supports. `elsefind-cli` validates the supported spec version at runtime during `initialize`.

## Compatibility matrix

| Impl | Supported spec versions | Notes |
|------|------------------------|-------|
| `dir2mcp` (Go) | `0.21.x` (0.22 partial) | Reference implementation; audited against `internal/` 2026-06-30 (dirstral-spec#29). Implements substantially the **0.15–0.21** surface (with the minor gaps noted below): extractor functional-check + graceful degradation (0.15); dual-machine corpus/index (`index.backend` memory/disk/qdrant/pgvector; remote `source.kind` local/nfs/s3 with stable `rel_path`) + the media transcription/translation/subtitle/quality-gate/derivation-identity surface (0.16); media-clip citations (`dir2mcp_open_media_clip` over `avutil.ExtractSegment`) + diarization speaker-aligned chunk boundary (0.17/0.19); CorpusFS abstraction + off-by-default distributed embedding (coordinator/workers/broker) (0.21). 0.18 retrieval-time dedup (`dedup.retrieval`) shipped; 0.18 §7.9 ingest-time canonicalization is unbuilt — it is marked **Status: Planned** in SPEC.md §7.9, so it is not a conformance miss. **0.22 per-language retrieval filter shipped end-to-end** (`languages[]` on `search`/`ask`, BCP-47 primary-subtag matching), but §8.8 **on-by-default language auto-detection is not yet wired** — language lands only via operator pin (`configured`) or sidecar (`declared`), not auto-`detected` (dir2mcp#471) — so the row is **`0.22 partial`**. Minor known gaps: distinct `TRANSLATE_FAILED`/`OCR_FAILED` codes (0.16 §14.4; dir2mcp#473) and the transcript-level `meta_json.words` granularity flag (0.20 §8.6.9; dir2mcp#472). The 0.13/0.14 multimodal-embedding arc (`gemini-embedding-2`, §8.1.7) is implemented but default-off and gated on the model's GA (Public Preview). The spec is authoritative — discrepancies are filed as spec-gap issues; maintainers decide whether to correct the spec or the implementation. |
| `elsefind-cli` | `0.4.x` | MUST update to `0.7.x` before releasing against spec `0.7.0`. No client code change for `0.6.0`/`0.7.0` (reranking and multi-provider selection are server-side; the wire/result contract is unchanged); the `0.5.0` tool-name rename remains the only wire-visible delta in this range. |
| `landfall` | TBD | |

## Contract freeze (issue #104)

As of spec version `0.4.0`, the following machine-readable artifacts have been added:

- `spec/tools/schemas/` — JSON Schema Draft-07 files for all 9 tools
- `spec/errors/taxonomy.md` — complete error code table including tool-execution errors
- `spec/sessions/lifecycle.md` — session expiry and `X-MCP-Session-Expired` header documented
- `spec/x402/extension.md` — `upto` scheme and `maxAmountRequired` field documented

Spec gaps identified during the review (see `<!-- spec-gap: ... -->` comments in each file):

- `SESSION_NOT_FOUND` JSON-RPC code was documented as `-32002`; implementation uses `-32001`
- `UNAUTHORIZED` JSON-RPC code was documented as `-32001`; implementation uses `-32000`
- Error `data` envelope (`{"code": ..., "retryable": ...}`) was not documented
- Tool execution errors return HTTP 200 with `isError: true`; this was not explicitly stated
- Several error codes (`MISSING_FIELD`, `INVALID_FIELD`, `INVALID_RANGE`, `STORE_CORRUPT`, `INTERNAL_ERROR`, `FORBIDDEN_ORIGIN`, `METHOD_NOT_FOUND`) were absent from the taxonomy

## 0.115.1: `decoded_by` needs a known model

0.115.0 said a machine STT transcript MUST record `decoded_by`,
`<profile>|<model>`, when one profile decoded the whole transcript. It did not
say what to do when the configuration names no model for that profile: a
profile with no STT model (the provider picks its default), or a route name
that does not resolve to an STT profile. The value then has no second half,
and the same section forbids a guess.

- §8.2.4: the transcript records `decoded_by` only when the decoding profile
  binds an STT model (`stt_model`). Otherwise it MUST NOT record it: not
  `<profile>|` with an empty model, and not a model taken from another profile
  or an unobserved provider default. A `route_fallback_by` with an empty model
  is not copied.
- §8.2.4 readers and §5.2: such a transcript is one more case of absent
  `decoded_by`, which means no assertion. The reader order is unchanged, but
  step 4 now covers every transcript that records `route`: the profile with
  the model `language_routes` binds, or with `model` when the route is the
  `provider` profile, or the profile alone. Before, a routed profile with no
  bound model fell through to `provider` and `model` and named the active
  engine, which can be another profile.
- §8.2.4 fallback: on an `item` fallback to a default profile with no STT
  model, `decoded_by` is absent, so the summary and the equality with
  `route_fallback_by` now hold only when that profile binds a model.
- Mirror: td-001 0.18.1.
- Motivation: dir2mcp#1165, gap found in the code PR (dir2mcp#1235), which
  already behaves this way.
- No new field, no identity change, no transcript is decoded again. The
  0.115.0 rule held for every profile that binds a model, so this is a PATCH.
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.115.0: a transcript names the profile that decoded it (`decoded_by`)

One new optional transcript field (`MINOR` per the pre-1.0 policy). No
derivation identity changes, so no transcript is decoded again on upgrade. This
follows the shot caption cap in 0.114.0 (#164).

- §8.2.4: a machine STT transcript (`source: stt`) MUST record `decoded_by`,
  `<profile>|<model>`, when one profile decoded the whole transcript, whether or
  not a route applied. Under `item` that is always true (default profile, route
  candidate, or the default profile after a fallback, where it equals
  `route_fallback_by`). Under `window` it is recorded only when every
  `coverage.languages` entry names the same `route` (a no-speech range counts,
  a refused range does not); the entries do not gain it.
  A retry or re-derivation that changes the text sets it again or removes it.
  A sidecar or a translated transcript does not record it.
- §8.2.4: `decoded_by` MUST NOT join the derivation identity. It is persisted
  and restored with the cached text. A transcript is never re-derived only to
  write it; an implementation MAY add it to a cached transcript when the record
  names the profile and model exactly.
- §8.2.4: a reader that names the engine of a transcript MUST use `decoded_by`
  when present. Absent means no assertion; the reader then names no engine for
  a sidecar, the translate provider and model for a translation, the per-range
  `route` (`window`), the pair (`route`, `language_routes`), or `provider` and
  `model`, in that order.
- `provider` and `model` keep their §8.6.7 meaning (the active STT identity).
- §5.2 lists the field; §8.6.7 gains a pointer bullet.
- Mirrors: df-003 0.17.0, td-001 0.18.0.
- Motivation: dir2mcp#1165. A Russian video routed to `gigaam` was decoded by
  `gigaam-v3`, but its transcript named `whisper` / `large-v3` in `provider`
  and `model`, so a reader of those fields showed the wrong engine.
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.114.0: shot captions bound their answer

One new optional key (`MINOR` per the pre-1.0 policy). With the key unset, a
caption request is unchanged byte for byte, and no recorded caption identity
changes.

- §8.11.1 **`media.captions.max_output_tokens`** (unset by default, at least
  `64`): the largest answer of the request for one shot. A set value that is
  not an integer, or that is less than `64`, is `CONFIG_INVALID`.
- §8.1.10 **Output cap.** A vision step MAY bound its answer with a per-call
  cap: the cap field of the chat path for `openai`, `max_tokens` for
  `anthropic`, and `generationConfig.maxOutputTokens` for `gemini`. A vision
  request with no cap of its own sends what earlier versions sent (`4096`, or
  no cap for `gemini`).
- §8.1.10 **Response.** An answer that stopped at the cap (`finish_reason`
  `length`, `stop_reason` `max_tokens`, `finishReason` `MAX_TOKENS`) is a
  provider error, not retryable, and not a valid answer.
- §8.11.3 **Answer budget.** A set key is the cap of each caption request,
  for every kind. Unset, the request is the request of earlier versions. An
  operator who serves the vision model with a small context sets the key
  below that context. A cut answer is a failure of the shot, so a cut JSON
  object is never stored as a plain caption.
- §8.11.6: a cut answer is a caption failure, and it counts with the `400`
  failures toward the stop after `10` in a row.
- §8.1.11 lists the caption cap with the per-call caps. The chat request keys
  still do not apply to `vision`, so no reasoning allowance is added to it.
- §8.11.5 and §5.2: the cap joins the caption identity and the caption
  `meta_json` only when it is set (`4096` included). Thus no shot is captioned
  again on upgrade. An answer stored before 0.114.0 that stopped at its cap
  stays while the key is unset. A set value is another identity, so a shot
  with no stored answer under it is captioned again, as for the synopsis cap
  (§8.13.7).
- §16.2 lists the key.
- Mirrors: td-001 0.17.0, bs-011 0.31.0.
- Motivation: a local vision server with a context of 4096 tokens rejected
  every caption request with `400`, because each request asked for 4096 output
  tokens. After 10 rejections in a row the step stopped for the run (§8.11.6),
  and no shot of the video got a caption. No configuration could change the
  cap: the chat request keys do not apply to `vision`.

## 0.112.0: search shares, withdrawn documents and silent footage

- [Search shares v1](shares/v1/README.md) defines a separate, optional
  stateless endpoint, the restricted search tool, projection, operator policy
  and quota contract. No changes to the ordinary MCP route or its tool list.
- §6.6 defines withdrawal of earlier results when a document is skipped or
  withheld. Retrieval and embedding must also honor the parent state in
  existing stores (dir2mcp #1151).
- §8.6.4 distinguishes an unreadable sidecar from a removed one and defines
  reconciliation on reactivation and forced STT reindexing.
- §3, §8.6.13 and §8.10.6 admit otherwise eligible silent videos to the
  configured visual passes. Searchable visual text makes a video indexed
  without changing its transcription outcome (dir2mcp #1231).
- Mirrors: bs-008 0.5.0, df-009 0.5.0, td-003 0.20.0.

## 0.111.0: a sidecar transcript lasts only as long as its sidecar

A behavior change on ingest (`MINOR` per the pre-1.0 policy). No field, tool or
schema changes.

- §8.6.4 **A sidecar transcript lasts only as long as its sidecar.** When a
  scan derives a media item's transcript again and no sidecar yields a
  transcript for a language, the transcript an earlier scan ingested from a
  sidecar for that language is retired with its chunks, and so are the
  summaries derived from it. This applies whatever the scan produces instead:
  an STT transcript, another language's sidecar transcript, or no transcript
  (`no_speech`, §8.6.6). With sidecar ingestion switched off the rule does not
  apply. Before, only `--force` retired a sidecar transcript, so
  a deleted sidecar's cues stayed searchable, also on an item recorded as
  having no speech.
- Mirrors: td-003 0.19.0.

## 0.110.0: chat request budget and reasoning effort

Three new optional profile keys (`MINOR` per the pre-1.0 policy). No default
changes: with none of them set, a chat request is unchanged byte for byte, and
no recorded identity changes.

- §8.1.11 (new) **Chat request budget and reasoning effort.** A reasoning
  model behind an OpenAI-compatible endpoint can return its reasoning in a
  separate field, and the reasoning tokens count against the cap. When the
  reasoning uses the whole cap, the answer is empty. A `kind: openai` profile
  MAY now declare:
  - `chat_reasoning_effort`: sent as `reasoning_effort` on every `chat`
    completion of the profile, verbatim, as a JSON string. Unset: not sent.
    The values are passed through, not enumerated, because servers differ.
  - `chat_max_tokens` (default `4096`): the budget of a completion that has
    no cap of its own (the `ask` answer, for example).
  - `chat_reasoning_tokens` (default `0`): an allowance added to the cap of
    every `chat` completion of the profile, the per-call caps included.
  - Validation: a key on another kind, an empty or malformed effort, a
    `chat_max_tokens` below 1 and a negative allowance are `CONFIG_INVALID`.
  - A 400 that names `reasoning_effort` as the refused parameter (the field
    or its value) gets one retry without it; the refusal is remembered for
    that endpoint, model and value, with one warning that names the profile,
    the parameter and the value.
  - An empty answer with `finish_reason` `length` stays a provider error of
    the chat path, but its message names the cap that was sent and the two
    remedies, and never the reasoning text.
  - Identity: the effort (only when it is set) and the allowance (only when
    it is not `0`) join the identities that already name a cap (the
    contextual generator token of §8.1.4 and the synopsis identity of
    §8.13.7). `chat_max_tokens` joins no identity.
- §8.1.1 names the keys. §8.1.4, §8.1.8, §8.6.7 and §5.5: the contextual
  generator identity covers the effort when set and the allowance when not
  `0`. §8.13.4 and §8.13.7: the synopsis cap adds the allowance, and the
  synopsis identity and its `meta_json` (§5.2) carry the effort when set and
  the allowance when not `0`. §16.2 lists the keys.
- Mirrors: td-001 0.15.0, bs-011 0.30.0, df-003 0.16.0.
- Motivation: a reasoning model on an OpenAI-compatible chat profile spent
  the whole 256-token cap of the query transform on its reasoning on every
  question, and the default answer cap on some answers, so retrieval fell back
  to the raw query and `ask` fell back to its extractive answer. A direct
  probe showed that `reasoning_effort: none` gave the full answer within the
  same cap, that `low` still reasoned past it, and that the accepted values
  differ from server to server.

## 0.109.0: face detection

One new optional step, two additive tables, one new error code, one new wire
schema and eight config keys (`MINOR` per the pre-1.0 policy). It is off by
default: an index without it has no rows and no change in any result.

- §8.14 (new) **Faces.** A served backend finds the faces on the keyframes of
  each shot (§8.10.5) and returns a box, a score and optional landmarks for
  each face. The step is detection only: it MUST NOT store or return a face
  embedding, an identity, a cluster or an inferred attribute, and identity
  stays with recognition (§8.9). Faces are structure, not text: no chunk, no
  hit, no citation and no tool surface in this version.
  - §8.14.1: `media.faces.{engine, base_url, image_height, min_score,
    min_face_px, max_faces_per_frame, timeout, timeout_per_media_second}`.
    `serve` with `media.shots.detector: off` is `CONFIG_INVALID`.
  - §8.14.2: face detection is its own step, at the end of a scan after shot
    detection. It never holds back the done marker.
  - §8.14.3: one request for each video, `POST {base_url}/faces` with the
    path, the keyframe times and `image_height`. The daemon decodes no frame.
  - §8.14.4: the response has `engine` and `frames` of
    `{t_ms, width, height, faces}`, each face `{box, score, landmarks?}`
    ([`spec/faces/response.schema.json`](faces/response.schema.json)).
    Parse rules drop a face below `min_score` or `min_face_px` and keep at
    most `max_faces_per_frame` faces on a keyframe. The daemon stores a
    normalized form with only the members it defines.
  - §8.14.5: for each shot, `frames`, `face_frames`, `face_count` (the most
    faces on one keyframe), `face_frame_share` and `largest_face_share` (the
    area of the largest face over the frame area), the shares rounded to four
    decimal places.
  - §8.14.6: the normalized response of each video is stored with its
    content hash, request hash (shots, keyframe times, `image_height`) and
    engine identity. A new response and its per-shot rows are written in
    one transaction. A parse rule change rebuilds the per-shot rows with no
    request. A media change deletes the per-shot rows, also while the engine
    is `off`.
  - §8.14.7: a failure never sets `status="error"`, never retires a
    representation and never holds back the done marker.
  - §8.14.8: the media, frames and boxes go only to the host of
    `media.faces.base_url`. No export by default.
- §5.11 (new) adds the additive tables `media_faces` and `media_shot_faces`.
  No `PRAGMA user_version` bump.
- §8.10: the keyframes are also read by face detection.
- §14.4 adds `FACES_FAILED`. §16.2 adds the `media.faces` block.
- Mirrors: bs-011 0.29.0, df-003 0.15.0, df-008 0.11.0, errors taxonomy. The
  new §8.14 has no numbered document yet (MIGRATION.md: To do).
- Motivation: archive enrichment. The number and size of the faces in a shot
  tell an interview from a crowd, a studio shot from a graphic, and a close
  shot from a wide one, with no identity and no text.

## 0.108.0: media synopsis

One new optional step, one new `rep_type`, one additive table, one new error
code, eight config keys and one new optional `Span` field (`MINOR` per the
pre-1.0 policy). It is off by default: an index without it has no rows and no
change in any result.

- §8.13 (new) **Media synopsis.** A text model writes a structured record of
  each audio and video document (a header, the people with their roles,
  topics, timed segments and a description) from its transcript and, when
  present, its on-screen text. The record uses the editorial record shape
  (§7.11.2) and the editorial mapping (§7.11.4), so its chunks are ordinary
  hits that the entity, event and attribute filters select. It is model
  output: every span carries `derivation` `generated` and no `sources`.
  - §8.13.1: `media.synopsis.{enabled, prompt, final_prompt,
    max_input_chars, max_output_tokens, include_captions}` and
    `model.synopsis.{provider, model}`. The binding uses the `chat` cell; an
    unset provider means the `chat` binding. Enabled with no resolvable
    `chat` provider is `CONFIG_INVALID`; a valid binding with no credential
    gives one warning, and the step does not run.
  - §8.13.2: the step runs on documents with a source transcript (the first
    audio track, not a translation; a sidecar counts), at the end of a scan
    after shots, captions and on-screen text. It is its own step and never
    holds back the done marker.
  - §8.13.3: a deterministic input: `[HH:MM:SS] text` lines in a transcript
    block and an on-screen text block (the persistent text excluded), and a
    shot description block only with `include_captions: true`. An input
    longer than `max_input_chars` (default `200000` code points) is split into
    the fewest parts in time order.
  - §8.13.4: one request for each document or part, with a default prompt
    that asks for one JSON object. Parse rules keep the valid items, count the
    dropped ones, and store an answer that does not parse as an empty record.
  - §8.13.5: a document in parts takes one request for each part and one
    final request. The part records merge deterministically (segments clamped
    to their part, people by person id, topics in order), and the final
    request writes only the header and the description.
  - §8.13.6: one `synopsis` representation for each document, written only
    when every request has an answer. Person ids use
    `annotations.name_folds`, so a person filter finds the same person in an
    editorial record and in a synopsis. A media change retires it, also while
    the step is off. Secrets are screened before an answer is stored.
  - §8.13.7: the raw answers are stored under the synopsis identity, the
    input hash and the request index. A changed identity or input requests
    again; a forced reindex and the rule, fold or duration changes rebuild
    from the stored answers with no request.
  - §8.13.8: a failure never sets `status="error"` and never retires a
    representation. The stop rules of §8.11.6 apply to the step on its own.
- §5.2 adds the `synopsis` `rep_type` and its `meta_json`. §5.10 (new) adds
  the additive table `media_synopses`. No `PRAGMA user_version` bump.
- §5.4 and df-005: a synopsis span carries `entities`, `event`, `attributes`
  and `derivation` `generated`. The `document` span gains the optional
  `derivation` field (common `Span` schema).
- §7.11: a synopsis uses the record shape and is a different trust class.
- §8.6.7: the derivation identity of `synopsis` is the synopsis identity.
- §9.2 and §9.3: a synopsis hit carries `rep_type: synopsis`, and its citation
  is the base form of the span, then ` › generated synopsis`.
- §9.9, §9.10 and §9.11: synopsis hits are eligible for the entity, event and
  attribute filters as `editorial` hits are, and never for the source filter.
  The `search` and `ask` schema descriptions and the common `Span` say so.
- §14.4 adds `SYNOPSIS_FAILED`. §16.2 adds the `model.synopsis` and
  `media.synopsis` blocks.
- Mirrors: bs-003 0.6.0, bs-011 0.28.0, df-003 0.14.0, df-005 0.7.0, df-007
  0.13.0, df-008 0.10.0, errors taxonomy. The new §8.13 has no numbered
  document yet (MIGRATION.md: To do).
- Motivation: archive enrichment. The transcript of a long recording tells
  what was said, but not who appears, what the stories are or where each one
  starts. A synopsis makes those questions answerable with a cited time range,
  from data that the index already holds.

## 0.107.0: TLS 1.3 and a post-quantum key exchange

One new config key and a stricter TLS listener (`MINOR` per the pre-1.0
policy). A client that offers only TLS 1.2 can no longer connect to a daemon
that terminates TLS itself.

- §17 **TLS.** The daemon accepts TLS 1.3 only. `server.tls.key_exchange`
  (new): `hybrid`, the default, prefers `X25519MLKEM768` (ML-KEM-768 with
  X25519) and accepts `X25519`; `hybrid_only` accepts `X25519MLKEM768` only
  and still keeps the X25519 half; no value offers a pure post-quantum group;
  another value is `TLS_CONFIG_INVALID`. Every TLS listener uses the same
  settings. The certificate stays the operator's choice.
- §17 **Outbound HTTPS.** A client keeps the post-quantum hybrid group that its
  TLS library offers by default, and never sets a minimum TLS version below the
  library default (a higher minimum is allowed).
- §16.2 and bs-011: the template lists `server.tls.key_exchange`. bs-009 0.4.0
  carries the rules.
- Motivation: an attacker can record TLS 1.2 or classical-ECDHE traffic now and
  decrypt it with a future quantum computer. TLS 1.3 with the hybrid group
  closes that gap. dir2mcp #1198.
## 0.106.0: shot on-screen text

One new optional step, one new `rep_type`, one additive table, one new error
code, eight config keys and one new wire schema (`MINOR` per the pre-1.0
policy). It is off by default: an index without it has no rows and no change in
any result.

- §8.12 (new) **Shot on-screen text.** An OCR backend reads the text that the
  screen shows (names, captions, tickers, scores, logos) at sampled times of
  each shot (§8.10), and the text of each shot becomes a searchable chunk with
  the shot's time range.
  - §8.12.1: `media.onscreen_text.{engine, base_url, interval_s,
    image_height, min_score, persistent_share, timeout,
    timeout_per_media_second}`. `engine` is `off` (default) or `serve`;
    `serve` needs shots, else `CONFIG_INVALID`.
  - §8.12.2: on-screen text is its own step, at the end of a scan after
    shots and captions. It never re-derives other representations and never
    holds back the done marker.
  - §8.12.3: the sample times use the keyframe formula of §8.10.5 with
    `interval_s` as the gap (default `2.0` s).
  - §8.12.4: one request for each video, `POST {base_url}/ocr` with the path,
    the sample times and `image_height`; the response holds lines with a
    normalized box, a score and an optional backend-declared `role`
    (`spec/onscreen_text/response.schema.json`). The daemon bounds the
    response and drops unknown times, short or low-score lines and invalid
    boxes itself.
  - §8.12.5: a text at the same place (IoU > 0.5) in at least
    `persistent_share` of all sampled frames of a video with 3 or more is
    persistent (a logo, a watermark). The other lines of each shot are grouped
    by normalized text in reading order.
  - §8.12.6: one `onscreen_text` representation for each video, one chunk for
    each shot with text and one chunk `[0, D)` for the persistent text. The
    spans are observed (no `derivation`) and carry `role` only when every line
    of the chunk has the same role. A media change retires it, also while the
    engine is off. Secrets are screened line by line at build time.
  - §8.12.7: the raw response of each video is stored with its content hash
    and a request hash. A changed request (shots, `interval_s`,
    `image_height`), a failure or a forced reindex requests again;
    `min_score` and `persistent_share` rebuild from the stored response with
    no request.
  - §8.12.8: a failure never sets `status="error"`, never retires a
    representation and never holds back the done marker.
- §5.2 adds the `onscreen_text` `rep_type` and its `meta_json`. §5.9 (new)
  adds the additive table `media_onscreen_text`. No `PRAGMA user_version`
  bump.
- §8.6.7: the derivation identity of `onscreen_text` (`engine.name` and
  `engine.version` from the response).
- §9.9, §9.10 and §9.11: on-screen text hits are eligible for the attribute
  filter by `role` only, never for entities, events or sources. The `search`
  and `ask` schema descriptions and the common `Span` say so.
- §14.4 adds `ONSCREEN_TEXT_FAILED`. §16.2 adds the `media.onscreen_text`
  block.
- Mirrors: bs-011 0.26.0, df-003 0.13.0, df-005 0.6.0, df-008 0.9.0, errors
  taxonomy. The new §8.12 has no numbered document yet (MIGRATION.md: To do).
- Motivation: archive enrichment. The prototype measured PaddleOCR on a GPU at
  about 0.085 s for each frame, about 153 s for each video-hour at one frame
  every 2 s.

## 0.105.0: shot captions

One new optional step, one new `rep_type`, one additive table, one new error
code and four config keys (`MINOR` per the pre-1.0 policy). It is off by
default: an index without it has no rows and no change in any result.

- §8.11 (new) **Shot captions.** A vision model (§8.1.10) describes each shot
  (§8.10) from its keyframes, and the captions become searchable chunks with
  the shot's time range.
  - §8.11.1: `media.captions.{enabled, prompt, image_height, max_images}`.
    `enabled` needs shots and an explicit `model.vision.provider`, else
    `CONFIG_INVALID`. A vision binding with no credential is off: one warning,
    no captions.
  - §8.11.2: captioning is its own step, after shot detection in the same
    scan. It never re-derives other representations and never holds back the
    done marker.
  - §8.11.3: one request for each shot, with up to `max_images` keyframes
    (default `1`, the measured setup; evenly chosen when a long shot has
    more; the model server must accept that many) as JPEG at `image_height`
    (never scaled up), and the prompt unchanged. The default prompt is
    domain-neutral, names no person, and asks for a JSON object. A
    **structured** answer (a JSON object with a string `caption`) gives the
    chunk text, the span `entities` (from an `entities` string array) and one
    attribute for each other scalar member. Any other answer is a **plain**
    caption. An empty answer is valid and is not requested again.
  - §8.11.4: one `caption` representation for each video, one chunk for each
    non-empty caption, `derivation: generated`. It is written only when every
    current shot has an answer under the current identity, so a prompt or
    model change replaces a video's captions in one step. A media change
    retires it, also while captions are off, and earlier shots of changed
    media are not current for captions. The §9.9 entity and §9.10 attribute
    filters select caption hits.
  - §8.11.5: the caption identity (vision provider, endpoint and model, the
    prompt hash, `image_height`, `max_images`, `max_keyframe_gap_s`). The raw
    answer of each shot is stored, keyed by the time range, the content and
    the identity: a failed shot is requested again alone, a re-detection that
    keeps a range keeps its caption, and a change to the parse rules rebuilds
    the representations with no new vision request. The one exception is an
    answer that the secret screen withholds: it is stored empty, so a later
    rule change cannot parse it again.
  - §8.11.6: a failure of one shot never sets `status="error"` and never
    retires a representation; the step SHOULD stop for the run on an error
    that every request repeats: at once on authentication, `401`, `403` or
    `404`, and on `400` only after 10 in a row with no success. A `400` from
    one oversized request fails that shot alone.
- §5.2 adds the `caption` `rep_type` and its `meta_json`. §5.8 (new) adds the
  additive table `media_shot_captions`. No `PRAGMA user_version` bump.
- §9.9 and §9.10: caption hits are eligible (entities and attributes, never an
  event or sources). The `search` and `ask` schema descriptions say so.
- §14.4 adds `CAPTIONS_FAILED`. §16.2 adds the `media.captions` block.
- Mirrors: td-001 0.14.0, bs-011 0.25.0, df-003 0.12.0, df-005 0.5.0,
  df-008 0.8.0, errors taxonomy. The new §8.11 has no numbered document yet
  (MIGRATION.md: To do).
- Motivation: archive enrichment. The prototype measured 181 s of caption time
  for each video-hour on an L4 with a Qwen-VL model, one keyframe per shot,
  and a JSON answer with a caption and per-shot fields.

## 0.104.0: image input (`vision`) as a capability

One new optional capability, one new profile field and two config keys
(`MINOR` per the pre-1.0 policy). No default changes and no step uses it yet.

- §8.1.2: the matrix gains a `vision` column: `openai` (endpoint- and
  model-dependent, footnote ⁴), `anthropic` and `gemini`.
- §8.1.10 (new) **Image input.** Off until `model.vision.provider` is set:
  `vision` is never auto-selected, a deliberate exception to 8.1.3, so that
  corpus images (frames can show faces) never leave the host for a provider
  that nobody named. The model is `model.vision.model` or the profile's
  `vision_model`; no built-in profile declares one, and a provider with no
  known vision model is `CONFIG_INVALID`. Images go inline, base64, in each provider's native shape, never by
  URL; the daemon bounds the images of one request. Errors are those of the
  chat path. The vision provider, endpoint and model join the derivation
  identity of the outputs that use them; `vision` is runtime-swappable.
- §16.2 adds the `model.vision` block.
- Mirrors: td-001 0.13.0, bs-011 0.24.0.
- Motivation: per-shot captions (archive enrichment) describe keyframes with a
  vision model, local (a Qwen-VL model on vLLM) or hosted.

## 0.103.0: shot detection and keyframes

One new optional feature, two additive tables, one new error code, seven
config keys and one new wire schema (`MINOR` per the pre-1.0 policy). It is off
by default: an index without it has no rows and no change in any result.

- §8.10 (new) **Shots and keyframes.** A shot is the time range of one camera
  take. Shots are structure, not text: they produce no chunk and no hit, and
  later per-shot outputs align to them.
  - §8.10.1: `media.shots.{detector, threshold, min_shot_s, base_url,
    timeout, timeout_per_media_second, max_keyframe_gap_s}` and their
    `CONFIG_INVALID` rules. `detector` is `off` (default), `ffmpeg` or `serve`.
  - §8.10.2: the built-in `ffmpeg` detector (the `select` scene score on a
    360-pixel decode, default threshold 0.2), with its measured limits.
  - §8.10.3: the served detector, `POST {base_url}/shots`, which returns cut
    times (`spec/shots/response.schema.json`).
  - §8.10.4: cuts to shots: sort, remove repeats, apply `min_shot_s` against
    the previous cut and the end, then cover the video with no gap.
  - §8.10.5: keyframes, derived and not stored: the middle of each of
    `ceil(L / max_keyframe_gap_s)` equal parts of a shot.
  - §8.10.6: persistence and the shot identity. Detection is its own step:
    a video with no shot set, an out-of-date one or a failed one is detected
    on the next scan without reprocessing its other representations.
  - §8.10.7: a failure never sets `status="error"`, never retires a
    representation and never holds back the done marker.
- §5.7 (new): the additive tables `media_shot_sets` and `media_shots`. No
  `PRAGMA user_version` bump (§5.6: additive).
- §14.4 adds `SHOTS_FAILED`. §16.2 adds the `media.shots` block.
- Design 0007 (new) records the measurement: on 71 films (50.6 h) the
  `ffmpeg` default agrees with a learned detector at F1 0.947, and a hand
  check shows that it misses real cuts inside inset pictures and between dark
  shots, which a tile grid does not recover.
- Mirrors: bs-011 0.23.0, df-003 0.11.0, df-008 0.7.0, errors taxonomy. The
  new §8.10 has no numbered document yet (MIGRATION.md: To do).
- Motivation: per-shot captions and on-screen text for archive enrichment
  need shot boundaries and keyframes first.

## 0.102.0: the recognition capability is normative (design 0004 promoted)

The `recognize` capability has shipped in the reference implementation since
design 0004, and §9.9 to §9.11 already filter on its output. This version puts
the capability itself into SPEC.md: one new `rep_type` value, one new section,
one new error code and five config keys that the implementation already reads
(`MINOR` per the pre-1.0 policy). No default changes: recognition stays off.

- §5.2 adds `recognition` to the `rep_type` enum, with its `meta_json`
  (`source: recognize`, `provider`, `model`, `model_version`, and the entity
  dictionary `entities`). Design 0004 §4 named the type `annotation`; the
  implementation has always written `recognition`, and the spec follows it.
- §8.9 (new) **Recognition.** §8.9.1 the keys and their `CONFIG_INVALID` rules;
  §8.9.2 the connect-only and managed backend lifecycles; §8.9.3 the wire
  contract, `POST {base_url}/recognize`, with the normative response schema at
  `spec/recognize/response.schema.json` (moved from the design folder); §8.9.4
  ingestion: video only, millisecond rounding, the malformed-annotation drops,
  one chunk per annotation, order-independent `rep_hash`, secret screening;
  §8.9.5 the duration-scaled bound on one call; §8.9.6 failure routing (a
  document with active representations is never set to `status="error"` by a
  recognition failure); §8.9.7 re-derivation.
- Three requirements of §8.9.4 are new for the reference implementation, and
  its code follow-up closes them:
  - a `derivation` of `generated` on the wire MUST reach the span (df-005
    defined the field; the implementation did not read it from the wire), and
    an unknown `derivation` value drops the annotation;
  - the entity dictionary MUST be kept in `meta_json.entities` (design 0004 §7
    required it; the implementation dropped it);
  - a successful call that leaves no annotation retires the earlier
    `recognition` representation when the media changed (the implementation
    kept it, so statements about replaced media kept answering). For the same
    media it is kept with a warning, so a faulty backend cannot erase a corpus
    on a reindex.

  The derivation and the dictionary join the `rep_hash` only when present, so
  an existing corpus is not recognized again. The sign and order checks on a
  span now use the raw seconds, before rounding.
- §8.1.2 states that recognition is not a cell of the capability matrix.
  §8.6.7 adds the `recognition` bullet. §14.4 adds `RECOGNIZE_FAILED`, which the
  implementation already writes. §16.2 adds the `recognize:` block.
- `spec/recognize/response.schema.json` is new. `spec/errors/taxonomy.md` adds
  `RECOGNIZE_FAILED`. The tool schemas are unchanged.
- Mirrors: bs-011 0.22.0, df-003 0.10.0, df-008 0.6.0. The new §8.9 has no
  numbered document yet (MIGRATION.md: To do).
- Motivation: archive enrichment. Shots, keyframe captions and on-screen text
  per shot are recognition output with time spans, so they build on this
  capability, and it must be specified first.

## 0.101.0: import external editorial annotations

One new optional CLI command, one new representation type, one new optional
filter on `dir2mcp_search` and `dir2mcp_ask`, new optional span fields and
one new optional config key (`MINOR` per the pre-1.0 policy). No existing field, default or error code
changes. A deployment that never imports sees no change.

- §7.11 (new; bs-002 points to it) **External editorial annotation import.**
  `dir2mcp annotate import <file.jsonl> --source <name> [--key stem|rel_path|content_hash]`
  validates a JSONL file of per-document annotations that people wrote outside
  dir2mcp and stages it in the state directory (`imports/`). An invalid record
  stages nothing (exit `1`, each bad line listed); a record is invalid only
  when a defined field is missing, empty or of the wrong type. A field that the
  shape does not define is never fatal: a scalar top-level field is kept as a
  provenance attribute under its own name (for example `content_id`), a scalar
  extra `match` member as `match_<member>` (for example `match_asset_id`), and
  every other extra field (a non-scalar value, or any field in a `people` or
  `segments` item) is ignored and reported by its path with a count
  (`ignored_fields`, for example `people[].x`). A top-level extra field named
  after a defined attribute, or starting with `match_` or `dir2mcp:`, is
  invalid.
  The process that writes the index (the running daemon, or the next `up` or
  `reindex` run) applies it, so one process writes the index. The record shape
  is generic: the key field, optional `source`, optional `match` (`score`,
  `external_id`, `external_name`, `external_date`), optional `language`,
  `header`, `people[{name, role}]`, `topics[]`, `segments[{t, text}]` and
  `description`.
- §7.11.3 **Apply rules.** A re-import is a full replace of that source's
  annotations on each document the file names (idempotent, atomic per
  document). With `--key stem` the key is a name prefix: a file name equal to
  the key, or the key followed by `.`, `_` or `-` (`<key>_1080p.mp4`). A key
  resolves only to indexed (`status=ok`) audio or video documents; it applies
  to each such document it matches (`multi_matched` in the report). A key that
  matches no document (`unmatched`), only documents that are not eligible
  (`non_media_only`), or a document that another record of the import also
  resolves to (`conflicting`), is counted and listed in the report and is never
  fatal. The §7.2 secret check applies to the record text. Applied records
  are kept in the state directory, so a `reindex` restores them; the
  representation is a function of the source name, the record, the media
  duration and `annotations.name_folds` only (one representation for each
  source and document).
- §7.11.4 **Mapping.** Each person is one annotation over the whole media
  (`[0, duration_ms]`, or the `document` span when no duration is known) with
  `entities: [<normalized person id>]`, `event: appears`, and the attributes
  `role` and `display_name`. Each segment is one annotation over `[t, next t)`,
  the last one to the media end, with `event: segment`. Header, topics and
  description form one document-level text with `event: description` and a
  `document` span. Every annotation carries `sources: [<source name>]` and the
  attributes `match_score`, `external_id`, `external_name`, `external_date` when
  the record has them, each extra scalar `match` member as `match_<member>`,
  and each extra top-level scalar field under its own name. Person id: NFC, lower case, white space collapsed and trimmed, then NFC
  again (so the function is idempotent); no alias merging. No character is
  folded by default. The new optional key `annotations.name_folds` (§16.2,
  bs-011; default empty) lists single-character folds such as `"ё=е"`, applied
  after lower case at import and to the requested filter value. The folds are
  part of the person id: the representation records them in `meta_json`
  (`name_folds`), and a change of the key rebuilds the ids from the retained
  records with no new import. A chain (`a=b`, `b=c`), a duplicate `<from>`, or
  a side that lower case or NFC changes, or that is white space or a combining
  mark, is `CONFIG_INVALID`; with a fold set, the steps after lower case
  repeat until the text does not change, so a stored id always matches itself
  as a filter.
- §5.2, §1.1 (df-003) **`editorial` rep_type.** Authored data in the sidecar
  trust class: no derivation identity, never re-derived by a model change
  (§8.6.7, td-003), and never merged into a transcript chunk or span. §5.4: a
  `document` `span_kind` row (`start` and `end` `0`) carries the annotation
  fields of a whole-document `editorial` chunk.
- §9.2, §9.3 (bs-003) **Provenance and citation.** An `editorial` hit has
  `rep_type: editorial`, and its span carries `sources` and the match
  attributes. It is cited as
  `[path@t=<start>-<end> › editor annotation (<source>, match <score>)]`, never as
  a transcript citation alone.
- §9.9, §9.10 (bs-003, bs-007) **Filters apply to `editorial` hits.** An
  `entities` value is compared with an `editorial` hit's person ids after the
  §7.11.4 normalization (recognition hits stay literal). New §9.11 **`sources`
  filter** (optional): restricts hits to annotations whose span `sources`
  contains a requested value; OR within, AND across, literal, candidate
  selection. Source names and recognizer tags share one namespace, so an
  operator should not name a source after a recognizer tag.
- §15.1.1 (df-005) **Span.** The `document` variant gains the optional
  `entities`, `attributes`, `event` and `sources`. df-005 also lists the
  `time` field `attributes`, which `common.json` had since 0.59.0.
- §2.1 (bs-001), §3.2 (df-009), §4.1 (df-002): the command, the
  `editorial_import_staged` and `editorial_import_applied` NDJSON events, and
  the `imports/` state directory.
- §7.11.6 **Out of scope:** segment-aware chunking of the transcript, entity
  alias merging and a role per entity, a minimum-confidence query filter
  (`match_score` is an attribute only), rights data, and removal of a whole
  source. §7.11.7 is a non-normative privacy note (imported names can include
  private persons). §7.11.8 lists the normative conformance cases.
- `spec/tools/schemas/common.json` (`Span`), `search.json` and `ask.json`
  (`sources`; descriptions of `entities`, `events`, `attributes`) change.
  `spec/errors/taxonomy.md` is unchanged.
- Mirrors: bs-001 0.2.0, bs-002 0.10.0, bs-003 0.5.0, bs-007 0.20.0, bs-011 0.21.0, df-002
  0.2.0, df-003 0.9.0, df-005 0.4.0, df-007 0.12.0, df-009 0.4.0, td-003 0.18.0.
- Motivation: dir2mcp#1187. An archive keeps a hand-written editor
  description for each asset: the programme and date, presenters, guests with
  job titles, topics and, for news blocks, timecoded segments. These
  descriptions were matched to the archive videos outside dir2mcp. They belong
  next to the transcripts, so search can filter by person and land on the right
  segment, with their provenance kept apart from transcript text and model
  output.

## 0.100.0: a `whisper`-engine translation is decoded on the transcription schedule

A behaviour change and one new optional `meta_json` field on a translated transcript (`MINOR` per the pre-1.0 policy). No key, tool, schema or error code changes.

- §8.6.2 (td-003) **Windowed whisper translation.** The `whisper` translate engine decodes the same audio as the source transcription on the same §8.6.13 schedule: one request when the source decode takes one, otherwise the same overlapping windows, merged by the same rules into one English transcript in absolute time. No translate request carries more audio than one window, and each request's time limit is sized to its audio. "One pass" names the audio-to-English step, not a single request. An implementation's own translate window MAY narrow the window and MUST NOT widen it. A failed window is skipped as in a transcription, and the partial translation is persisted for the run, but only a complete translation is cached: a translation with any failed window (a window counts as failed when any part of it failed, including one piece of a window split under the payload cap) is not cached, records `translation_incomplete: true` in `meta_json`, does not count as present, and is re-derived on the next run. When every window fails the translation failed (`TRANSLATE_FAILED`), nothing is persisted or cached, and the next run translates again. §8.6.13 `coverage` is recorded on the source-language transcript; a `whisper`-engine translation records none and the partial-transcript floor does not apply to it (clarification of the existing behaviour).
- Mirrors: td-003.
- Motivation: the TV Rain archive (dir2mcp, whisper translate windowing). A 72-minute broadcast transcribed as 8/8 windows of 600 s, but its audio was under the 50 MB payload cap, so the translate task received the whole track in one request and timed out at 120 s on every scan (`whisper-translate …: WHISPER_FAILED: transcription request timed out after 2m0s`). 97 of 101 logged translation failures since 2026-11-20 were this timeout; those recordings had no English track.

## 0.99.0: secret-pattern false positives, a `.doc` engine, and the no-speech details

Three normative changes, one clarification, and additions to the 0.98.0 `no_speech` rule (`MINOR` per the pre-1.0 policy: changed defaults, one new security key, one new optional engine with two new keys). No tool, field, schema or error code changes. An archive of videos and Word descriptions showed each gap. Spec 0.98.0 (#148) already made a no-speech item `status=skipped` with `skip_reason="no_speech"`, added the value to the enum and `stats.json`, cached the empty transcript, and counted a silent window as decoded. This version keeps that text and adds only the rules below.

- §7.2 (bs-002) **Secret-pattern defaults.** Two defaults matched benign text and withheld whole documents. The generic bearer-token default `(?i)token\s*[:=]\s*[A-Za-z0-9_.-]{20,}` matched a video-host redirect link pasted into a document (`...&redir_token=<base64>`). The hyphenated-key default `sk-[A-Za-z0-9-]{20,}`, which only the reference implementation listed, matched inside a transliterated URL slug (`.../krasnoyarsk-podpisanie-dogovorov-...`). The changes:
  - a new key `security.secret_allow_patterns`: a match of the generic bearer-token default that an allow match covers is cancelled (a match of any other secret pattern never is), and the text matches only when a secret match is left uncancelled. The default allow list is `(?i)(?:^|[\s"'<>(\[])https?://(?:www\.|m\.)?youtube\.com/redirect\?(?:[^\s&#<>"']*&)*?(redir_token=[^\s&#;?=:<>"']*)`, so a YouTube redirect link no longer withholds a document; the pattern names the host and path, because a parameter name alone does not show that a value is not a credential. A generic match that starts inside a cancelled match is judged on its own. An allow pattern with a capture group cancels only inside that group (its cover); the rest of the match is context. The default covers only the `redir_token` assignment, and its URL must begin the text or follow whitespace, a quote, a bracket or an angle bracket. Its parameters and its value stop at a single or double quote, so a link in quotes does not take in an assignment that follows its closing quote. The generic bearer-token default stays broad (`(?i)token\s*[:=]\s*[A-Za-z0-9_.-]{20,}`): a rule that lists credential key names would miss every provider it does not name. A text that holds a redirect link and a real credential is still withheld.
  - hyphenated secret keys, now listed in §7.2: `(?:^|[^A-Za-z0-9_-])sk-[A-Za-z0-9-]{20,}`.
  - API key formats: `(?:^|[^A-Za-z0-9_])(?:sk_[a-z0-9]{32}|api_[A-Za-z0-9]{32})`.

  Every default is valid RE2 (no lookbehind). New normative regression fixtures: must hit `GITHUB_TOKEN=<40 chars>`, `token: <24 chars>`, `PASSWORD_RESET_TOKEN=<24 chars>`, `VERCEL_TOKEN=<24 chars>`, `id_token: <30 chars>`, `OPENAI_API_KEY=sk-proj-<chars>`, a redirect link plus a credential in one text, a credential after `;`, `?` or `:` in an allowed parameter, and an AWS key inside an allowed parameter; must not hit the redirect link and the URL slug above; must hit a token assignment inside an allowed value and a `page_token` URL (a parameter name alone is not trusted). **A change of the effective pattern set** (a new default, or an operator edit of `security.secret_patterns` or `security.secret_allow_patterns`) MUST make the next scan evaluate each `secret_excluded` document again, also with an unchanged `content_hash`; a document the new set does not match is indexed. A document already indexed that the new set matches MUST be withheld and its chunks retired (a background pass is allowed). An implementation SHOULD persist a fingerprint of the effective set to detect the change. No earlier rule covered this. §16.2 (bs-011) lists the new defaults.
- §15.4 (bs-007, df-008) **`open_file` checks the whole source.** The secret check of `open_file` covers the whole source text, not only the returned slice, so a credential outside the slice refuses the call, as ingestion withholds the document. A text source above `ingest.max_file_mb` returns `FILE_TOO_LARGE` (df-008).
- §7.6 (bs-002) **A classification change re-processes a document.** When the type that the current version assigns to a file (§7.3) differs from the stored `doc_type`, the next scan processes the document again, also with an unchanged `content_hash` (a `.ts` stored as `code` that is a transport stream, a camcorder `.mod` stored as binary).
- §7.3 (bs-002) **Video containers** (clarification; the transport-stream test also requires a byte that text never holds, a NUL or invalid UTF-8, because the sync byte `0x47` is the letter `G`): the list of video containers beyond `.mp4`/`.mov`, and `.ts`/`.mts` decided by content: an MPEG transport stream (sync byte `0x47` every 188 bytes, every 192 bytes for BDAV, or every 204 bytes with error correction) is `video`, other content is `code`.
- §7.4.B.1 (td-004) **`libreoffice` engine for legacy `.doc`.** A capability-activated T2 engine. It converts `.doc` to `.docx` with a headless LibreOffice (`soffice --headless --convert-to docx`, an isolated user profile and a new temporary output directory outside the corpus for each conversion, a per-file time limit) and reads the result with the pandoc `docx` reader, so its provenance equals pandoc's (section breadcrumb + `label`, no page or bbox). Active only when a `soffice` (or `libreoffice`) binary and a `pandoc` binary both pass a probe. Its only `✅` cell is `.doc`. `ingest.extractor: libreoffice` pins it, with no cross-engine fallback. A conversion failure or timeout is a per-document error (§7.7); an absent binary is a coverage gap (§7.4.B.2), and the coverage report names the remediation. A `.doc` skipped or errored for want of an engine MUST be extracted on the first scan in which the engine is available, also with an unchanged `content_hash`. The time limit covers the conversion and the read step; on expiry every process the engine started stops. The temporary profile and output directory are removed after the read step, also on failure or timeout. A cached `.docx` copy is kept in the state directory or outside the corpus root, so discovery never indexes it. New keys `ingest.libreoffice.command` (empty: `soffice`, then `libreoffice`, from `PATH`) and `ingest.libreoffice.timeout_sec` (default `300`, env `DIR2MCP_LIBREOFFICE_TIMEOUT_SEC`; `0` or less is `CONFIG_INVALID`). §8.1.2 (td-001) and §16.2 (bs-011) list the engine. A `.doc` at `status=error` after a failed conversion is processed again on the next scan (one attempt for each scan, bounded by the time limit); §7.7 (bs-002) now states this for every document at `status=error`.
- §8.2 (td-001) **A no-speech result.** This defines the STT success with no speech that §8.6.6 (0.98.0) names. A well-formed STT response with empty text and no segment that holds text (for example `{"text":"","segments":[]}` for music or ambient sound) is a no-speech result. It is not a provider error: not a failed window, no `on_route_error` fallback, no candidate-list advance. A response that does not parse, has neither a text nor a segments field, or has a field of the wrong type, stays an error. A segment with a `start` or an `end` but no `text`, or timed words with no text anywhere, is malformed too. §8.2.3/§8.2.4: a no-speech identifier response that reports no language is no signal (one with empty text that reports a language at or above the confidence floor is still a signal); the item decodes on the default profile. The generated text of the Gemini native surface is the text field of the normalized response, so empty generated text is a no-speech result; a candidate with no text or only whitespace and a `finishReason` other than `STOP` stays a provider error. §8.6.6: under window scope a no-speech window is not gated, and the low-density check does not count no-speech windows in the duration. §8.6.12: a no-speech track is not a failed track. A failed track with every other selected track no-speech makes the document `error` (retried). When a document is next processed, the results of a track that `media.stt.tracks` no longer selects are retired (a change of `media.stt.tracks` alone does not process a document, bs-002 §7.6).
- §8.6.13 (td-003) **No-speech windows and recordings.** A no-speech window adds no language, never joins the representation-language sum, and with no language from another signal does not change the continuity state. A failed window or a quality-gate refusal with every other window no-speech is an error. A failed window takes precedence over the `language_uncovered` skip when no window produced transcript text. `no_speech` applies only when every selected track is a no-speech result and the document has no other searchable representation; otherwise the document stays `ok`. The 0.98.0 cache guard applies per track and covers no-speech tracks only: a track that failed with a transport or provider error in a document that stays `ok` is retried on the next run, also with an unchanged `content_hash`; on an STT identity change a still-selected no-speech track is decoded again. `dir2mcp_transcribe` follows the guard with `retranscribe=false` and decodes again with `retranscribe=true` (bs-007); a recording with no speech is a success result with `indexed: false` and no segments. `dir2mcp_open_file` returns the non-retryable `MEDIA_NO_TEXT` for a document skipped as `no_speech`, and where an `ok` document has no transcript after no speech (bs-007, df-008). An earlier transcript of the track is retired; subtitle files that write-back wrote stay. A sidecar still replaces STT. A no-speech fallback window in a recording with transcript text keeps its `fallback_from` entry.
- §3.2 (df-009) and the bs-007 `skip_reasons` list name `no_speech`, and also `language_uncovered`, `transcript_partial` and `symlink_ignored`, which they lacked. `spec/tools/schemas/stats.json` is unchanged (0.98.0 added `no_speech`).
- Mirrors: bs-002 0.9.0, bs-007 0.19.0, bs-009 0.3.0, bs-011 0.20.0, df-008 0.5.0, df-009 0.3.0, td-001 0.12.0, td-003 0.16.0, td-004 0.8.0. df-007 is unchanged (0.11.0 from 0.98.0).
- Motivation: an archive of about 4,250 videos and 4,450 Word descriptions. Pasted redirect links and transliterated URL slugs withheld descriptions as secrets; legacy `.doc` descriptions had no engine; and two OpenAI-compatible STT servers returned `{"text":"","segments":[]}` for clips with only music, which the implementation recorded as failed videos and failed windows (0.98.0 fixed the document outcome; this version fixes the window, track and tool details).
- `spec/errors/taxonomy.md`: `MEDIA_NO_TEXT` is also the `dir2mcp_open_file` outcome for a document skipped as `no_speech` (non-retryable, not `OCR_NOT_READY`, not empty content). No new code.

## 0.98.0: silence is an outcome: `skip_reason="no_speech"`

A behaviour change and one new `skip_reasons` value (`MINOR` per the pre-1.0 policy). No key, tool or error code changes.

- §8.6.6 (td-003) **Silence is an outcome, not degenerate output**: when STT answers successfully and the item has no speech (an empty transcript for the whole item, or audio/video with no audio track) and the item therefore has no representation, it is `status=skipped` with `skip_reason="no_speech"`, not `status=error`. The empty transcript is cached like any other (content + STT identity, §8.6.7), so later runs do not call STT for it again; it is re-derived only when its content or the STT identity changes. A provider failure (no answer, timeout, non-success response) stays an error and is retried. An item with no audio track is `no_speech` without an STT call. An empty transcript that is a route-fallback result still follows §8.6.7's retry conditions. A windowed decode with refused windows stays under §8.6.13 / §8.2.2; a window that completed with no speech counts as decoded for §8.6.13 coverage (`windows_decoded` and `ranges`), so a half-silent recording is not `transcript_partial`.
- §3.2 and §15.6 (df-007): the `skip_reasons` enum gains `no_speech` (the NDJSON `reason` list, the `dir2mcp_stats` schema, `spec/tools/schemas/stats.json`).
- Mirrors: td-003, df-007 (`stats.json`).
- Motivation: the TV Rain archive (dir2mcp#1182). About 2,587 speechless clips ended as `WHISPER_FAILED: transcription response had no text content` and 457 more as "produced no representation"; as errors they were read, hashed and sent to Whisper again on every scan (10-40 s each), adding hours to every pass.

## 0.97.0: a `*` line in the priority list places the files no other line covers

A new list entry (`MINOR` per the pre-1.0 policy: it changes the processing order of a list that has the line). No key, tool, schema or error code changes.

- §7.1 (bs-002) **Processing order**: in `ingest.priority_list`, a line that is exactly `*` stands for every file no other line covers, at that line's place, in relative-path order. Without one, those files come last, as before. A second `*` line is ignored.
- Mirrors: bs-002 0.8.0.
- Motivation: the TV Rain archive run (dir2mcp, 2026-11-17). The newest-first list is built from the folders known when it is made, so a video uploaded later is covered by no line and went last: behind about 2 million listed files, roughly 16 hours of a scan. A `*` line first in the list processes such new uploads first, when no listed directory covers them (each archive video has its own listed folder, so a new upload is in a new one).
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.96.0: a list of paths to process first

One optional key (`MINOR` per the pre-1.0 policy). The default keeps relative-path order.

- §7.1 (bs-002) **Processing order**: `ingest.priority_list` (a file path, default empty; relative to the corpus root) holds one corpus-relative file or directory path per line (`#` comments, blank lines ignored). Each pass processes the files an entry covers first, by the line of the first entry that covers them and then by relative path, then every other file by relative path. Discovery, the set of processed files and the outputs are unchanged. A missing or unreadable list, or an absolute or `..` entry, is a warning; the scan goes on without it.
- §8.6.11 (td-003) **Determinism** names that order: the same corpus and the same list give the same order.
- §16.2 (bs-011): the template lists the key.
- Mirrors: bs-002 0.7.0, bs-011 0.19.0, td-003 0.14.0.
- Motivation: the TV Rain archive (about 145,000 videos). Its paths are content hashes, so relative-path order is unrelated to age, and about 101,000 files carry the date of a July 2022 re-encode rather than of their arrival. The date each video's folder was created does track arrival, so a list of folders sorted by it lets a backlog run process the newest videos first.

## 0.95.0: the SMIL caption patch keeps entries for caption files it did not write

A behaviour fix to §8.6.14 (td-003; `MINOR` per the pre-1.0 policy: it changes which SMIL edits are made). No key, tool, schema or error code changes.

- §8.6.14 (td-003) **An entry for a caption file write-back did not write is kept**: a managed `<textstream>` whose source exists and has no write-back ownership record (an authored file, e.g. another tool's TTML) MUST be kept exactly as it is: not rewritten, not removed, its `system-language` not recomputed. This holds also for a name the patch would not write (`<stem>.ttml` beside a `<stem>_<N>p.ttml` the patch writes). Such a file MAY be linked only when no entry references it yet. An entry whose file is missing is still replaced or removed.
- §8.6.14 (td-003) **A TTML entry lists the file's own languages**: `system-language` lists the languages of the TTML file's caption text (the `xml:lang` in effect for it, inherited from the root `<tt>` when blocks carry none), primary first; only a file whose text has no language falls back to the document's transcript languages.
- Motivation: the TV Rain archive run (dir2mcp, 2026-11-16). The patch recomputed livevtt-wired entries from dir2mcp's transcripts; where livevtt had left one of its VTTs empty, that narrowed `rus,eng` to `rus` or `eng` on 2,702 SMILs, and 1,833 of them lost an English track whose TTML had text. The SMILs were restored from the patch's own backups.
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.94.0: discovery can read directories in parallel

One optional key (`MINOR` per the pre-1.0 policy). The default keeps the sequential walk.

- §7.1 (bs-002) **Parallel walk**: `ingest.discovery_workers` (integer, default `1`, range `1`–`64`; `0` means `1`; a negative value or one above `64` is `CONFIG_INVALID`) bounds how many directories the walk reads at the same time. The result MUST NOT depend on the value: same files in the same sorted order, same skip reports (order MAY differ), same ignore/`.gitignore`/symlink rules, same loop protection, same scan-cache contents. With symlink following on, a sequential walk is allowed. Filesystem walks only; a remote source ignores it.
- §16.2 (bs-011): the template lists the key.
- Mirrors: bs-002 0.6.0, bs-011 0.18.0.
- Motivation: the TV Rain archive (NFS, ~145,000 videos in a 20-level hash tree, ~2.6 million directories). The sequential walk reads about 85 directories a second there, so one discovery pass takes about 8.5 hours before ingest processes anything, and a new upload waits that long for a rescan. With 16 concurrent readers the same tree was listed in about 50 minutes.
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.92.0: dir2mcp_recheck_path, an optional tool to reconcile one path now

One new optional tool and two new error codes (`MINOR` per the pre-1.0 policy). A server that does not serve the tool adds nothing to its `tools/list`. One thing changes for every server: a call that names a tool this spec defines but the server does not serve in its current mode (`dir2mcp_recheck_path`, and any other spec-defined tool it leaves out, such as `dir2mcp_related`) MUST now return `TOOL_UNAVAILABLE` (§12.2, bs-006), where before it returned whatever the server returned for an unknown tool name. No existing tool or field changes. `spec/errors/taxonomy.md` now lists `PATH_OUTSIDE_ROOT` and names the policy code `FORBIDDEN`, as §14 and df-008 already did, in place of `PERMISSION_DENIED`, which no other document defines.

- §15.13 (bs-007) **`dir2mcp_recheck_path`** (optional extension, §13.3, bs-006): a client asks a server in watch mode to reconcile one path under the corpus root now, instead of at the next periodic safety rescan. Input: `rel_path` (required; the grammar and normalization of `dir2mcp_open_file`, §15.4) and `recursive` (default `true`: the whole subtree of a directory; `false`: only the regular files that are its direct children). The server checks the input before any filesystem access: it normalizes the path lexically (a climb above the root is `PATH_OUTSIDE_ROOT`) and consults the exclusion engine's path rules (an excluded path reports `kind: excluded` without a stat, the one exception §17 and bs-009 name). Only then does it resolve a path that is not excluded under the root-isolation rules of §17 (bs-009; `PATH_OUTSIDE_ROOT`): with symlinks followed it checks each in-root target against the path rules before it dereferences it (an excluded hop, a cycle or more than 40 hops reports `excluded`); a symlink the server does not follow, in the path or in any component, and a special entry such as a FIFO are ineligible and report `excluded` after an `lstat`. It stats any other path once to report `kind` (`file`, `directory` or `missing`), enqueues the reconcile and returns without a wait for ingestion. The reconcile applies the rules of a filesystem event for that path (§7.6, §7.8, bs-002), as the path is found when the reconcile starts: change detection on a file (and a tombstone for every document under a path that turned from a directory into a file), the subtree of a directory (its direct regular-file children only, when `recursive` is `false`), a tombstone for a missing path, and retirement for an excluded path and everything under it. The queue holds at most one request per normalized path; a repeat returns `queued: false`. Output: `rel_path`, `kind`, `queued`, `pending`, and nothing else.
- §15.13 **Availability**: the tool is served only when the server runs the file watcher (watch mode on a `local` or `nfs` source, §7.8) and is not read-only. Otherwise it is absent from `tools/list` and a call fails with `TOOL_UNAVAILABLE`. Availability is fixed for the lifetime of the process.
- §14.3 (df-008) **`TOOL_UNAVAILABLE`**: a tool this spec defines that the running server does not serve in its current mode. Non-retryable for the lifetime of the process. Also added to `spec/errors/taxonomy.md`.
- §14.3 (df-008) **`QUEUE_FULL`** (retryable): a bounded request queue is full. `dir2mcp_recheck_path` MUST bound its queue (a missing path is accepted, so distinct paths could grow it without limit) and returns this code for a call that would add a new pending request; a call for an already-pending path still deduplicates. Also added to `spec/errors/taxonomy.md`.
- §7.8 (SPEC.md only; bs-002 is unchanged): an `nfs` mount reports no event for a write from another host; a new paragraph says so and points to the tool, whose guidance is in bs-007.
- §19 is unchanged: the tool adds no write path of its own. The reconcile it enqueues is the watcher's, so the corpus sees only the writes that reconcile makes: none by default, and the opt-in subtitle write-back (§8.6.14) when it is enabled. It asks the server to reconcile a path it already owns, as `dir2mcp_transcribe` and `dir2mcp_annotate` already write representations to the store.
- §17 (bs-009 0.2.0): the sensitive-file rule names `dir2mcp_recheck_path` as its one exception.
- New `spec/tools/schemas/recheck_path.json`. `spec/tools/schemas.md` indexes it as `planned (optional extension)` until the implementation ships, as 0.68.0 did for the two tools before it.
- Mirrors: bs-006 0.2.0, bs-007 0.18.0, bs-009 0.2.0, df-007 0.10.0, df-008 0.4.0.
- Motivation: dir2mcp (TV Rain archive: NFS corpus written by the transcoder host). The watcher receives no inotify event for a write made by another host, so a new or changed file waits for the periodic safety rescan, which stats every file over NFS (289k files on that archive). A system that knows a path changed (a transcoder webhook) can now ask for that one path.

## 0.91.0: a TTML layout with one div per language

Two optional keys (`MINOR` per the pre-1.0 policy). Defaults keep the current output byte for byte.

- §8.6.10 **TTML layout**: `media.subtitles.ttml.layout` is `spans` (default: one `<p>` per cue, each language a `<span xml:lang>`) or `divs` (one `<div xml:lang>` per language, primary first, each holding that language's own cues with their own timings; cross-language alignment applies to `spans` only). `media.subtitles.ttml.language_codes` is `bcp47` (default) or `iso639_2` and applies to every `xml:lang`. Any other value is `CONFIG_INVALID`. Both apply to TTML export and write-back; neither changes ingest, a chunk or a citation.
- §16.2: the template lists both keys.
- Mirrors: td-003 0.13.0, bs-011 0.17.0.
- Motivation: the SMIL caption patch canary (dir2mcp #1144) on the TV Rain archive. Wowza builds one caption track per `<div xml:lang>` and matches it to the SMIL `system-language` (`rus`, `eng`). With interleaved spans it put both languages in the Russian track and left the English track empty. The livevtt TTML it replaces used one `<div>` per language with ISO 639-2 codes.
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.90.0: discovery skips the SMIL backups of write-back

One discovery rule (`MINOR` per the pre-1.0 policy: it removes files from the index; no key, tool or field is added).

- §7.1 **SMIL backups are never indexed**: discovery MUST skip a file whose name ends in `.smil.bak.<YYYYmmdd_HHMMSS>`, with or without a `.<n>` suffix. This is the backup that the SMIL caption patch (§8.6.14) writes before each change. The rule applies to every scan, to watch mode and to every corpus source, whether or not write-back is enabled. The test uses the file name only. A backup that an earlier version indexed is tombstoned like any other file that is gone.
- The SMIL itself is unchanged: `<stem>.smil` is still classified by §7.3 like any other file, and a patched SMIL is indexed again at its new version.
- §8.6.14: the backup rule points to §7.1.
- §8.6.14 **A patch invalidates the cached change signal of the SMIL**: a patch can keep the byte length of the SMIL, and a filesystem with a coarse mtime can then show the same `(size, mtime)`. The next scan MUST check the SMIL by its content, so the patched bytes are indexed even when the size and the observed mtime are unchanged. §7.8 notes this exception at the `(size, mtime)` pre-check, and §7.1 points to it.
- Mirrors: bs-002 0.5.0 (§7.1 rule, §7.8 exception), td-003 0.12.0 (pointer only).
- Motivation: dir2mcp #1144 review. Each SMIL change writes one backup into the corpus. Its extension is unknown, so discovery indexed it as a text document: one stale copy for each patched video. A second finding: a same-size patch on a filesystem with a coarse mtime could pass the `(size, mtime)` pre-check, and the old SMIL would stay indexed.
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.89.0: the reconcile pass probes a suspect window before it forces the item language

A safety rule for the 0.88.0 reconcile pass (`MINOR` per the pre-1.0 policy: it changes which stored windows the pass may decode again; no key, tool or field is added).

- td-003 (SPEC.md §8.6.13) **Probe before a forced re-decode**: the reconcile pass finds suspect windows from stored text, but text alone cannot tell a window decoded in the wrong language from a real passage in another language. Before it decodes a suspect window again with the item language, the pass MUST decode one centred slice of at most `media.stt.language_probe_sec` without a language hint, and decode the window again only when that probe reports the item language at or above `media.stt.redecode_below`. Otherwise the window stays as recorded. A window that qualifies from a stored per-window decoder report is unchanged by this rule; its record keeps that report as `first_language` and `first_confidence`, and only a probed window records the probe result there.
- Motivation: dir2mcp #1148 review. Under 0.88.0 a stored item with Russian questions and Ukrainian answers, indexed under `item` scope, would have its confident Ukrainian windows decoded again as Russian. The jingle case still qualifies: away from its opening the window's speech reports the item language.
- Mirror: td-003 0.11.0 (pointer only; SPEC.md holds the rule).
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.88.0: a low-confidence window in another language is decoded again

One rule and one key (`MINOR` per the pre-1.0 policy: it changes transcript text for an affected window; no tool or wire change). The number follows `0.87.0`.

- §8.6.13 **Re-decode of a low-confidence window**: under `language_scope: item` with no pin, declaration or identifier hint, a window whose decoder-reported language differs from the item language `L` (§8.8) at a confidence below `media.stt.redecode_below` (default `0.5`; `0` = off), while another window reported `L` at or above it, is decoded once more with `L` as the request language. The second decode replaces the window only when it yields content. Recorded as `redecoded_windows` (or `redecode_rule` with none). Not under `window` scope.
- Not part of the derivation identity, so an upgrade does not re-transcribe stored items. A stored transcript without the marker SHOULD be checked in a later reconcile pass, which finds candidate windows from the stored text and decodes again only those windows.
- §16.2: template line for `media.stt.redecode_below`.
- Mirror: td-003 0.10.0 (pointer only; SPEC.md holds the rule).
- Motivation: dir2mcp #1143. A Ukrainian broadcast recording with an English jingle in its first seconds had its first 600 s window decoded as English (reported confidence 0.34), while the other windows were Ukrainian at 0.99 and 1.00. Spec 0.85.0 fixed the recorded item language; this rule fixes the text of the window.
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.87.0: a translated cue is not timed across a pause in the source speech

A timing rule for broadcast cues of a translation, and one new key (`MINOR` per the pre-1.0 policy: it changes exported cue timing; no stored data, tool or field changes).

- §8.6.3 **Translated cues follow the source speech**: under `media.subtitles.segmentation: broadcast`, a translated transcript without its own word timings is spread over synthesized word times per segment (this states the existing behavior, which the text called a `chunk` fallback). New: when the source segment carries word timings, it is split at each source pause of at least `media.subtitles.source_pause_ms` (default `2000`; `0` = off), the translated tokens are given to the spoken runs in proportion to their source words, and each share is timed inside its run only. No translated cue starts or ends in a source pause, and display-time relaxation never carries a cue past the start of the next spoken run. Applies to broadcast TTML (§8.6.14) too.
- Export timing only: stored segments, chunk `text`, citations and the derivation identity are unchanged. The `chunk` builder is unchanged.
- §16.2: template line for `media.subtitles.source_pause_ms`.
- Mirror: td-003 0.9.0 (pointer only; SPEC.md holds the rule).
- Motivation: dirstral-spec #135. On a broadcast pilot of 12,420 subtitle pairs after the 0.83.0 fix, 98% to 99.7% of the English time in source gaps was one unbroken tail from the previous cue, and translated cues stayed on screen through source pauses for 69 h and 86 h in the two language sets. The gaps were real non-speech (VAD speech in 6.7% of gap time, against 84.7% inside cues).
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.86.0: write-back can caption a video in its existing SMIL

New optional keys, all off or unchanged by default (`MINOR` per the pre-1.0 policy).

- §8.6.14: `media.subtitles.emit.smil: off | ttml | vtt` adds caption `<textstream>` entries to the EXISTING `<stem>.smil` beside the media. A SMIL is never created; a missing or malformed one is reported (`SMIL_INVALID`) and left alone. Only entries for the document's own `<stem>.<lang>.vtt`, `<stem>.ttml`, `<stem>_<N>p.ttml` are replaced; other entries and elements are kept. Entries carry `smil_params` as `<param>` children and `system-language` in `bcp47` or `iso639_2` form. A SMIL whose entries are already right is not written; otherwise it is backed up to `<smil>.bak.<YYYYmmdd_HHMMSS>` and replaced atomically with its mode kept.
- §8.6.14: `media.subtitles.emit.ttml_name: group | top_rendition` names the TTML after the SMIL's highest rendition (some streaming servers resolve captions against a rendition name). `media.subtitles.ttml.segmentation: chunk | broadcast` builds TTML cues like broadcast VTT/SRT cues.
- §14.4: `SMIL_INVALID`, `SMIL_PATCH_FAILED`, both non-fatal.
- §16.2: the template lists the five keys.
- Motivation: the archive pipeline dir2mcp replaces (livevtt) wired captions into each video's Wowza SMIL; the channel still plays from Wowza, so the replacement must do the same, without rewriting SMILs that are already correct.

## 0.85.0: the `media.language` pin, and a long text is sampled for its language

One config alias and two rules (`MINOR` per the pre-1.0 policy). A deployment without `media.language` and with no long mixed-language text is unchanged. The number follows `0.84.0` (spec PR #133).

- §8.8 **The source-language pin**: `media.language` (already in the §16.2 template and named by §8.2.1 and §8.8) is now defined. It is a BCP-47 tag that fills the `stt_language` of each provider profile that sets none; a profile's own `stt_language` wins for that profile. It reaches the transcription request, the `language_providers` route, the derivation identity and the §8.2.2 to §8.2.4 identifiers (which a pin disables). `media.stt.language` is an accepted alias; both keys set with different values (ignoring case) is `CONFIG_INVALID`. A value that is not a BCP-47 language tag is `CONFIG_INVALID`. The precedence list now states the pin order: profile `stt_language`, then `media.language`, then `declared`, then `detected`. Motivation: dir2mcp #1136. The implementation read neither key, so an operator who followed the spec got no pin.
- §8.8 **A long text is sampled across its length**: a detector that reads a bounded amount of a long text MUST NOT read only its start, and SHOULD vote over samples spread across the text, weighted by confidence, skipping a sample with too little text or a confidence below the floor. Motivation: dir2mcp #1135. A broadcast transcript whose first decode window held an English jingle was recorded as English, although its other two windows were in another language.
- §8.8 **Stability**: the rule now matches §8.6.7 without an opt-in. A `configured` or `declared` language is part of the derivation identity, so a pin change re-derives the item; a `detected` language is not. Before, the rule said the pin was outside the identity unless an implementation opted in, which contradicted §8.6.7.
- §16.2: the template comment on `media.language` names the precedence and the alias.
- Mirror: td-001 0.11.0 (pointer only; SPEC.md holds the rules).
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.84.0: an answer in the wrong script may be generated once more

An optional output check on generated answers (`MINOR` per the pre-1.0 policy: it changes which generated answer an ask may publish; no new key, tool or field). A server that does not implement it is unchanged and conformant.

- bs-003, answer script check (new; full rule in `docs/SPEC.md` under RAG generation): a server MAY compare the Unicode script of a generated answer with the script of the question, and on a clear mismatch MAY generate the answer once more. The check counts letters per script and MUST NOT guess a language. The dominant-script decision is normative: letters only (Unicode category `L`), at least 8 letters, the leading group holds at least 60% of them and at least twice all other letters together, otherwise no verdict; Han, Hiragana and Katakana are one group, added together before the rule runs. On an answer, a model-written `Sources:` footer, code, URLs, quoted passages and citation tags (by citation locator or by path shape) are removed first, in that order. No verdict on the question or the first answer means no retry. It applies only when the prompt in force states the answer-language rule, so an operator who fixed one answer language is never overruled.
- bs-003, answer script check: at most one more generation per request. The second prompt adds an instruction that speaks only about the answer's script and language. The second answer replaces the first only when its dominant script is the question's (a second answer with no dominant script does not pass); otherwise, and when the second call fails, the first answer stands. A kept first answer is generated, not `retrieval_only` (answer provenance, bs-007). The grounding rules for citations and the optional answer faithfulness check (bs-003, bs-007) apply to the published answer.
- No wire change. A server SHOULD log each mismatch and its outcome.
- Mirror: bs-003 0.4.0 carries a pointer; SPEC.md holds the rule.
- Motivation: dir2mcp #1083. In a 344-question benchmark run, `qwen2.5:7b-instruct` answered one English question about an English corpus in Chinese, with the answer-language rule, the trailing reminder (#892) and the script reminder (#957) all in the prompt.
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.83.0: a translated segment carries the spoken span of its source segment

A timing rule for translated transcripts (`MINOR` per the pre-1.0 policy: it changes stored spans of `chat`-engine translations; no new key, tool or field). A deployment without translation, or with the `whisper` engine, is unchanged. No derivation identity changes.

- §8.6.2 **Translated segment timing**: a `chat`-engine translated segment MUST carry the spoken span of the source segment it translates (same `start_ms`; `end_ms` = the latest per-word end of the source line when word timings exist, else the source segment's stored span). It MUST NOT take the next line's start as its end. Motivation: on RFE/RL order 2022600662 the silence after a source cue was handed to its translation, and broadcast re-segmentation (§8.6.3) spread the translated words across that silence, one word per cue, tens of seconds apart, in 41% of the Russian and 32% of the Ukrainian English tracks (2026-11-03). The source track, re-segmented from word timings, was clean.
- A translation produced under the rule records `span_rule: "source-spoken"` in `meta_json`. The rule does not join the derivation identity: the translated text is unchanged and no stored translation is re-translated on upgrade. A stored `chat` translation without the marker keeps its recorded spans until a later reconcile pass re-times it from the stored text and the source word timings (dir2mcp #1133); it is served as recorded until then.
- §8.6.9's rule that word timing never changes segment boundaries is scoped to the source transcript's own chunking; a translated segment's end is the one exception.
- Implementation: dir2mcp `fix/translated-segment-ends`.
- `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.82.0: a route-fallback transcript is provisional

One new optional config key and two new transcript fields (`MINOR` per the pre-1.0 policy). A deployment that never falls back (`on_route_error: fail`, the default, with no fallback record in its cache) is unchanged, and no derivation identity changes. The number follows `0.81.0`, which spec PR #129 (sampled media identity) holds.

- §8.2.4: a transcript with `route_fallback_from` (`item`) or a window with `coverage.languages[].fallback_from` (`window`) is a **fallback result**. It is provisional, not permanent. `media.stt.on_route_error` MUST NOT join the derivation identity.
- §8.2.4: under `on_route_error: fail` a cached fallback result is stale and MUST be re-derived on its route; a failure then fails the item (`TRANSCRIBE_FAILED`) or the window (§8.6.13), and the fallback text is retired from the index. A cached result with no fallback record stays valid, so a change of policy re-derives only fallback results.
- §8.2.4: under `default` a fallback result is due when its `route_fallback_at` is older than `media.stt.route_retry_after` (a duration, default `24h`, `0` every run, negative `CONFIG_INVALID`, env `DIR2MCP_MEDIA_STT_ROUTE_RETRY_AFTER`), or when it records no valid `route_fallback_at`. A due result is decoded once on its route. Success replaces the text; failure keeps the cached fallback text and resets `route_fallback_at`, with no second default decode. A change to the candidate (profile or model) already changes the derivation identity, and the interval MUST NOT delay it.
- §8.2.4: under `window` a retry decodes only the windows with a fallback record. Under `item` it reuses the recorded language and does not run the identifier again.
- §8.2.4: `route_fallback_at` (RFC 3339 UTC) is recorded on a transcript that holds a fallback result and is persisted and restored with the cached text. It is not part of the identity.
- §8.2.4: `route_fallback_by` (`<profile>|<model>` of the default profile that decoded the fallback text, one value per transcript) is recorded, persisted and restored the same way. When it differs from the current default profile, or is absent, the fallback result is stale on the next run under both policies, without regard to the interval: the route candidate decodes first, then `on_route_error` applies. It records the producer and is not part of the identity.
- §8.2.4: a retry logs one line per item. `dir2mcp doctor` `stt_routes` SHOULD count the fallback results and name the next due time. No new CLI flag: `route_retry_after: 0` for one run forces a retry.
- §8.6.7: a pointer bullet states that a cache hit on a fallback result is not final, and names the producer rule.
- §16.2: the template lists `media.stt.route_retry_after: 24h`.
- Mirrors: bs-011 0.15.0, td-001 0.10.0, td-003 0.8.0. They carry the key and pointers only; SPEC.md holds the rules.
- Motivation: dir2mcp #1122. A fallback transcript was cached under the same identity as a route decode, so it was served after the policy changed to `fail` and after the failed checkpoint worked again.

## 0.81.0: a media file can be identified by a sample, so a subtitled video is not read in full only to hash it

A new optional key with the old behavior as its default (`MINOR` per the pre-1.0 policy).

- §7.6: `ingest.media_identity: full | sampled` (default `full`). Under `sampled` an audio/video `content_hash` is SHA-256 over a domain tag, the size, and three 4 MiB slices (start, middle, end); a file of at most 12 MiB is hashed whole, identically to `full`. The rest of the file MUST NOT be read unless a representation needs the bytes (STT, direct media embedding). A sidecar removes only the transcription read: a media document whose transcript comes from a sidecar, and that no other representation reads, is never read in full. The digest input is normative: the tag and a `0x00` byte, the size in ASCII decimal and a `0x00` byte, then the three slices with no framing; the middle slice starts at `floor(size / 2) - 2 MiB`. Test vectors are given. The trade-off, a same-size edit outside the slices going unseen, is stated.
- §7.6: the two-phase derivation pass MUST NOT read a media document's bytes when it has nothing to derive (no model-derived transcript, or every target language present under a current derivation identity).
- §7.8: the `(size, mtime)` confirm step reads only the slices under `sampled`.
- §16.2: the template lists `ingest.media_identity: full`.
- Motivation: a pilot on a 145k-video archive read ~350 MB per video only to hash it while every transcript came from an existing sidecar; the first pass projected to ~18 days of NFS reads.

## 0.80.0: the evidence threshold calibrates itself from a null baseline

A new optional config key with the old behaviour as its floor. A deployment that does not set it keeps the old behaviour wherever the baseline sits below the fixed value (`MINOR` per the pre-1.0 policy). Numbered after 0.79.0 (dirstral-spec#126, item-scope identifier and route fallback), which is on main.

- §9.4.3: new block "Calibrated threshold from a null baseline (optional)". A server MAY derive the absolute threshold for a scale from the top signal of a fixed, shipped, versioned set of at least 16 probe questions against the corpus. The effective threshold is `max(fixed, statistic(baseline))`; the statistic MUST be a quantile that a few probes cannot move (the maximum is non-conformant); the baseline is per embedder and corpus and MUST be recomputed when the embed identity or the probe set changes; an unavailable baseline falls back to the fixed value and never refuses a request. Measured on the dir2mcp benchmark corpus with `nomic-embed-text`: the p90 rule refuses 1.5% of answerable, 0% of on-topic unanswerable and 26.6% of off-corpus questions; the fixed `0.05` refused none.
- §9.4.3: `rag.evidence_threshold` (§16.2): `auto` (default) selects the calibrated rule; a number in `(0,1]` pins the cosine threshold; any other value is `CONFIG_INVALID`.
- §9.4.3: a similarity threshold separates questions whose subject is absent from the corpus (AUC about 0.9) and cannot separate on-topic unanswered questions (AUC about 0.6). §9.4.4 is the control for that class.
- §9.4.4: verification is named as the refusal control for on-topic unanswered questions, with the reference implementation's measured cost (dir2mcp #1084): refusals of unanswerable questions 25% to 75%, correct answers 75% to 67.5%, false refusals 6.2% to 22.5%.
- §15.6: `dir2mcp_stats` MAY carry an optional additive top-level `evidence` object (`cosine_threshold`, `cosine_threshold_source: auto|config|floor`, `rerank_threshold`, and `null_baseline` with `probes`, `probe_set`, `p50`, `p90`, `max`, `chunks`, `embed_model`, `computed_at`). A server that calibrates MUST emit it. `stats.json` declares it.
- §16.2: the template lists `rag.evidence_threshold: auto`.
- Mirrors: bs-007 0.17.0, bs-011 0.13.0, df-007 0.9.0.
- Motivation: dir2mcp #1081. With local embedders every unrelated question scores far above a constant that fits cloud providers, so the guard of 0.47.x never fired.

## 0.79.0: the language identifier runs under item scope, and a failed route can fall back to the default profile

Two new optional controls and one new static check (`MINOR` per the pre-1.0 policy). A deployment that binds no identifier and sets no `on_route_error` keeps the old behavior, and its transcript derivation identity is byte-stable. The number follows `0.78.0`, which spec PR #125 (subtitle write-back) holds.

- §8.2.4: under `media.stt.language_scope: item`, a bound `media.stt.language_identifier` resolves the item's language BEFORE transcription from a probe of at most `language_probe_sec`, and the item is decoded by the first eligible `language_providers` candidate for that language, else by the default profile. No signal (empty, below the floor, or an error) leaves item behavior unchanged. The transcript records `language_identifier`, `language_scope: item`, `language_routes` and, when a language was resolved, `language`/`language_source: detected`/`language_confidence` and `route` (the profile that decoded). The identifier, probe length and candidate lists join the item identity only when an identifier is bound.
- §8.2.4: `media.stt.on_route_error: fail | default` (default `fail`). Under `default` a `language_providers` candidate that fails with a transport or provider error is replaced, once, by the default STT profile for the same window or item; the record names the failed candidate (`coverage.languages[].fallback_from` under `window`, `route_fallback_from` under `item`). A pin-routed corpus keeps the failed item. §8.2.2 lists `fallback_from` in the `coverage.languages` entry and its coalescing key.
- §8.2.4: a `language_providers` key whose primary subtag is not 2 to 8 ASCII letters is `CONFIG_INVALID`.
- §8.2.4: `dir2mcp doctor` reports the resolved STT route table as the `stt_routes` check: identifier, candidates per language with the model each binds and its eligibility, and the `on_route_error` policy; a language with no eligible candidate is a warning.
- §16.2: the template lists `media.stt.on_route_error: fail` and notes the item-scope identifier.
- Motivation: a 2026-10 speech benchmark on 100 FLEURS utterances per language found per-language fine-tuned checkpoints well ahead of the base model for some languages (Persian 13.3% against 20.7% WER, Kazakh 8.9% against 31.4%; Kyrgyz has no base-model token at all) and the base model best for others (Russian, Ukrainian, Romanian, Serbian). A checkpoint table per language needs the language of each recording before it is decoded, which `item` scope could not do without a pin (dir2mcp#1059, dir2mcp#1060).

## 0.78.0: subtitles are written beside the media as the corpus is indexed

A new optional surface, off by default (`MINOR` per the pre-1.0 policy). A deployment that does not enable it is unchanged. Spec-first, ahead of the dir2mcp implementation.

- §8.6.14 (new): **subtitle write-back**. With `media.subtitles.emit.enabled: true`, once a media document's transcript representations exist the pipeline writes the configured formats (`vtt | srt | ttml`, default `[vtt]`) beside the media, one VTT/SRT per transcript language in the §8.6.4 sidecar shape and one TTML per document (bilingual when the document has a translated transcript, else monolingual). The cues are identical to what §8.6.3/§8.6.10 export produces; a written VTT or TTML also carries the provenance marker below, which export does not, and SRT carries none. SMIL is never written.
- §8.6.14: a written file is an **owned output**, recorded in state (§5.6) and excluded from §8.6.4 sidecar discovery and the §7.6 sidecar fingerprint, so write-back never changes document identity, never re-ingests its own output, never bypasses the §8.6.6 gate and never blocks §8.6.7 re-derivation. Ownership is a property of the record, not of the feature flag. A file edited on disk stops being owned and becomes an authored sidecar; discovery decides by size and mtime (a stat), and a rewrite first verifies the on-disk hash so a same-size edit is never overwritten.
- §8.6.14: `policy: if_missing` (default) never overwrites a file the implementation did not write; `refresh` rewrites owned files whose render changed. A remote source (`s3`) requires an output `dir`; a non-empty `dir` must resolve outside the corpus root; ownership rows record the root they were written under and apply only under it.
- §8.6.14: written VTT and TTML carry a **provenance marker** (a comment holding the SHA-256 of the body). With no ownership record, discovery adopts a file whose marker is intact as the implementation's own output, so a lost or reset state database does not turn every written file into an authored transcript. An edited file fails the hash and is authored. SRT carries no marker.
- §14.4: `SUBTITLE_WRITE_FAILED`, a non-fatal per-document code for a failed write.
- §16.2: the template lists `media.subtitles.emit.{enabled, formats, languages, policy, dir}`.
- Motivation: an archive pipeline being retired wrote `.ru.vtt`/`.en.vtt`/`.ttml` beside each video and skipped videos whose files existed. Its replacement must put the same files on disk without an operator exporting 140k documents one at a time, and must not then treat its own output as human-authored truth, which would freeze the archive at the first model that transcribed it.

## 0.77.0: the per-document docling timeout defaults to one hour

A changed default (`MINOR` per the pre-1.0 policy). A deployment that sets `ingest.docling.timeout_sec` keeps its value. A deployment that does not set it now waits up to 3600 seconds, not 900, before it records a docling timeout for one document.

- §7.4.B: the default of `ingest.docling.timeout_sec` is `3600` (1 hour). It was `900` (15 minutes). The other rules of the key do not change.
- §16.2: the template lists `ingest.docling.timeout_sec: 3600`.
- Mirrors: td-004 0.7.0, bs-011 0.10.0.
- Motivation: the dir2mcp release gate of 2026-10-06 failed with the default `900`. One 2.6 MB PDF of about 195 pages needed about 1200 seconds with docling on CPU on a loaded 16-core host, and about 13 minutes on the same host when idle. With a limit of `3600` the gate passed. One hour gives room for large documents on a busy CPU host. A real hang still stops, and indexing continues with the next document.

## 0.74.0: the per-document docling timeout is configurable

A new optional key with the old value as its default. A deployment that does not set it keeps the old behavior (`MINOR` per the pre-1.0 policy).

- §7.4.B: one call of the local `docling` CLI on one document MUST have a time limit. `ingest.docling.timeout_sec` sets it in seconds (env `DIR2MCP_DOCLING_TIMEOUT_SEC`). The default is `900`, the fixed 15-minute limit from before. A value of `0` or less is `CONFIG_INVALID`.
- §7.4.B: a timeout records a non-fatal per-document error (§7.7). The error MUST name the document by its `rel_path` and the limit that applied.
- §16.2: the template lists `ingest.docling.timeout_sec: 900`.
- Motivation: docling on CPU took about 13 minutes for one 2.6 MB PDF with many tables. A slower or busier host goes past the fixed limit and records an error for a document that has no fault. The old error did not name the document or say which setting to raise.

## 0.73.0: two first-run defaults: the server's own configuration is not indexed, and `auto` search reaches code

Two changed defaults (`MINOR` per the pre-1.0 policy). An existing corpus loses at most its own config and dotenv files from the index on the next run, and `index=auto` returns code hits it did not return before for non-code-oriented queries on a mixed corpus.

- §7.2: the default `security.path_excludes` MUST list `**/.dir2mcp.yaml`, `**/.env` and `**/.env.local`, the configuration file and the two dotenv files the server reads (§16.1). `**/.env` was already listed; the other two are new in the §16.2 default.
- Motivation: a first run on a fresh folder indexed `.dir2mcp.yaml` and cited it as a source for an unrelated question. Either file can hold a provider key or a token, and content screening may not catch every format.
- An operator who wants one of them indexed removes it from the list (§7.1 list semantics).
- §9.1 `index=auto`: a query that is not code-oriented now searches **both** axes and fuses them when the corpus holds text and code chunks (text only for a text-only corpus, code only for a code-only corpus); a code-oriented query still narrows to `code`. Before, `auto` defaulted to `text`, so a plain-English question about a repository never reached its code: measured on a 15-file repository, the question "how is the SSO signature verified, and what makes a link single-use?" was answered from the README alone and wrongly, and with both axes from the source file and its tests, correctly. `index_used` reports `both`.

## 0.72.0: language identifier and candidate routes (optional)

New **optional**, off-by-default STT controls; additive, so every existing deployment is unchanged (`MINOR` per the pre-1.0 policy).

- §8.2.3 **Language identifier**: `media.stt.language_identifier` names an STT-capable profile used only for the language it reports. Precedence: configured, declared, identifier, the decoder's own report, text detection. A report below the floor, empty or failed is no signal and never fails the item. `media.stt.language_probe_sec` (default 30) bounds the audio sent.
- **Candidate routes**: a `language_providers` value may be an ordered list. Under `window`, a refused window falls through to the next candidate; `route` records the one whose text was kept; the window is refused only when every candidate refused it. A single name keeps its meaning.
- **Validation records**: a profile may declare `stt_validation` records (`{language, method, sample, score, date}`, informational apart from `language`). `media.stt.require_validation: true` makes a candidate eligible only with a record for the language.
- `language_identifier` is recorded on the transcript `meta_json`. The identifier, its effective probe length, the candidate lists and, under `require_validation`, the resolved eligibility join the transcript derivation identity (§8.6.7).
- Motivation: the RFE validation corpus (2026-09-22) showed a Whisper-class decoder reporting Kyrgyz recordings as Macedonian or Turkmen at confidence 1.0, so §8.2.2 routing on the decoder's own report cannot reach a Kyrgyz route; and dir2mcp #566 measured one public Kyrgyz fine-tune collapsing on in-domain audio. Implementation: dir2mcp #1031 (WBSO P3 milestone).
- No new tool, tool-schema field, capability cell or error code. `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged; no model is trained or shipped.

## 0.71.0: per-window language identification and routing (optional)

New **optional**, off-by-default STT behaviour; additive, so every existing deployment is unchanged (`MINOR` per the pre-1.0 policy).

- §8.2.2 **Per-window language identification and routing**: `media.stt.language_scope: item | window` (default `item`, today's behaviour). Under `window`, §8.8 resolution, `language_providers` routing and the §8.2.1 honest-coverage floor are evaluated per decode window (§8.6.13), so a recording that changes language inside itself is decoded per passage instead of under one language for its whole length. A low-confidence window inherits the preceding window's language (`language_source: inherited`), which is the anti-flapping rule; no look-ahead.
- `on_uncovered_language` per window: `warn` decodes and records `covered: false` for the range; `skip` refuses the window, which counts as not decoded for §8.6.13, so `min_coverage` and `on_partial_transcript` decide the item.
- Recording: `coverage.languages[]` (`{start_ms, end_ms, language, language_source, language_confidence?, route, covered}`, coalesced on all four of language, source, route and covered; REQUIRED under `window`) and `coverage.refused[]` (`{start_ms, end_ms, reason}`, `language_uncovered | quality_gate`; present when a window was refused) on the transcript `meta_json`. The representation `language` is the largest covered language by duration with its §8.8 source, never `inherited`; a window with no resolvable language (nothing detected and nothing to inherit) is decoded by the default profile and recorded without a tag, and its spans record `language: "und"` when the representation has a language, so they are never read as being in it; a segment span in another language records `language` in its `extra_json`. All windows refused with mixed reasons is `status=skipped`, `language_uncovered`; all `quality_gate` is `TRANSCRIBE_FAILED`.
- §8.6.1 chunk windows gain a fourth close rule: a language change. A chunk has one language; §9.5 MAY match on it.
- §8.6.6 quality checks MAY run per window; a failing window is a refused range and the document fails only when every window fails.
- `language_scope` and `language_providers` join the transcript derivation identity (§8.6.7).
- Motivation: dir2mcp #566 measured 27% real coverage on a Kyrgyz recording under a single route, and #964 showed answer language following the wrong passage. Implementation: dir2mcp #1029, #1030 (WBSO P3 milestone).
- No new tool, tool-schema field, or error code. `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged; no model is trained or shipped.

## 0.70.0 — answer provenance (optional)

New **optional** output fields on the three answer surfaces; additive, so every existing client is unaffected (`MINOR` per the pre-1.0 policy).

- §9.4.5 **Answer provenance**: a server that publishes retrieved material in `answer` in place of a generated answer MUST mark it, when it advertises a schema declaring the field. The fallback itself stays legal and its `citations[]` stay populated (the published text IS the cited material), `evidence` MUST NOT be downgraded for it (the retrieval succeeded), and `faithfulness` MUST be `unchecked` or absent (nothing was generated to verify).
- `answer_source` (`generated | retrieval_only`) and `answer_source_reason` (`generator_not_configured | generator_unavailable | generator_error`) added to `ask.json`, `ask_audio.json` and `transcribe_and_ask.json`. The reason vocabulary carves at the line an operator acts on: change the configuration, fix the provider, or investigate the model.
- Absent `answer_source` means generated. The field is absent in `search_only` and wherever `rag.generate_answer: false` makes a request be served as search-only, because no answer is produced. An answer WITHHELD under §9.4.4 is `generated`: generation ran.
- Motivated by a real three-day silent outage (dirstral-spec#117). Retrieval was healthy, every field was correct, and the only detector was an operator script matching the fallback's own prose. `dirstral-conformance` SHOULD add a suite asserting the marking.
- No new tool and no new error code: a retrieval-only answer is a normal result, not an error (§14).

## 0.69.0: the published schemas disagreed with the rules they follow

Two independent drifts, both between a published artifact and the contract it
is supposed to obey.

**The input/output wrapper (#75).** `spec/tools/schemas.md` states that each
per-tool document has two top-level sections, `input` and `output`, and that a
generic validator loads those explicitly. `annotate.json`, `list_files.json`
and `stats.json` shipped a legacy shape instead: the root object was the input
schema and the output sat under `definitions.output`. A consumer following the
documented rule could not load them at all, and one that special-cased the
legacy layout was no longer generic. All three now use the wrapper. No `$ref`
pointed at the moved `definitions.output`, in these files or anywhere else in
the repo, so nothing resolves differently.

**`dir2mcp_list_files` fields (#76).** Two fields existed in the reference
implementation and not in the canonical text:

- `include_hidden` was in `list_files.json` and the server's advertised input
  schema, and appeared **nowhere** in `docs/SPEC.md`. A client generated from
  the canonical prose did not know it existed.
- The server emits an optional `files[].title`, while both `list_files.json`
  and §15.5 declared `additionalProperties: false` without it. A strict client
  validating real output **rejected every listed document that had a title**.
  That is a live interoperability break, not a documentation gap.

Both are now declared in both documents. `title` is optional and absent from
`required`, matching the server, which omits the key entirely when the title is
empty.

A new `schema-index` guard asserts the wrapper rule, so #75 cannot recur. It
fails closed: an unparseable schema and a file with no per-tool schema at all
both exit non-zero rather than passing on an empty set.

**The wrapper migration is a breaking change for consumers**, and this entry
says so rather than filing it under additions. Both legacy lookup paths are
gone: code that read the root of `annotate.json`, `list_files.json` or
`stats.json` as the input schema, or read their `definitions.output`, must move
to `.input` and `.output`. Nothing inside the schemas changed meaning, but the
path to them did.

`MINOR` is still the correct bump, per the pre-1.0 policy stated at the top of
this file: while the spec is `0.x` the `MAJOR` component stays `0`, and **both**
breaking wire/schema changes **and** new optional fields bump the `MINOR`. A
`MAJOR` bump is not available before `1.0.0`.

The `list_files` half is additive by comparison: `include_hidden` and `title`
are new optional surface in the canonical text, and no conforming server changes
behaviour, since both already described what the reference implementation
does.

## 0.68.0: two shipped tools were still marked planned

`docs/SPEC.md` §15.11 `dir2mcp_open_media_clip` and §15.12 `dir2mcp_related`
both carried `> **Status: Planned.**` and closed by saying each "lands in a
follow-up dir2mcp code PR". Both had already landed. The reference
implementation registers and serves them, with an input schema, an output
schema and a handler (`internal/mcp/tools.go:60,67,137,186`), and
`internal/mcp/server.go` cites §15.11 by section number for its `max_bytes`
limits.

So a client author reading the spec built less than a conforming server
offers, while a client reading `tools/list` received both tools. The index in
`spec/tools/schemas.md` was correct to say `planned`: it mirrors the status the
spec states, and could not overrule it.

- Both `Status: Planned` blockquotes are removed. A shipped tool carries no
  status line in this document; the nine that remain are genuinely planned.
- Both "lands in a follow-up dir2mcp code PR" tails now say the tool ships.
- The two `spec/tools/schemas.md` status cells become `stable` and
  `stable (optional extension)`.

MINOR, not PATCH: under the pre-1.0 policy new optional tools bump the MINOR,
and this is the change that declares them offered rather than planned. No
tool's contract, schema or behaviour changes.

## 0.67.3: the spec document stated a version twenty minors stale

`docs/SPEC.md` declared **Spec version:** `0.47.1` while this file, which the
paragraph below names as the single source, said `0.67.2`. The header had not
moved since roughly `0.47.1`, so the authoritative document misstated its own
version across everything merged from `0.48.0` onward, including the cleaning
family, cue segmentation, the translate engine, the name-hint conventions and
the `0.67.2` html routing rule.

This is the defect `0.67.2` addressed, one file up: an artifact disagreeing
with the contract it indexes. It was not caught there because `0.67.2` looked
at the tool index and `td-004`, not at the front matter of `SPEC.md`.

- `docs/SPEC.md` now states `0.67.3` and names `spec/versioning.md` as the
  source inline, so a reader who finds the two disagreeing knows which wins.
- A new `version-header` CI job asserts the two literals are equal. The drift
  was possible because nothing compared them; now a bump that updates only one
  file fails the build.

Neither change alters a rule, so this is a PATCH.

## 0.67.2: three artifacts that disagreed with the contract they index

Three clarifications, no contract change: PATCH under the pre-1.0 policy. No new
tool, schema field, error code or config key. Each one is a place where a
pointer, a machine-readable description or a migrated copy fell behind the
canonical text it was supposed to track.

- **The tool schema index omitted a shipped tool (#74).**
  `spec/tools/schemas.md` calls itself the canonical index, but it listed ten
  tools while `spec/tools/schemas/` holds eleven tool schemas.
  `dir2mcp_related` (§15.12) was missing from both tables even though
  `schemas/related.json` is present, df-007 indexes it, and the reference
  implementation serves it. A generator or a conformance suite that discovered
  the surface from the index saw ten tools; a filesystem glob saw eleven, so
  discovery depended on which one you read. Both tables now carry the tool and
  its schema file. The index also states the rule it was silently breaking:
  every file in `spec/tools/schemas/` except the shared `common.json` appears
  exactly once, and every linked file exists. CI enforces both directions, so
  the next schema cannot ship unindexed. The file header moved from `0.17.0`,
  which was 50 minor versions stale.
- **`stats.json` documented a document status that does not exist (#77).** The
  `skip_reasons` description said `doc_counts` "groups status='ready' docs".
  There is no `ready` document status (the enum is `ok | skipped | pending |
  error`), and a count restricted to successfully indexed documents could not
  overstate coverage, so the sentence contradicted the rationale it was
  giving. §15.2 and the bs-007 0.3.0 changelog already carried the correction;
  the machine-readable copy did not, so generated documentation and
  schema-reading clients received the false semantics that `skip_reasons`
  exists to prevent. The corrected wording is now in the schema: `doc_counts`
  groups **all** non-deleted documents by `doc_type` regardless of status, and
  a client MUST NOT read it as an indexed-document count. CI enforces the
  parity two ways: a named regression guard for the literal `status='ready'`
  string, and a general assertion that every document status a schema
  description names is a member of the canonical enum. The enum is read out of
  `list_files.json` rather than hardcoded, so the check cannot drift from the
  declaration it enforces, and an invented `status='done'` fails the same way
  `status='ready'` does. A third guard closes the loop on the drift itself:
  the doc_counts explanation lives in two places, the canonical §15.2 schema
  block and `stats.json`, and CI now extracts both and asserts the
  load-bearing claims are present on each side and the retracted claim on
  neither. It does not demand byte equality. The two copies are deliberately
  worded for different readers, so a byte diff would fail on wording rather
  than on meaning.
- **td-004 deferred a default to a closed issue (#78).** §A still said the
  default html routing was deferred to dir2mcp #556, and that an
  implementation MAY keep routing html to `raw_text` "until #556 lands". #556
  closed in July. §B.1 of the same document already ranks the markup row
  docling (T1), pandoc (T2), `raw_text` (T4) and never bypasses a
  higher-fidelity active engine, so the two sections gave opposite conformance
  answers for the same `extractor: auto` configuration: an implementer
  following §A could emit lower-fidelity representations and believe it
  conformed. §A now states the fidelity order and defers the rule to §B.1. The
  two §A bullets had a second copy of the same drift: each named only "the
  docling family" as the structured HTML path, wording that predates the 0.4.0
  pandoc binding. Read literally they sent html to `raw_text` whenever docling
  was absent, even with an active pandoc that reads html. Both bullets now key
  on an **active** §B.1 engine that reads HTML. The first bullet also moves
  from **SHOULD** to **MUST**. §B.1 already states that a higher-fidelity
  active engine is never bypassed, so a SHOULD in §A read as a licence §B.1
  does not grant. The conformance set does not change, because §B.1 already
  forbade that bypass at the current spec version; only §A's wording did not
  say so. That is why this stays a PATCH. The descriptive `MAY` in the
  **Markup boundary (html)** sentence went with it: a blanket "html MAY be
  handled here as flat `raw_text`" granted the permission the bullets below
  forbid, one paragraph higher up. Both §A passages were swept for other RFC
  2119 keywords used descriptively. None remain. The §A scope note also
  deferred the cross-format matrix to dir2mcp #395 as separate future work;
  #395 is closed and that matrix is §B.1 of this document, so the note points
  there. td-004 0.5.0 -> 0.5.1.

Deliberately **not** closed here:

- SPEC.md §15.12 still carries `Status: Planned` for `dir2mcp_related` and says
  it "lands in a follow-up dir2mcp code PR", but `internal/mcp/tools.go`
  registers and serves the tool. `schemas.md` therefore records the status the
  spec itself still states, `planned (optional extension)`, rather than promote
  a tool by editing an index. The same doubt applies to
  `dir2mcp_open_media_clip`, which the index has always called `planned` while
  the implementation serves it. Promoting either is a status decision for a
  maintainer, not an index fix, and it needs its own issue.
- The §B.1 "dir2mcp #394/#556" reference in the best-available paragraph stays.
  It names the defects the selection rule fixes. That is history, not a pending
  condition.
- The #77 parity checks are claim-level, not sentence-level. CI verifies the
  document-status vocabulary against the canonical enum, and verifies the named
  `doc_counts` claims on both copies of the `skip_reasons` description. It does
  not diff the two descriptions sentence by sentence, because they are worded
  for different readers on purpose and such a diff would fail on wording rather
  than on meaning. The §8.6 transcription `ready` state is a different field
  and is out of scope by design; a schema that ever needs to name it will have
  to phrase it distinctly or take an explicit exclusion.

## 0.67.1: the reference implementation carries a second name-hint convention

A clarification, not a contract change: PATCH under the pre-1.0 policy. §8.6.2
already scoped proper-noun spelling hints to a "(source language, target
language) pair for which the implementation carries a transliteration
convention", and already required none for any other pair. What changed is the
list: dir2mcp added Ukrainian to English (the Ukrainian national system,
Cabinet of Ministers resolution 55 of 2010, recommended for international use
by resolution X/9 of the Tenth United Nations Conference on the Standardization
of Geographical Names in 2012, and adopted by BGN/PCGN in its 2019 Agreement)
beside Russian to English (BGN/PCGN). The prose named only the first and would
have read as a limit rather than an example.

- §8.6.2: name both pairs; state that the two systems disagree on the same
  letters (Гриценко is "Gritsenko" under one and "Hrytsenko" under the other),
  so resolving a source to the wrong pair is a confidently wrong pin rather
  than a near miss; state that a convention also governs which oblique forms
  may be restored, since that is language-specific grammar; and require the
  convention to join the translated transcript's derivation identity.
- §8.6.7: state the matching provenance rule. A translated transcript that
  carried hints records the convention that produced them, because two
  conventions render the same source text differently and a gate that ignored
  the convention would serve a translation across a source-language change. The
  recorded value MUST be stable per convention.
- §16.2 template: the comment on `media.translate.name_hints` names both pairs.
- td-003 0.5.0 -> 0.5.1.

No new tool, schema field, error code or config key.

## 0.67.0: ratify the cleaning family, cue segmentation and the translate engine

Seven config keys that dir2mcp `main` has shipped for weeks had no line in
§16.2 and no normative text: `media.translate.engine`,
`media.subtitles.segmentation`, and the export-time cleaning members
`glossary`, `drop_urls`, `drop_phrases`, `scrub_phrases`, `collapse_repeats`.
The 0.66.0 entry recorded the gap; this entry closes it. Resolved impl to spec
under the "spec ratifies shipped behaviour" rule: the text states what the
reference implementation does and draws the lines it must keep holding. No new
tool, schema field or error code (`CONFIG_INVALID` is reused). MINOR bump under
the pre-1.0 policy.

- §8.6.2 **`media.translate.engine`**: `chat` (default) or `whisper`; `whisper`
  requires a `kind: whisper` STT profile and English-only targets, otherwise
  `CONFIG_INVALID`; the prompt-side keys (`glossary`, `name_hints`) are
  chat-only.
- §8.6.3 **`media.subtitles.segmentation`**: `chunk` (default) or `broadcast`
  (re-segment from word timings, at most 6 s and 2x42 characters, reading-speed
  aware, falls back to `chunk` without timings); VTT/SRT only; never ingest,
  never TTML, whose cue region is the bilingual alignment unit (§8.6.10).
- §8.6.3 **export-time cleaning family**: `glossary` (regex `pattern=>replacement`
  rewrite, never drops, export-only), `drop_urls`, `drop_phrases`,
  `scrub_phrases`, `collapse_repeats`, plus `expect_script` from 0.66.0. Pass
  order is normative (`drop_urls`, `expect_script`, `drop_phrases`,
  `scrub_phrases`, `collapse_repeats`, `glossary`). An implementation that also
  cleans the indexed transcript MUST apply the same drop, script, scrub and
  collapse rules at both points and MUST NOT rewrite indexed text with
  `glossary`. No built-in list; no language or broadcaster assumed.
- §16.2 template: the seven lines.
- td-003 0.4.0 -> 0.5.0.

## 0.66.0: two optional media keys, both off by default

Two new optional config keys, one paragraph each in §8.6.2 and §8.6.3 and two
lines in the §16.2 template. No new tool, tool-schema field, or error code
(the one new validation case reuses `CONFIG_INVALID`). MINOR bump under the
pre-1.0 policy. Spec-first, ahead of the dir2mcp ports of #904 and #985 from
the retired `integration/rfe-batch` branch to `main`.

Both features were built and measured on a broadcast archive and shipped on a
side branch without a spec entry. This entry ratifies the general form and
draws the line the implementation must hold.

- §8.6.2 **`media.translate.name_hints`** (default `false`): with the chat
  translate engine, the implementation derives `<source name> -> <target
  spelling>` pairs from a deterministic transliteration convention and
  prepends them to the translate prompt. Scope is a (source language, target
  language) pair the implementation carries a convention for; the reference
  implementation carries Russian to English (BGN/PCGN). An unknown source
  matches no pair. A name the implementation cannot normalise with confidence
  MUST yield no hint: a wrong hint overrides the model, an absent one does not.
  Guidance only; MUST NOT rewrite output; MUST be deterministic per line.
- §8.6.3 **export-time cue cleaning** is now a named family under
  `media.subtitles.*`, every filter off by default. New member
  **`expect_script`** (default `""`): a cue with at least one letter and none of
  the declared Unicode script is dropped; a digit or one matching letter keeps
  the cue; an unknown script name is `CONFIG_INVALID` with the accepted names
  listed. Script-level, not language-level; no phrase list ships. An
  implementation that also cleans the indexed transcript MUST use the same rules
  at both points.
- §16.2 template: `media.translate.name_hints: false`,
  `media.subtitles.expect_script: ""`.
- Known gap, not closed here: the §16.2 template still lacks the other members
  of the cleaning family that dir2mcp `main` already ships
  (`media.subtitles.glossary`, `drop_phrases`, `scrub_phrases`,
  `collapse_repeats`, `drop_urls`, `segmentation`) and `media.translate.engine`.
  §8.6.2 already references two of them. A separate entry should ratify them.

## 0.65.0: the coverage report says how much of the corpus was never heard

Two new paragraphs in §7.7, extending the honest-coverage report that section
already makes normative. No new field, no new config key, no wire change: it
reports a record §8.6.13 already requires. MINOR bump under the pre-1.0 policy.
Spec-first, ahead of dir2mcp #972.

0.63.0 made a partial transcript record its own coverage, per representation.
That closed the per-document silence and left the aggregate one. An operator
learns that a corpus holds partial transcripts by reading one representation's
`meta_json` at a time, or by catching a per-document warning in a log that
scrolls away. §7.7's report is the place that question belongs, and it answers
only the extraction half.

The default is what makes this a gap rather than a nicety.
`media.stt.on_partial_transcript` defaults to `warn`, so a partial transcript is
**persisted and indexed** and its document stays `status=ok`. The `skip` path
aggregates already, through `skip_reasons`. The default path aggregates nowhere.
A corpus can therefore be 100% indexed, report no skips and no errors, and still
be missing hours of speech.

- §7.7: startup diagnostics and `doctor` MUST report the number of transcripts
  whose recorded coverage does not state completeness, the summed
  `coverage.decoded_ms` against the summed `coverage.duration_ms` (qualified: a
  transcript `meta_json` carries its own top-level `duration_ms`, the media's
  length), and a remediation.
- The remediation MUST name the STT **provider and model** recorded on the
  transcript, and MUST NOT claim to name the endpoint: one provider may be
  routed to several endpoints and the record does not hold which one served a
  window.
- The remediation MUST name an action that actually re-decodes, and "re-index"
  is not one. §8.6.13 keys the transcript cache on the media bytes and the STT
  derivation identity and restores the coverage on a hit, so a repaired endpoint
  changes neither key component and an ordinary re-index returns the same partial
  transcript. An implementation with no cache-bypassing re-decode MUST say that
  the transcripts cannot be repaired without clearing their cache entries, rather
  than name a re-index that will not repair them.
- A `duration_ms` of 0 (the §8.6.13 duration probe failed) counts toward the
  file total and is excluded from the length total, and the number excluded MUST
  be reported. An unknown length summed as zero reports a shortfall of nothing,
  which is the silence this change removes.
- "Partial" is defined on the coverage record and NOT on document status,
  because the default path leaves status `ok`. It is also the MEASURED question
  wherever it can be asked: with a known `duration_ms`, completeness is
  `decoded_ms` reaching that length, and only an unknown duration falls back to
  the window counts. Every window can come back while the decoded time still
  falls short, and that gap is invisible to the counts. A complete multi-window record, a
  single-request decode that records nothing, and a pre-coverage cache entry are
  all NOT partial: §5.2 absence is no assertion, in either direction.
- A record with no partial transcript MUST be reported positively. An omitted
  line and a clean corpus read identically to the operator.
- §7.7's existing rule that a coverage gap MUST never be reported as an indexed
  document is scoped, in text, to a document left with no searchable
  representation. A partial transcript IS indexed on purpose under `warn`; what
  must never be silent is the shortfall.

**No behavior changes for an existing corpus.** Nothing is recorded that was not
recorded at 0.63.0, no default moves, and an implementation that has not yet
built the aggregate reports the same extraction verdict it reports today.

## 0.64.0: a config references a shipped prompt rule instead of copying it

One new config subsection, §16.1.2, and one new substitution namespace inside
one existing key. MINOR bump under the pre-1.0 policy. Spec-first, ahead of
dir2mcp #965.

**One config that was valid becomes invalid, and this says so rather than
claiming otherwise.** Closing the `${rag.*}` namespace means a prompt that
today writes a literal `${rag.anything_else}` is passed through as prompt text
and will be `CONFIG_INVALID` at load. Nothing else changes: a prompt with no
`${rag.*}` in it keeps its exact current meaning, and `${...}` outside the
namespace is untouched. The pre-1.0 policy above puts a breaking change of this
size in a MINOR bump; the alternative, leaving an unknown reference as literal
text, reproduces the silent loss this section exists to remove and was rejected
for that reason.

The state this fixes: `rag.system_prompt` replaces the shipped domain rules, and
two of those rules are matched by the server rather than read by a human. The
answer-language rule gates the reminder the server restates after the context.
The citation rule states the bracketed tag a client parses back into a link or a
playable moment. An operator who wants either behavior under a custom prompt has
had to reproduce our wording, so the match is against text we change. dir2mcp
#963 added one clause to the answer-language rule; on the four deployments
measured right after that commit, three had reproduced the previous wording
precisely, and all three stopped matching. Nothing warned at any layer: config
load passed, the daemon started, ask answered, and only the answer quality
changed.

- §16.1.2: `rag.system_prompt` MAY write `${rag.answer_language_rule}` or
  `${rag.citation_rule}` in place of the rule text. A server MUST expand them
  before the prompt reaches a model, and MUST NOT write an expansion back to the
  config or the snapshot, so the file keeps the reference and the next release's
  wording arrives with no edit.
- An unknown name in the `${rag.*}` namespace is `CONFIG_INVALID` at load. The
  namespace is closed because a near miss left as literal text reproduces the
  exact silent loss this section removes. `${...}` outside the namespace stays
  prompt text, so the secret reference of §16.1.1 and any other `${...}` an
  operator writes are untouched.
- A prompt that reproduces PART of a shipped rule SHOULD warn at load, naming
  the rule, the behavior that no longer applies, and the reference to use. It
  MUST NOT change what the prompt does. The detection may match on a fragment
  precisely because it decides nothing: gating the reminder itself on a fragment
  would risk contradicting an operator who fixed a different answer language,
  and that error is one the operator cannot see.
- A server that GENERATES config (a setup wizard, an `init` command) SHOULD
  write the reference. A generator that writes a copy is a generator of stale
  configs.

**No behavior changes for an existing config.** A prompt that holds no `${rag.`
text is read exactly as before. The new warning is additive and advisory, and
the new error can only fire on syntax that had no meaning before this version.

## 0.63.0: a transcript that decoded one window of eight says so

One new subsection (§8.6.13), one new `meta_json` object, two new config keys and
one new `skip_reasons` value. MINOR bump under the pre-1.0 policy. Spec-first,
ahead of dir2mcp #961. It changes no default: the floor ships off.

The state this fixes, measured 2026-09-11 on a multilingual validation corpus: a
73-minute recording was scheduled as eight decode windows. Seven failed. The
daemon logged `1/8 windows decoded` and then indexed the merged result as a
transcript. The document status was `ok`, the representation recorded no
coverage, and `search` and `ask` returned its chunks with nothing to say that 88%
of the audio was never transcribed. An editor searching that corpus gets "not
found" for everything after minute ten and cannot tell it from "not said". The
honest-coverage report (§7.7) exists to forbid exactly that silence for a format
no engine reads; nothing extended it to audio no window decoded.

- §8.6.13 (new) / §5.2 / td-003 / df-003: a transcript merged from **two or more**
  decode windows MUST record a `coverage` object on its `meta_json`:
  `windows_attempted`, `windows_decoded`, `decoded_ms`, `duration_ms`, and the
  decoded `ranges` in absolute time, coalesced and ascending. A full decode
  records it too, so `windows_decoded == windows_attempted` is a positive
  statement of completeness and absence keeps its §5.2 meaning of "no assertion".
  A single-request decode and a sidecar record nothing and are unchanged.
- `media.stt.min_coverage` (default **0.0**) and `media.stt.on_partial_transcript`
  (`warn|skip`, default **warn**), §8.6.13 / bs-011: below the fraction, `warn`
  indexes the partial transcript and says so, `skip` drops it. The pair mirrors
  the §8.2.1 language floor exactly (a declaration key and an action key), so an
  operator learns one shape, not two.
- §15.6 / `stats.json` / df-007: the `skip_reasons` enum gains
  `transcript_partial`, the reason a `skip` records. Additive and
  closed-per-minor as before.
- §8.6.13 requires the coverage to **survive the transcript cache**, written
  before the text it describes. Without that rule the next run reads the cached
  text, records no coverage, and re-indexes the same partial transcript as a
  complete one. A cache entry written before coverage existed has none to restore,
  so it asserts nothing and the floor does not apply to it: an unknown fraction is
  not evidence of a low one, exactly as §8.2.1 treats undeclared language coverage.
- §8.6.13 also requires a refusal to **retire what an earlier run indexed** from
  the refused transcript. The floor is evaluated every run, and the likely adoption
  path is "index with it off, discover the gap, turn it on". Recording
  `status=skipped` over live chunks would give a document that reports itself not
  indexed and still answers from audio it never heard.
- bs-011 also gains the `media.stt` block itself. It was missing, so
  `language_providers`, `on_uncovered_language` and `tracks` are synced from
  SPEC.md §16.2 here for the first time.

**No default change, and that is a choice.** `min_coverage: 0.0` leaves the floor
off, so the only behavior delta is a recorded fact. A non-zero default was
rejected: a partial transcript is genuinely useful to some operators, and the
defect reported was never "the partial transcript exists" but "the index does not
say it is partial". Recording is therefore mandatory and refusing is opt-in. The
`warn` action carries the same fail-open reasoning §8.2.1 uses.

## 0.62.0: a transcript chunk is a turn, not a breath group

One new rule in §8.6.1 and two new config keys. MINOR bump under the pre-1.0
policy. Spec-first, ahead of dir2mcp #955. This one changes a default, and says
so in the spec text rather than only here.

The state this fixes: §8.6.1 has always made the transcript chunk equal to the
provider segment, and a whisper-class provider emits one segment per breath
group. Measured on a three-hour spoken recording, that gave 1,271 chunks of
about eight seconds each. Retrieval over speech then fails in the way the unit
predicts: the most quoted line in the recording was cut between two chunks, so
the answer quoted half of it and cited the half; a two-minute continuous speech
came back as fragments, because ten retrieved chunks covered eighty seconds of
a three-hour recording. Raising `k` and the context budget did not repair it,
because the context stayed a bag of eight-second snippets.

- `media.transcript_chunk_sec` (default **40**) and
  `media.transcript_chunk_gap_sec` (default **6**), §8.6.1 / bs-011: consecutive
  transcript segments merge into a chunk window, which closes on the duration
  rule, on a silence longer than the gap, or at a speaker change. The merged
  window is what retrieval scores and what a `time`-span citation names. `0`
  restores one chunk per segment. "Transcript segment" covers both an STT breath
  group and a sidecar's authored cue (§8.6.4), which merge under the same rules.
- §8.6.3: subtitle export does **not** inherit the window. A merged chunk records
  the boundaries of the segments it merged, and export cuts the text back into
  exactly those segments, so the exported subtitles are byte-identical to a
  corpus indexed without the window. That is what lets an authored sidecar cue
  survive a round trip instead of being re-cut at forty seconds. A chunk with no
  record, or a record that does not describe its text, is exported whole.
- §8.6.9 is unweakened: word timing still adds no chunks and changes no text. A
  merged window's `words` array is its members' arrays concatenated.

**Default change, stated plainly.** An implementation that shipped one chunk per
segment produces different `time`-span citation boundaries for already-indexed
media after its next re-index. The speech, its text and its timing do not
change; only the boundary positions do. `transcript_chunk_sec: 0` pins the old
behavior. The pre-1.0 policy puts a behavior change of this kind in a MINOR
bump, and the alternative (default `0`) was rejected: it leaves the shipped
default measurably wrong for every spoken corpus and asks each operator to
discover the knob.

## 0.61.0: late chunking can run: the `tei` kind and the inputs the pooling step needs

One new provider kind, one new companion table, two new chunk columns and one
new normative section. MINOR bump under the pre-1.0 policy (new optional
surface; nothing existing changes shape). Spec-first, ahead of dir2mcp #565.

The state this fixes: `ingest.late_chunking` has been a config key since 0.3.0
of bs-011 and an embed-identity component since td-001 0.5.0, but no provider
could serve it and no spec text said how it runs. The reference implementation
therefore held a complete, tested pooling library with no production caller
(dir2mcp #446), and the config key was inert. dir2mcp #565 refuses to wire it
half-way, because partial wiring is exactly the vector-space mixing §8.1.4
forbids, so the missing normative pieces land here first:

- `tei` (§8.1.1, §8.1.2; td-001): a self-hosted Hugging Face Text Embeddings
  Inference server on its native surface (`/embed`, `/embed_all`, `/tokenize`,
  `/info`). It is the first kind that returns one vector per token with token
  offsets, which is the input late chunking pools. Embed only, credential-optional,
  no shipped default endpoint.
- §8.1.9 Late chunking (new; td-001 §8.1.9): the runtime contract. Token-embedding
  capability with fallback and honest logging; the persisted document text and
  rune spans the pooling step reads; mean pooling with L2 normalization; the
  one-vector-space requirement (a `tei` model must use `mean` pooling, read from
  `/info`); deterministic windowing for long documents; transient failures stay
  `pending` and never degrade to chunk-then-embed; pre-feature rows are an error
  with a `dir2mcp reindex` remediation, not a silent unpooled vector; mutual
  exclusion with contextual retrieval; under distributed workers, one job per
  document representation (below).
- `representation_texts` (§5.2; df-003) and `chunks.rune_start` /
  `chunks.rune_end` (§5.3; df-003): additive, in-place, no re-embed.

The embed identity tuple (§6.4, §8.1.4) does not change: `late_chunking` was
already its 8th component.

- Review round 2. The TEI wire contract is pinned in td-001 (verified against
  the published OpenAPI 1.9.3: `/info` `model_type` is one of classifier |
  embedding | reranker and the embedding variant carries `pooling`; floor TEI
  1.9), and SPEC 8.1.9 points at it rather than restating it. Under 8.7,
  late-chunking jobs are per document representation, not per chunk: one worker
  token-embeds a document once and pools all its chunks, so the no-partial-set
  guarantee holds across the pool and a document is not re-embedded per chunk;
  per-chunk jobs for a late-chunked representation are failed.
- Review round 3. The pooling unit is one text representation (its own document
  text and rune coordinates), never the file. No mixed modes: windowing is
  required, and a non-transient token-embedding failure of one document is a
  recorded terminal failure of its chunks (7.7, 15.6 failed_chunks), not a
  per-document chunk-then-embed fallback; the only fallback is the corpus-wide
  capability fallback of 8.1.4.

## 0.60.1: the coverage report must count the documents it exists to name

Clarification of §7.7 (bs-002), so a PATCH bump. No field, tool, or error code
changes; no schema touched.

The measured failure (dir2mcp #395): 0.32.0 made a lenient unsupported-format
outcome a durable `status=skipped` and strict mode records `status=error`, both
so the gap survives the run that found it. The reference implementation's
`doctor` coverage check counted extractable documents at `status=ok` only. The
moment the gap was recorded honestly it left that set, and `doctor` reported the
coverage check healthy with an `.odt` durably skipped and a `.tiff` errored in
the store. Each rule was correct alone; together they hid the exact documents
the report exists to name.

Two readings are now ruled out in the normative text:

- "Present" means the durable record holds a non-deleted extractable document in
  the class, regardless of `status`. A `status=ok`-only basis is non-conforming.
  Before the first scan has recorded the corpus, the startup report names what
  the record already holds; a gap the first scan finds MUST be named by the next
  startup and by `doctor`, not only by the run that produced it.
- The engine list covers every engine the `ingest.extractor` policy makes
  eligible, including a capability-activated secondary engine such as `pandoc`
  under `auto`, and an eligible engine that is unavailable is listed with its
  reason. Listing only the primary engine of the cascade leaves the operator
  unable to tell why `.odt` is uncovered on an install where `pandoc` would
  cover it.

## 0.60.0: the failed chunks a run counter cannot show

One optional `dir2mcp_stats.indexing` field, MINOR bump under the pre-1.0
policy. Spec-first, like `watch_overflows` and `skip_reasons` before it.

The measured failure (dir2mcp #932/#939): a provider quota ran out mid-run, the
embed worker marked 406 chunks terminally failed, and `dir2mcp_stats` reported
`errors: 0`. Both facts were true. `errors` counts what the CURRENT run saw, and
the run that did the damage had ended, so the number an operator reads as "is my
corpus healthy" is structurally incapable of showing a corpus that is already
missing a quarter of itself. A chunk in that state is absent from BOTH retrieval
paths and raises nothing at query time, so on the pilot corpus an entire topic
had silently disappeared from search while every surface looked fine.

New optional `indexing.failed_chunks`: `total`, `retryable`, and a `by_category`
breakdown. The recovery already existed and took under a minute; the only thing
missing was anything that said to run it.

Decisions worth restating rather than rediscovering:

- It is a STANDING corpus count, from any run, deliberately not scoped to the
  current job. That is the whole difference from `errors`, which keeps its
  meaning and gains a description saying what it is not.
- The server states `retryable` per category instead of publishing a category
  list a client would map itself. Which failures a bare retry can clear is
  implementation policy that may change, and a client that hard-coded it would
  mis-advise an operator after a server upgrade.
- A server that CAN derive the counts SHOULD emit the object even when `total`
  is 0. "Zero failed chunks" and "this server does not report failed chunks"
  are different facts, and reading the second as the first is the exact error
  the field exists to prevent, so silence must not be the way to say zero.
- Omission therefore means unknown, never zero (the `watch_overflows`
  precedent), and it is what the ListFiles-only fallback path emits.
- Zero-count categories are omitted, so an intact corpus carries an empty array
  rather than a list of zeros (the `skip_reasons` precedent).
- The category vocabulary is open: a client MAY receive a value it does not
  recognise from a newer server and SHOULD render it verbatim rather than error.
- The three counts MUST agree: by_category sums to total, and retryable is
  the sum of the retryable entries (so retryable cannot exceed total). A
  producer that cannot compute the breakdown MUST omit the whole object
  rather than emit an inconsistent one, because a breakdown that does not add
  up leaves an operator unable to tell which number to act on. Draft-07
  cannot compare sibling fields, so this is stated normatively and enforced
  by the producer and by conformance tests, not by schema validation.
- No new tool, no new error code, and no change to any existing field's
  meaning, so a client that ignores the field is unaffected.

## 0.59.0: annotation attributes, the structured scope a filter can require

Promotes Design 0006. One optional annotation field, one optional filter on
both retrieval tools, MINOR bump under the pre-1.0 policy.

0.58.0's new 9.9 recorded the gap on purpose: an annotation value that is
neither an entity nor an event, an inning or a chapter number, existed only in
prose, so it could be preferred by similarity but never required by a filter.
Measured shape of the failure on the pilot corpus: an "8th inning" query's
score spread across twelve play-by-play hits was 0.0137 to 0.0250, because the
embedding matches "baseball text", not ordinals, while the recognizer HAD the
inning as structured feed data and the wire contract gave it nowhere to put it
(the annotation object is additionalProperties: false).

New 9.10 adds the whole chain. The annotation MAY carry a flat map of
producer-defined string keys to string values; the map MUST survive ingestion
per annotation; and search/ask MAY accept an `attributes` filter with 9.9's
exact semantics: OR within a key, AND across keys and every other filter,
literal equality, no vocabulary, only annotation-derived hits eligible,
unknown values empty rather than an error, candidate-selection placement.

Decisions worth restating rather than rediscovering:

- Absent, {}, and key: [] all disable. Only a stated value narrows a result,
  so a client serialization quirk cannot turn "no filter" into "match
  nothing".
- Values are strings even when semantically numeric: the filter is literal
  equality, and one representation avoids 8 vs "8" vs 8.0. Canonicalization is
  the producer's, once, documented; the server compares bytes.
- No ranges. Ordered values mean types and comparison semantics, and the tool
  for a contiguous timeline stretch is 9.8. "Innings 7 through 9" is three
  OR-ed values.
- The annotation carries ONE string per key (a span is in exactly one inning);
  the filter carries an ARRAY per key (a caller may accept several). The
  asymmetry is deliberate.
- Key names with the dir2mcp: prefix are reserved for future core semantics,
  at zero cost today, so producer keys and core keys can never collide.

## 0.58.0: declare the three retrieval filters the reference server already serves

Three optional input fields on `dir2mcp_search` and `dir2mcp_ask`, MINOR bump
under the pre-1.0 policy. No new behaviour: every one of them has been on the
wire for some time. This closes the gap between what the server advertises and
what the canonical schemas declare.

Found by diffing the served input schemas against `spec/tools/schemas/` rather
than by reading, which is how the drift stayed invisible: the audit reported
`entities`, `events` and `language_match` served-but-undeclared on both tools,
and nothing declared-but-unserved. One direction only, the implementation ahead
of the spec.

The three are not the same kind of gap, and the fix differs accordingly.

**`language_match` was a pure schema omission.** §9.5 already specifies it
normatively, down to the `primary`/`strict` vocabulary and the `INVALID_FIELD`
response for an unrecognized value. Only the JSON schema was missing it, so
nothing is decided here beyond transcribing what §9.5 already says.

**`entities` and `events` were specified only as a PROPOSAL.** Design 0004 §7
carried a complete contract labelled "at promotion", and the promotion never
happened while the implementation shipped anyway. New §9.9 promotes that
contract essentially verbatim, because it was already right: OR within a field
and AND across fields, values matched literally, a backend-declared event
vocabulary the filter MUST NOT constrain, only annotation-derived hits
eligible, unknown values empty rather than an error, and candidate-selection
placement so `k` counts survivors.

§9.9 also records what it does NOT cover, rather than leaving a reader to
discover it: an annotation attribute that is neither an entity nor an event, an
inning or a chapter number for instance, can still only be matched as text, so
it can be preferred but never required. Widening `events` into a general
attribute channel would have closed that cheaply and wrongly, by overloading
one field with two meanings. The gap is left open deliberately and gets its own
design.

## 0.57.0: expose whether the answer was checked against its own evidence, and close the ask_audio verdict gap

Optional additive fields on all three answer surfaces, MINOR bump under the
pre-1.0 policy, plus the normative section that gives them meaning (9.4.4).

9.4.3 answers "is there relevant material here". It cannot answer "does the
answer report what that material says". The two come apart, and the failure is
not hypothetical: on the dir2mcp pilot corpus, "Who was ejected from the game?"
returned "Buddy Kennedy was ejected", with `evidence: sufficient` and ten
citations, over a corpus where the word "eject" appears in no chunk at all. The
nearest passage read "Buddy Kennedy challenged (pitch result), call on the
field was confirmed". Retrieval was correct: a challenge really is the closest
thing the corpus holds to an ejection, so the threshold was right to say so.
The model renamed the event and kept the name attached.

9.4.4 therefore permits a server to verify a generated answer against the
passages it actually placed in the prompt, and to withhold one that fails. Four
constraints make that safe rather than merely available: verification is
against the shown passages and not a re-rendered set; a withheld answer carries
an explicit refusal with empty citations; a withheld answer is NOT reported as
insufficient evidence, because the retrieval was fine and only the answer
failed; and verification MUST NOT be required to answer, so a verifier outage
degrades to `unchecked` rather than to silence.

The field exists because withholding creates a THIRD empty-citation outcome.
9.4.3 already obliges a server to let a caller tell abstention from an empty
corpus, and it accepts answer text as the channel. Text does not let a client
ROUTE on the difference, and a client that keys on `evidence` would read
`sufficient` on a refusal and treat it as an answer. `faithfulness` is
orthogonal to `evidence` on purpose: one describes the retrieval, the other the
answer, and a withheld answer may sit on `strong` evidence.

`unchecked` is the default and is deliberately not a quality signal: it says
verification produced no verdict, either because it was not configured or
because it was attempted and could not complete. Both causes reach it, which is
why it cannot be read as a weak `verified` or a soft `unsupported`: it carries
no answer-level judgement at all. The 0.54.0 compatibility condition applies
verbatim: the output object
is closed, so a server MUST NOT emit `faithfulness` unless it advertises a
schema that declares it (15.1.1).

**`dir2mcp_ask_audio` gains both verdicts, closing the gap 0.56.0 left open.**
0.55.0 added `evidence` to ask and 0.56.0 added it to transcribe_and_ask; the
third surface that returns the same answer shape was missed both times. Adding
`faithfulness` to two of three and leaving the third short would have recreated
the exact drift 0.56.0 existed to correct, so ask_audio is brought level here:
`evidence` with the 0.55.0 semantics, `faithfulness` with the semantics above.

All three answer surfaces now declare the same two verdicts with the same
vocabularies. A caller can read the retrieval verdict and the answer verdict
off any of them, which is what "same answer surface" ought to have meant from
0.55.0 onward.

## 0.56.0: declare `evidence` on transcribe_and_ask, the 0.55.0 omission

One optional additive field, MINOR bump under the pre-1.0 policy.

0.55.0 added the `evidence` verdict to the `dir2mcp_ask` output.
`dir2mcp_transcribe_and_ask` returns the SAME answer surface (its output is
ask's plus the transcription provenance fields), and the reference
implementation serves it through the same code path, so a transcribe_and_ask
response that carries a verdict failed canonical validation: the field was
declared on one of the two answer surfaces and not the other. Found by the
dir2mcp #643 conformance gate, which tolerates exactly this one drift and
self-tightens when this version is pinned.

Same field, same closed vocabulary, same normative aggregation as ask.json;
nothing is redefined here. The 0.54.0 compatibility condition applies
verbatim: the output object is closed, so a server MUST NOT emit `evidence`
on this tool unless it advertises a schema that declares it (15.1.1).

## 0.55.0: expose the evidence verdict the server already computes

One optional additive field in two placements (the shared `Hit`, and the
`dir2mcp_ask` output), so a MINOR bump under the pre-1.0 policy.

The abstention guard of 9.4.3 already computes an absolute evidence verdict and
acts on it; no client could see it. Behaviour was therefore binary: abstain or
answer, with a barely-cleared answer indistinguishable from an overwhelmingly
supported one (dir2mcp #896), and no absolute relevance readable off a search
hit (dir2mcp #785, the same gap from the search side). Both are resolved with
ONE closed vocabulary rather than two: `strong | sufficient | insufficient |
unknown`, defined in 9.4.3 next to the thresholds it is measured against.

It is a NAME, never a raw score or scale. Raw scores are incomparable across
retrieval modes (9.1.1), and exposing them invites exactly the cross-mode
comparison that section rules meaningless. `strong` is an optional refinement a
server emits only if it documents a stronger per-scale threshold, the same
documentation duty 9.4.3 already imposes for the abstention threshold; a server
that maintains none simply never emits it. The ask-level field's aggregation is
normative for the field itself: the strongest eligible hit's verdict, ordered
strong > sufficient > insufficient, with unknown only when no eligible hit
carries an absolute signal. 9.4.3 deliberately leaves the ABSTENTION test's
aggregation open, so the field cannot borrow its rule from there: two servers
emitting `evidence` for the same eligible verdicts must agree, or the name stops
travelling. An abstaining answer carries `insufficient`, giving 9.4.3's required
abstention-vs-empty distinction a structured form.

Both fields are optional, and both host objects are closed
(`additionalProperties: false`), so the 0.54.0 compatibility condition applies
verbatim: an optional field is not transparent to a closed schema, and a server
MUST NOT emit `evidence` unless it advertises a schema that declares it
(15.1.1).

## 0.54.0: let the caller bound clip bytes, and mark previews as previews

Two optional additive fields on `dir2mcp_open_media_clip` (one input, one
output), so a MINOR bump under the pre-1.0 policy.

The problem is dir2mcp #878: the tool cuts at the source bitrate, so an 8-second
clip of a ~20 Mbit/s broadcast recording is ~22 MB (~30 MB base64 on the wire),
and a caller has no way to ask for less. Both halves of the fix are contract
surface, and the schema closes both objects with `additionalProperties: false`,
so neither could ship implementation-first.

`max_bytes` (input) is the caller's ceiling on the CLIP bytes; the effective
bound is `min(max_bytes, media.clip.max_bytes)`. The server MAY re-encode the
span to a reduced-fidelity preview to fit under it; when even a preview cannot
fit, `CLIP_TOO_LARGE`, exactly as an oversized span fails today.

`preview` (output) is present exactly when the served bytes are a re-encode
rather than a source-fidelity cut, and names the rendition for a human. Its
PRESENCE is the machine signal, mirroring `reference_fallback` (0.53.0): a
caller tests presence and does not parse the text. Without this field a server
that quietly served a smaller clip would be undetectable, and a preview would be
mistakable for the original, which is worse than the size problem the input half
solves.

Both fields are optional inputs to their producers: a caller may omit
`max_bytes`, and a server that never re-encodes never emits `preview`, so such
pairs are unaffected. But an optional field is NOT transparent to a closed
schema: the output object is `additionalProperties: false`, so a strict client
still validating against the 0.53.0 schema rejects any response that carries
`preview`. A server therefore MUST NOT emit `preview` unless it advertises the
0.54.0 output schema, which is the same discipline 15.1.1 already imposes and
the same failure class 0.53.0 records for `reference_fallback`.

## 0.53.0: declare the reference fallback an implementation already emits

One optional additive field on the `dir2mcp_open_media_clip` output, so a MINOR
bump under the pre-1.0 policy.

This closes a conformance break rather than adding a capability. The output
object is `additionalProperties: false`, and an implementation emits
`reference_fallback` when a caller asks for `return=reference` and the server
serves inline instead. A client validating against the canonical schema
therefore rejected the whole tool result for every such response, which is the
failure mode 15.1.1 exists to prevent: a server MUST NOT emit a field the
advertised branch does not declare.

The field is deliberately defined by its PRESENCE rather than its text. A caller
reads `return` to learn the carrier it got, and reads whether
`reference_fallback` is present to learn that the carrier is not the one it
asked for. The string explains why, for a human. Nothing should parse it.

It is optional and absent on every response that honoured the requested carrier,
so an implementation that always honours `return=reference`, and every client
written before this version, are unaffected.

## 0.52.0: name the recognizer behind an annotation

One optional additive field on the `time` span, so a MINOR bump under the
pre-1.0 policy.

A recognition annotation is produced by one or more recognizers: a play-by-play
feed, a scorebug reader, a jersey reader, a face matcher. The recognize response
has carried that in `sources` since design 0004, and the span had nowhere to put
it, so the information stopped at the implementation boundary and never reached
a client.

**Why a client needs it, and why `derivation` does not cover it.** 0.51.0 added
`derivation`, which reports whether an annotation RECORDS or DESCRIBES. That is a
two-value judgement about kind. `sources` reports WHICH component produced the
annotation, and that is what lets a client weigh one reading against another.
Recognizers within one implementation differ widely in reliability: a scorebug
reader covering most of a broadcast and a face matcher covering a fraction of it
are both `observed`, and a viewer asking "how do you know" deserves to be told
which one spoke.

**The vocabulary stays open.** The recognizers an implementation runs are its own
design, and enumerating their names here would make adding one a spec change. A
client MUST render an unrecognized tag verbatim rather than error, the same rule
the skip-reason enum already states for its own growth.

`sources` is provenance only. An implementation MUST NOT require a client to
read it in order to rank or filter correctly.

df-005 goes to 0.3.0 and holds the normative rule; SPEC.md 5.4 stays a pointer.
All four copies of the published Span carry the field: `common.json`, the
SPEC.md 15.1.1 inline copy, df-005, and the 0004 recognize-response schema,
which already had it.

Unblocks dir2mcp #861.

## 0.51.0: let a span say what it is and where it came from

Two optional additions to the `time` span, so a MINOR bump under the pre-1.0
policy. Both are additive in the same way `speaker` already is on that branch: a
consumer that does not recognize them treats the span as it did before.

**Attribution, for dir2mcp #856.** `entities` and `event` are what
`dir2mcp_search` and `dir2mcp_ask` filter recognition hits on, and a served hit
carried neither. A caller who asked for `events: ["home_run"]` and got five hits
could not confirm all five carry that event, nor tell a filtered result from an
unfiltered one. That is not theoretical: #856 reported the filters as silently
ignored, an impossible value returning a full page of hits, and the reason it
survived is that no client could look.

**Derivation, for dir2mcp #860.** `derivation` is `observed` or `generated`, and
it separates a reading of something recorded from a model's description of the
media. Absent means `observed`, so every existing producer stays correct.

The rule is normative: a consumer MUST NOT present a `generated` annotation as
the source's own account of what happened. The scoping work for #860 measured a
frame captioner at 0.63 precision on crowd reactions, with every failure a FALSE
POSITIVE claiming a reaction that was not there. A fluent sentence reads like
evidence, so the more convincing a description is, the more a reader needs to
know it is one.

Both fields reach the client end to end: the 0004 recognize-response schema
carries `derivation` from the recognizer, and the canonical Span carries both to
the citation. **df-005 is the source of truth for all three fields**, per the repository rule
that a numbered document owns migrated content and SPEC.md must not duplicate
it. SPEC.md 5.4 points there. df-005 goes to 0.2.0.

The published `Span` exists in four places and all four now agree: the canonical
`common.json`, the inline copy in SPEC.md 15.1.1, df-005, and the 0004
recognize-response schema. The inline copy is `additionalProperties: false`, so
leaving it behind would have made the prose reject what the canonical schema
permits.

Unblocks the wire half of dir2mcp #856, and is a precondition for dir2mcp #860.

## 0.50.0: resolve how k is chosen, and name generate_answer where it is defined

Wire-visible correction, so a MINOR bump under the pre-1.0 policy. Resolves #61.

Two changes with different risk, in two commits.

**The clarification, no behavior change.** §9.4 has always defined what happens
when answer generation is off: "If disabled or `mode=search_only`: return hits
only [...] `answer: ""`, `citations: []`". It never named the key. So a reader
searching for `generate_answer` found only the §16 config template and concluded
the false case was undefined, which is what #61 reports. The clause now names
`rag.generate_answer`, and states the precedence that always followed from it
being a disjunction: either condition is sufficient, and a request cannot turn
generation back on against the server setting. `mode=answer` against
`generate_answer: false` is SERVED as `search_only` rather than refused, because
the response shape is identical.

**The correction.** §9.1 now resolves `k`:

- precedence: the request field, then `rag.k_default`, then the shipped fallback;
- `rag.k_default` MUST satisfy the same `1..50` bound as the request field, and a
  value outside it is `CONFIG_INVALID` at load rather than a failure at some
  later request the operator did not write;
- scope: every tool that takes a `k`, which is `search`, `ask`, `related`,
  `ask_audio` and `transcribe_and_ask`. It is one setting about how much evidence
  a corpus needs, not a per-tool knob, and a server MUST NOT apply it to some of
  those surfaces and not others;
- **a served schema reports the EFFECTIVE default.** A server publishes its
  input schemas through `tools/list`, so that schema describes THIS deployment,
  and the advertised `default` for `k` MUST be what an omitted field really
  produces.

That last rule is the wire-visible one. A fixed advertised default would make
the schema state something untrue the moment an operator configured another
value: a client reading the schema and sending the advertised value explicitly
would get a different `k` from a client omitting the field, with nothing to
explain the difference.

Consequently the canonical schemas carry NO literal default for `k`. Five files
held `"default": 15` (`search`, `ask`, `ask_audio`, `transcribe_and_ask`,
`related`); each now describes the field, its bound, and what an omitted field
resolves to. A conformance fixture must not assert a specific advertised default
without also fixing `rag.k_default` in the configuration under test.

bs-007 goes to 0.10.0 with the same rule, so prose, numbered doc and schema
agree.

Unblocks dir2mcp #654.

## 0.49.0: name the content carrier for an inline video clip

Wire-visible correction, so a MINOR bump under the pre-1.0 policy.

§15.11 said an inline clip travels "as an `audio`/`video`-typed `content[]`
item". MCP `2025-11-25` defines `text`, `image`, `audio`, `resource_link` and
`resource`. It defines no `video` item, so that sentence asked for something no
conforming client accepts and no SDK that models the union as a closed set can
build.

The reference implementation showed the cost. Its SDK adapter could not
construct the item, so it produced an empty `text` item instead: the call
reported success and the client got a blank result with no player, no text and
no error. Audio worked, so the failure looked arbitrary. The bytes survived only
in `structuredContent`. That is dir2mcp #663, and the conformance measurement is
in dir2mcp PR #827.

This release:

- names the carrier per media kind. Audio keeps the native `audio` item. Video
  travels as an **embedded resource** whose `resource` carries `blob` and a
  `video/*` `mimeType`, which is the only MCP-valid carrier for inline video
  bytes;
- forbids the invented `video` item, because a strict client rejects it;
- forbids the `text` fallback, because it drops the clip while reporting
  success. That is the defect, not a lesser form of the answer;
- states the relationship between `data` and `content[]` rather than changing
  it. `data` stays REQUIRED for `inline`, so the clip travels in both places and
  an inline response is about twice `media.clip.max_bytes`. That duplication is
  now written down instead of implied. It is NOT narrowed here: dropping `data`
  would break a client reading it today, and audio inline works today, so that
  is a separate client-visible decision. #60 stays open for it.

Audio behavior does not change. `reference` mode does not change, and video is
NOT forced onto it: the spec already requires an implementation without
`reference` support to fall back to `inline`, so making `reference` normative
for video would contradict that rule and would split video from audio at the
tool level for no gain.

bs-007 goes to 0.9.0 with the same contract, and
`spec/tools/schemas/open_media_clip.json` records the `data` relationship, so
prose, numbered doc and schema agree.

Resolves the video-carrier half of #60. The `data` versus `content[]` narrowing
and the fixture set stay open there. Unblocks dir2mcp #663.

## 0.48.0: a document status a client can act on

New optional enum value, so a MINOR bump under the pre-1.0 policy.

`dir2mcp_list_files` published `status` as `ok | skipped | error` while a store
holds more states than that. Two of them had nowhere honest to go: a document
withheld by secret detection, and a document the corpus knows about but has not
finished indexing. The reference implementation reported the second one as
`ok`, so a caller read "indexed and readable", asked for the content, and got
nothing back.

Neither existing value was usable for it. `skipped` means "not indexed, and not
going to be", which is a different claim. `error` is false. So the gap was in
the contract, not in the implementation.

This release:

- adds `pending` to the §15.5 `status` enum, for a document that is known and
  not yet retrievable, and states that it is transient and MUST NOT be read as
  a failure;
- makes the storage-to-public mapping normative as a table, so a secret-
  withheld document publishes as `skipped` with skip reason `secret_excluded`
  and the two surfaces cannot disagree;
- forbids reporting unfinished work as `ok`, which is the rule the defect broke;
- says in §5.1 and in df-003 that the PERSISTED status vocabulary MAY be wider
  than the published one, which is the distinction the two documents were
  missing.

`spec/tools/schemas/list_files.json` carries the same enum, so the prose and
the machine-readable schema still agree.

Resolves the `status` half of #63. The `source_type` half (`file` versus
`filesystem`) and the canonical error/skip-reason field names stay open there.
Unblocks dir2mcp #676.

## 0.47.1 — one source for the current spec version

Doc fix, so a PATCH bump. No normative statement changes.

The repository exposed five disagreeing "current spec version" values
(#58, #73): `docs/SPEC.md` at `0.47.0`, this file at `0.22.0`,
`spec/tools/schemas.md` at `0.17.0`, and the errors, sessions and x402
artifacts at `0.16.0`. A consumer could not tell which contract version the
schemas and the prose belonged to, and the governance rule "a breaking change
requires a version bump" could not be audited, because the pointers disagreed
about what the version even was.

This file is now the single source. The four artifacts under `spec/` carry
**Last changed in spec version** instead, which is what their number always
meant, and each links here for the current one.

The 0.23.0 to 0.47.0 changelog gap is stated rather than backfilled. See the
note above the changelog.

## 0.22.0 — detected-language metadata + per-language retrieval filter

Pins the contract for dir2mcp #267 item 4: **store detected language per
representation** to enable multilingual-corpus filtering and **per-language
retrieval**. `MINOR` bump per the pre-1.0 policy; fully **additive**, general-
purpose (auto-detect, no fixed language), and **off by default** — search/ask
return identical results when the new filter is omitted, and a corpus indexed
before any language was recorded simply carries unknown-language representations
that no specific filter matches (no migration, no breaking change).

**New / extended surface:**

- §5.2 **(extended) representation `meta_json` — detected-language metadata** —
  any representation (transcript, OCR `extracted_markdown`, plain `raw_text`) MAY
  record `language` (BCP-47, the effective indexed language), `language_source`
  (`detected` | `configured` | `declared`), and `language_confidence` (`[0,1]`,
  informational). All optional and additive; absent ⇒ unknown (never an error).
  Distinguishes the operator-pinned/expected language from the auto-detected one
  via `language_source`, consistent with the existing transcript/translation
  `language` / `source_language` fields (§8.6.2). A translated transcript's
  `language` is its **target** language; `source_language` is what it was
  translated from — both matchable.
- §8.8 **(new) Detected-language resolution (representation language)** —
  best-effort, on-by-default auto-detection with an optional operator pin; a
  deterministic resolution precedence (`configured` > `declared` > `detected`)
  recorded in `language_source`; graceful degradation (no signal ⇒ unknown, a
  first-class non-error state); an optional confidence floor at detection time;
  and detection stability/re-derivation rules (a pure detector change MAY refresh
  `language` without re-embedding, since language metadata never changes chunk
  `text`).
- §9.5 **(new) Per-language retrieval filter (optional)** — an OPTIONAL
  `languages` array (BCP-47 tags) on `dir2mcp_search` (§15.2) and `dir2mcp_ask`
  (§15.3). Matching is **case-insensitive on the BCP-47 primary subtag**, logical
  OR across the array. Absent/empty ⇒ no filtering (today's behavior, unchanged).
  An unknown/absent-language representation never matches a specific filter but is
  unaffected when no filter is given; an optional `und` sentinel MAY include
  unknown hits. Applied at candidate selection (with `path_prefix`/`file_glob`/
  `doc_types`), before dedup (§9.2), rerank (§9.1.1), and truncation; it only
  removes non-matching candidates and never reorders or changes result structure
  (§9.2) or citation format (§9.3). No match is an empty result, never an error;
  a syntactically invalid tag is `INVALID_FIELD` (§14).
- §15.2 / §15.3 + `spec/tools/schemas/search.json` & `ask.json` **(extended)** —
  add the optional `languages: string[]` input property to the `dir2mcp_search`
  and `dir2mcp_ask` schemas. Additive only; not `required`; existing callers that
  never send it observe no behavior change.

**No change to:** the persisted store shape beyond the optional §5.2 meta fields,
the result structure (§9.2), citation format (§9.3), the RAG contract (§9.4), any
output schema, span kinds, the error taxonomy (§14) beyond reusing the existing
`INVALID_FIELD`, or any other tool. No new tool or error code.

**Config:** the existing language pins (`media.language` / per-provider
`stt_language`, §16.2) are reused; an analogous pin for non-media text and an
optional detection confidence floor are implementation-defined and out of scope
for the normative template. No required new keys.

**Implementation note:** lands in a follow-up dir2mcp code PR once this spec
change is merged (gated submodule re-pin), unblocking dir2mcp #267 item 4
(detected-language metadata + per-language retrieval). **Status: Planned.**

## 0.21.0 — CorpusFS abstraction + distributed embedding (coordinator + workers)

Completes the distributed-ingest governance gate (dir2mcp #239) by adding the two
contracts the `0.16.0` dual-machine surface (§6, §7.8, §8.5) did not yet pin: the
**CorpusFS** corpus-filesystem abstraction (dir2mcp #242) and the **distributed
embedding** coordinator/worker job-queue contract (dir2mcp #248 distributed
workers, dir2mcp #249 standalone embed-worker mode). `MINOR` bump per the pre-1.0
policy; fully **additive** and **off by default** — the local-first single-binary
deployment (§1.2) runs the in-process embedding loop with no broker and no
external store, exactly as before.

**New surface:**

- §7.10 **(new) CorpusFS — corpus filesystem abstraction** — formalizes the
  backend-neutral **logical contract** that the §7.8 schemes (`local`/`nfs`/`s3`)
  implement, so discovery and media byte-reads work against any backing store
  without callers caring. Three capabilities: **list** (enumerate with `rel_path`
  + size + the backend's cheap change signal — `(size,mtime)` for fs, **ETag** for
  s3, §7.8), **stat** (single-`rel_path` metadata; a missing path is
  distinguishable from an error → drives the deletion/tombstone path), and
  **open / range-read** (random-access ranged reads, required for media windowing
  §8.1.7, per-page PDF, and `open_media_clip` §15.11). Invariants:
  backend-independent identity (`rel_path`/`content_hash` identical across schemes
  ⇒ `local⇄nfs⇄s3` relocation forces no reindex, §7.8), `PATH_OUTSIDE_ROOT`
  isolation on every capability (§17), state-stays-local + read-only-corpus
  (§1.2). No new config (the §16.2 `source:` block already selects the backing
  store). **Status: Planned.**
- §8.7 **(new) Distributed embedding (coordinator + workers)** — **optional,
  off-by-default** contract for embedding a corpus with multiple workers on
  separate machines (GPU pool) instead of the in-process loop; the single-binary
  default is the degenerate one-process case (§1.2). (8.7.1) **roles** —
  coordinator owns discovery/chunking/store/serve/retrieval + enqueues `pending`
  chunks (§5.3); stateless **embed-workers** pull jobs, read corpus bytes directly
  via CorpusFS (§7.10), embed via the configured provider (typically a co-located
  self-hosted endpoint §8.5), and write vectors + status back to the **shared**
  store. (8.7.2) **job description** — corpus ref (`corpus_id` + `source`), chunk
  identity (`chunk_id` + `index_kind`), payload identity (`text_hash`, or
  media `rel_path`+span for §8.1.7 media chunks), and the **embed identity**
  (§8.1.4) the job was enqueued under; workers read bytes directly from source
  (not relayed). (8.7.3) **idempotency/ordering** — at-least-once delivery,
  idempotent `chunk_id`-keyed writes (re-run = no-op, no duplicate vectors), no
  global ordering (partial-index retrieval, §1.2), per-job embed-identity
  enforcement (mismatch ⇒ fail, never mix spaces, §6.4), non-fatal failures with
  redelivery/dead-letter + lease expiry for crashed workers, tombstone safety
  (§6.6). (8.7.4) **shared store + broker** — a distributed pool REQUIRES a
  **Tier C** external store (§6.2/§6.3) reachable by all participants (the
  embedded Tier A/B are single-node); the broker is implementation-defined
  (NATS/Redis/SQS — any at-least-once + redelivery + dead-letter), credentials per
  §16.1.1 (never persisted); capability-driven + off by default; the standalone
  embed-worker run mode (dir2mcp #249) is the worker role without serving.
  **Status: Planned.**

**No change to:** the persisted store shape (§5), embed identity (§8.1.4),
retrieval/answer contract (§9), the MCP tool surface (§12–§15), the error taxonomy
(§14), or the §8.1.2 capability matrix. No new tool, error code, span kind, or
wire-contract change; the distributed mode changes **where** embedding runs, not
**what** is persisted. The existing `0.16.0` remote-source (§7.8), backend-tier
(§6), and self-hosted-endpoint (§8.5) contracts are referenced, not modified.

**Config:** no new keys. CorpusFS is selected by the existing §16.2 `source:`
block; the distributed mode reuses the existing Tier C `index:` connection (§16.2)
and adds only implementation-defined broker connection parameters (resolved per
§16.1.1, never persisted), out of scope for the normative template.

**Implementation note:** lands in follow-up dir2mcp code PRs once this spec change
is merged (gated submodule re-pin): CorpusFS local+S3 (#242), distributed workers
via job queue (#248), and the standalone embed-worker CLI mode (#249). These build
on the already-merged corpus-source config (#244) and self-hosted endpoints (#240)
under the same epic (#250).

## 0.20.0 — transcription word-level timing + bilingual subtitle export + batch ergonomics

Completes the §8.6 media surface for the `livevtt archive_transcriber` absorption
(dir2mcp #251) by adding the three downstream contracts that §8.6.1–§8.6.8 left
open: word-level timestamp normalization/surfacing (#252), bilingual TTML + SMIL
packaging (#255), and two-phase batch + progress/manifest ergonomics (#260).
`MINOR` bump per the pre-1.0 policy; **fully additive** and consistent with the
existing transcript-span (§8.6.1), diarization (§8.6.8), and media-chunk-window
behavior — every new surface is **optional and off/segment-level by default**, so a
conforming deployment behaves unchanged.

**New media subsections (all Status: Planned, domain-general — no language/
broadcaster specifics):**

- §8.6.9 **(new) Word-level timing: capture, normalization, and surfacing**
  (#252) — refines §8.6.1's per-word rule. Granularity is **recorded** via the
  `meta_json.words` flag, not assumed; absent ⇒ segment-only, graceful-degrade.
  Defines normalization of an OpenAI-compatible / faster-whisper `verbose_json`
  `words` array (`{word,start,end}` seconds) into the §8.6.1 `{t,d,w}` ms shape
  (deterministic round-half-up) as a **sibling** parser to the existing Mistral
  `[mm:ss]` segment path. Reaffirms `words` is metadata-only (no extra chunks, no
  text/boundary change ⇒ citation-stable). A `time` span MAY OPTIONALLY narrow to
  word boundaries **within** its segment without adding/dropping hits; citation
  syntax `[path@t=<start>-<end>]` is **unchanged** (bounds MAY be word-snapped).
- §8.6.10 **(new) Bilingual subtitle export (TTML + SMIL)** (#255) — refines
  §8.6.3's optional/off-by-default TTML/SMIL. Per-cue primary + secondary language
  text aligned to the **same** segment time region, each run `xml:lang`-tagged,
  both tracing back to the same transcript span. Deterministic cross-language cue
  alignment within `media.subtitles.ttml.align_tolerance_ms` (default `2500`);
  unmatched secondary cues are emitted, not dropped. SMIL packaging carries probed
  track metadata (codec/bitrate/width/height via `ffprobe`/`avutil`) and references
  the subtitle docs. **Fail-open** on missing metadata (omit SMIL, keep text
  subtitles). Missing-language export = `INVALID_FIELD`; bilingual requires
  translation (§8.6.2) or degrades to monolingual. Speaker voice markup per §8.6.8.
- §8.6.11 **(new) Two-phase batch transcription, progress, and run manifest**
  (#260) — opt-in two-pass ingest (transcribe-all, then translate/export) that is
  **observably output-equivalent** to single-pass (ordering/reporting only),
  independently resumable via existing identity/cache state (§7.6/§8.6.7). Optional
  **side-channel** progress that never affects output, monotonic against a
  pass-start total (cache hits count as completed). A **JSONL run manifest** (one
  record/asset) recording at least `rel_path` + `content_hash`, terminal `status`
  (+ canonical §14.4 error code), `duration_ms`, processing time, and outputs
  produced; **advisory for resume** only — live identity/cache/mtime gates win.
  Deterministic asset ordering. Worker-pool / multi-GPU distribution is out of scope.

**Supporting edits:**

- §8.6.1 — cross-references §8.6.9 for word normalization/surfacing.
- §8.6.3 — cross-references §8.6.10 for the bilingual TTML/SMIL contract.
- §9.3 **citation formatting** — transcript bounds MAY be word-snapped (§8.6.9);
  syntax unchanged.
- §16.2 **config template** — `media.subtitles.ttml.align_tolerance_ms` (default
  2500) and a new `media.batch:` block (`two_phase`/`progress`/`manifest`, all
  off/empty by default).
- Implementation note: lands in follow-up dir2mcp code PRs (#252/#255/#260) once
  this spec change is merged (gated submodule re-pin); the surfaces are **Planned**.

## 0.19.0 — diarization speaker-aligned chunk boundary

Refines the §8.6.8 speaker-diarization contract (dir2mcp #266) so it is
internally consistent and implementable. The original wording said diarization
changes neither chunk `text` nor segment boundaries, but the one-`speaker`-per-
span model (§5.4/§9.3) cannot hold when the char-budget chunker merges cues
across speaker turns. `MINOR` bump per the pre-1.0 policy (normative behavior
refinement on an opt-in, default-off path).

- §8.6.8 — clarifies that diarization is metadata-only for transcript **content**
  (never edits/reorders/re-times text) but MAY introduce a **chunk boundary at a
  speaker change** so every emitted chunk carries a single `speaker`. This
  speaker-aligned split is the **only** boundary effect permitted, applies **only
  when diarization is active**, and a transcript with no speaker attribution MUST
  chunk **identically** to the non-diarized path (default-off ⇒ unchanged).

## 0.18.0 — cross-file dedup & canonicalization

General corpus hygiene (dir2mcp #265): real corpora contain duplicates — the same
content at multiple paths, mirrored directories, byte-identical copies — and
indexing every copy bloats the index and returns the same content multiple times
per query. This release adds an **optional, off-by-default** cross-file
canonicalization surface. `MINOR` bump per the pre-1.0 policy; fully additive
(default-off ⇒ behavior unchanged).

**New surface:**

- §7.9 **Cross-file canonicalization (optional)** (new) — `dedup.exact: true`
  groups documents by identical `content_hash` (§7.6) into a **duplicate group**,
  selects one **canonical** document deterministically (`dedup.select: best|first`,
  sharing the media-variant selection vocabulary, §8.6.5), and generates
  representations/chunks/embeddings **only for the canonical**. Non-canonical
  members become **aliases** (discoverable + resolvable, but zero chunks/hits).
  Canonical removal **promotes** an alias. Near-duplicate (similarity) detection is
  explicitly **out of scope / future** and, if added, MUST stay opt-in.
- §9.2 **Cross-file de-duplication at retrieval** (addendum) — `dedup.retrieval:
  true` collapses candidate hits whose documents share a duplicate group to a
  single best-ranked survivor, **before** reranking and truncation to `k`. The
  candidate *pool* shrinks, not the rerank output, so the §9.1.1 **no-result-loss**
  guarantee is preserved (defined relative to the de-duplicated pool); a query MAY
  therefore return fewer than `k` hits when the corpus lacks `k` distinct results.
  Works whether or not ingest-time canonicalization is enabled.
- §5.1 `documents` (addendum) — optional `canonical_doc_id` / `is_alias` columns;
  alias rows share the canonical `content_hash` and hold no representations.
- §8.6.5 (addendum) — media variant selection is documented as the media-specific
  special case of §7.9, sharing the `best|first` selection vocabulary.

**Config (additive, default-off):** `dedup.exact` (bool), `dedup.select`
(`best|first`), `dedup.retrieval` (bool).

## 0.17.0 — media clip citations + speaker diarization

Two coordinated media-retrieval feature contracts land together to avoid a
SPEC.md collision: **media clip citations** (dir2mcp #264) and **speaker
diarization** (dir2mcp #266). Both build on the `0.16.0` media surface (§8.6) and
are **additive** — `MINOR` bump per the pre-1.0 policy (new optional tool, new
optional fields, new error codes; no breaking wire/schema change). Both ship
**Status: Planned**; implementation lands in follow-up dir2mcp code PRs (gated
submodule re-pin).

**(A) Media clip citations (#264):**

- §13.2 **Recommended extended tools** — adds `dir2mcp_open_media_clip`, the
  time-media analogue of `dir2mcp_open_file`: given a `chunk_id` (or
  `rel_path` + `start_ms`/`end_ms`), it extracts the **actual audio/video snippet**
  for the hit's `time` span (via the existing `avutil.ExtractSegment` seam) and
  returns it `inline` (base64) or by `reference` (short-lived `uri`).
- §15.11 **(new) `dir2mcp_open_media_clip`** — full input/output schema; selection
  rules (chunk-id resolution vs. explicit range); **normative bounds**
  (`media.clip.max_duration_ms` default 120000, `media.clip.max_bytes` default
  25 MiB); relationship to `open_file` (text vs. bytes for the same span);
  optional word-level deep-link refinement (§8.6.1 word spans); exclusion-engine
  and x402 gating inherited from `open_file`.
- §14.2 / §14.4 — new error codes `CLIP_TOO_LARGE` (bounds rejection,
  non-retryable) and `MEDIA_CLIP_FAILED` (extraction failure), distinct from the
  existing `MEDIA_NO_TEXT` on `open_file`.
- §16.2 — new `media.clip.{max_duration_ms,max_bytes}` config keys.
- New machine-readable contract `spec/tools/schemas/open_media_clip.json`;
  `spec/tools/schemas.md` index updated.

**(B) Speaker diarization (#266, Status: Planned):**

- §8.6.8 **(new) Speaker diarization** — **optional, off by default,
  provider-dependent** (requires a diarization-capable STT backend, §8.5). Speaker
  attribution is **metadata only** (does not change chunk `text` or segment
  boundaries). `media.diarize.enabled` is tri-state (omit ⇒ auto-enable when the
  backend advertises the capability; `false` ⇒ force off; `true` ⇒ require it,
  `CONFIG_INVALID` if absent). Speaker ids MUST be stable/deterministic across
  re-indexing; the diarization provider/model joins the transcript derivation
  identity (§8.6.7). Sidecar voice markup (WebVTT `<v>`) MAY populate speakers
  without a model derivation.
- §5.4 **spans** — `time`-span `extra_json` MAY carry `speaker` (stable id) and
  optional `speaker_label`; additive (consumers degrade to a flat citation).
- §5.2 **transcript meta_json** — adds `diarized`, `diarize_provider`,
  `diarize_model`, and a `speakers` set.
- §9.2 / §9.3 — a `time` hit `span` MAY surface `speaker`/`speaker_label`; human
  citations MAY append the speaker (e.g. `[interview.mp4@t=02:13-02:41 › S2]`).
- §15.2 **`dir2mcp_search`** — adds an optional `speaker` filter (restricts
  time-spanned transcript hits); `spec/tools/schemas/search.json` updated.
- §15.1.1 **`Span`** / `spec/tools/schemas/common.json` — the `time` variant gains
  optional `speaker`/`speaker_label` properties.
- §16.2 — new `media.diarize` config block.

No breaking wire/schema change; clients that ignore the new optional tool, fields,
and error codes interoperate unchanged.

## 0.16.0 — dual-machine corpus/index + media transcription surface

Two coordinated governance gates land together: the **dual-machine contract**
(remote corpus sources + pluggable vector-index backends, dir2mcp #239) and the
**media transcription/translation/subtitle surface** (absorbing the retired
`livevtt archive_transcriber`, dir2mcp #251). `MINOR` bump per the pre-1.0 policy.

> **Partly breaking — invariant relaxation.** This release **relaxes the
> long-standing "no external vector DB / no Qdrant" invariant** (§1.2, §19). The
> embedded, zero-infra index stays the **default** (Tier A), but an external
> vector store (Qdrant/pgvector, Tier C) MAY now be configured — it is
> **optional and never required**. A conforming deployment still runs with zero
> external infrastructure beyond model providers. Under the pre-1.0 policy a
> breaking change is still a `MINOR` bump.

**Dual-machine contract (#239):**

- §1.2 **Invariants** — the two vector-DB lines are replaced: default index is
  embedded/on-disk (no external service); an external store MAY be configured but
  MUST NOT be required; the state dir is always local even when the corpus root is
  remote.
- §6 **Vector index backends and identity** (rewritten from "Embedded ANN
  indices") — `index.backend` selector + tier table: `memory` (Tier A, in-memory
  pure-Go HNSW, **default**), `disk` (Tier B, pure-Go on-disk/memmapped,
  single-node), `qdrant`/`pgvector` (Tier C, external, optional-never-required).
  Two logical axes (text/code) with `chunk_id` as label/payload key. Embed
  identity (§8.1.4) binds **every** backend; Tier C is addressed by a
  collection/namespace derived from `corpus_id`; an unreachable Tier C at
  preflight fails `CONFIG_INVALID` (no silent fallback). New normative pure-Go /
  `CGO_ENABLED=0` subsection that explicitly **rejects `sqlite-vec`**. Tier C MAY
  delete natively while honoring the SQLite tombstone.
- §7.8 **(new) Remote corpus sources** — `source.kind` ∈ `local|nfs|s3`;
  filesystem walk for local/nfs, object enumeration for s3. `rel_path` is stable
  across schemes (s3 = object key minus prefix) so a corpus relocates
  local⇄nfs⇄s3 without changing identity; root-escape protections apply to every
  scheme. Change detection: (size, mtime)+content_hash for local/nfs; ETag (not
  MD5 for multipart/SSE-KMS) as the cheap signal for s3, with content_hash still
  reading the body. Missing object → tombstone. State dir stays local.
- §8.5 **(new) Self-hosted / OpenAI-compatible provider endpoints** — a
  self-hosted model server is first-class via the existing `kind: openai` contract
  (no new kind); MAY be credential-less and still auto-selectable. Capability
  mapping (embed/chat/stt via `/v1/embeddings`,`/v1/chat/completions`,
  `/v1/audio/transcriptions`; ocr has no OpenAI analog; STT validated at first
  use). Self-hosted embed bound by embed identity; STT normalization deferred to
  §8.6. No shipped self-hosted default.
- §19 **Non-goals** — external stores reframed as optional-never-required;
  `sqlite-vec` rejected (C extension); embedded no-in-place-delete retained, Tier
  C native delete allowed while honoring the tombstone.

**Media contract (#251, Status: Planned):**

- §8.6 **(new) Media transcription, translation, and subtitle surface** —
  domain-general, no language/broadcaster specifics. (8.6.1) transcript = TEXT
  with `time` spans, per-segment timestamps MUST when returned, per-word MAY in
  `spans.extra_json.words` ({t,d,w}) without extra chunks, no-timestamp fallback
  flagged `timing:"estimated"`, deterministic windowing. (8.6.2) source
  auto-detected (optional pin), translation opt-in/off by default, target langs
  configurable with no default (enabling with none = `CONFIG_INVALID`),
  per-language keying (`TranscriptLangSuffix`), translated transcripts record
  source_language + translate provider/model. (8.6.3) VTT/SRT always available
  (no re-transcription), TTML/SMIL optional/off (fail-open), missing language =
  `INVALID_FIELD`. (8.6.4) sidecar `.vtt/.srt/.ttml` ingested as transcript
  instead of STT, mtime-gated, `--force` overrides, multiple → per-language.
  (8.6.5) variant grouping, transcribe canonical/best once, no duplicate
  chunks/embeddings. (8.6.6) degenerate-output quality gates (empty/repetition/
  low-density; flag detected≠pinned) → non-fatal `TRANSCRIBE_FAILED`/`OCR_FAILED`/
  `TRANSLATE_FAILED`, deterministic. (8.6.7) representation provenance +
  derivation identity {capability,provider,model,version,language}; mismatch →
  re-derive+re-chunk+re-embed (per-representation analogue of embed-identity →
  reindex); sidecar transcripts are not model-derived.

**Supporting edits (both):**

- §5.2 **transcript meta_json** — provider enum no longer closed to
  `mistral|elevenlabs`; adds `model_version`, `timing`, `words`, `source`;
  translated transcripts add `source_language`/`translate_provider`/
  `translate_model`.
- §14.4 **error taxonomy** — new `TRANSLATE_FAILED`; `TRANSCRIBE_FAILED`/
  `OCR_FAILED` noted to also cover degenerate-output rejection. Mirrored in
  `spec/errors/taxonomy.md` (new Ingestion/extraction section).
- §16.2 **config template** — new `source:` block (`kind` local|nfs|s3 + s3
  bucket/prefix/region/endpoint, credentials per §16.1.1, never persisted), new
  `index:` block (`backend` memory|disk|qdrant|pgvector, default memory; Tier C
  connection optional), and new `media:` block (translate off + empty targets;
  subtitles vtt/srt + ttml off; sidecars on; variants group/best; quality_gate
  thresholds).
- §15.6 / §15.7 / `spec/tools/schemas/{stats,transcribe,transcribe_and_ask}.json`
  — `stt_provider` relaxed from the closed `["mistral","elevenlabs"]` enum to an
  open string (any STT-capable provider per §8.2/§8.5), matching the §5.2 change.
- Section-number map: §8.5 = self-hosted endpoints, §8.6 = media surface (both
  after §8.4 Rerank; resolves the dual-draft "§8.5" collision).
- Implementation note: both contracts land in follow-up dir2mcp code PRs once
  this spec change is merged (gated submodule re-pin). The media surface is
  **Planned** and ships phased.

## 0.15.0 — extractor availability (functional check)

Refines §7.4 so an extractor counts as *available* only when it can actually
run, not merely when it is configured. The `docling` CLI must both resolve and
pass a lightweight functional probe; a present-but-non-functional command (e.g.
a bundled virtualenv with ABI-incompatible dependencies) is **unavailable**,
exactly as an unreachable `serve_url` already makes `docling-serve` unavailable.
`MINOR` bump per the pre-1.0 policy (changes `auto` selection behavior; no new
tool, error code, config field, span kind, or wire-contract change). The §8.1.2
capability matrix is unchanged.

- §7.4 **(new) Extractor availability** — availability = resolves **and** passes
  a functional check; implementations SHOULD probe and MUST treat a
  present-but-broken extractor as unavailable, caching the result for the run.
- §7.4 **graceful degradation** — under `extractor: auto` an unavailable docling
  CLI is skipped and the cascade continues (docling-serve → Mistral OCR →
  disabled) instead of failing every document; under explicit `extractor:
  docling` an unavailable command disables extraction with no silent fallback,
  mirroring explicit `docling-serve`.
- §7.4 / §7.7 — the availability decision and its reason MUST be surfaced in
  startup diagnostics and `dir2mcp doctor`, so a broken extractor is visible
  rather than reported as healthy.
- No new tool, error code, config field, span kind, or wire-contract change.
- Implementation note: lands in a follow-up dir2mcp code PR (`doctor` functional
  probe + `auto` fallback). The dependency lock (homebrew-tap) and docling
  subprocess env isolation (#234) that make the bundled venv reproducible and
  immune to host-Python shadowing ship alongside.

## 0.14.0 — audio/video media windowing

Extends the multimodal-embedding surface (0.13.0, §8.1.7) with normative
**time-window chunking** for audio and video direct embedding under
`model.embed.multimodal` `augment`/`replace`, completing the modality set
after images and PDFs. `MINOR` bump per the pre-1.0 policy (refines optional
multimodal behavior; no new tool, error code, config field, span kind, or
wire-contract change — `time` spans already exist, §5.4). The §8.1.2
capability matrix is unchanged.

- §8.1.7 **(new) Media chunking (windowing)** — audio/video are split into
  non-overlapping, contiguous **time windows** (one media chunk each, `time`
  span) that MUST respect both the per-modality duration cap (audio ≤ 180 s,
  video ≤ 120 s) and the unified 8192-token budget; window boundaries are
  deterministic for stable citations. Image = one chunk; PDF = one chunk/page.
- §8.1.7 **fallback** — a file whose duration cannot be determined is a
  non-fatal per-document condition (§7.7): not directly embedded, warned;
  modalities with a text path (image/PDF OCR, audio transcript) keep that text
  representation even under `replace`, while video (no text path) is left
  unindexed.
- §8.1.7 **video** — has no default text representation (no video→text
  analogue to audio STT, §7.4.C): searchable only via media windows.
- §5.1 / §7.3 — `video` added to the `documents.doc_type` enumeration and the
  type-classification list (`.mp4`, `.mov`).
- No new tool, error code, config field, span kind, or wire-contract change.
- Implementation note: lands in a follow-up dir2mcp code PR (Phase 2c); the
  reference impl reads media duration via an `ffprobe` subprocess with a
  graceful skip when absent.

## 0.13.0 — multimodal embeddings (gemini-embedding-2)

Promotes [Design 0003](../docs/design/0003-multimodal-embeddings.md) to normative
spec: optional native **multimodal embeddings** that map text + images + audio +
video + PDFs into one shared vector space, via Google `gemini-embedding-2`,
behind a per-corpus `model.embed.multimodal` toggle. `MINOR` bump per the pre-1.0
policy (new optional config + one new tool-execution error code; no wire/tool
shape change). The §8.1.2 capability matrix is unchanged — multimodality is a
property of the chosen embed model, not a new capability cell. The model is
**Public Preview**: §8.1.7 carries a re-verify caveat and the implementation is
phased + GA-gated (compatibility row stays pending).

- §8.1.7 **(new) Multimodal embeddings** — `gemini-embedding-2`, modalities +
  per-request limits + the unified 8192-token window, the
  `model.embed.multimodal` (`off|augment|replace`) toggle, the single-shared-
  space constraint (`augment`/`replace` ⇒ `gemini-embedding-2` for all
  modalities, else `CONFIG_INVALID`), reindex-bound mode, provenance reusing
  existing span kinds, the page-image retrieval dedup rule, the `ask` grounding
  rule, and inspection via `MEDIA_NO_TEXT`.
- §8.1.4 **embed identity** — gains the multimodal mode.
- §14.2 **error taxonomy** — new non-retryable `MEDIA_NO_TEXT` (`open_file` on a
  `replace`-mode media chunk with no text representation); mirrored in
  `spec/errors/taxonomy.md`.
- §15.4 **`open_file`** — documents the `MEDIA_NO_TEXT` outcome.
- §16.2 **config template** — `model.embed.multimodal` (default `off`).
- No new tool, span kind, or wire-contract change.
- Implementation note: lands in phased follow-up dir2mcp code PRs (adapter →
  ingestion → store → retrieval → `ask` → `replace`), starting with the
  default-off adapter slice; preview limits/endpoints re-verified at GA.

## 0.12.0 — native Gemini STT/TTS

Pins the native wire mechanism for the already-`✅` Gemini STT and TTS
capability cells (8.1.2). Gemini's OpenAI-compatible layer does not expose
`/v1/audio/*`, so audio must use the native `models/{model}:generateContent`
surface — this release makes that normative and defines the TTS audio
container. `MINOR` bump per the pre-1.0 policy (provider-behavior change on
already-`✅` matrix cells; no new tool, error code, config field, or
wire-contract change — STT/TTS knobs `stt_model`/`stt_language`/`tts_model`/
`tts_voice` already exist since 0.7.0).

- §8.1.1 **provider profiles**: `gemini` STT/TTS clarified as native
  (`generateContent`); the `kind: openai` Gemini path serves chat only.
- §8.2 **STT**: Gemini transcribes via `generateContent` with the audio as
  an inline-data part; output normalized to the `transcript` representation
  like every other provider. `stt_model` default `gemini-2.5-flash`.
- §8.3 **TTS**: Gemini synthesizes via `generateContent` with
  `generationConfig.responseModalities: ["AUDIO"]` + a `speechConfig` voice (`tts_voice`,
  default `Kore`; `tts_model` default `gemini-2.5-flash-preview-tts`). The
  returned raw PCM (s16le, 24 kHz, mono) MUST be wrapped in a WAV container
  so the bytes are directly playable, matching ElevenLabs/OpenAI. TTS stays
  fail-open (8.3).
- No new tool, error code, config field, span kind, or wire-contract
  change; the §8.1.2 matrix is unchanged (`gemini` STT/TTS were already `✅`).
- Implementation note: the native Gemini STT/TTS backend lands in a
  follow-up dir2mcp code PR once this spec change is merged (replacing the
  current OpenAI-compat `/audio/*` shim, which Gemini does not serve).

## 0.11.0 — native Gemini embedding parity (taskType + Matryoshka)

Promotes the `gemini` embed adapter from the OpenAI-compatible shim to Gemini's
**native** embed surface so it reaches feature parity with `gemini-embedding-001`:
asymmetric `taskType` (document/query, with a code-aware refinement) and
configurable Matryoshka output dimensionality. `MINOR` bump per the pre-1.0
policy (new optional config fields + provider-behavior change on an already-`✅`
matrix cell; no new tool, error code, or wire-contract change). The §8.1.2
matrix is unchanged (`gemini` embed was already `✅`).

- §8.1.1 **provider profiles**: `gemini` embed clarified as native, **asymmetric**
  via `taskType`, with Matryoshka output dimensionality; the OpenAI-compatible
  alternative forgoes `taskType` and stays symmetric.
- §8.1.4 **embed identity**: the requested output dimension joins provider+model
  in the corpus-lifetime embed identity (recorded as `embed_text_dim`/
  `embed_code_dim`, §5.5); changing it forces a reindex / `CONFIG_INVALID`.
- §8.1.5 **asymmetric embeddings**: `gemini` added alongside Cohere/Voyage. Role
  mapping: `document`→`RETRIEVAL_DOCUMENT`, `query`→`RETRIEVAL_QUERY`; for the
  configured **code** model a `query` maps to `CODE_RETRIEVAL_QUERY`.
- §8.1.6 **configurable embedding dimensionality (Matryoshka/MRL)** (new):
  optional `model.embed.text_dim`/`code_dim`; adapters request `outputDimensionality`
  where supported and **re-normalize** truncated vectors; unsupported dimensions
  are `CONFIG_INVALID`, never silently ignored.
- §16.2 **config template**: `model.embed` gains optional `text_dim`/`code_dim`
  (commented; native dimension when omitted). No provider/matrix change.
- No new tool, error code, span kind, or wire-contract change. STT/TTS remain
  `✅` in the matrix; native Gemini STT/TTS implementation is a separate slice.
- Implementation note: the native Gemini embedding backend (and, separately,
  native Gemini STT/TTS) land in follow-up dir2mcp code PRs once this spec
  change is merged.

## 0.10.0 — docling-serve HTTP extraction transport (docling-serve)

Adds `docling-serve` as an `ingest.extractor` value: an alternative *transport*
for docling extraction that talks to a local docling-serve HTTP container
instead of the docling CLI subprocess. Extraction remains its own selection axis
(`ingest.extractor`), independent of the §8 model/provider bindings — it is
deliberately **not** modeled as a provider capability (the §8.1.2 matrix is
unchanged). `MINOR` bump per the pre-1.0 policy (new optional `ingest.extractor`
value + one new optional config field, non-breaking). Output is byte-identical
to the docling CLI path (same `extracted_markdown` + `region` spans from 0.9.0).

- §7.4.B **representation**: `ingest.extractor` gains `docling-serve`. The `ingest.extractor` value selects the transport explicitly (`docling` = CLI subprocess, `docling-serve` = HTTP service); both transports MUST produce identical output, and extraction is independent of the §8 provider bindings. Selecting `docling-serve` requires a non-empty, reachable `serve_url`; an empty or unreachable endpoint disables that extractor for diagnostics (§7.7), like a missing docling binary, and MUST NOT silently fall back to the CLI. (Under `extractor: auto` the transport is implementation-determined.)
- §16.2 **config template**: add `ingest.docling.serve_url` (empty by default; required when `extractor=docling-serve`, otherwise the HTTP transport is simply not used). One new optional config field; no provider/matrix change.
- No new tool, error code, span kind, provider kind, or wire-contract change. The MCP tool surface and persisted store shape are unchanged.
- Implementation note: the dir2mcp docling-serve backend lands in a follow-up code PR once this spec change is merged (HTTP extractor reusing the existing DoclingDocument parser; doctor probes the endpoint's `/ready`). Container lifecycle is user-managed (dir2mcp probes and fails fast; it does not start/stop the container).

## 0.9.0 — structured docling extraction (region provenance)

Formalizes structured `DoclingDocument` ingestion as the docling extraction contract (previously flat Markdown) and adds region-level provenance for precise citations. `MINOR` bump per the pre-1.0 policy (new optional span kind + new optional citation fields, non-breaking — clients that ignore the new fields continue to work). Design: [docs/design/0002-structured-extraction.md](../docs/design/0002-structured-extraction.md).

- §5.4 **spans**: new `region` span kind — page range in `start`/`end`, with `bbox` (primary-page bounding box), `section` breadcrumb, and element `label` carried in the existing `extra_json` column. **No schema migration** (reuses `extra_json`).
- §7.4.B **representation**: structured extraction preserves reading order, section hierarchy, per-element page/bbox provenance, atomic tables, and figure captions/classifications; title from the model's title element. The persisted `extracted_markdown` representation remains rendered Markdown (structure lands in spans); raw `DoclingDocument` JSON is an implementation-private cache, not a representation. Page-separated OCR fallback (Mistral) is unchanged.
- §7.5 **chunking**: section/element-aware chunking for structured documents (group by section breadcrumb, keep tables atomic).
- §15.1.1 **`Span`** (client-facing) + `spec/tools/schemas/common.json`: additive `region` variant (`start_page`/`end_page`, required `bbox`, optional `section`). A `region` span always carries a `bbox` — an element without provenance is recorded as a `page` span instead. The machine-readable `common.json` `Span` (previously the drifted minimal `{start,end}` shape) is brought in line with the kind-tagged `§15.1.1` union (`lines|page|time|region|document`) so the authoritative JSON schema matches the prose. Backward compatible — existing kinds unchanged; clients MUST ignore unrecognized kinds/fields.
- §9.2 **result objects** / §9.3 **citation rendering**: `region` added to the hit span-kind list; region citations render the primary page (`bbox.page`), or a page range when `start_page != end_page`, optionally suffixed with the section breadcrumb.
- No new tool, no new error code, no config-shape change. `spec/errors/taxonomy.md` and `spec/sessions/lifecycle.md` are unaffected (header version bump only). A new `dirstral-conformance` test for the `region` span variant is recommended-not-required.
- Implementation note: the structured pipeline lands in a follow-up dir2mcp PR (extractor → `--to json`, store `extra_json` read/write, section-aware chunking, retrieval + MCP citation surface) once this spec change is merged.

## 0.8.0 — stats.recent_failures (per-document failure visibility)

Extends `dir2mcp_stats` output with an **optional** `recent_failures` array surfacing the most-recent documents with `status='error'` along with a short, sanitized `error_message`. `MINOR` bump per the pre-1.0 policy (new optional field on an existing tool, non-breaking — clients that ignore the field continue to work).

Motivation: a maintainer triaging a failed corpus today can see *that* documents failed (existing `indexing.errors` counter) but not *which* documents or *why*. The information already exists in the implementation's metadata store (per-document `error_message`) and ships in `dir2mcp support-bundle`'s `list-files.json`; this spec change makes it available programmatically through the spec-blessed diagnostic surface (`stats`) so doctor-style dashboards and remote diagnostics can render it without scraping the bundle.

- §15.6 `dir2mcp_stats` output: optional `recent_failures` array (`additionalProperties: false`), each item `{rel_path, doc_type, mtime_unix, error_message}` (all required when an item is present), newest-first by `mtime_unix`. Implementations SHOULD cap at 20 entries by default and SHOULD cap `error_message` at 512 bytes on a UTF-8 rune boundary with control characters stripped (one-line render). Implementations MAY omit the field entirely when no failures are recorded; clients MUST treat omission as "no recent failures" (not "unsupported") per the existing "Clients MUST ignore unknown fields" rule. `error_message` is normative as a **diagnostic** signal — it MUST NOT contain secrets, raw file content, or unsanitized provider response bodies.
- `spec/tools/schemas/stats.json`: mirrored.
- No new tool, no new error code, no config-shape change. `spec/errors/taxonomy.md`, the rest of `spec/tools/schemas/*`, and the `dirstral-conformance` suites are unaffected (a new conformance test for the optional field is recommended-not-required).
- Implementation note: dir2mcp reference impl 0.5.8+ persists per-document `documents.error_message` (additive SQLite migration; introduced in dir2mcp #212). The stats wiring lands in a follow-up dir2mcp PR once this spec change is merged.

## 0.7.0 — multi-provider model abstraction

Generalizes the model pipeline from Mistral-centric to **provider-agnostic**: every capability (embed/chat/ocr/stt/rerank) binds to a configurable provider profile. A `MINOR` bump per the pre-1.0 policy — it is both a config-shape break (the monolithic `mistral:` block is removed) and new optional surface; a clean break is acceptable (no compatibility users). Design: [docs/design/0001-multi-provider.md](../docs/design/0001-multi-provider.md).

- §1 **Implementation goal** rewritten provider-agnostic; Mistral is the default profile, not privileged.
- §8.1 **Provider model**: profiles (`kind` = `openai`/`mistral`/`anthropic`/`gemini`/`cohere`/`elevenlabs`), the OpenAI-compatible backbone covering OpenAI/OpenRouter/Groq/Azure/local **and Mistral chat+embed**, bespoke adapters only for non-OpenAI surfaces (Mistral `/v1/ocr`, Anthropic, Cohere rerank, ElevenLabs).
- §8.1.2 **Capability matrix** (normative): binding a capability to an incapable `kind` is `CONFIG_INVALID`.
- §8.1.3 **Provider selection**: explicit `<cap>.provider`, else capability-driven auto-pick by precedence among credentialed+capable profiles (generalizes the rerank/STT rule).
- §8.1.4 **Embeddings corpus-lifetime invariant**: embed identity is bound to the index; mismatched reload MUST error or reindex (no silent vector-space mixing).
- §8.1.5 **Asymmetric embeddings (input role)**: every embedding call carries a document/query input role; asymmetric providers (Cohere `input_type`, Voyage) MUST honor it, symmetric providers ignore it. The reference `Embedder` interface gains the role parameter (clean internal pre-1.0 break).
- **Full Cohere**: `kind: cohere` serves embed + chat (`/v2/chat`) + rerank in 0.7.0 (not rerank-only).
- **Provider-agnostic STT/TTS**: §8.2/§8.3 generalized — STT/TTS are selected per §8.1.3 among capable profiles (Mistral/ElevenLabs/OpenAI/Gemini for STT; ElevenLabs/OpenAI/Gemini for TTS). `kind: openai` audio is endpoint-dependent (validated at first use, never `CONFIG_INVALID`); every other matrix `✅` is statically valid. No provider is left half-wired.
- §16.2 config template: monolithic `mistral:` replaced by `providers:` map + `model:` capability bindings; `stt:`/`rerank:` shapes retained.
- §2.5 startup preflight generalized from "requires Mistral API key" to per-capability provider credentials.
- **No new tool, tool-schema field, or error code** (one new config-validation case reuses `CONFIG_INVALID`). `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged; `dirstral-conformance` unaffected.

## 0.6.0 — optional reranking (Cohere)

New **optional** retrieval-quality stage; capability-driven (auto-activates only when a rerank provider credential is present, off otherwise), non-breaking — `MINOR` bump per the pre-1.0 policy (new optional surface → `MINOR`).

- §8.4 **Rerank providers (optional)**: Cohere (`POST /v2/rerank`, default `rerank-v3.5`); capability-driven activation (auto-on when a credential is present, mirroring embedding/OCR provider gating); `rerank.enabled` is a tri-state override (unset → auto, `false` → force off, `true` → require + warn/fail-open if absent); fail-open; key not persisted.
- §9.1.1 **Optional reranking**: post-fusion re-scoring of the top `rerank.candidate_pool` (default 50) candidates before truncation to `k`; reorder-only (result structure §9.2 unchanged); `index=both` reranks once on the merged pool; deterministic tie-break by `chunk_id`.
- §16.2 config template: `rerank:` block (mirrors the `stt:` provider-selector shape).
- No new tool, tool-schema field, or error code (fail-open surfaces no new tool error). `spec/tools/schemas/*` and `spec/errors/taxonomy.md` unchanged.

## 0.5.0 — reconcile shipped dir2mcp (spec-gap resolution)

Protocol-council decision: the dir2mcp reference implementation had shipped behavior that diverged from canonical `0.4.0`. Per the pre-1.0 beta policy and the "spec is authoritative; maintainers decide spec-vs-impl direction" rule, all of the following were resolved **impl → spec** (the spec now ratifies shipped behavior); breaking deltas bump `MINOR` (`0.4.0 → 0.5.0`):

- **Tool naming** `dir2mcp.<tool>` → `dir2mcp_<tool>` (breaking; ratifies dir2mcp #172). The former dotted-namespace rule is **superseded** — underscore form is canonical across `docs/SPEC.md`, `spec/tools/schemas.md`, and every `spec/tools/schemas/*.json` title.
- **`rep_type` enum** `ocr_markdown` → `extracted_markdown` (breaking; ratifies dir2mcp #152 docling extractor abstraction).
- **`k` default** `10` → `15` for `search`/`ask`/`ask_audio`/`transcribe_and_ask` (ratifies dir2mcp #163).
- **`OCR_NOT_READY`** tool-execution error added + `open_file` binary-doc semantics + `span.kind="document"` variant (new optional; ratifies dir2mcp #180).
- **`serverInfo.name`** per-instance auto-derivation + `dir2mcp-dev-` prefix for dev builds (new optional; ratifies dir2mcp #184/#185).
- **x402 adapter**: facilitator defaults to the Coinbase x402 Go SDK client (clarification).

`dirstral-conformance` SHOULD extend suites for the renamed tool surface before any impl releases against `0.5.0`.

## Breaking change process

1. Open a spec PR with the proposed change
2. Maintainer review required (protocol council gate)
3. Bump the version in `spec/versioning.md` (while `0.x`: breaking → `MINOR` per the pre-1.0 policy; post-`1.0`: `MAJOR`)
4. All implementation repos must update their compatibility matrix before releasing against the new spec version
5. `elsefind-conformance` must add a new test suite for the new behavior

## Non-breaking additions

New optional tools or optional fields in existing tool schemas may be added in a minor version without breaking existing clients. Clients MUST ignore unknown fields.
