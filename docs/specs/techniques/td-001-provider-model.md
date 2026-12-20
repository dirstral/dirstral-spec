# td-001: Provider model & capability activation

- **ID:** td-001
- **Version:** 0.18.1
- **Status:** Draft
- **Supersedes:** —
- **Superseded-by:** —
- **Source:** SPEC.md §8.1–§8.5 (excl. §8.1.7 → td-002), §8.8

## Scope

dir2mcp's **provider-agnostic** model: how each model capability
(`embed`, `chat`, `ocr`, `stt`, `tts`, `rerank`) binds to a named **provider
profile**, how a profile maps to an adapter / wire protocol, how providers are
selected (set vs. auto), and how optional providers **activate automatically on
credential presence**. It also covers the OpenAI-compatible **backbone** vs. the
handful of **bespoke native** adapters, the corpus-lifetime embed identity,
asymmetric (input-role) and Matryoshka (configurable-dimension) embeddings,
STT / TTS / rerank provider selection (each an **open** set, not a closed enum),
first-class self-hosted OpenAI-compatible endpoints, and the **detected-language
resolution** rules for representation language.

Two principles govern the whole document: dir2mcp is **best-config-by-default
AND fully provider-swappable**. Mistral is the **default** profile but is **not**
privileged — no provider is — and every runtime capability may be reconfigured
to any provider that can serve it. Multimodal embeddings and media chunking are
split out to **td-002**; audio/video transcription, translation, and subtitles
to **td-003**; structured document extraction to **td-004**.

## Specification (normative)

### 8.1 Provider model (provider-agnostic)

dir2mcp is **provider-agnostic**. Each model capability — `embed`, `chat`,
`ocr`, `stt`, `tts`, `rerank` — binds to a named **provider profile**. Mistral
is the default profile but is **not** privileged. Rationale and full design:
[Design 0001](../../design/0001-multi-provider.md).

#### 8.1.1 Provider profiles

A profile declares a `kind` (the adapter / wire protocol), a `base_url`
(defaulted per kind; overridable), an **optional** `api_key` secret reference
(resolved per bs-011 §16.1.1, never persisted), and per-capability default model
names. A profile with no `api_key` is **credential-less** (e.g. a local
Ollama/vLLM/LM Studio endpoint that requires no key); credential-less profiles
are first-class and count as **eligible** for selection and preflight (8.1.3).
Defined `kind`s:

* `openai` — the OpenAI-compatible **backbone**: OpenAI, OpenRouter, Groq,
  Together, Azure-style, and local Ollama/vLLM/LM Studio — **and Mistral
  chat/embeddings** (`api.mistral.ai` already serves `/v1/chat/completions` and
  `/v1/embeddings`). Endpoints that expose audio also serve STT
  (`/v1/audio/transcriptions`, Whisper / `gpt-4o-transcribe`) and TTS
  (`/v1/audio/speech`) — endpoint-dependent, see 8.1.2. A model that reads
  images also serves image input (8.1.10), endpoint- and model-dependent.
* `mistral` — native `/v1/ocr` (and Voxtral STT); the only genuinely non-OpenAI
  Mistral surface.
* `anthropic` — Messages API (chat, and image input, 8.1.10).
* `gemini` — native embed (**asymmetric** via `taskType`, with Matryoshka output
  dimensionality — see 8.1.5/8.1.6), chat, image input (8.1.10), STT (audio transcription), and TTS.
  The native embed surface (`models/{model}:batchEmbedContents`) is required for
  `taskType`/`outputDimensionality`; STT and TTS likewise use the native
  `models/{model}:generateContent` surface (see 8.2/8.3) — Gemini's
  OpenAI-compatible layer does **not** expose `/v1/audio/*`, so only chat may
  ride the `kind: openai` path. A `gemini` profile MAY alternatively be
  configured as a `kind: openai` profile via Gemini's OpenAI-compatible
  endpoint, which serves chat only and forgoes `taskType` (and thus the
  asymmetric/role behavior).
* `cohere` — embed, chat, and rerank (8.4). Cohere embeddings are **asymmetric**
  (see 8.1.5).
