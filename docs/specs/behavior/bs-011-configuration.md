# bs-011: Configuration (single file)

- **ID:** bs-011
- **Version:** 0.31.0
- **Status:** Draft
- **Supersedes:** —
- **Superseded-by:** —
- **Source:** SPEC.md §16

## Scope

The single-file configuration model for dir2mcp: how settings are resolved
(precedence), how credential material is sourced (secret-source precedence), and
the full annotated minimal config template. This covers provider profiles,
per-capability model bindings, the corpus source, the vector index backend, RAG
parameters, ingestion, chunking, STT, the media surface, reranking, x402, the
server, session timeouts, secrets, and security.

A central invariant: **secrets are never persisted to the snapshot**. The config
snapshot (`.dir2mcp.yaml.snapshot`) records only secret *source* metadata, and
credentials are resolved at runtime per the secret-source precedence below.

## Specification (normative)

### 16.1 Precedence

1. CLI flags
2. env vars
3. `.dir2mcp.yaml`
4. defaults

### 16.1.1 Secret source precedence

For credential material (API keys/tokens), the runtime resolves sources in this order:

1. Explicit env var (for example `MISTRAL_API_KEY`, `ELEVENLABS_API_KEY`, `DIR2MCP_AUTH_TOKEN`)
2. OS keychain entry (when configured and supported)
3. Configured secret file reference (for example `security.auth.token_file`)
4. Interactive session-only value (not persisted; TTY flow only)

The config snapshot (`.dir2mcp.yaml.snapshot`) MUST record secret source metadata (env/keychain/file/session) and MUST NOT contain plaintext secrets.

### 16.1.2 Prompt rule references in `rag.system_prompt`

`rag.system_prompt` replaces the server's shipped domain rules (§16.2). Two of those rules are not editorial, because server behavior keys on their exact text: the **answer-language rule**, which the server matches to decide whether it may restate the rule after the context (bs-003), and the **citation-format rule**, whose bracketed tag a client parses out of the answer to build a link or a playable moment (bs-007). An operator who keeps either rule under a custom prompt has had to reproduce the server's wording, and that wording changes between releases. A copy therefore stops matching at the release that rewords the rule, in silence: the config still loads, the server still answers, and only the answer quality changes.

A prompt MAY **reference** a shipped rule instead of copying it:

* `${rag.answer_language_rule}` expands to the server's current answer-language rule.
* `${rag.citation_rule}` expands to the server's current citation-format rule.

Rules:

1. A server MUST expand these references in `rag.system_prompt` before the prompt reaches a model, and MUST NOT expand them in any other key. Expansion resolves against the rules the RUNNING server ships, so an upgrade changes the expansion with no config edit.
2. A server MUST NOT write an expansion back to configuration. The value persisted to `.dir2mcp.yaml` and recorded in the snapshot (§16.1.1) MUST be the text as the operator wrote it, references included. An expansion written back would be a copy again, pinned to the version that wrote it.
3. A reference in the `${rag.*}` namespace that names no rule this server ships is `CONFIG_INVALID` at load. The namespace is closed: left as literal text, a near-miss name would reach the model in place of the rule and the behavior keyed on it would stand down unannounced. `${...}` text outside this namespace is prompt text and MUST be left as written. (This namespace is distinct from the secret reference of §16.1.1, which names an environment variable; an environment variable name cannot contain a dot.)
4. A `rag.system_prompt` that reproduces PART of a shipped rule verbatim, but not the whole of it, SHOULD produce a warning at load. That is the signature of a copy taken from an earlier release. The warning SHOULD name the rule, the behavior that no longer applies, and the reference to use instead. It MUST NOT change what the prompt does: detection only, so a prompt the operator wrote themselves is never altered by a heuristic.

A server that generates configuration (a setup wizard, an `init` command) SHOULD write a reference rather than a copy, for the same reason.

### 16.2 Minimal config template (dual STT, 2025-11-25)

```yaml
version: 1

# Provider profiles (built-ins exist; declare only what you override).
# `kind` selects the adapter/wire protocol; credentials follow the
# secret-source precedence (16.1.1) and are never persisted to the snapshot.
providers:
  mistral:                                 # chat+embed are OpenAI-shaped
    kind: openai
    base_url: https://api.mistral.ai/v1
    api_key: ${MISTRAL_API_KEY}
  mistral-ocr:                             # native /v1/ocr (non-OpenAI)
    kind: mistral
    api_key: ${MISTRAL_API_KEY}
  openai:
    kind: openai
    api_key: ${OPENAI_API_KEY}
  openrouter:
    kind: openai
    base_url: https://openrouter.ai/api/v1
    api_key: ${OPENROUTER_API_KEY}
  anthropic:
    kind: anthropic
    api_key: ${ANTHROPIC_API_KEY}
  local:
    kind: openai
    base_url: http://localhost:11434/v1    # Ollama / vLLM / LM Studio
    # Optional chat request keys for a reasoning ("thinking") model, kind: openai
    # only (td-001 §8.1.11). With none set, a chat request is unchanged.
    # chat_reasoning_effort: none          # sent as reasoning_effort, verbatim; unset = not sent
    # chat_max_tokens: 4096                # budget of a chat completion with no cap of its own
    # chat_reasoning_tokens: 0             # added to the cap of every chat completion

# Per-capability bindings. `provider` unset => auto-select the first
# credentialed profile that can serve the capability (td-001).
model:
  embed:                                   # reindex-bound (td-001)
    provider: mistral
    text_model: mistral-embed
    code_model: codestral-embed
    # Optional output dimensionality for Matryoshka/MRL models (td-001),
    # e.g. Gemini gemini-embedding-001 (native 3072, truncatable to
    # 1536/768). Omit to use the model's native dimension. Truncated
    # vectors are re-normalized by the adapter. Reindex-bound (td-001).
    # text_dim: 3072
    # code_dim: 3072
    # Optional multimodal embeddings (td-002): off (default) | augment |
    # replace. augment/replace require provider: gemini with BOTH
    # text_model AND code_model set to gemini-embedding-2 (all axes — a
    # mixed model is CONFIG_INVALID). Reindex-bound (td-001).
    # multimodal: off
  chat:
    provider: mistral
    model: mistral-small-2506
  vision:                                  # image input (td-001 §8.1.10). Off until provider is set:
    provider: ""                           # never auto-selected, so frames never leave for a
    model: ""                              # provider nobody named. e.g. a Qwen-VL model on vLLM
  synopsis:                                # media synopsis (SPEC.md §8.13), the chat cell. Unset provider
    provider: ""                           # = the chat binding; set it for a long-context model
    model: ""                              # unset = the profile's chat_model
  ocr:
    provider: mistral-ocr
    model: mistral-ocr-latest

# Corpus source (bs-002). Default is a local filesystem path (the --dir root).
# rel_path is stable across schemes so a corpus may relocate local<->nfs<->s3
# without changing identity. The state dir always stays LOCAL.
source:
  kind: local            # local|nfs
  # kind: s3             # objects under a bucket+prefix
  # s3:
  #   bucket: my-corpus-bucket
  #   prefix: docs/
  #   region: us-east-1
  #   endpoint: ""       # optional, for S3-compatible stores
  #   # credentials resolve per the secret-source precedence (16.1.1,
  #   #   env/keychain/file); never persisted.

# Vector index backend (bs-008). Default is the embedded, zero-infra Tier A.
# An external store (qdrant|pgvector, Tier C) is OPTIONAL and never required.
index:
  backend: memory        # memory (Tier A, default) | disk (Tier B) | qdrant | pgvector (Tier C)
  # qdrant:              # required only when backend=qdrant
  #   url: http://127.0.0.1:6333
  #   api_key: ${QDRANT_API_KEY}   # secret-source precedence (16.1.1); never persisted
  # pgvector:            # required only when backend=pgvector
  #   dsn: ${PGVECTOR_DSN}         # secret-source precedence (16.1.1); never persisted
  # An unreachable Tier C backend fails preflight with CONFIG_INVALID
  # (no silent fallback to an embedded tier, bs-008).

rag:
  generate_answer: true
  k_default: 15
  # Replaces the shipped domain rules. Keep a shipped rule by REFERENCE, never
  # by copy (§16.1.2): `${rag.answer_language_rule}` and `${rag.citation_rule}`
  # expand to the rules the RUNNING server ships, so a release that rewords one
  # reaches this config with no edit. A copy stops matching at that release and
  # nothing says so. The reference is expanded on the way to the model and never
  # written back, so this file keeps the token.
  system_prompt: |
    You are a retrieval-augmented assistant.
    ${rag.citation_rule}
    ${rag.answer_language_rule}
  max_context_chars: 20000
  oversample_factor: 5
  # Absolute evidence threshold on the cosine scale (§9.4.3). `auto` derives it
  # per embedder and corpus from the null baseline, never below the server's
  # fixed value; a number in (0,1] pins it. dir2mcp_stats.evidence reports the
  # value in effect and the baseline behind it.
  evidence_threshold: auto

ingest:
  gitignore: true
  discovery_workers: 1   # directories the walk reads at once (bs-002 §7.1); raise on a network filesystem
  priority_list: ""     # file of paths to process first, in its line order (bs-002 §7.1); empty = relative-path order
  extractor: auto      # auto|docling|docling-serve|mistral|pandoc|libreoffice|off
  # auto = best-available per format (td-004 §B.1): highest-fidelity ACTIVE
  # engine that supports each format; no format routed to an engine that can't
  # read it, no higher-fidelity engine bypassed. A pinned engine (docling|
  # docling-serve|mistral|pandoc|libreoffice) is honored exactly; formats it
  # can't read degrade per on_unsupported. pandoc and libreoffice (both T2) are
  # capability-activated: a functional pandoc activates the docx/odt/rtf/epub/html
  # cells; a functional soffice/libreoffice binary AND a functional pandoc activate
  # the .doc cell.
  on_unsupported: lenient   # lenient|strict (td-004 §B.2). lenient (default) =
    # skip-with-warning + name the gap in the coverage report (bs-002 §7.7);
    # strict = non-fatal per-document UNSUPPORTED_FORMAT error (bs-002 §7.7).
    # Backward-compatible: lenient preserves the current not-indexed outcome,
    # minus the silent part.
  docling:
    # HTTP endpoint of a running docling-serve container. REQUIRED when
    # extractor=docling-serve: an empty or unreachable URL disables that
    # extractor (no silent fallback to the docling CLI). Under extractor=auto
    # an empty value simply means the HTTP transport is not used.
    serve_url: ""      # e.g. http://127.0.0.1:5001
    # Time limit in seconds for one docling CLI call on one document (td-004).
    # MUST be greater than 0. A timeout records a per-document error that names
    # the document and the limit. Env: DIR2MCP_DOCLING_TIMEOUT_SEC.
    timeout_sec: 3600
  pandoc:
    # Optional override for the pandoc binary (td-004). Empty = resolve `pandoc`
    # from PATH. Capability-activated: a working binary activates the T2 matrix
    # cells; no enable flag. A resolved-but-non-functional binary is unavailable.
    command: ""        # e.g. /opt/homebrew/bin/pandoc
  libreoffice:
    # Optional override for the LibreOffice binary (td-004). Empty = resolve
    # `soffice`, then `libreoffice`, from PATH. Converts a legacy .doc to .docx
    # for the pandoc docx reader; needs a functional pandoc too. No enable flag.
    command: ""        # e.g. /usr/bin/soffice
    # Time limit in seconds for one .doc extraction (conversion + read). MUST be
    # greater than 0. A timeout records a per-document error that names the
    # document and the limit. Env: DIR2MCP_LIBREOFFICE_TIMEOUT_SEC.
    timeout_sec: 300
  pdf:
    mode: ocr          # off|ocr|auto
  images:
    mode: ocr_auto     # off|ocr_auto|ocr_on
  audio:
    mode: auto         # off|auto|on
    cache: true
  archives:
    mode: deep         # off|shallow|deep
  follow_symlinks: false
  max_file_mb: 20
  media_identity: full  # full|sampled (SPEC.md 7.6): sampled hashes size + 3 x 4 MiB slices of
                        #   audio/video; it reads the rest only when a representation
                        #   needs the bytes (STT, direct media embedding)
  # Late chunking (opt-in, off by default; td-001 §8.1.9): embed the whole
  # document through a long-context model, then apply chunk boundaries and
  # mean-pool each chunk's token vectors. Requires an embed provider that exposes
  # token-level embeddings (kind: tei, td-001 §8.1.1, served with mean pooling);
  # any other embedder falls back to chunk-then-embed and logs the reason.
  # Mutually exclusive with retrieval.contextual.enabled (CONFIG_INVALID). Part
  # of the corpus-lifetime embed identity (td-001 §8.1.4) — toggling it is
  # reindex-bound (`dir2mcp reindex`).
  late_chunking: false

chunking:
  max_chars: 2500
  overlap_chars: 250
  min_chars: 200
  code:
    max_lines: 200
    overlap_lines: 30
  transcript:
    segment_ms: 30000
    overlap_ms: 5000

stt:
  provider: mistral        # mistral|elevenlabs
  mistral:
    api_key: ${MISTRAL_API_KEY}
    model: voxtral-mini-latest
    timestamps: true
  elevenlabs:
    api_key: ${ELEVENLABS_API_KEY}
    model: scribe_v1
    timestamps: true

# Media transcription/translation/subtitle surface (td-003; Status: Planned).
# Domain-general: no built-in language list, no default target language.
media:
  # language: ""              # optional pin; omit => auto-detect source language
  transcript_chunk_sec: 40    # merge consecutive transcript segments into retrieval
                              #   chunks of up to this many seconds (td-003).
                              #   0 => one chunk per provider segment (pre-0.62 behavior).
  transcript_chunk_gap_sec: 6 # a silence longer than this closes the current chunk
                              #   window, so a chunk does not span a turn boundary.
                              #   Subtitle export keeps the provider segments (td-003).
  stt:                        # language-coverage-aware STT selection (td-001 8.2.1)
    language_providers: {}    # NO default; map BCP-47 lang => STT provider profile name
                              #   (e.g. route a language the default model covers poorly
                              #    to one that covers it). Empty => single-provider behavior.
                              #   A value may be an ordered candidate list (SPEC.md 8.2.3).
    # language_identifier: ""  # optional STT-capable profile used ONLY to identify the language
                              #   (SPEC.md 8.2.3); under item scope it runs before transcription
                              #   and routes the item through language_providers (SPEC.md 8.2.4).
    # language_probe_sec: 30   # at most this much audio is sent to the identifier
    # require_validation: false  # true => a candidate is eligible only when its profile declares
                              #   stt_validation for the language (SPEC.md 8.2.3).
    on_route_error: fail      # fail|default (SPEC.md 8.2.4): a language_providers candidate that
                              #   fails is a failed window/item (fail) or is replaced once by the
                              #   default STT profile (default), recorded as fallback_from
                              #   under window scope and route_fallback_from under item scope.
    route_retry_after: 24h    # duration; env DIR2MCP_MEDIA_STT_ROUTE_RETRY_AFTER.
                              #   Rules: SPEC.md 8.2.4 and 16.2.
    on_uncovered_language: warn  # warn|skip: response when the source language is outside
                              #   the model's declared stt_languages and no route covers it.
                              #   warn (default, fail-open) transcribes + records covered=false;
                              #   skip records status=skipped (skip_reason=language_uncovered).
    min_coverage: 0.0         # 0..1: the fraction of a windowed recording that must decode
                              #   (td-003 8.6.13). 0 (default) => the partial-transcript floor
                              #   never trips; coverage is recorded on meta_json either way.
    on_partial_transcript: warn  # warn|skip: response when the decoded fraction is below
                              #   min_coverage. warn (default, fail-open) indexes the partial
                              #   transcript and warns; skip drops it and records
                              #   status=skipped (skip_reason=transcript_partial).
    tracks: first             # first|all|[indices]: which audio tracks to transcribe
                              #   (SPEC.md 8.6.12; not yet migrated to td-003).
  translate:
    enabled: false            # opt-in; off by default (td-003)
    target_langs: []          # NO default; enabling with [] is CONFIG_INVALID
  subtitles:
    formats: [vtt, srt]       # always available, derived from segment spans (td-003)
    ttml:
      enabled: false          # TTML + SMIL optional, off by default; fail-open if codec metadata absent
      align_tolerance_ms: 2500 # bilingual cue cross-language alignment tolerance (td-003)
      segmentation: chunk     # chunk | broadcast: TTML cues built like broadcast VTT/SRT (SPEC.md 8.6.14)
      layout: spans           # spans | divs: one <div xml:lang> per language (td-003 §8.6.10)
      language_codes: bcp47   # bcp47 ("ru") | iso639_2 ("rus") for every xml:lang (td-003 §8.6.10)
    emit:                     # subtitle write-back (td-003 §8.6.14): write subtitles beside media as it is indexed
      enabled: false          # opt-in, off by default; output-neutral (changes no chunk or citation)
      formats: [vtt]          # subset of vtt|srt|ttml; ttml requires ttml.enabled: true
      languages: []           # [] => every transcript language the document has (VTT/SRT only)
      policy: if_missing      # if_missing | refresh; a file dir2mcp did not write is never overwritten
      dir: ""                 # "" => beside the media; else mirror the corpus tree under this root, which must lie outside the corpus (required for s3)
      smil: off               # off | ttml | vtt: add caption entries to the EXISTING <stem>.smil (never created)
      smil_params: []         # <param> children of each entry, "name=value" (e.g. isWowzaCaptionStream=true)
      smil_language_codes: bcp47  # bcp47 | iso639_2 ("rus,eng")
      ttml_name: group        # group (<stem>.ttml) | top_rendition (<stem>_1080p.ttml, from the SMIL)
  sidecars:
    enabled: true             # ingest .vtt/.srt/.ttml next to media as the transcript (td-003)
  variants:
    group: true               # group multi-rendition by normalized name (td-003)
    select: best              # transcribe canonical/best rendition once, deterministically
  quality_gate:               # degenerate-output checks before indexing (td-003)
    min_chars_per_minute: 1   # low-density threshold (tune per corpus)
    max_repetition_ratio: 0.5 # repetition/looping threshold
  diarize:                    # speaker diarization (td-003; Status: Planned)
    enabled: false            # off by default; requires a diarization-capable STT backend (td-001)
    # tri-state: omit => auto-enable when the STT backend advertises the
    # capability; false => force off; true => require it (CONFIG_INVALID if absent)
  clip:                       # media clip citations (§15.11; dir2mcp_open_media_clip)
    max_duration_ms: 120000   # max clip span; longer requests => CLIP_TOO_LARGE
    max_bytes: 26214400       # 25 MiB inline byte cap; over => CLIP_TOO_LARGE
  batch:                      # large-archive ergonomics (td-003; Status: Planned)
    two_phase: false          # opt-in: transcribe-all pass, then translate/export pass; output-equivalent to single-pass
    progress: false           # opt-in side-channel progress reporting (never affects output)
    manifest: ""              # path to a JSONL run manifest (per-asset status/duration/outputs); empty => disabled
  shots:                      # shot detection and keyframes (SPEC.md §8.10). Off by default.
    detector: off             # off | ffmpeg | serve
    threshold: 0.2            # ffmpeg only: scene score that starts a new shot, (0, 1]
    min_shot_s: 0.5           # shortest shot; a nearer cut is dropped
    base_url: ""              # serve only, REQUIRED: the backend's http(s) root (POST /shots)
    timeout: 10m              # serve only: flat floor of the bound on one call
    timeout_per_media_second: 1.0  # serve only: seconds of bound per second of media
    max_keyframe_gap_s: 60    # longest time between two keyframes of one shot
  captions:                   # shot captions (SPEC.md §8.11). Off by default. Needs shots and model.vision.
    enabled: false
    # prompt: "..."           # unset = the default prompt of SPEC.md §8.11.3; set but empty is CONFIG_INVALID
    image_height: 720         # keyframe height sent; never scaled up
    max_images: 1             # keyframes in one request, 1..8; the model server must accept that many
    # max_output_tokens: 512  # answer cap of one request, at least 64; unset = 4096 (no cap for gemini); set it below the context of a local server
  onscreen_text:              # shot on-screen text (SPEC.md §8.12). Off by default. Needs shots.
    engine: off               # off | serve
    base_url: ""              # serve only, REQUIRED: the backend's http(s) root (POST /ocr)
    interval_s: 2.0           # longest time between two sampled frames of one shot; at least 0.5
    image_height: 720         # height the backend decodes at, at least 64; never scaled up
    min_score: 0.6            # a line with a lower score is dropped; in [0, 1]
    persistent_share: 0.5     # share of all sampled frames that makes a text persistent; in (0, 1]
    timeout: 10m              # flat floor of the bound on one call
    timeout_per_media_second: 1.0  # seconds of bound per second of media
  synopsis:                   # media synopsis (SPEC.md §8.13). Off by default. Needs a source transcript.
    enabled: false
    # prompt: "..."           # unset = the default prompt of SPEC.md §8.13.4; set but empty is CONFIG_INVALID
    # final_prompt: "..."     # unset = the default final prompt of SPEC.md §8.13.5
    max_input_chars: 200000   # input of one request, in code points, at least 4000; larger is split into parts
    max_output_tokens: 4096   # answer of one request, at least 256
    include_captions: false   # add shot captions (SPEC.md §8.11) to the input
  faces:                      # face detection (SPEC.md §8.14). Off by default. Needs shots. Boxes only, no identity.
    engine: off               # off | serve
    base_url: ""              # serve only, REQUIRED: the backend's http(s) root (POST /faces)
    image_height: 720         # height the backend decodes each keyframe at, at least 64; never scaled up
    min_score: 0.6            # a face with a lower score is dropped; in [0, 1]
    min_face_px: 24           # a face with a shorter side below this (pixels of the decoded frame) is dropped; at least 8
    max_faces_per_frame: 32   # faces kept on one keyframe, highest scores first; at least 1
    timeout: 10m              # flat floor of the bound on one call
    timeout_per_media_second: 1.0  # seconds of bound per second of media

rerank:
  # Reranking auto-activates when a provider credential is present
  # (cohere.api_key / COHERE_API_KEY). `enabled` is an optional
  # override: omit for auto, `false` to force off even with a
  # credential, `true` to require it (warns + fails open if absent).
  provider: cohere        # cohere
  candidate_pool: 50      # fused candidates re-scored before truncation to k
  cohere:
    api_key: ${COHERE_API_KEY}   # presence of this credential auto-enables reranking
    model: rerank-v3.5

x402:
  # `mode` is the primary, authoritative field controlling whether
  # payment gating is active.  Allowed values are `off`, `on`, and
  # `required` (see x402 spec).  The configuration loader normalizes
  # the mode string and writes it back into the struct during
  # validation.  After validation callers should rely solely on
  # `mode`.
  #
  # `enabled` is retained only for historical compatibility and
  # as a convenience for simple boolean cases; it is not consulted by
  # the loader.  When both fields are present, `mode` wins and `enabled`
  # is effectively derived (`enabled` == mode != "off").  Operators are
  # encouraged to specify `mode` exclusively and may treat `enabled` as
  # deprecated.  Future releases may drop `enabled` entirely.
  enabled: false               # deprecated; use `mode` instead (see note above)
  mode: off                    # off|on|required
  facilitator_url: ""
  resource_base_url: ""
  route_policy:
    tools_call:
      enabled: false
      price: "0.001"
      network: "eip155:8453"
      scheme: "exact"
      asset: ""
      pay_to: ""
  bazaar:
    enabled: false
    metadata:
      description: ""

# Recognition (SPEC.md §8.9; design 0004). Off by default.
recognize:
  provider: off                 # off | serve
  base_url: ""                  # REQUIRED for serve: the backend's http(s) root; no user:password@
  serve_command: ""             # optional: dir2mcp starts and stops the backend itself
  timeout: 10m                  # flat floor of the bound on one /recognize call
  timeout_per_media_second: 2.0 # seconds of bound per second of media; 0 = floor only

annotations:
  name_folds: []                # SPEC.md §7.11.4: optional single-character folds for editorial person ids, "<from>=<to>" (for example "ё=е"); empty = none

server:
  listen: "127.0.0.1:0"
  mcp_path: "/mcp"
  protocol_version: "2025-11-25"
  tls:
    enabled: false
    cert_file: ""
    key_file: ""
    key_exchange: hybrid        # bs-009: hybrid (X25519MLKEM768 preferred, X25519 accepted) | hybrid_only
  public: false

# session timeouts for MCP sessions
# default inactivity ~24h, adjust as needed
# session_max_lifetime zero disables absolute limit
session_inactivity_timeout: "24h"
session_max_lifetime: "0"

secrets:
  provider: auto         # auto|keychain|file|env|session
  keychain:
    service: "dir2mcp"
    account: "default"
  file:
    path: ".dir2mcp/secret.env"
    mode: "0600"

security:
  auth:
    mode: auto           # auto|none|file
    token_file: ""       # used when mode=file
    token_env: "DIR2MCP_AUTH_TOKEN"
  allowed_origins:
    - "http://localhost"
    - "http://127.0.0.1"
  path_excludes:
    - "**/.git/**"
    - "**/node_modules/**"
    - "**/.dir2mcp/**"
    - "**/.env"
    - "**/.env.local"
    - "**/.dir2mcp.yaml"
    - "**/*.pem"
    - "**/*.key"
    - "**/id_rsa"
  secret_patterns:
    - 'AKIA[0-9A-Z]{16}'
    - '(?i)(?:aws(?:[_\s.]{0,20})?secret(?:[_\s.]*(?:access[_\s.]*)?key)?|secret[_\s.]*access[_\s.]*key)\s*[:=]\s*[0-9A-Za-z/+=]{20,}'
    - '(?i)(?:authorization\s*[:=]\s*bearer\s+|(?:access|id|refresh)_token\s*[:=]\s*)[A-Za-z0-9_-]{8,}\.[A-Za-z0-9_-]{8,}\.[A-Za-z0-9_-]{8,}'
    - '(?i)token\s*[:=]\s*[A-Za-z0-9_.-]{20,}'
    - '(?:^|[^A-Za-z0-9_-])sk-[A-Za-z0-9-]{20,}'
    - '(?:^|[^A-Za-z0-9_])(?:sk_[a-z0-9]{32}|api_[A-Za-z0-9]{32})'
  # An allow match cancels only a generic bearer-token match that it covers;
  # a match of any other secret pattern is never cancelled (bs-002 §7.2).
  secret_allow_patterns:
    - '(?i)(?:^|[\s"''<>(\[])https?://(?:www\.|m\.)?youtube\.com/redirect\?(?:[^\s&#<>"'']*&)*?(redir_token=[^\s&#;?=:<>"'']*)'
```