* `elevenlabs` — STT/TTS.
* `tei` — a self-hosted [Hugging Face Text Embeddings
  Inference](https://github.com/huggingface/text-embeddings-inference) server on
  its **native** surface: `POST /embed` (pooled, normalized embeddings),
  `POST /embed_all` (one vector per token, no pooling), `POST /tokenize` (token
  offsets) and `GET /info` (served model, pooling, maximum input length). It is
  the first kind that exposes **token-level embeddings**, so it is the first kind
  that can serve late chunking (§8.1.9). Embed only. Credential-optional: a
  Bearer token is sent only when an `api_key` is configured. No shipped default
  `base_url` (§8.5): the operator declares the endpoint, and the normalized
  endpoint is always a non-empty component of the embed identity (§8.1.4).
  **Transport:** late chunking sends whole documents here, so a `tei` endpoint
  that is not loopback, link-local or private-network MUST use `https`, an
  `api_key` on a plain-`http` remote endpoint is `CONFIG_INVALID`, and the Bearer
  token is sent only to the configured scheme and host (never across a redirect
  that changes either). A TEI server also exposes an OpenAI-compatible
  `/v1/embeddings`; a `kind: openai` profile pointed at it keeps working, but it
  cannot serve late chunking, because that surface returns pooled vectors only.

A `kind: openai` profile MAY also declare the chat request keys
`chat_reasoning_effort`, `chat_max_tokens` and `chat_reasoning_tokens`
(§8.1.11). With none of them set, a chat request is unchanged.

Built-in profiles ship for common providers so operators typically only supply a
credential.

#### 8.1.2 Capability matrix (normative)

| `kind` | embed | chat | vision | ocr | stt | tts | rerank |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| `openai` | ✅ | ✅ | ✅⁴ | ❌ | ✅³ | ✅³ | ❌ |
| `mistral` | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| `anthropic` | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `gemini` | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| `cohere` | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `elevenlabs` | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| `tei` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

Binding a capability to a `kind` whose cell is `❌` MUST be rejected as
`CONFIG_INVALID` (static validation). ³ = `kind: openai` audio (STT/TTS) is
**endpoint-dependent** and cannot be statically validated (an arbitrary
OpenAI-compatible `base_url` may omit `/v1/audio/*`). The adapter implements it;
if the configured endpoint lacks it, the failure surfaces **at first use** as a
provider error — a required STT path fails that ingest item, optional TTS fails
open (8.3) — never as `CONFIG_INVALID`. All other `✅` cells are statically
valid.

⁴ = `kind: openai` vision (8.1.10) is **endpoint- and
model-dependent**: an OpenAI-compatible server accepts image content parts only
for a model that reads images (for example a Qwen-VL model on vLLM). Like ³, it
cannot be statically validated, and a model that rejects images fails **at first
use** as a provider error, never as `CONFIG_INVALID`.

**Extraction is not a cell in this matrix.** Document/image *extraction-engine*
selection (docling / docling-serve / mistral-ocr / pandoc / libreoffice) is a
per-format, fidelity-ordered routing decision owned by
[td-004](td-004-representation-extraction.md) §B.1, not a `kind`-level capability
here: extraction fidelity is per-format and three engines (`docling`, `pandoc`,
`libreoffice`) have no §8.1.1 provider profile. Where an extraction engine *is* an §8 surface,
it binds through the corresponding capability — the `mistral` extraction engine
is the active `ocr` provider (selected per 8.1.3), and the audio extraction path
binds `stt` ([td-004](td-004-representation-extraction.md) §C). No
`extract`/`CapExtract` capability cell is added.

#### 8.1.3 Provider selection

For each capability, with `<cap>.provider`:

1. **Set** → use that profile, validated against 8.1.2. If it is required and the
   profile is not eligible (no credential present **and** not credential-less) →
   `CONFIG_INVALID` with remediation.
2. **Unset (auto)** → select the first profile, by a fixed deterministic
   precedence, that both (a) is **eligible** — a credential is present, or the
   profile is credential-less (e.g. a local endpoint) — and (b) can serve the
   capability. This generalizes the capability-driven activation rule already
   used by rerank (8.4) and STT (8.2).
3. **None qualify** → a *required* capability (`embed`) fails the startup
   preflight; an *optional* one (`rerank`) stays off silently.

#### 8.1.4 Embeddings are a corpus-lifetime invariant

Vectors from different embed providers/models — **or from the same provider/model
served at a different endpoint** — are not comparable. The embed
**identity** — provider, **the normalized embed endpoint `base_url` (8.1.1)**,
per-axis model, **and the requested output dimension**
(8.1.6, recorded as `embed_text_dim`/`embed_code_dim`, df-003 §5.5) — is bound to
the index at first build and recorded in the config snapshot. On load, if the
configured embed identity differs from the index's, the server MUST refuse to mix
vector spaces — either erroring (`CONFIG_INVALID`) or triggering a full reindex.
`embed.provider`/**the normalized `base_url`**/`embed.text_model`/`embed.code_model`/`embed.text_dim`/`embed.code_dim`
— **and the multimodal mode (td-002)**, **the late-chunking mode
(`ingest.late_chunking`)** **and the contextual-retrieval mode
(SPEC §8.1.8)** — are therefore deploy-time, reindex-bound choices;
`chat`/`ocr`/`stt`/`rerank` providers are runtime-swappable. The input role
(8.1.5) is **not** part of this identity.

**The identity tuple (ordered).** The full pipe-delimited identity is
`provider | base_url | text_model | code_model | text_dim | code_dim | multimodal | late_chunking | contextual`.
New fields are **appended**, never inserted, so every extension is a
backward-compatible migration. `contextual` is the terminal field; `late_chunking`
sits between `multimodal` and `contextual`.

`late_chunking` is the literal `on`/`off` rendering of `ingest.late_chunking`
(SPEC §8.1.4, §16; dir2mcp #332/#446). Late chunking embeds the whole document
through a long-context model and pools each chunk's token vectors, so its chunk
vectors are **not** comparable to chunk-then-embed vectors from the same
provider/model — toggling the mode MUST re-derive rather than mix vector spaces.
It is the one component derived from a **config** key rather than a provider
attribute, and it is deliberately conservative: it records the configured flag,
not the runtime token-embedding capability, so it re-derives even where the
graceful chunk-then-embed fallback means no vector changed. A named token
(`on`/`off`) rather than a bare boolean leaves room for future pooling modes
without a further field migration.

`contextual` is `off` when contextual retrieval (SPEC §8.1.8) is disabled or
falls open to `off`, and
otherwise `ctx:<hash>` — a single opaque token hashing a canonical serialization
of **every** context-generation input (generator provider **+ normalized
endpoint**, model, `max_tokens`, `prompt_version`, and the effective prompt text;
an operator prompt override is folded in via its content; and the generator
profile's `chat_reasoning_effort` (§8.1.11), only when it is set, and its
`chat_reasoning_tokens` (§8.1.11), only when it is not `0`, so the token of a
generator with neither key is the token of earlier versions). The hash makes the
nested identity collision-free against the outer `|` delimiter and ensures a
change to **any** generator input re-embeds rather than reusing vectors built
from a different generator. The per-chunk `embedding_mode` (df-003 §5.3) is
**not** part of this identity.

**Migration ladder.** A recorded identity MUST be canonicalized to the current
9-field form, by field count, before comparison; every pre-`base_url` form also
gains an empty `base_url` inserted at position 2 (SPEC §8.1.4):

| Recorded fields | Canonicalization |
|---|---|
| 3 (pre-8.1.6) | insert empty `base_url`, append `0`, `0`, `off`, `off`, `off` |
| 5 (pre-td-002) | insert empty `base_url`, append `off`, `off`, `off` |
| 6 (pre-late-chunking) | insert empty `base_url`, append `off`, `off` |
| 7 (pre-`base_url`) | insert empty `base_url`, append `off` |
| 8 (pre-contextual) | append `off` |
| 9 | unchanged |

Each canonicalized value is exactly what a fresh build with the newer features
disabled computes, so the identities **compare equal** and **no existing corpus
spuriously reindexes** (the migrated string gains components, but the vectors and
the comparison outcome are unchanged). An empty recorded identity (fresh index)
always passes; an unrecognized field count is left unchanged and fails loudly.

**Why `base_url` is part of the identity.** Two profiles with the same `kind` and
model name pointed at **different** endpoints (e.g. two `kind: openai` self-hosted
vLLM/Ollama deployments, or a proxy vs. the hosted API) serve **different** vector
spaces. Without `base_url` in the identity they collapse to one identity and their
vectors can silently mix in a single index — a violation of the "MUST refuse to
mix vector spaces" rule above. Including the endpoint closes that gap.

**`base_url` normalization (normative).** `base_url` enters the identity in
**canonical, normalized** form so that trivially-different-but-equivalent URLs do
not fragment the identity and force needless re-embeds. The recorded value is
computed as follows:
1. **Hosted vendor surface → empty (native kinds).** For a `kind` whose embed
   requests go to a single hosted vendor surface (native `gemini`, `cohere`), an
   effective `base_url` that is unset or equal to **that vendor's hosted
   endpoint** normalizes to the **empty string** `""`. The match is per-**kind**
   (not per-profile-name, unlike rule 2), and every spelling of that surface an
   implementation accepts (e.g. Gemini's native embed base and the
   OpenAI-compatible base it derives from) normalizes alike. A **custom**
   `base_url` on such a profile does **not** normalize away: implementations
   honor it and send the embedding request there, so two custom endpoints can
   serve different vector spaces and MUST NOT compare identity-equal.
2. **Canonical/default → empty.** If the effective `base_url` is unset, or equals
   the built-in profile's shipped canonical `base_url` for that provider (e.g.
   `kind: openai` at `https://api.openai.com/v1`, the default `mistral` profile at
   `https://api.mistral.ai/v1`), it normalizes to `""`. Only an
   operator-**overridden**, non-canonical endpoint (the exact mis-bind case)
   yields a non-empty component.
3. **URL canonicalization** (applied before comparison, for the non-empty case):
   lowercase the scheme and host; remove the default port (`80` for `http`, `443`
   for `https`); strip trailing slash(es) and collapse duplicate slashes in the
   path; **preserve** the remaining path (e.g. `/v1`, which can select a different
   API mount); drop any userinfo, query, and fragment; apply canonical
   percent-/IDN-encoding. The result is compared exactly (path remains
   case-sensitive after host lowercasing).

**`""` is a valid identity component.** The empty string is a first-class,
legitimate value of the `base_url` component, not a sentinel for "unknown".
Consequently an index built **before** this rule — which recorded no `base_url` —
is treated as having `base_url == ""` and remains **valid** on reload against any
provider whose normalized `base_url` is also `""` (all built-in/hosted-default
deployments, per rules 1–2). Only a corpus whose embed endpoint is a
**non-canonical / custom** `base_url` sees a one-time `CONFIG_INVALID`/reindex on
first reload after this change — the correct, bounded safety action, since those
are exactly the corpora previously at risk of silent cross-endpoint mixing. The
same bounded action applies to the native-kind correction in rule 1: hosted
`gemini`/`cohere` corpora are unaffected, a custom native endpoint reindexes once,
and the implementation MUST surface that as the normal identity-mismatch error
rather than a silent re-embed.

**The model components are the EFFECTIVE models (normative).** `text_model` /
`code_model` MUST be the concrete model ids sent on the wire, not the raw
configuration fields — a profile may leave a model unset and let the adapter
substitute its default, and recording the unset field would name no model at all,
leaving the per-axis model fence inert for exactly those profiles. An
implementation MUST treat an **empty recorded** model component as compatible
with whatever concrete model the current identity names for that axis (its
vectors came from the adapter default of the day), provided every other component
matches. That grace is legacy-only and applies to the recorded side only: a
recorded **concrete** model never matches a different one.

#### 8.1.5 Asymmetric embeddings (input role)

Some embedding providers (notably **Cohere** via `input_type`, **Gemini** via
`taskType`, and Voyage) are **asymmetric**: documents and queries MUST be
embedded with a distinct input role to achieve their stated retrieval quality.
Therefore:

* Every embedding call carries an **input role** ∈ {`document`, `query`}:
  corpus/index-time embeddings use `document`; search-time query embeddings use
  `query`. The role is determined by the call site, not by configuration.
* Adapters for asymmetric providers MUST map the role to the provider's
  mechanism. Adapters for symmetric providers (OpenAI, Mistral) MUST accept the
  role and MAY ignore it; behavior MUST NOT differ for symmetric providers.
  * **Cohere**: `input_type=search_document` (role `document`) / `search_query`
    (role `query`).
  * **Gemini** (native embed surface): `taskType` MUST be sent on every call.
    Role `document` → `RETRIEVAL_DOCUMENT`; role `query` → `RETRIEVAL_QUERY`.
    **Code-aware refinement:** when the call uses the configured **code** model
    (`embed.code_model`), role `query` maps to `CODE_RETRIEVAL_QUERY` (code
    documents still embed as `RETRIEVAL_DOCUMENT`, since Gemini has no
    code-specific document task). A `gemini` profile configured as `kind: openai`
    (OpenAI-compatible endpoint) cannot send `taskType` and is therefore treated
    as symmetric.
* The input role is **not** a configuration knob and does not affect the
  corpus-lifetime invariant (8.1.4): the recorded embed identity is provider +
  model + requested dimension (8.1.6), independent of role.
* The reference `Embedder` interface gains the role parameter (a clean, internal,
  pre-1.0 break — no compatibility users); see
  [Design 0001 §5.6](../../design/0001-multi-provider.md).

#### 8.1.6 Configurable embedding dimensionality (Matryoshka / MRL)

Some embedding models (notably **Gemini** `gemini-embedding-001`) are trained
with Matryoshka Representation Learning: a single model emits a high-dimensional
vector (Gemini native **3072**) whose leading prefix MAY be truncated to a
smaller dimension (e.g. **1536**, **768**) with graceful quality degradation.
Therefore:

* `model.embed.text_dim` / `model.embed.code_dim` are **optional** config knobs
  requesting a specific output dimensionality per axis. Omitted ⇒ the model's
  native dimension. The default for `gemini-embedding-001` is its native
  **3072**.
* When a non-native dimension is requested, the adapter MUST (a) request it from
  the provider where supported (e.g. Gemini `outputDimensionality`) and (b)
  **re-normalize** the returned vector to unit L2 length — MRL-truncated vectors
  below the native dimension are not pre-normalized, and the index's cosine/IP
  scoring assumes unit vectors.
* The requested dimension is part of the corpus-lifetime embed identity (8.1.4):
  it is recorded as `embed_text_dim`/`embed_code_dim` (df-003 §5.5), and changing
  it forces a reindex / `CONFIG_INVALID` on mismatched reload, exactly like a
  model change.
* A provider/model that does not support a requested dimension (no MRL, or a
  value its model cannot serve) MUST fail with `CONFIG_INVALID` rather than
  silently ignoring the knob, so an operator never believes a dimension is in
  effect when it is not.

#### 8.1.7 Multimodal embeddings (optional)

Multimodal embeddings — the optional **natively-multimodal** embed mode (text and
media mapped into one shared vector space), the `model.embed.multimodal`
tri-state knob, and media chunking / windowing (standalone image, PDF page,
audio/video time-window) — are specified in **td-002** (migrated from SPEC.md
§8.1.7). The 8.1.2 capability matrix is unchanged: multimodality is a property of
the chosen embed model, not a new capability cell.

#### 8.1.9 Late chunking (optional)

Late chunking embeds a **whole document** once through a long-context model,
obtains one contextualized embedding per **token**, then applies the chunk
boundaries and **mean-pools** the token vectors inside each chunk's span, so each
chunk vector carries document context that chunk-then-embed loses. It is opt-in,
off by default (`ingest.late_chunking`, bs-011) and a component of the embed
identity (§8.1.4). The full normative text is SPEC §8.1.9; the rules it fixes:

- **Capability.** Late chunking needs token-level embeddings **with token
  offsets**. This is an optional property of an embed provider, not a new matrix
  cell; `tei` (§8.1.1) is the first kind that provides it. Any other kind falls
  back to chunk-then-embed per §8.1.4, the fallback and its reason are logged once
  per run, and the mode is never reported active unless the pooling path runs.
- **Persisted inputs.** While the mode is enabled, ingest persists each text
  representation's **document text** (df-003 `representation_texts`) and each
  chunk's **rune span** `[rune_start, rune_end)` into it (df-003 §5.3), in
  Unicode code points. A windowed chunker (raw text, code) records the exact
  trimmed window in the source string; any other chunker records positions in the
  chunks' `text` joined in ordinal order with `\n`.
- **Unit.** One text representation (`raw_text`, `extracted_markdown`, ...): its own
  persisted document text, its own rune coordinates, its own token embedding; a
  chunk is pooled only against its own representation's text.
- **Pooling.** Arithmetic mean of the token vectors whose span overlaps the chunk's
  span (half-open intersection), then **L2-normalized** before indexing. A span no
  token overlaps is embedded chunk-then-embed (per chunk, logged).
- **One vector space.** Pooled corpus vectors and `Embed` query vectors MUST share
  one space. For `tei` this requires a served model with `mean` pooling; the
  adapter reads `GET /info` and MUST NOT return token embeddings otherwise (the
  mode falls back, with a logged reason).
- **TEI wire contract (pinned; authoritative for SPEC §8.1.1/§8.1.9).** Verified
  against the published TEI OpenAPI `1.9.3`; the supported floor is TEI 1.9.
  `GET /info` returns `model_type` as one of `{"classifier": …}`,
  `{"embedding": {"pooling": <string>}}` or `{"reranker": …}`. The adapter requires
  the `embedding` variant with `pooling` equal to `mean`; a classifier or reranker
  variant, any other pooling value, or an `/info` without `model_type` (a server
  older than the floor) all mean "no token embeddings" and the mode falls back with
  a logged reason. `POST /embed_all` takes `{"inputs", "truncate",
  "truncation_direction"}` and returns, per input, an array of per-token float
  vectors (no pooling, no normalization); `POST /tokenize` supplies the token
  offsets the pooling step aligns against a chunk's rune span. `/info` also carries
  `max_input_length`, which bounds the long-document windows below.
- **Long documents.** MAY be split into consecutive non-overlapping token windows
  of at most the model's maximum input length, deterministically. Every window's
  token spans are rebased to document coordinates before pooling, and a
  document's token embedding is one operation: all windows succeed before any of
  its chunks is pooled or indexed, so no partial or mixed pooled vectors are
  written. Windowing is required; a document over the input length is never
  written chunk-then-embed while the rest of the corpus is pooled.
- **Distributed (§8.7).** While the mode is on, embedding jobs are enqueued per
  document representation, not per chunk (SPEC §8.1.9): one worker token-embeds
  the document once and pools every chunk of it, so the no-partial-set guarantee
  holds across the worker pool and a document is never token-embedded once per
  chunk. A per-chunk job for a late-chunked representation is failed, not served.
  §8.7.3 idempotency applies per document job (identical vectors on redelivery).
- **Capability transitions.** The identity records the configured mode (§8.1.4).
  Moving the embed profile's kind between one that exposes token embeddings and
  one that does not, with name, endpoint and models unchanged, is reindex-bound
  like the flag; the once-per-run fallback log makes the state visible, and an
  implementation MAY record the effective mode and refuse to switch it without a
  reindex.
- **Failures.** A transient token-embedding failure leaves the chunks `pending`
  and MUST NOT produce chunk-then-embed vectors; a non-transient one is recorded as
  a terminal failure of every chunk of that document (category + reason; SPEC §7.7,
  §15.6 failed_chunks), never a per-document fallback. No mixed modes: under one
  identity the corpus is all pooled or, by the corpus-wide 8.1.4 capability
  fallback, all chunk-then-embed.
- **Pre-feature rows.** With the mode enabled and a token embedder active, a chunk
  without a persisted rune span or document text is marked
  `embedding_status=error` with a `dir2mcp reindex` remediation, never silently
  embedded chunk-then-embed. Media chunks (td-002) are unaffected.
- **Mutual exclusion.** `ingest.late_chunking: true` with
  `retrieval.contextual.enabled: true` is `CONFIG_INVALID` (SPEC §8.1.8).
- **Distributed workers** (td-005) match the job's `late_chunking` identity
  component as before and read the document text and spans from the shared store;
  a chunk's pooled vector does not depend on which siblings share its batch.

#### 8.1.10 Image input (`vision`, optional)

New in 0.104.0. The `vision` capability is a chat completion whose input holds
one or more **images** next to the text prompt. It serves the per-shot steps
that describe or read keyframes (SPEC.md §8.10.5). Shot captions (SPEC.md
§8.11, new in spec 0.105.0) are the first step that uses it.

**Binding: an explicit choice only.** `vision` is **off** until
`model.vision.provider` names a profile. It is **never auto-selected**, also
when a profile with a vision-capable kind has a credential. This is a
deliberate exception to 8.1.3 step 2: images of a corpus (video frames, which
can show faces) MUST NOT leave the host for a provider that nobody named,
merely because a key for it is present for another capability.

* The model is `model.vision.model`, or else the named profile's
  `vision_model` (8.1.1). A chat model is not assumed to read images, and no
  built-in profile declares a `vision_model`.
* `model.vision.provider` set with no known vision model is `CONFIG_INVALID`,
  and so is a provider whose kind has `❌` in the `vision` column (8.1.2).
* A step that needs `vision` while it is off reports that it is unavailable;
  it does not fall back to another provider.

**Request.** A request is one user turn with the prompt text and the images, in
that order, and no conversation history. Each image is sent **inline**, base64
encoded, in the provider's native shape:

* `openai`: content parts `{"type": "text"}` and
  `{"type": "image_url", "image_url": {"url": "data:<mime>;base64,<data>"}}`;
* `anthropic`: content blocks `{"type": "image", "source": {"type": "base64",
  "media_type": "<mime>", "data": "<data>"}}` after the text block;
* `gemini`: parts `{"inline_data": {"mime_type": "<mime>", "data": "<data>"}}`
  after the text part.

The daemon sends `image/jpeg` or `image/png` only. It MUST bound the images of
one request (the reference implementation sends at most 8 images, and at most
4 MiB for each image after encoding) and reject a larger request before it
sends it. An image is never fetched by URL, so a provider never reads a
location that the corpus did not give it.

**Output cap.** A vision step MAY bound its answer with a per-call cap, as a
`chat` step can (8.1.11). The daemon sends the cap in the field of the kind:
for `openai`, the cap field of the chat path (the reference implementation
sends `max_completion_tokens`, and `max_tokens` to a server that refuses it);
`max_tokens` for `anthropic`; and `generationConfig.maxOutputTokens` for
`gemini`. A vision request with no cap of its own sends what earlier versions
sent: `4096` for `openai` and `anthropic`, and no cap for `gemini` (the
model's own limit applies). Shot captions bound their answer with
`media.captions.max_output_tokens` when it is set (SPEC.md §8.11.1). With the key unset,
a caption request has no cap of its own (SPEC.md §8.11.3). The chat request keys of
8.1.11 do not change a vision cap.

**Response.** The text of the first answer, as for `chat`. An empty answer is a
valid answer. An answer that stopped at the cap is not a valid answer, because
it is cut: the provider reports it with `finish_reason` `length` (`openai`),
`stop_reason` `max_tokens` (`anthropic`) or `finishReason` `MAX_TOKENS`
(`gemini`). It is a provider error with the codes of the chat path. It is not
retryable, because the same request stops again. Its message names the cap
that the daemon sent, or says that it sent none. A model that rejects images, an HTTP error and a body that does
not decode are provider errors, with the codes of the chat path (df-008 §14.5).

**Identity.** The vision provider, the normalized `base_url` and the model are
part of the derivation identity (td-003 §8.6.7) of every output that a vision step
produces, together with that step's own prompt. A change re-derives those
outputs only. `vision` is **not** part of the embed identity (8.1.4): it is
runtime-swappable, like `chat`.

**Privacy.** Images leave the host for a cloud provider in the same way as text
does for `chat`. A deployment that must not send pixels out binds `vision` to a
local endpoint (8.5), or leaves it off. Every step that uses it is off by
default.

#### 8.1.11 Chat request budget and reasoning effort (`kind: openai`, optional)

New in 0.110.0. A reasoning model (a "thinking" model) can write reasoning
before its answer. Behind an OpenAI-compatible endpoint, the server can return
that reasoning in a separate message field (for example `reasoning` or
`reasoning_content`), and the reasoning tokens count against the cap of the
completion. When the reasoning uses the whole cap, the answer text is empty. A
step with a short cap (for example the hypothetical document of a query
transform) then fails on every call, and a long answer can fail too. Three
optional profile keys let an operator run such a model: they set its reasoning
effort, set the output budget, and give each completion room for the
reasoning.

**Keys.** A `kind: openai` profile (8.1.1) MAY declare:

| Key | Default | Meaning |
|---|---|---|
| `chat_reasoning_effort` | unset | The reasoning effort of every `chat` completion of the profile. The daemon sends it as the request field `reasoning_effort`. Unset: the daemon does not send the field. |
| `chat_max_tokens` | `4096` | The output budget of a `chat` completion that has no cap of its own (below). |
| `chat_reasoning_tokens` | `0` | An allowance for the reasoning. The daemon adds it to the cap of every `chat` completion of the profile. |

* **Scope.** The keys apply to the `chat` capability of the profile, that is to
  every chat completion that a client of that profile sends, whichever step
  sends it: the `ask` answer, a query transform, contextual retrieval (SPEC §8.1.8),
  a summary (bs-003 §9.7), a translation (td-003 §8.6.2), and the synopsis
  (SPEC §8.13) when its binding names the profile. They do not apply to
  `vision` (8.1.10): a vision request has its own cap (8.1.10). They have no
  environment variable and no flag.
* **The effort value is passed through.** Servers accept different values (for
  example `none`, `low`, `high`, or a number), and a value that one server
  accepts, another can refuse. The daemon does not enumerate the values. It
  sends the configured value verbatim, as a JSON string. A value is a token of
  1 to 32 characters from `A`-`Z`, `a`-`z`, `0`-`9`, `_` and `-`. A YAML
  integer is accepted as its decimal string (`50` and `"50"` are the same
  value).
* **The cap of a completion.** A step that bounds its own answer has a
  per-call cap (in the reference implementation, 256 tokens for the
  hypothetical document of HyDE, 128 for a cross-lingual query variant,
  `retrieval.contextual.max_tokens` for a context,
  `media.synopsis.max_output_tokens` for a synopsis and
  `media.captions.max_output_tokens` for a shot caption). Every other
  completion (for example the `ask` answer) uses `chat_max_tokens`. The cap
  that the daemon sends is that value plus `chat_reasoning_tokens`. A shot
  caption is a `vision` completion, not a `chat` completion, so the daemon
  sends its cap with no allowance (8.1.10). `chat_max_tokens` does not change
  a per-call cap. With the defaults every cap is the cap of
  earlier versions, and with no key set a request is unchanged byte for byte.
  Example: `chat_reasoning_tokens: 4096` gives a HyDE cap of 4352 and an `ask`
  cap of 8192.
* An operator SHOULD set `chat_reasoning_tokens` only for a model that
  reasons. On a model that does not reason, the allowance lets an answer run
  past the cap of its step.

**Validation.** These configurations are `CONFIG_INVALID` at load. The message
names the profile and the key:

* one of the keys on a profile whose kind is not `openai`;
* a `chat_reasoning_effort` that is set but empty or holds only white space,
  that is not a token as above, or that is a YAML value other than a string or
  an integer;
* a `chat_max_tokens` less than `1`;
* a `chat_reasoning_tokens` less than `0`.

A YAML null is the same as an absent key.

**A server that refuses the effort.** A server can answer HTTP 400 and name
`reasoning_effort` as the parameter that it refuses (in a structured `param`
field, or in a rejection phrase that the name follows). It can refuse the
field (it does not know it) or the value (it does not accept that value for
the model). Both are a refusal, and a refusal is not a failure of the call.
The daemon sends the request once more without the field. It remembers the
refusal for that endpoint, model and value for the rest of the process, so
later completions with that value go without the field. A completion with
another value (for example from another profile on the same endpoint and
model) still sends its own value. The daemon logs one warning for each
endpoint, model and value. The warning names the profile, the parameter and
the value. It MUST NOT carry the error body, because a server can echo request
content in it. A 400 that does not name the parameter stays a provider error
of the chat path (df-008 §14.5).

**The budget ran out before the answer.** A completion with an empty answer
text and `finish_reason` `length` is a provider error, with the codes of the
chat path (df-008 §14.5). It is not retryable, because the same request runs out
again. Its message:

* MUST say that the output budget ran out before any answer text;
* MUST name the cap that the daemon sent;
* MUST name `chat_reasoning_effort` and `chat_reasoning_tokens` as the
  remedies;
* SHOULD say so when the message of the response carries a reasoning field.

The error and every log line MUST NOT carry the reasoning text.

**Identity.** `chat_reasoning_effort` changes the text that a model writes, so
it is a generator input. `chat_reasoning_tokens` changes the cap that the
daemon sends, and the cap is a generator input too: on a model that writes
less reasoning than the allowance, the answer can use the rest. Both keys join
each identity that already names the cap of a chat completion: the
context-generator identity of contextual retrieval (8.1.4, td-003 §8.6.7) and
the synopsis identity (SPEC §8.13.7). Each joins as one more field, the effort
only when it is set and the allowance only when it is not `0`. Thus an
identity recorded before 0.110.0, and the identity of a profile with neither
key, stay equal: no corpus re-embeds and no synopsis is requested again on
upgrade. An identity that names no cap (the derivation identity `{capability,
provider, model, version, language}` of td-003 §8.6.7, the summary generator
identity) does not name these keys either. The identity records the
configured effort, also when the server refused it.

`chat_max_tokens` is not part of any identity. It applies only to a completion
that has no cap of its own, and no identity that names a cap covers such a
completion.

**Operator guidance (non-normative).** For a thinking model behind an
OpenAI-compatible endpoint, first find the effort values that the server
accepts. When one of them turns the reasoning off (often `none`), set it: the
caps then hold as before. When the server can only reduce the reasoning (for
example `low`), set that effort and an allowance, for example
`chat_reasoning_tokens: 4096`.

### 8.2 STT providers

* STT provider is selected per 8.1.3 among STT-capable profiles (8.1.2):
  **Mistral** (Voxtral), **ElevenLabs** (Scribe), **OpenAI** (Whisper /
  `gpt-4o-transcribe`), **Gemini**. Default profile: **Mistral**. The set of
  STT-capable providers is **open** (not a closed enum) — any profile whose
  `kind` carries the `stt` capability (8.1.2) qualifies.
* Outputs MUST be normalized to the same `transcript` representation format
  regardless of provider.
* **A response with no speech is a result, not an error (normative).** An STT
  provider can return a well-formed response for audio that holds no speech. For
  example, an OpenAI-compatible server returns `{"text":"","segments":[]}` for a
  clip that holds only music or ambient sound. Such a response is a **no-speech
  result**: a successful decode that found no speech. A response is a no-speech
  result when all of these are true:
  * it parses and is not malformed (the rules below);
  * it has a text field, a segments field, or both;
  * its text is empty or holds only whitespace (an absent text field counts
    as empty, so `{"segments":[]}` is a no-speech result);
  * it holds no segment whose text holds more than whitespace (zero segments
    is the usual case).

  The implementation MUST NOT treat a no-speech result as a transport or
  provider error. It is not a failed window
  ([td-003](td-003-transcription-translation-subtitles.md) §8.6.13), it does not
  trigger `media.stt.on_route_error` (§8.2.4), and it does not advance a
  candidate list (§8.2.3). A response that does not parse, or that has neither a
  text field nor a segments field, is malformed and stays a provider error. A response is
  also malformed when its `text` is present and not a string, when its
  `segments` is present and not an array, or when a segment is not an object or
  has a `text` that is present and not a string. A `words` field (top level
  or inside a segment) that is present and not an array is also malformed; a JSON
  `null` there counts as an absent field, because a server with an optional
  word list sends it when word timing is off. A
  response is also malformed
  when a segment has a `start` or an `end` but no `text`: the decoder reports a
  timed range of speech that the text does not hold. A response is
  also malformed when it carries timed words (a top-level `words` array or a
  `words` array inside a segment, with at least one entry) but no text anywhere in
  the response (the text field and the text of every segment are absent, empty
  or hold only whitespace): the
  decoder reports speech that the text does not hold. A malformed response is never
  a no-speech result, so it never becomes a durable `no_speech` skip.
  td-003 §8.6.6 and §8.6.13 say what a no-speech result does to the transcript
  and to the document (`no_speech`). A sidecar (td-003 §8.6.4) still replaces
  STT, so these rules never apply to a document whose transcript comes from a
  sidecar.
* **Gemini** transcribes via the native `models/{model}:generateContent` surface:
  the audio is sent as an inline-data part (base64, with its MIME type) alongside
  a transcription instruction, and the model's text output is the transcript.
  That generated text is the text field of the normalized response, and
  normalization runs before the no-speech test above, so empty or
  whitespace-only generated text is a no-speech result, not a malformed
  response. A response with no candidate has no text field and is malformed.
  A candidate with no text, or with only whitespace, that did not finish
  normally (a `finishReason`
  other than `STOP`, for example a safety block or a token limit) is a
  provider error, not a no-speech result: the model did not complete the
  transcription. This rule covers only a candidate with no text or only
  whitespace; the handling of a candidate that holds other text and did not
  finish normally is unchanged by
  this version.
  Gemini's OpenAI-compatible layer exposes no `/v1/audio/transcriptions`, so the
  native surface is required (a `kind: openai` Gemini profile is therefore not
  STT-capable). The `stt_model` (default `gemini-2.5-flash`) and optional
  `stt_language` apply as for other providers.

#### 8.2.2 Per-window language identification and routing (optional)

SPEC.md §8.2.1 resolves one source language per item and routes the whole item
on it, which decodes a recording that changes language inside itself under one
language for its whole length. SPEC.md §8.2.2 (0.71.0) makes resolution,
`language_providers` routing and the honest-coverage floor available per
decode window (td-003 §8.6.13) behind `media.stt.language_scope: item | window`
(default `item`). A low-confidence window inherits the preceding window's
language (`language_source: inherited`); `on_uncovered_language: skip` refuses a
window rather than the item; the transcript records `coverage.languages[]` and
`coverage.refused[]`; a segment in another language records `language` in its
span `extra_json`; a chunk window closes at a language change. No language list
ships and no model is trained. Until this document is Stable, SPEC.md §8.2.2 is
the authoritative text.

#### 8.2.3 Language identifier and candidate routes (optional)

SPEC.md §8.2.3 (0.72.0) adds `media.stt.language_identifier`, an STT-capable
profile used only for the language it reports, which outranks a decoder's own
report; ordered-list values for `language_providers`, where under `window` a
refused window falls through to the next candidate; and `stt_validation`
records on a profile, enforced by `media.stt.require_validation`. No capability
cell is added: the identifier binds through `stt`. Until this document is
Stable, SPEC.md §8.2.3 is the authoritative text.

#### 8.2.4 Item-scope identifier and route fallback (optional)

SPEC.md §8.2.4 (0.79.0) runs the identifier under the default `item` scope,
before transcription, on a probe of at most `language_probe_sec`, and routes the
item through `language_providers` on its answer; no signal leaves item behavior
unchanged. `media.stt.on_route_error: fail | default` (default `fail`) lets a
route candidate that fails with a transport or provider error be replaced once
by the default STT profile, recorded as `fallback_from` (window) or
`route_fallback_from` (item). A `language_providers` key with a malformed
primary subtag is `CONFIG_INVALID`, and `dir2mcp doctor` reports the resolved
route table as `stt_routes`. Until this document is Stable, SPEC.md §8.2.4 is
the authoritative text.

Spec 0.82.0 adds rules for when a route-fallback transcript is decoded again
(`media.stt.route_retry_after`, `route_fallback_at`, `route_fallback_by`). See
SPEC.md §8.2.4, the authoritative text.

Spec 0.115.0 adds `decoded_by` to the transcript `meta_json`: `<profile>|<model>`,
the STT profile and model that decoded the text. A machine STT transcript
records it when one profile decoded the whole transcript, with or without a
route. Since 0.115.1 it is recorded only when the model of that profile is
known; a profile that binds no STT model leaves it absent, never `<profile>|`.
Under `window` it is recorded only when every `coverage.languages` entry names
the same `route`. `provider` and `model` keep their meaning (the active STT
identity), and `decoded_by` is not part of the derivation identity. A reader
that names the engine of a transcript uses `decoded_by` first. See SPEC.md
§8.2.4, the authoritative text.

Spec 0.99.0: a no-speech result (§8.2) from the language identifier that
reports no language is no signal, under `item` and under `window` (SPEC.md
§8.2.3, §8.2.4). An identifier response with empty text that reports a language
at or above the implementation's confidence floor is still a signal (a report
below the floor is no signal, as SPEC.md §8.2.3 states): the identifier's text is discarded in any case. Under `item`,
on no signal the default profile decodes the item. When that decode is also a
no-speech result, the document outcome follows the conditions of td-003
§8.6.13: the skip reason `no_speech` applies only when the document has no other
searchable representation. Under `window`,
resolution continues per window down the SPEC.md §8.2.3 precedence (decoder
report, then text) and the §8.2.2 continuity rule applies.

### 8.3 Note on TTS

* TTS is optional and not required for core retrieval/inspection functionality.
* When used, the TTS provider is selected per 8.1.3 among TTS-capable profiles
  (8.1.2): **ElevenLabs**, **OpenAI** (`/v1/audio/speech`), **Gemini**. As with
  STT, the set of TTS-capable providers is **open**, not a closed enum.
* It must remain additive and must not break non-TTS workflows; a TTS provider
  error fails open (the workflow proceeds without audio).
* **Gemini** synthesizes via the native `models/{model}:generateContent` surface
  with `generationConfig.responseModalities: ["AUDIO"]` and a `speechConfig`
  voice (`tts_voice`, default `Kore`); the TTS model is `tts_model` (default
  `gemini-2.5-flash-preview-tts`). Gemini returns raw single-channel PCM (signed
  16-bit little-endian, 24 kHz) as inline data; the adapter MUST wrap it in a
  self-describing container (WAV) so the bytes are directly playable, matching
  the ready-to-play audio the ElevenLabs/OpenAI adapters return. Gemini's
  OpenAI-compatible layer exposes no `/v1/audio/speech`, so the native surface is
  required.

### 8.4 Rerank providers (optional)

* Reranking is **optional** and **capability-driven**: it activates automatically
  when a rerank provider credential is present and is disabled otherwise. No
  explicit enable flag is required (this mirrors how embedding/OCR providers
  activate on credential presence under the server-first preflight model).
* `rerank.enabled` is an **optional override**, not the activation switch:
  * unset → auto (reranking on **iff** a credential is present);
  * `false` → force reranking **off** even when a credential is present;
  * `true` → require reranking — if no credential is present the server MUST fall
    back (fail-open) and SHOULD emit a warning.
* Optional rerank provider: **Cohere** (`POST /v2/rerank`, default model
  `rerank-v3.5`). The set of rerank-capable providers is **open** (not a closed
  enum) — any profile whose `kind` carries the `rerank` capability (8.1.2)
  qualifies.
* When active, the reranker re-scores the fused candidate pool before truncation
  to `k` (see bs-003 §9.1.1).
* Reranking MUST be **fail-open**: any provider error (missing key, network
  failure, non-2xx) falls back to the pre-rerank fused order and MUST NOT fail
  the query.
* The rerank API key follows the same secret-source rules as other provider
  credentials (bs-011 §16.1.1) and MUST NOT be persisted to the config snapshot.

### 8.5 Self-hosted / OpenAI-compatible provider endpoints

A **self-hosted model server** is a **first-class provider** when it conforms to
the OpenAI-compatible contract: it is declared as a `kind: openai` profile
(8.1.1) whose `base_url` points at the self-hosted endpoint. **No new `kind` is
introduced** — a self-hosted server is just an `openai`-kind profile on a
non-OpenAI `base_url`, exactly like Ollama/vLLM/LM Studio already are (8.1.1).

* **Credential-less by default.** A self-hosted endpoint on a trusted network MAY
  have **no `api_key`** and is therefore credential-less (8.1.1).
  Credential-less self-hosted profiles are still **eligible** for selection and
  auto-selection (8.1.3) and pass preflight — they are not second-class.
* **Capability mapping** (which OpenAI-compatible route serves each capability):
  * **embed** → `POST /v1/embeddings` (e.g. Hugging Face TEI, vLLM, Infinity).
  * **chat** → `POST /v1/chat/completions`.
  * **stt** → `POST /v1/audio/transcriptions` (e.g. a faster-whisper or
    whisper.cpp server). As with any `kind: openai` audio route, STT here is
    **endpoint-dependent** and **validated at first use** (8.1.2 footnote ³), not
    statically rejected — an arbitrary self-hosted `base_url` may or may not
    expose `/v1/audio/transcriptions`, and that can only be known when it is
    called.
  * **ocr** has **no OpenAI analog** — OCR is a bespoke surface (8.1.2 shows
    `ocr` as `❌` for `kind: openai`); a self-hosted OCR server is not reachable
    through this contract.
* **Embed identity.** A self-hosted **embed** endpoint is bound by the
  corpus-lifetime embed identity (8.1.4) like any other embed provider: changing
  the self-hosted embed model (or its endpoint such that the model changes)
  forces a reindex / `CONFIG_INVALID` on mismatch.
* **STT normalization.** A self-hosted STT response is normalized to the
  `transcript` representation as defined in **td-003** (transcript
  representation, timestamps, language) — this section does not re-define it; see
  td-003 §8.6.1.
* **No shipped defaults.** dir2mcp ships **no per-deployment default and no
  built-in self-hosted profile** — there is no canonical self-hosted `base_url`
  to guess. The operator MUST declare the self-hosted profile explicitly in
  config (bs-011 §16.2).

### 8.8 Detected-language resolution (representation language)

A representation's recorded language (df-003 §5.2 `language`, `language_source`,
`language_confidence`) enables multilingual-corpus filtering and per-language
retrieval (bs-003 §9.5). Recording it is **optional, additive, and best-effort**;
it MUST NOT make ingestion fail.