> **Drift note:** the `media.clip` comment still cites `§15.11`
> (`dir2mcp_open_media_clip`), a section of the SPEC monolith that has no stable
> doc ID assigned in this restructure pass. Left as-is pending the media-clip
> tool's own numbered doc.

## Changelog

- **0.31.0**: mirrors spec 0.114.0 (SPEC.md §8.11.1, §16.2): the `media.captions` block lists `max_output_tokens` (commented out: unset sends the request of earlier versions, `4096` or no cap for `gemini`; at least `64`), the cap of each caption request.
- **0.30.0**: mirrors spec 0.110.0 (SPEC.md §8.1.11, §16.2): the template lists the optional `kind: openai` profile keys `chat_reasoning_effort` (unset, not sent), `chat_max_tokens` (`4096`) and `chat_reasoning_tokens` (`0`), commented out on the `local` profile.
- **0.29.0**: mirrors spec 0.109.0 (SPEC.md §8.14.1, §16.2): the template lists the `media.faces` block (`engine` `off` by default, `base_url`, `image_height` `720`, `min_score` `0.6`, `min_face_px` `24`, `max_faces_per_frame` `32`, `timeout` `10m`, `timeout_per_media_second` `1.0`).
- **0.28.0**: mirrors spec 0.108.0 (SPEC.md §8.13.1, §16.2): the template lists the `model.synopsis` block (`provider`, `model`; unset means the `chat` binding) and the `media.synopsis` block (`enabled` `false` by default, `prompt` and `final_prompt` unset for the default prompts, `max_input_chars` `200000`, `max_output_tokens` `4096`, `include_captions` `false`).
- **0.27.0**: mirrors spec 0.107.0 (bs-009 0.4.0; SPEC.md §16.2): the template lists
  `server.tls.key_exchange` (`hybrid` by default, or `hybrid_only`).