* **Auto-detect by default; pin optional.** Language detection is **on by default
  and best-effort**: an implementation SHOULD record a representation's language
  when it can determine one (a `transcript` already does, td-003 §8.6.2; OCR and
  plain text MAY add it). An operator MAY pin the language (`media.language` /
  per-provider `stt_language`, bs-011 §16.2; an analogous pin for non-media text
  is implementation-defined and optional). No fixed or default language is
  assumed — the surface is general-purpose and language-agnostic.
* **Resolution precedence.** When more than one signal is available, the recorded
  effective `language` MUST be resolved deterministically with this precedence,
  and `language_source` MUST record which signal won:
  1. **`configured`** — an explicit operator pin always wins (bs-011 §16.2).
  2. **`declared`** — a language asserted by the source itself (sidecar suffix
     td-003 §8.6.4, document/track language tag, OCR-provider-reported language).
  3. **`detected`** — an auto-detector's best-effort result.
  A translated transcript's effective `language` is its **target** language
  (td-003 §8.6.2), recorded independently of the above.
* **Graceful degradation (absent ⇒ unknown, never an error).** When no signal is
  available — no pin, no declaration, and detection is unavailable, fails, or
  returns below a configured confidence floor — the representation records **no**
  `language` and is treated as **unknown language**. Unknown is a first-class,
  non-error state: ingestion, indexing, retrieval, and citation all proceed
  exactly as today; only per-language filtering (bs-003 §9.5) is affected.
* **Confidence floor (optional).** An implementation MAY apply a configured
  minimum confidence at detection time and decline to record a low-confidence
  `detected` language (leaving it unknown). Once a `language` value is written it
  is authoritative for retrieval matching (bs-003 §9.5); `language_confidence` is
  informational and MUST NOT be re-applied as a filter at query time.
* **Stability & re-derivation.** Detection MUST be deterministic for identical
  input + detector so the recorded language is stable across re-indexing. A
  `configured` or `declared` language is part of a representation's derivation
  identity (td-003 §8.6.7): a pin change re-derives the item. A `detected`
  language is **not** part of the identity: a pure detector change MAY refresh
  `language` opportunistically without forcing re-embedding (language metadata
  does not change chunk `text`).
* **Pin key and sampled detection (spec 0.85.0).** `media.language` (alias
  `media.stt.language`) fills the `stt_language` of each profile that sets none,
  and a profile's own `stt_language` wins. Both keys set with different values
  is `CONFIG_INVALID`. A detector that reads a bounded
  amount of a long text samples it across its length and votes; it never reads
  only the start. SPEC.md §8.8 holds the rules.

## Changelog

- **0.18.1**: mirrors spec 0.115.1: `decoded_by` is recorded only when the model of the decoding profile is known; a profile with no STT model leaves it absent.
- **0.18.0**: mirrors spec 0.115.0: §8.2.4 a pointer to the `decoded_by` transcript field (the STT profile and model that decoded the text; not part of the identity; readers use it before `provider`/`model`).
- **0.17.0**: mirrors spec 0.114.0: §8.1.10 gains the output cap of a vision request (the cap field of the chat path for `openai`, `max_tokens` for `anthropic`, `generationConfig.maxOutputTokens` for `gemini`; a request with no cap of its own sends `4096`, or no cap for `gemini`, as before). Shot captions send `media.captions.max_output_tokens` when it is set (SPEC.md §8.11.1). An answer that stopped at the cap is a provider error, not a valid answer. §8.1.11 lists the caption cap with the per-call caps; the chat request keys still do not apply to `vision`, so no allowance is added to it.
- **0.15.0**: mirrors spec 0.110.0: §8.1.11 (new) the optional `kind: openai` chat request keys `chat_reasoning_effort` (passed through as `reasoning_effort`; unset = not sent), `chat_max_tokens` (default `4096`, the budget of a completion with no cap of its own) and `chat_reasoning_tokens` (default `0`, added to every cap); validation, a server refusal of the field or its value (one retry without it, remembered for the endpoint, model and value, one warning), the clear error for an answer budget that ran out, and the identity rule (the effort when set and the allowance when not `0` join the contextual and synopsis identities; `chat_max_tokens` joins none). §8.1.1 names the keys. §8.1.4: the contextual generator token covers the effort when set and the allowance when not `0`.
- **0.14.0**: mirrors spec 0.105.0: §8.1.10 names shot captions (SPEC.md §8.11) as the first step that uses `vision`. No change to the capability.
- **0.13.0**: mirrors spec 0.104.0: §8.1.2 gains the `vision` column (footnote ⁴: `kind: openai` vision is endpoint- and model-dependent); §8.1.10 (new) image input: an explicit binding only (never auto-selected), inline base64 request shapes per kind, the request bound, errors, identity and privacy.
- **0.12.0**: §8.2 (spec 0.99.0): a well-formed STT response with empty text and no segment that holds text is a **no-speech result**, a successful decode, not a provider error; a malformed response stays an error. §8.2.3/§8.2.4: a no-speech identifier response that reports no language is no signal. §8.1.2: the extraction-engine list names `libreoffice`. A segment with a `start` or an `end` but no `text` is malformed. The Gemini generated text is the text field of the normalized response.
- **0.11.0**: §8.8 (spec 0.85.0): pointers to the `media.language` pin rules and
  the sampled-detection rule for a long text.