- **0.26.0**: mirrors spec 0.106.0 (SPEC.md §8.12.1, §16.2): the template lists the `media.onscreen_text` block (`engine` `off` by default, `base_url`, `interval_s` `2.0`, `image_height` `720`, `min_score` `0.6`, `persistent_share` `0.5`, `timeout` `10m`, `timeout_per_media_second` `1.0`).
- **0.25.0**: mirrors spec 0.105.0 (SPEC.md §8.11.1, §16.2): the template lists the `media.captions` block (`enabled` `false` by default, `prompt` unset for the default prompt, `image_height` `720`, `max_images` `1`).
- **0.24.0**: mirrors spec 0.104.0 (SPEC.md §8.1.10, §16.2): the template lists the `model.vision` block (`provider`, `model`); vision is off until `provider` is set and is never auto-selected.
- **0.23.0**: mirrors spec 0.103.0 (SPEC.md §8.10.1, §16.2): the template lists the `media.shots` block (`detector` `off` by default, `threshold` `0.2`, `min_shot_s` `0.5`, `base_url`, `timeout` `10m`, `timeout_per_media_second` `1.0`, `max_keyframe_gap_s` `60`).
- **0.22.0**: mirrors spec 0.102.0 (SPEC.md §8.9.1, §16.2): the template lists the `recognize` block (`provider` `off` by default, `base_url`, `serve_command`, `timeout` `10m`, `timeout_per_media_second` `2.0`), which the reference implementation already reads.
- **0.21.0**: mirrors spec 0.101.0 (SPEC.md §7.11.4, §16.2): the template lists `annotations.name_folds` (default empty), the optional character folds for editorial person ids.
- **0.20.0**: mirrors spec 0.99.0 (bs-002 §7.2, td-004, and the configuration template of SPEC.md §16.2): the `security.secret_patterns` defaults change (the `sk-` key format with a left boundary; a left boundary on `sk_`/`api_`), and the new `security.secret_allow_patterns` list releases the `redir_token` parameter of a YouTube redirect link. `ingest.extractor` lists `pandoc` (missing here since spec 0.31.0) and the new `libreoffice`; the template lists the `ingest.pandoc` block and the new `ingest.libreoffice.{command, timeout_sec}` block.
- **0.19.0**: mirrors spec 0.96.0 (SPEC.md §7.1, §16.2): the template lists `ingest.priority_list` (default empty).
- **0.18.0**: mirrors spec 0.94.0 (SPEC.md §7.1, §16.2): the template lists `ingest.discovery_workers` (default `1`).
- **0.17.0**: mirrors spec 0.91.0 (SPEC.md §8.6.10, §16.2): the template lists `media.subtitles.ttml.layout` (`spans` default, or `divs`) and `media.subtitles.ttml.language_codes` (`bcp47` default, or `iso639_2`).
- **0.16.0**: mirrors spec 0.86.0 (SPEC.md §8.6.14, §16.2): the template lists `media.subtitles.emit.{smil, smil_params, smil_language_codes, ttml_name}` and `media.subtitles.ttml.segmentation`, all off or unchanged by default.
- **0.15.0**: mirrors spec 0.82.0 (SPEC.md §8.2.4, §16.2): the template lists `media.stt.route_retry_after: 24h` (env `DIR2MCP_MEDIA_STT_ROUTE_RETRY_AFTER`), with a pointer to SPEC.md §8.2.4 and §16.2 for its rules.
- **0.14.0**: mirrors spec 0.81.0 (SPEC.md §7.6, §16.2): the template lists `ingest.media_identity: full`; `sampled` hashes the size and three 4 MiB slices of audio/video.
- **0.13.0**: mirrors spec 0.80.0 (SPEC.md §9.4.3, §16.2): the template lists `rag.evidence_threshold: auto`, the calibrated absolute evidence threshold; a number in (0,1] pins it.
- **0.12.0**: mirrors spec 0.79.0 (SPEC.md §8.2.4, §16.2): the template lists `media.stt.on_route_error: fail`, and syncs the 0.72.0 identifier keys (`language_identifier`, `language_probe_sec`, `require_validation`) that were missing here, with the item-scope note.
- **0.11.0**: mirrors spec 0.78.0 (SPEC.md §8.6.14, §16.2): the template lists the `media.subtitles.emit` block (`enabled`, `formats`, `languages`, `policy`, `dir`), opt-in subtitle write-back beside the media; `enabled: false` keeps the old behavior.
- **0.10.0**: mirrors spec 0.77.0 (SPEC.md §16.2): the template lists `ingest.docling.timeout_sec: 3600`. The old default `900` failed a large PDF on a loaded CPU host.
- **0.9.0**: mirrors spec 0.74.0 (SPEC.md §7.4.B, §16.2): the template lists `ingest.docling.timeout_sec: 900`, the time limit for one docling CLI call on one document.
- **0.8.0**: mirrors spec 0.73.0 (SPEC.md §7.2): the `security.path_excludes` example lists `**/.env.local` and `**/.dir2mcp.yaml`, so a copied configuration keeps the server's own config and dotenv files out of the index.
- **0.7.0** — rag: added §16.1.2, prompt rule references. `rag.system_prompt` may
  write `${rag.answer_language_rule}` or `${rag.citation_rule}` in place of a copy
  of the shipped rule. The server expands them on the way to the model, never
  back into the config; an unknown name in the `${rag.*}` namespace is
  `CONFIG_INVALID`; a partial copy of a shipped rule SHOULD warn at load without
  changing behavior. The §16.2 template shows the references (dir2mcp #965).
- **0.6.0** — media: added the `media.stt` sub-block to the 16.2 template. It was
  missing entirely, so `language_providers`, `on_uncovered_language` and `tracks`
  are synced from SPEC.md 16.2 here for the first time, and the two new keys join
  them: `media.stt.min_coverage` (default `0.0`) and
  `media.stt.on_partial_transcript` (`warn|skip`, default `warn`). They set the
  partial-transcript floor of td-003 8.6.13, so a recording whose windowed decode
  covered less than `min_coverage` is either indexed with a warning or dropped as
  `skip_reason=transcript_partial`. `min_coverage: 0.0` keeps the floor off
  (dir2mcp #961).
- **0.4.0** — ingest: `ingest.late_chunking` now names the provider kind that can
  serve it (`kind: tei`, td-001 §8.1.1/§8.1.9), the fallback rule for every other
  embedder, and its mutual exclusion with `retrieval.contextual.enabled`
  (`CONFIG_INVALID`). Template comment only; no new key (dir2mcp #565/#446).
- **0.5.0** — media: added `media.transcript_chunk_sec` (default 40) and
  `media.transcript_chunk_gap_sec` (default 6) to the §16.2 template. They set
  the transcript chunk window of td-003 §8.6.1, the unit retrieval scores and a
  `time`-span citation names. `transcript_chunk_sec: 0` restores one chunk per
  provider segment. Subtitle export keeps the provider segments (dir2mcp #955).
- **0.3.0** — ingest: added `ingest.late_chunking` (opt-in, off by default) to
  the §16.2 template. It is a component of the corpus-lifetime embed identity
  (td-001 §8.1.4; dir2mcp #332/#446), so toggling it is reindex-bound rather than
  a runtime knob.
- **0.2.0** — ingest: documented extractor=auto as best-available-per-format
  (td-004 §B.1) and added `ingest.on_unsupported: lenient|strict` (td-004 §B.2).
- **0.1.0** — Migrated from SPEC.md §16 (Configuration — single file), including
  §16.1 Precedence, §16.1.1 Secret source precedence, and §16.2 the full
  annotated minimal config template. The "secrets are never persisted to the
  snapshot" invariant and the secret-source precedence are preserved verbatim.
  Cross-references in the template comments rewired to stable doc IDs:
  §16.1.1 → secret-source precedence (this doc); §6/§6.3 → bs-008; §7.8 → bs-002;
  §8.1.3/§8.1.4/§8.1.6/§8.5 → td-001; §8.1.7 → td-002; §8.6 (and §8.6.2/.3/.4/.5/
  .6/.8/.10/.11) → td-003. `§15.11` (media clip) retained pending its own doc ID
  (see drift note).