- **0.10.0**: §8.2.4 (spec 0.82.0): a pointer to the SPEC.md §8.2.4 rules for
  a route-fallback transcript.
- **0.9.0**: §8.2.4 added (spec 0.79.0): the identifier under `item` scope, the
  `on_route_error` route fallback, the `language_providers` key check and the
  `doctor` `stt_routes` report. Pointer to SPEC.md §8.2.4.
- **0.8.0**: §8.2.3 added (spec 0.72.0): language identifier binding, candidate
  route lists and validation records, optional and off by default. Pointer to the
  authoritative SPEC.md text.
- **0.7.0**: §8.2.2 added (spec 0.71.0): per-window language identification and
  routing, optional and off by default (`media.stt.language_scope`). Pointer to
  the authoritative SPEC.md text; the recording shape lives in td-003 §8.6.13.
- **0.6.0** — §8.1.1/§8.1.2: added the `tei` kind (self-hosted Hugging Face Text
  Embeddings Inference on its native surface; embed only; credential-optional),
  the first kind that exposes token-level embeddings. §8.1.9 (new): the
  late-chunking runtime contract that §8.1.4 only referenced: the
  token-embedding capability, the persisted document text and rune spans
  (df-003), mean pooling with L2 normalization, the one-vector-space requirement
  (`tei` needs `mean` pooling), long-document windowing, failure classification,
  pre-feature rows, mutual exclusion with contextual retrieval, and the
  distributed-worker rule. Unblocks dir2mcp #565/#446 (the pooling path was a
  library with no production caller and no provider).
  Pinned the TEI wire contract (OpenAPI 1.9.3: `/info` `model_type.embedding.pooling`,
  `/embed_all`, `/tokenize`, floor TEI 1.9) and made late-chunking jobs per document
  representation under §8.7 (document ownership; per-chunk jobs are failed).
- **0.5.0** — §8.1.4: recorded `late_chunking` as the 8th embed-identity field,
  between `multimodal` and `contextual` (SPEC §8.1.4; dir2mcp #332/#446). The
  reference implementation has recorded it since #446 but it was never specified,
  so the documented tuple and the shipped one had diverged on the 8th slot.
  Documents why the mode is corpus-lifetime (context-pooled vectors are not
  comparable to chunk-then-embed vectors), that it uniquely derives from a config
  key, the conservative config-not-capability gate, the `on`/`off` named token,
  and the full field-count migration ladder (3/5/6/7/8 ⇒ 9). Mirrors the §6.4
  tuple in bs-008.
- **0.4.0** — §8.1.4: appended `contextual` as the terminal embed-identity field
  for contextual retrieval (SPEC §8.1.8; dir2mcp #330). Documented the ordered
  identity tuple, the deterministic no-reindex append (`…|multimodal` ⇒
  `…|multimodal|off`, which compares equal to a fresh contextual-off build), and
  that the enabled value is a `ctx:<hash>` token over the full generator identity
  (provider+endpoint, model, max_tokens, prompt_version, effective prompt).
  Mirrors the §6.4 tuple in bs-008 and the SPEC §8.1.4 amendment.
- **0.3.0** — §8.1.2: clarified that document/image extraction-engine selection
  is a td-004 §B.1 routing decision, not a capability cell here; the `mistral`
  extraction engine binds the `ocr` capability (§8.1.3). No matrix cell added.
- **0.2.0** — Added the normalized embed endpoint `base_url` to the
  corpus-lifetime embed identity in §8.1.4, with normalization rules
  (not-meaningful/default → empty; scheme/host/port/trailing-slash
  canonicalization) and the back-compat rule that pre-existing indexes with no
  recorded `base_url` are treated as `""` and stay valid. Mirrors the §6.4 tuple
  in bs-008. Unblocks dir2mcp #560.
- **0.1.0** — Migrated from SPEC.md §8.1–§8.5 and §8.8. §8.1.7 (multimodal
  embeddings & media chunking) is **not** included here — it moves to td-002, and
  8.1.7 is replaced by a one-line pointer. §8.6 (→td-003) and §8.7 (→td-005) are
  out of scope. Cross-references rewired to stable doc IDs: §1→df-000; §5→df-003
  (incl. §5.2/§5.5); §6→bs-008; §7→bs-002; §7.4→td-004; §8.1.7→td-002; §8.6→td-003
  (incl. §8.6.1/§8.6.2/§8.6.4/§8.6.7); §8.7→td-005; §9→bs-003 (incl. §9.1.1/§9.5);
  §14→df-008; §16→bs-011 (incl. §16.1.1/§16.2). Internal §8.x cross-references are
  preserved as in-document section numbers; the `Design 0001` link is repointed to
  `../../design/0001-multi-provider.md`. Added explicit "open set, not a closed
  enum" notes to the STT/TTS/rerank provider lists (faithful to §8.1.3's
  auto-selection semantics).
