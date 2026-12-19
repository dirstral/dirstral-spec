# td-003: Transcription, translation & subtitles

- **ID:** td-003
- **Version:** 0.20.0
- **Status:** Draft
- **Supersedes:** —
- **Superseded-by:** —
- **Source:** SPEC.md §8.6

## Scope

This document defines the normative contract for the media surface that absorbs
the retired `livevtt archive_transcriber` (dir2mcp #251): transcript
representation and timing, source-language detection and optional translation,
subtitle export (VTT/SRT always; TTML/SMIL optional), subtitle sidecar
ingestion, multi-rendition selection, the degenerate-output quality gate,
representation derivation identity / re-derivation, optional speaker
diarization, word-level timing, bilingual broadcast packaging, and the optional
two-phase batch ingest with progress reporting and a resumable run manifest,
and opt-in subtitle write-back beside the media (§8.6.14).

**Status: Planned.** Implementation lands in follow-up dir2mcp code PRs once this
spec change is merged. The contract is **domain-general**: it carries **no**
language- or broadcaster-specific behavior (no built-in language list, no default
target language, no station-specific rules). It refines the audio/STT path
(td-004, §7.4.C) and adds translation and subtitle surfaces. All behavior is
deterministic so citations and exports are stable across re-indexing.

The transcript `meta_json` and diarization speaker fields are stored per the
df-003 SQLite schema; the timed provenance coordinate is the df-005 `Span`
(`kind: "time"`).

> Internal `§8.6.x` references below point to the correspondingly numbered
> subsection of this document. External `§N` references have been rewired to
> stable doc IDs (see Changelog).

## Specification (normative)

### 8.6.1 Transcript representation and timing

* A transcript is a `transcript` representation (df-003 §5.2), `index_kind=text`,
  organized into **time-spanned segments** (`time` spans, `start_ms`/`end_ms`,
  df-005).
* **Per-segment timestamps MUST** be stored when the provider returns them.
* **Per-word timestamps MAY** be stored when available, in the segment span's
  `extra_json` as a `words` array of `{t, d, w}` (`t` = start ms, `d` = duration
  ms, `w` = word). Word timing is **metadata only**: it MUST NOT create extra
  chunks and MUST NOT change the chunk `text`. Provider-response normalization
  into this shape and the optional surfacing of word granularity in spans and
  citations are defined in §8.6.9; word-level timing is always optional and
  graceful-degrade.
* **No-timestamp fallback.** When a provider returns no timing, the transcript
  falls back to text-size chunking (td-004 §7.4.C) and the segments MUST be
  flagged `timing: "estimated"` (in `meta_json` and/or span `extra_json`), so
  consumers know the spans are not provider-authoritative.
* **Deterministic windowing.** Segment/window boundaries MUST be deterministic so
  `time`-span citations are stable across re-indexing (consistent with td-002
  windowing).
* **Transcript chunk window.** A **transcript segment** is the unit the
  transcript arrives in: one breath group of about eight seconds from an STT
  provider, or one authored cue from a subtitle sidecar (§8.6.4). Either is too
  fine a retrieval unit for a spoken recording: a sentence splits across two
  chunks, and a retrieved set of ten chunks covers eighty seconds of a three-hour
  recording. An implementation **MUST** therefore merge consecutive transcript
  segments into **chunk windows** under three rules, two of them
  operator-configurable (`media.transcript_chunk_sec`,
  `media.transcript_chunk_gap_sec`, bs-011):
  * a window closes when adding the next segment would make it longer than
    `transcript_chunk_sec`;
  * a window closes when the silence before the next segment is longer than
    `transcript_chunk_gap_sec`, so a window does not span a pause;
  * a window closes at a **speaker change** (§8.6.8), which is already a chunk
    boundary. A window that crossed one would attribute a chunk to a speaker who
    did not say half of it;
  * a window closes at a **language change** (SPEC.md §8.2.2, under
    `media.stt.language_scope: window`): a chunk has one language, so the
    segment's recorded `language` is also the chunk's.

  The window's span keeps the **first segment's `start_ms` and the last
  segment's `end_ms`**, and the window's `text` is the member segments' text
  joined by a single space. This is the transcript **chunk** unit: it is the unit
  a `time`-span citation names and the unit retrieval scores. Merging is
  deterministic given the same segments and the same values, so the determinism
  rule above still holds.

  `media.transcript_chunk_sec: 0` **disables** merging and restores one chunk per
  transcript segment. Word timing (§8.6.9) is unaffected: merging removes chunk
  boundaries and concatenates text, so the `words` array of a merged window is
  the concatenation of its members' arrays, and the §8.6.9 rule that word timing
  MUST NOT add chunks or change text is not weakened.

  **Subtitle export MUST NOT inherit the window** (§8.6.3). A forty-second cue is
  unreadable, and re-cutting a sidecar's authored cues would destroy editorial
  work that a round-trip through the implementation has no right to touch. A
  merged chunk therefore **MUST record the boundaries of the segments it merged**
  (each member's start, duration and text length, in order), and export cuts the
  merged text back into exactly those segments. A chunk with no such record, or
  one whose record does not describe its text, is exported whole: an ugly cue is
  recoverable, text cut at the wrong offset is not.

  **Upgrade note.** An implementation that previously emitted one chunk per
  segment produces coarser chunks and different `time`-span citation boundaries
  for already-indexed media after its next re-index. Subtitle output does not
  change. The text and the timing of the underlying speech do not change either,
  only the boundaries the chunks are cut at. Operators who need the old spans
  MUST pin `transcript_chunk_sec: 0`.

### 8.6.2 Language: detection and optional translation

* **Source language is AUTO-DETECTED by default**; an operator MAY pin it
  (`media.language` / per-provider `stt_language`, bs-011 §16.2).
* **Translation is OPT-IN and off by default** (`media.translate.enabled: false`).
* **Target language(s)** are configurable (`media.translate.target_langs`) with
  **NO default**. Enabling translation with an **empty** target list is
  `CONFIG_INVALID`.
* **Transcripts are keyed per language.** A transcript representation is
  identified per language using a **`TranscriptLangSuffix`** convention (the
  source-language transcript and each translated transcript are distinct
  representations of the same document). A translated transcript MUST record its
  `source_language` plus the **translation provider/model** that produced it
  (df-003 §5.2; §8.6.7).
* **Translate engine.** `media.translate.engine` selects HOW a transcript is
  translated: `chat` (default) translates the transcript text line by line, or
  in windows of consecutive cues, through the chat generator; `whisper`
  re-decodes the source audio with Whisper's native translate task (one pass,
  audio to English), which keeps names and terms in the acoustic model's
  context and yields its own segment timings. `whisper` REQUIRES an STT profile
  of `kind: whisper` and an English-only `target_langs`; any other combination
  is `CONFIG_INVALID`. Any other value is `CONFIG_INVALID`. The key is read only
  when translation is enabled. The prompt-side keys below (`glossary`,
  `name_hints`) apply to the `chat` engine only.
* **A `whisper`-engine translation is decoded on the transcription schedule
  (0.100.0).** The translate task decodes the same audio as the source
  transcription (a video's audio track, not its container) and on the same
  §8.6.13 schedule. When the source decode of that audio takes one request, the
  translation takes one request. When the source decode is windowed (the audio
  is over the provider's per-request payload cap, or the recording is longer
  than the implementation's decode window), the translation is decoded in the
  same overlapping windows and merged by the same rules into one English
  transcript in absolute time. No translate request carries more audio than one
  window, and the time limit of each request is sized to the audio it carries,
  as for a transcription request. "One pass" above names the single
  audio-to-English step, not a single request. An implementation MAY offer a
  translate window of its own (to bound timestamp drift); it MAY narrow the
  window and MUST NOT widen a request past the transcription window.
  * A window that fails is skipped, as a failed transcription window is
    (§8.6.13), and the translation of the decoded windows is persisted for the
    run (a partial track is better than none). **Only a complete translation
    is cached.** For this rule a window counts as failed when any part of it
    failed, including one piece of a window split to fit the payload cap while
    its other pieces decoded. A translation with any failed window MUST NOT be cached, MUST
    record `translation_incomplete: true` in its `meta_json` (df-003 §5.2), and
    MUST be re-derived on the next run, which MUST NOT count it as a
    translation already present. The implementation SHOULD log the failed
    window count. When **every** window fails, the translation failed
    (`TRANSLATE_FAILED`, df-008 §14.4; the source transcript is not affected):
    no translated transcript is persisted or cached, and the next run
    translates again.
  * The §8.6.13 `coverage` object is recorded on the source-language
    transcript. A `whisper`-engine translation is a representation derived from
    the same audio and records no `coverage` (absence is "no assertion",
    df-003 §5.2); the partial-transcript floor does not apply to it.
* **Proper-noun spelling hints (optional, off by default).** When translation
  runs on a chat provider, the operator MAY set `media.translate.name_hints:
  true`. The implementation then detects the proper nouns in each source line
  and prepends a list of `<source name> -> <target spelling>` pairs to the
  translate prompt, with the instruction to use those spellings exactly. A
  translation model tends to **regenerate** a name rather than transliterate
  it, and that is the dominant named-entity error; the hint pins the spelling
  before the model sees the text. A hint is **derived, not configured**: it
  comes from a deterministic transliteration convention, so the operator
  maintains no per-name list (the operator-maintained list is
  `media.translate.glossary`, and the two MAY be combined; a glossary entry
  wins over a derived hint for the same name). Scope is a **(source language,
  target language) pair**: an implementation MUST emit a hint only for a pair
  for which it carries a transliteration convention and MUST emit none for any
  other pair. The reference implementation carries two: Russian to English
  (BGN/PCGN) and Ukrainian to English (the Ukrainian national system, Cabinet
  of Ministers resolution 55 of 2010, recommended for international use by
  resolution X/9 of the Tenth United Nations Conference on the Standardization
  of Geographical Names in 2012, and adopted by BGN/PCGN in its 2019
  Agreement). The two disagree on the same letters, which is the point of the
  rule: Гриценко is "Gritsenko" under the first and "Hrytsenko" under the
  second, so a source language resolved to the wrong pair produces a
  confidently wrong pin. A convention also governs which oblique forms the
  implementation may restore, since that is language-specific grammar, and
  the derivation identity of a translated transcript MUST record which
  convention produced it (§8.6.7). An **unknown** source language
  (td-001 §8.8) matches no pair. A
  name the implementation cannot normalise with confidence (an ambiguous
  inflection, an indeclinable form, a compound it cannot render part by part,
  a word that opens a sentence) MUST produce **no hint** rather than a doubtful
  one: a wrong hint overrides the model, an absent hint leaves it its own
  rendering. Hints are **guidance, not post-processing**: they MUST NOT rewrite
  model output. They apply to both the per-line and the windowed translate
  prompts, and the hint list for a given line MUST be deterministic so a
  re-derivation reproduces the prompt (§8.6.7). No built-in names ship.

### 8.6.3 Subtitle export

* **VTT and SRT MUST always be available** for any transcribed media: they are
  **derived from the transcript segment spans** (no re-transcription required).
  "Segment" here means the **transcript segment** (an STT breath group, or a
  sidecar's authored cue), not the merged retrieval chunk window of §8.6.1. A cue
  must stay readable on screen and an authored cue must survive a round trip, so
  subtitle export is **not** affected by `media.transcript_chunk_sec`: a merged
  chunk is cut back at the segment boundaries recorded on it.
* **TTML and SMIL are OPTIONAL and off by default**
  (`media.subtitles.ttml.enabled: false`). Producing them MAY require additional
  codec/track metadata (e.g. via `ffprobe`); when that metadata is absent the
  export MUST **fail open** (omit TTML/SMIL, do not fail the request). The
  **bilingual** TTML/SMIL packaging contract (cross-language cue alignment, SMIL
  track metadata) is defined in §8.6.10.
* Export is **on demand**, one document per request. Writing every document's
  subtitles beside its media as the corpus is indexed is **write-back**, §8.6.14
  (opt-in, off by default).
* The **exported language is selectable** (any language for which a transcript
  exists, §8.6.2). Requesting an export for a language with no transcript is
  `INVALID_FIELD`.
* **Cue segmentation (VTT and SRT only).** `media.subtitles.segmentation`
  selects HOW time-coded cues are built: `chunk` (default) emits one cue per
  stored transcript segment; `broadcast` re-segments from the per-word timings
  (§8.6.9) into legible cues (at most 6 s, at most two lines of 42 characters,
  reading-speed aware). A span with no word timings falls back to the `chunk`
  builder, so output is unchanged where the timings are absent. Any other value
  is `CONFIG_INVALID`. The key never affects ingest, and never affects TTML:
  the TTML cue region is the alignment unit of bilingual packaging (§8.6.10)
  and MUST stay the stored transcript segment span.
* **Translated cues follow the source speech (spec 0.87.0).** Under
  `broadcast`, a translation without its own word timings is timed from
  synthesized word times, and no translated word is placed inside a source
  pause of at least `media.subtitles.source_pause_ms` (default `2000`). SPEC.md
  §8.6.3 holds the rule.
* **Export-time cue cleaning (optional, every filter off by default).** Before
  cues are written, an implementation MAY apply operator-configured,
  deterministic filters under `media.subtitles.*` to the rendered cue text.
  Each filter is independent; unset or empty means no-op. The family:
  * **`glossary`**: a list of `pattern=>replacement` entries; `pattern` is a
    case-insensitive regular expression matched on whole words with
    Unicode-aware boundaries, so a rule applies to any script. A glossary
    REWRITES cue text and never drops a cue. It is the export-time find/replace
    that §8.6.2 distinguishes from the translate-prompt glossary, and it is
    **export-only**: indexed and cited transcript text is not rewritten, so a
    search matches the pre-glossary spelling while every exported artifact
    shows the post-glossary one. A malformed entry or regular expression is
    `CONFIG_INVALID`.
  * **`drop_urls`** (default `false`): drop a cue whose text is a URL, a bare
    domain or a credit line, which an STT decoder emits over silence or music.
    It is a whole-cue verdict, which is why it is opt-in.
  * **`drop_phrases`**: a list of regular expressions; a cue composed ENTIRELY
    of matches plus punctuation is dropped (decoder keyword-spam over
    non-speech). Real speech that merely mentions a listed word is kept.
  * **`scrub_phrases`**: a list of regular expressions EXCISED from a cue that
    also carries real speech (a hallucinated phrase that leaked into a genuine
    cue). A cue that scrubs to empty is dropped. Operators configure the full
    contiguous phrase so a legitimate single word is untouched.
  * **`collapse_repeats`** (default `0` = off): in a run of identical
    consecutive cues, drop the Nth and later; a value below 2 disables the
    pass so short legitimate repeats survive.
  * **`expect_script`** (0.66.0): defined below.

  Order is normative because the passes do not commute: `drop_urls`, then
  `expect_script`, then `drop_phrases`, then `scrub_phrases`, then
  `collapse_repeats` on the post-scrub text, then `glossary` last. An
  implementation that also cleans the **indexed** transcript MUST apply the
  same drop, script, scrub and collapse rules at both points, so the export and
  the retrieval index agree on which cues exist, and MUST NOT rewrite indexed
  text with `glossary`. No filter ships a built-in list: every pattern is
  operator-provided, and no language or broadcaster is assumed.

  **`media.subtitles.expect_script`**: the name of the Unicode script the
  track's text is written in, one of `cyrillic`, `latin`, `greek`, `arabic`,
  `hebrew`, `georgian`, `armenian`, `han`, `hangul`, `devanagari`. When set, a
  cue that contains at least one letter and **not one letter of that script**
  MUST be dropped: an STT decoder emits wrong-script gibberish over non-speech
  audio (music, crosstalk, B-roll), and such a cue is machine output by
  construction. Two guards keep real content: a cue that contains **any digit**
  MUST be kept (`COVID-19`), and a cue that contains **one letter of the
  expected script** MUST be kept (a foreign brand name inside a sentence
  survives). An unknown script name is `CONFIG_INVALID` and the error MUST list
  the accepted names; it MUST NOT degrade to a silent no-op. The filter is
  **script-level, not language-level**: it ships no per-language phrase list
  and applies the same way to every track whose script is in the table. An
  implementation that also applies these filters to the **indexed** transcript
  MUST apply the same rule set at both points, so the export and the retrieval
  index agree on which cues exist.

### 8.6.4 Sidecar ingestion

* A subtitle **sidecar** (`.vtt`, `.srt`, `.ttml`) sitting next to a media file
  MUST be ingested **as the transcript** for that media **instead of** running STT
  — an authored transcript is authoritative over a machine transcription.
* Sidecar ingestion is **mtime-gated** (bs-002 §7.6): a sidecar newer than the
  cached transcript triggers re-ingest; `--force` overrides the gate.
* **Multiple sidecars** for one media file (e.g. `clip.en.vtt`, `clip.fr.vtt`)
  produce **per-language transcripts** (§8.6.2 keying).
* **A sidecar transcript lasts only as long as its sidecar** (new in 0.111.0).
  A removed sidecar changes the item's `content_hash` (bs-002 §7.6), so the next
  scan derives the item's transcript again. When that scan finds no sidecar that
  yields a transcript for a language (the file was removed or renamed, or it no
  longer parses), the transcript that an earlier scan ingested from a sidecar
  for that language MUST be retired with its chunks. The summaries derived from
  it (§8.6.7) MUST be retired with it. This applies whatever the scan produces
  instead: an STT transcript, the transcript of another language's sidecar, or
  no transcript, when the item is then recorded as `no_speech` (§8.6.6). A
  sidecar that is still present and still yields the transcript of that
  language keeps it.
* **Reconciliation after an interruption (0.112.0).** If a discovered
  sidecar cannot be read, the scan MUST leave the item retryable and MUST NOT
  infer removal from that failure. Ordinary scans with sidecar ingestion
  disabled skip removal checks. Once ingestion is enabled again, the next
  scan MUST reconcile any retained sidecar transcripts even if the media
  bytes are unchanged. A forced STT reindex with sidecar ingestion disabled
  MUST retire earlier sidecar transcripts, their chunks and derived summaries.

### 8.6.5 Variant / multi-rendition selection

* When a corpus contains multiple **renditions of the same media** (e.g. several
  bitrates/resolutions of one recording), they MUST be **grouped by normalized
  name** (`media.variants.group: true`).
* The pipeline transcribes the **canonical/best** rendition **once**
  (`media.variants.select: best`), **deterministically**, and MUST NOT duplicate
  chunks or embeddings across renditions of the same logical media.
* This is the media-specific special case of **cross-file canonicalization**
  (bs-002 §7.9); `media.variants` and `dedup` share the `best|first` selection
  vocabulary.

### 8.6.6 Output quality gates

* STT, OCR, and translation output MUST pass **degenerate-output checks** before
  being indexed. Minimum checks:
  * **empty** output (but see *Silence is an outcome* below: STT that answered
    and found no speech is not degenerate);
  * **repetition / looping** (the classic STT failure mode);
  * **low density vs. duration** (far too little text for the media length).
  * Implementations **SHOULD** additionally flag a **detected language ≠ pinned
    language** mismatch.
  * Under `media.stt.language_scope: window` (SPEC.md §8.2.2) the checks MAY run
    per decoded window; a failing window is a refused range
    (`reason: quality_gate`) and the document fails only when every gated
    window fails. A no-speech window is not gated (§8.6.13): a recording whose windows
    are all `quality_gate` refusals or no-speech results, with at least one
    refusal, fails. A `language_uncovered` refusal is not a gate failure; the
    mixed-reason rule of SPEC.md §8.2.2 and §8.6.13 decides a recording that has one.
  * The **low density** check MUST NOT count the length of a no-speech window
    (§8.6.13) in the duration it compares the text with. A recording with one
    window of speech and long windows of music is not degenerate output.
* A failed gate is a **non-fatal per-document error** (bs-002 §7.7): the document
  is marked `status=error` with the appropriate code — `TRANSCRIBE_FAILED`,
  `OCR_FAILED`, or the new `TRANSLATE_FAILED` (df-008 §14.4) — and indexing
  continues.
* **Silence is an outcome, not degenerate output.** When the item has no
  speech, either because the STT provider answered successfully with an empty
  transcript for the whole item, or because the audio or video item has no audio
  track (no STT call is needed to establish that), and the item therefore
  produces no representation, it MUST NOT be marked `status=error`:
  it is recorded `status=skipped` with `skip_reason="no_speech"` (df-007). The
  empty transcript is cached like any transcript (keyed by the content and the
  STT identity, §8.6.7), so a later run does not call STT for it again; the
  item is re-derived only when its content or the STT identity changes, or when
  the empty transcript is a route-fallback result (§8.6.7) that meets one of that
  section's retry conditions (`on_route_error: fail`, a retry due under
  `media.stt.route_retry_after`, or a changed default profile). A window of a
  windowed decode that completes with no speech counts as decoded for coverage
  (§8.6.13). A
  provider failure (no answer, a timeout, a non-success response) is still an
  error and is retried on the next run. An item whose windowed decode refused
  windows is governed by §8.6.13 and SPEC.md §8.2.2, not by this rule.
* The checks MUST be **deterministic** (the same output is judged the same way
  every run).

### 8.6.7 Representation provenance and re-derivation

* Every **derived** representation (extracted markdown, transcript, translated
  transcript, annotation) MUST record the **provider + model (+ model version)**
  that produced it (df-003 §5.2).
* A representation's **derivation identity** is
  `{capability, provider, model, version, language}`. On load, if the configured
  derivation identity for a capability differs from the one recorded on a
  representation, that representation is **stale** and MUST be **re-derived,
  re-chunked, and re-embedded**. This is the runtime analogue of the
  embed-identity → reindex rule (td-001 §8.1.4), but **scoped to a single
  representation** rather than the whole index.
* **A derived representation that carries a transliteration convention records
  it.** When proper-noun spelling hints (§8.6.2) contributed to a translated
  transcript, the convention that produced them is part of that representation's
  derivation identity, because two conventions render the same source text
  differently. A cache or re-derivation gate that ignored it would serve a
  translation produced under one convention after the source language
  resolved to another. The recorded value MUST be stable per convention; the
  reference implementation records the source-language tag the convention is
  keyed by.
* **Sidecar-sourced transcripts are NOT model-derived** (§8.6.4): they have no
  STT provider/model derivation identity and MUST NOT be invalidated by an STT
  model change. (A change to the sidecar file itself still re-ingests via the
  mtime gate, §8.6.4.)
* **`editorial` representations are NOT model-derived**, as a sidecar
  transcript is not. SPEC.md §7.11 and §8.6.7 are the normative text.
* **A route-fallback transcript** (spec 0.82.0): the rules for when a cached
  route-fallback transcript is decoded again are in SPEC.md §8.2.4 and §8.6.7,
  the authoritative text.

### 8.6.8 Speaker diarization (optional)

> **Status: Planned.** This subsection defines an **optional** contract for
> **speaker-attributed transcripts** (dir2mcp #266). It is **OFF by default** and
> **provider-dependent**: speaker attribution requires a **diarization-capable
> STT backend** (e.g. a self-hosted WhisperX / pyannote-backed endpoint, td-001
> §8.5). The contract is **domain-general** — no built-in speaker roster, no
> language- or broadcaster-specific behavior. Implementation lands in a follow-up
> dir2mcp code PR once this spec change is merged.

Diarization attributes each transcript segment to a **speaker**. It refines the
transcript representation (§8.6.1) **without changing chunk `text`** — speaker
attribution is **metadata only**: it never edits, reorders, or re-times
transcript content. An implementation MAY, however, introduce a **chunk boundary
at a speaker change** so that every emitted chunk carries a single `speaker` (the
one-`speaker`-per-span model of df-005 / bs-003 §9.3); this speaker-aligned split
is the only boundary effect diarization may have, and it applies **only when
diarization is active**. A transcript with no speaker attribution MUST chunk
**identically** to the non-diarized path.

* **Off by default; opt-in.** Diarization is enabled via
  `media.diarize.enabled: true` (bs-011 §16.2). When disabled (the default),
  transcripts carry no speaker attribution and behave exactly as today.
* **Provider-dependent (capability-gated).** Diarization requires a
  diarization-capable STT backend. If `media.diarize.enabled: true` but no
  configured STT provider advertises the diarization capability, startup MUST fail
  `CONFIG_INVALID` with remediation (no silent partial behavior). Consistent with
  capability-driven activation, an implementation MAY additionally **auto-enable**
  diarization when the active STT backend advertises the capability *and* the
  operator has not set `media.diarize.enabled: false`; the tri-state opt-out
  (`false`) always forces it off.
* **Storage.** Per-segment speaker attribution is stored on the segment `time`
  span's `extra_json.speaker` (a stable per-transcript identifier, e.g. `"S1"`),
  with an optional human-readable `extra_json.speaker_label` (df-003 §5.4;
  df-005). The transcript representation records `diarized: true`, the
  `diarize_provider`/`diarize_model`, and the distinct `speakers` set in its
  `meta_json` (df-003 §5.2).
* **Stable, deterministic identifiers.** Speaker identifiers MUST be **stable and
  deterministic across re-indexing** of the same media with the same diarization
  identity, so `speaker`-scoped citations and filters are reproducible. Mapping a
  raw diarization label to a friendly name (`speaker_label`) is optional and MUST
  NOT change the underlying `speaker` identifier.
* **Sidecar speakers.** A subtitle sidecar (§8.6.4) that carries voice/speaker
  markup (e.g. WebVTT `<v Speaker>` cues) MAY populate `speaker`/`speaker_label`
  directly; such a transcript is **not** model-derived for diarization (no
  `diarize_provider`/`diarize_model`), mirroring §8.6.7.
* **Derivation identity.** When diarization is active, the diarization
  provider/model is part of the transcript's derivation identity (§8.6.7): a
  change to the diarization backend invalidates and re-derives the transcript like
  any other capability change.
* **Retrieval and citation surface.** Speaker is **additive** at retrieval time:
  * `dir2mcp_search` MAY accept an optional `speaker` filter (the search tool
    surface, SPEC §15.2) that restricts time-spanned transcript hits to segments
    attributed to that speaker; a corpus without diarized transcripts simply
    returns no speaker-filtered hits.
  * A hit `span` of kind `time` MAY surface `speaker`/`speaker_label` (bs-003
    §9.2), and human-readable transcript citations MAY append the speaker, e.g.
    `[interview.mp4@t=02:13-02:41 › S2]` (bs-003 §9.3). The base citation form is
    unchanged when no speaker is present.
* **Export.** Subtitle export (§8.6.3) MAY carry speaker as voice markup when the
  target format supports it (WebVTT `<v>`, TTML voice); formats that cannot
  represent it omit it (fail open, never fail the export).
* **Degenerate output.** Diarization that yields a single speaker for clearly
  multi-speaker audio, or an implausible speaker count, MAY be flagged by the
  output quality gate (§8.6.6) but MUST NOT fail the transcript: a
  diarization-quality concern degrades to a flat (un-attributed) transcript rather
  than `TRANSCRIBE_FAILED`.

### 8.6.9 Word-level timing: capture, normalization, and surfacing

> **Status: Planned.** This subsection refines §8.6.1's per-word timing rule
> (dir2mcp #252) by defining (a) how a provider's word-level response is
> normalized into the `words` array and (b) how word granularity is **optionally
> surfaced** in spans and citations. Word-level timing is **always optional and
> graceful-degrade**: a transcript with only segment timing remains fully
> conformant. Implementation lands in a follow-up dir2mcp code PR.

Per-segment timing is the conformance baseline (§8.6.1); per-word timing is a
finer, **optional** refinement layered on top of it.

* **Granularity is recorded, not assumed.** A transcript declares its finest
  available granularity in `meta_json` via the `words` flag (df-003 §5.2):
  `words: true` iff at least one segment carries a populated `extra_json.words`
  array. Consumers MUST treat absent/`false` as "segment granularity only" and
  degrade gracefully — never error because word timing is missing.
* **Provider normalization (OpenAI-compatible / verbose-JSON).** When an STT
  backend returns word-level timing — e.g. a self-hosted faster-whisper /
  whisper.cpp `/v1/audio/transcriptions` endpoint (td-001 §8.5) responding in the
  OpenAI `verbose_json` shape with a `words` array of `{word, start, end}`
  (seconds) — the implementation MUST normalize it into the §8.6.1 `words` shape
  `{t, d, w}` (`t` = start **ms**, `d` = duration **ms**, `w` = word) on the
  owning segment span's `extra_json`. Seconds-to-ms conversion MUST be
  deterministic (round half-up). A response that carries only segment timing
  normalizes to segment spans with no `words` arrays (the existing path,
  unchanged). This parser is a **sibling** to the existing provider segment
  parser, not a replacement: the Mistral `[mm:ss]` segment path is unaffected.
* **Word arrays do not change chunking.** Reaffirming §8.6.1: `words` is metadata
  on the segment span only. It MUST NOT create extra chunks, MUST NOT alter chunk
  `text`, and MUST NOT change segment boundaries. The chunker behaves identically
  whether or not word timing is present, so a transcript chunks the **same** with
  word timing added or removed (deterministic, citation-stable).
* **Optional word-level span surfacing.** A `time` span (df-005; bs-003 §9.2) MAY
  OPTIONALLY narrow its `start_ms`/`end_ms` to **word boundaries** drawn from the
  segment's `words` array (for tighter highlighting/deep-linking), provided the
  narrowed span stays **within** the owning segment's bounds. When word timing is
  absent, the span uses segment bounds (the default). This narrowing is a
  presentation refinement: it MUST NOT add or drop hits and MUST NOT change which
  chunk a span belongs to. It is consistent with the word-level deep-linking
  already permitted for `dir2mcp_open_media_clip` (the open-media-clip tool
  surface, SPEC §15.11).
* **Citation form is unchanged.** Word-level surfacing reuses the transcript
  citation form `[path@t=<start>-<end>]` (bs-003 §9.3); the only difference is
  that `<start>`/`<end>` MAY be word-snapped. No new citation syntax is
  introduced, and a consumer that ignores word timing renders the segment-level
  citation identically.

### 8.6.10 Bilingual subtitle export (TTML + SMIL)

> **Status: Planned.** This subsection refines §8.6.3's optional TTML/SMIL surface
> (dir2mcp #255) to define **bilingual** packaging precisely. It is **OPTIONAL and
> OFF by default** (`media.subtitles.ttml.enabled: false`), broadcaster-neutral
> (no station-specific rules), and requires the translation surface (§8.6.2) only
> for the bilingual case. Implementation lands in a follow-up dir2mcp code PR.

VTT and SRT are always available and monolingual per export (§8.6.3). TTML and
SMIL are the **optional broadcast-packaging** surface and MAY carry **two
languages in one document**.

* **Off by default.** With `media.subtitles.ttml.enabled: false` (the default),
  no TTML/SMIL is produced and behavior is exactly as in §8.6.3. Enabling the
  surface is purely additive — VTT/SRT remain unaffected.
* **Bilingual TTML.** When enabled with a primary and a secondary language (each
  identified per §8.6.2 keying), TTML export MUST emit, per cue, the primary- and
  secondary-language text aligned to the **same** time region, with each text run
  language-tagged (`xml:lang`). Both languages MUST map back to the **same
  transcript segment span** (§8.6.1) so a TTML cue is traceable to its
  `start_ms`/`end_ms` and chunk. Monolingual TTML (one configured language) is
  also valid.
* **TTML layout.** `media.subtitles.ttml.layout` selects how the languages of
  one TTML document are arranged:
  * `spans` (default): one `<p>` per cue inside a single `<div>`; each language
    is a language-tagged `<span xml:lang>` child of that `<p>`.
  * `divs`: one `<div xml:lang>` per language, primary first; each holds that
    language's own cues as plain-text `<p>` elements with that transcript's own
    `begin`/`end`. The same-region and cross-language alignment rules of this
    section apply to `spans` only: a player shows each `<div>` as its own
    track, and forcing one language onto the other's cue windows moves a
    sentence into a neighbouring cue whenever the two transcripts' timings
    differ by a second or two. Players that build one caption track per
    language (e.g. Wowza, which maps each `<div xml:lang>` to the matching SMIL
    `system-language`) need this layout; with `spans` they put every language
    in one track.

  `media.subtitles.ttml.language_codes` is `bcp47` (default: the §8.6.2 tag,
  e.g. `ru`) or `iso639_2`. `iso639_2` writes the **ISO 639-2/T**
  (terminological) code of the tag's primary language subtag: `ru` → `rus`,
  `en-US` → `eng`, `fr` → `fra` (never the bibliographic `fre`), `de` → `deu`.
  A tag whose primary subtag has no ISO 639-2 code is written unchanged. The
  SMIL caption patch (`media.subtitles.emit.smil_language_codes: iso639_2`,
  §8.6.14) uses this same mapping, so equal settings give equal codes. It
  applies to every `xml:lang` the TTML carries, including the document-level
  one. `iso639_2` is a **compatibility choice** for players that match caption
  languages by three-letter code (Wowza requires them): a code such as `rus` is
  not the canonical BCP 47 tag (`ru`) that `xml:lang` expects, so a strict TTML
  consumer MAY reject it or fail to match it. `bcp47` stays the
  standards-conforming output.
  `iso639_2` can make two languages of one document indistinguishable: tags
  that share a primary subtag (`pt-BR` and `pt-PT` both become `por`) get the
  same code. The TTML then still carries one `<div>` per language, primary
  first, each with that code, and the SMIL entry lists the code twice; a player
  that matches tracks by code cannot tell them apart. Use `bcp47` for a corpus
  whose transcript languages differ only below the primary subtag, where the
  player accepts BCP 47 tags.
  Any other value of either key is
  `CONFIG_INVALID`. Both keys apply to TTML export and write-back (§8.6.14)
  alike; neither changes ingest, a chunk or a citation. With write-back and the
  SMIL caption patch, `language_codes` SHOULD equal
  `media.subtitles.emit.smil_language_codes`, so a `<div xml:lang>` matches the
  SMIL entry's `system-language`. A TTML that write-back wrote earlier keeps its
  old layout and codes under `emit.policy: if_missing`; after changing either
  key, `refresh` rewrites it (an unedited file dir2mcp wrote) so its `<div>`
  languages match the SMIL entry again.
* **Cross-language cue alignment.** Source and translated transcripts (§8.6.2) are
  distinct representations whose segment boundaries MAY differ slightly. The
  exporter MUST align the secondary language to the primary segment's time region
  within a **configurable tolerance** (`media.subtitles.ttml.align_tolerance_ms`,
  default `2500`); a secondary segment whose start is within tolerance of a
  primary cue is merged into that cue. Alignment MUST be **deterministic** (same
  inputs → identical cues). A secondary segment with no primary cue within
  tolerance is emitted as its own secondary-only cue rather than dropped.
* **SMIL packaging.** When SMIL is produced it describes the media presentation:
  the media reference plus probed track metadata — container/codec, bitrate, and
  video **width/height** when applicable — and references the companion subtitle
  document(s). Track metadata is obtained via `ffprobe` (reusing `internal/avutil`,
  df-000 §1) and MAY be cached. SMIL is emitted alongside TTML under the same
  enable flag. The caption entry's `system-language` attribute (the attribute
  Wowza matches caption tracks on; `systemLanguage` on a `<video>` entry names
  the audio language and is not used for captions) MUST list every language the
  TTML carries, comma-separated, primary first: with `divs` that is the order of
  the `<div>` elements, with `spans` the order of the `<span xml:lang>` children
  in each `<p>`. Each code is written with the same
  `media.subtitles.ttml.language_codes` mapping as the TTML's `xml:lang`; under
  `iso639_2` a two-language file gives `rus,eng`. A list that omits a language
  the TTML carries is a defect. With `divs` a player that builds one caption
  track per language (e.g. Wowza) offers one track per listed code; with
  `spans` it builds a single track that carries every language, whatever the
  list says.
* **Fail-open on missing metadata.** Consistent with §8.6.3, when required codec/
  track metadata is absent or `ffprobe` is unavailable, the export MUST **fail
  open**: omit SMIL (and any metadata-dependent TTML attributes) and still emit the
  text-bearing subtitle output, never failing the request.
* **Language selection.** The exported primary/secondary languages are selectable
  among languages for which a transcript exists (§8.6.2). Requesting an export for
  a language with no transcript is `INVALID_FIELD` (§8.6.3). The bilingual case
  requires translation (§8.6.2) to be enabled for the secondary language; if it is
  not, the export degrades to monolingual rather than failing.
* **Speaker markup.** Per §8.6.8, TTML export MAY carry speaker as voice markup
  when present; formats/cues that cannot represent it omit it (fail open).

### 8.6.11 Two-phase batch transcription, progress, and run manifest

> **Status: Planned.** This subsection defines the **batch ergonomics** contract
> for large-archive ingests (dir2mcp #260): an optional two-phase pass split,
> progress reporting, and a resumable run manifest. It is **implementation-agnostic
> but precise**, additive, and changes no per-document representation, chunk, or
> citation. Worker-pool / multi-GPU distribution is explicitly **out of scope**
> (covered separately). Implementation lands in a follow-up dir2mcp code PR.

* **Optional two-phase ingest.** An implementation MAY run media ingest as **two
  ordered passes** over the corpus — a **transcription pass** (STT/sidecar →
  transcript, §8.6.1/§8.6.4) followed by a **derivation pass** (translation §8.6.2
  and subtitle export §8.6.3/§8.6.10). Two-phase mode is **opt-in**; the default
  single-pass per-document pipeline is unchanged. The two-phase split MUST be
  **observably equivalent** to single-pass for the resulting representations,
  chunks, embeddings, and citations — it changes **ordering and reporting only**,
  never output. Either pass MUST be independently **resumable** (a pass picks up
  where it left off using existing identity/cache state, bs-002 §7.6 / §8.6.7), so
  an interrupted transcription pass does not force re-transcription of completed
  assets.
* **Progress semantics.** Progress reporting is **optional and side-channel**: it
  MUST NOT alter representations, chunks, embeddings, citations, ordering of
  results, or error semantics. Progress is reported against a **total unit count**
  established at pass start (e.g. assets, or asset-seconds of media) and is
  **monotonic** within a pass — completed/failed/skipped units only increase. A
  unit resolved from cache (no work performed) counts as **completed** so a resumed
  run reports faithful totals. Progress output is for human/operator consumption
  and is not part of the MCP wire contract.
* **Run manifest (JSONL).** When enabled, a batch run MUST write a **manifest** as
  newline-delimited JSON (one record per asset) for auditability and resume. Each
  record MUST be **self-describing and deterministic** in field set, and MUST
  record at least:
  * **asset identity** — the corpus-relative path (`rel_path`, stable across source
    schemes per bs-002 §7.8) and the resolved `content_hash` (bs-002 §7.6);
  * **outcome** — a terminal `status` (`completed` | `skipped` | `error`), and for
    `error` the canonical code (df-008 §14.4, e.g. `TRANSCRIBE_FAILED` /
    `TRANSLATE_FAILED` / `OCR_FAILED`) so a manifest is a faithful record of bs-002
    §7.7 per-document outcomes;
  * **media duration** (`duration_ms`, when known) and **processing time** for the
    asset;
  * **outputs produced** — the derived representations and any export artifacts
    (e.g. transcript language(s), translated language(s), subtitle formats emitted).
* **Manifest as resume index.** A manifest MAY be consumed by a subsequent run to
  **skip** assets already terminal in a compatible derivation identity (§8.6.7) and
  to re-attempt `error` assets. The manifest is **advisory for resume** — it MUST
  NOT override the authoritative identity/cache and mtime gates (bs-002 §7.6;
  §8.6.4; §8.6.7); when the manifest and the live state disagree, the live state
  wins (the manifest can only avoid redundant work, never suppress required
  re-derivation).
* **Determinism.** Asset processing order within a pass MUST be deterministic so
  manifests and progress are reproducible across runs of an unchanged corpus.
  The order is relative-path order, or the order `ingest.priority_list` sets
  (bs-002 §7.1); the same corpus and the same list give the same order.

### 8.6.13 Windowed decode and partial-transcript coverage

> §8.6.12 (multi-track audio, `media.stt.tracks`) is **not yet migrated** into
> this document; it lives in SPEC.md only. The numbering here follows SPEC.md so
> the two do not diverge.

A recording longer than a provider will accept in one request is decoded in
**several windows** and the results merged into one transcript (the §8.6.1 timing
rules are unchanged: the merged transcript is still time-spanned segments in
absolute time). Windowing is derived from the media and the provider, not
configured, and a recording that fits in one request is still one request.

Windowing introduces a failure mode a single request does not have: **some
windows decode and some do not**. A 73-minute recording scheduled as eight
windows, of which one decoded, yields a transcript of the first ten minutes.
Merged, that transcript is indistinguishable from a complete one: the document
is `ok`, its chunks are returned by `search` and `ask`, and nothing says the
other 88% of the audio was never transcribed. An editor then reads "not found"
for minute eleven onward and cannot tell it from "not said". That is the silence
the honest-coverage contract (bs-002 §7.7) exists to forbid, and it applies to a
transcript exactly as it applies to an unreadable format.

* **Coverage MUST be recorded.** When a transcript is produced by a decode of
  **two or more** windows, the implementation **MUST** record a `coverage` object
  on the `transcript` representation's `meta_json` (df-003 §5.2):
  * `windows_attempted`: integer ≥ 2, the scheduled windows.
  * `windows_decoded`: integer ≥ 0, those the provider decoded successfully,
    whether or not they held speech: a window that completed with no speech was
    listened to and counts (§8.6.6); a refused window does not.
  * `ranges`: the decoded time ranges (silent decoded windows included, refused
    windows excluded) as `{start_ms, end_ms}` objects in
    **absolute** recording time. They MUST be **coalesced** (adjacent or
    overlapping windows merge into one range), **non-overlapping**, and in
    **ascending** `start_ms` order, so a fully decoded recording records exactly
    one range and a consumer reads the gaps directly.
  * `decoded_ms`: the summed length of `ranges`.
  * `duration_ms`: the recording's length, when known (0 when the duration
    probe failed).
  * `languages`: **REQUIRED** under `media.stt.language_scope: window`
    (SPEC.md §8.2.2), absent under `item`. `refused`: present under `window`
    when a window was refused, absent or empty otherwise. SPEC.md §8.2.2 also
    requires this object for a one-window decode when a window was refused. A
    refused range is never inside `ranges`.

  A decode that took **one** request records nothing (SPEC.md §8.2.2 excepted): absence is "no assertion"
  (df-003 §5.2), never "complete". Recording the object for a **fully** decoded
  multi-window transcript is REQUIRED, not optional. `windows_decoded ==
  windows_attempted` with one full-length range is a positive statement of
  completeness, and an implementation that recorded coverage only on failure
  would make absence ambiguous again.

* **Partial-transcript floor.** The decoded fraction is
  `decoded_ms / duration_ms` when `duration_ms > 0`, else
  `windows_decoded / windows_attempted`. When it falls **below**
  `media.stt.min_coverage` (a fraction in `[0,1]`, default `0`, bs-011), the item
  trips the **partial-transcript floor** and the response is governed by
  **`media.stt.on_partial_transcript`** (`warn | skip`, default `warn`), the same
  shape as the SPEC.md §8.2.1 language floor:
  * **`warn`** (default, **fail-open**): persist the transcript and emit a
    warning naming the decoded fraction. The coverage object is recorded either
    way; `warn` adds the operator-visible signal. The §8.6.6 quality gate remains
    the backstop for degenerate output.
  * **`skip`** (strict): **do not persist** the partial transcript. Record the
    item as `status=skipped` with `skip_reason="transcript_partial"` (df-007
    `stats.json`), so the gap surfaces in the `skip_reasons` honest-coverage
    aggregate rather than as a transcript that silently answers "no" for the
    audio it never saw. No transcript representation is produced for that track.

  `min_coverage: 0` (the default) means **the floor never trips**, so the shipped
  default behavior is unchanged except that coverage is now recorded. A partial
  transcript is genuinely useful to some operators; what is not acceptable is a
  partial transcript that does not say so. The floor is the opt-in for operators
  who would rather have a declared gap than a partial answer.

* **The floor is not the quality gate.** §8.6.6 screens the text that WAS
  decoded for degeneracy. This floor measures how much of the recording was
  decoded at all. Text that never existed cannot be screened, so one cannot
  substitute for the other.

* **The language of a window with no speech (normative).** §8.6.6 counts a
  window that completes with no speech as decoded (`windows_decoded`, `ranges`,
  and so `decoded_ms`). These rules add to it. A window with no speech is a
  window whose decode is a no-speech result (SPEC.md §8.2, td-001 §8.2). It is
  not a failed window. The no-speech decode adds no language. When SPEC.md
  §8.2.2 resolves a language
  for the window from another signal (a pin, or an identifier report at or
  above the floor when the implementation has one; it need not ask the
  identifier about a window whose decode is a no-speech result), that language is the language of the window, and the
  continuity rule uses it as for any window. Otherwise the window has no
  language. This rule takes precedence over the inheritance rule of
  SPEC.md §8.2.2: that rule gives a language to a window that holds transcript
  text and has no confident language, and a no-speech window holds none, so it
  inherits nothing: its entry in `coverage.languages` carries its time range
  and route and no `language`. A no-speech window never joins the
  representation-language sum of SPEC.md §8.2.2, whatever its language. A no-speech
  window with no resolved language does not change the continuity state: a
  following window with
  no confident language inherits the last language resolved before the
  no-speech window. The low-confidence re-decode rule below does not use a
  no-speech window.

* **All windows failed is still an error.** When **no** window decodes, the
  recording produced no transcript and the existing per-document rules apply
  unchanged (bs-002 §7.7): it is a transcription failure recorded as
  `documents.status=error`, not a coverage record. The distinction is the point: a
  failure is retried on the next run, a `skip` is a decision the daemon already
  made. When at least one window failed and every other window is a no-speech
  result, the outcome is also this error, because a failed window can hold
  speech. A window that the quality gate refused
  (§8.2.2, `reason: quality_gate`) counts as a failed window in this rule: when
  every window is a no-speech result or a quality-gate refusal, and at least
  one is a refusal, the outcome is this error (`TRANSCRIBE_FAILED`) and the
  recording is retried. When the refusals of such a recording are all
  `language_uncovered`, or of both reasons, the mixed-reason rule of §8.2.2
  applies unchanged (`status=skipped`, `skip_reason="language_uncovered"`). A
  window that failed (a transport or provider failure, not a refusal) takes
  precedence over that rule: when at least one window failed and no window
  produced transcript text, the outcome is this error and the recording is
  retried, also when other windows are `language_uncovered` refusals or
  no-speech results. The failed window can hold speech in a covered language.
  When at least one window produced transcript text, this precedence does not
  apply: the coverage rules of this section (`media.stt.min_coverage`,
  `on_partial_transcript`) decide the outcome as before, so a
  `transcript_partial` skip stays a skip.
  The skip reason `no_speech` applies only when every window is a no-speech
  result.

* **No speech in a document with tracks or other representations
  (normative).** §8.6.6 makes an item with no speech `status=skipped` with
  `skip_reason="no_speech"`, caches the empty transcript, and re-derives it
  only when the content or the STT identity changes. These rules add to it:
  * A track whose decode is a no-speech result (the single request, or every
    window of a windowed decode, with no failed window) produces no transcript
    representation. It is not a failed track.
  * When at least one selected track (SPEC.md §8.6.12) failed and every other
    selected track is a no-speech result, the document is `error`, as when
    every track failed: the failed track can hold speech, so the failure is
    retried on the next run.
  * The `no_speech` skip applies when every selected track (SPEC.md §8.6.12)
    is a no-speech result and the document has no other searchable
    representation (for example a direct media embedding, td-002). When the
    document keeps another searchable representation, it stays `status=ok`,
    as td-004 §B.2 rules for an absent extraction.
  * A video with no speech is still eligible for visual processing
    (SPEC.md §8.10.6). Preserve its no-speech result even if captions or
    on-screen text make it searchable.
  * The §8.6.6 cache guard applies per track. When the STT derivation identity
    changes, a no-speech track that is still selected (§8.6.12) MUST be
    decoded again on the next run; a track that is no longer selected is not
    decoded. The guard covers only a track whose decode was a no-speech
    result. A failed track is not covered by it.
    When no selected track produced a transcript and at least one selected
    track failed, the document is `error` and is processed again on the next
    run (§8.6.12). A track that failed with a
    transport or provider error, in a document that stays `ok` because another
    selected track produced a transcript, is retried on the next run: the
    implementation MUST process the document again, also with an unchanged
    `content_hash` (bs-002 §7.6), until the track produces a transcript or a
    no-speech result. The tracks that succeeded are read from the stored
    results and are not decoded again. A track that the quality gate refused
    (§8.6.6) is not retried this way, because its decode is stored and a new
    run reads the same result. It is decoded again when the document is
    processed again (a content change, a re-index or an identity change).
  * `dir2mcp_transcribe` (bs-007) follows this guard. With `retranscribe=false` it
    sends no decode request for a recording whose stored result is a no-speech
    result for every selected track under the current STT derivation identity, and it returns a success result
    with `indexed: false` and no segments. `retranscribe=true` is an explicit
    request and is exempt from the guard: the implementation MUST decode the
    recording again. When the new decode is again a no-speech result for every selected track,
    the tool returns the same success result, and an earlier transcript is retired as
    the rule below requires. `dir2mcp_transcribe_and_ask` (bs-007) has no `retranscribe`
    argument and behaves as `retranscribe=false`: it sends no decode request
    and returns no error. Its result has the shape of its schema, with
    `transcribed: false`: the question is answered with no transcript for the
    file, so the answer is an abstention unless other indexed text of the
    corpus answers it.
  * `dir2mcp_open_file` on a document that is `status=skipped` with
    `skip_reason="no_speech"` MUST return the non-retryable `MEDIA_NO_TEXT`
    (df-008, bs-007 `dir2mcp_open_file`), never the retryable `OCR_NOT_READY` and never empty
    content. No later scan produces a transcript while the content and the
    STT derivation identity are unchanged.
    The same holds for a document that stays `status=ok` through another
    representation after every selected track was a no-speech result: its
    transcript is absent, not pending. A call that would return the transcript
    (the default call on audio, or a time span that no other representation
    answers) MUST return `MEDIA_NO_TEXT`, never `OCR_NOT_READY` and never
    empty content. A call that another representation answers (for example
    recognition text for a time span) is answered from it.
  * A no-speech result of a route-fallback decode (td-001 §8.2.3) follows
    §8.6.6: it is cached with its fallback record, and the retry conditions of
    §8.6.7 decide when the route is tried again. A fallback window with no
    speech, in a recording that has transcript text, keeps its `fallback_from`
    entry and follows the window retry of td-001 §8.2.3.
  * When an earlier run indexed a transcript for the same track (for example
    under another model), the implementation MUST retire it, its chunks, the
    translations derived from it and the summaries derived from it (§8.6.7), as the refusal rule below retires a refused
    transcript.
  * Subtitle files that write-back (§8.6.14) wrote for that track in an
    earlier run remain. The implementation MUST NOT delete them: a no-speech
    result of one model is not proof that the earlier subtitles are wrong,
    and the files are in the operator's media folder. Their
    `emitted_artifacts` rows also remain, so the files stay owned and are
    never read as authored sidecars. A later run that produces a transcript
    for the track rewrites them under `refresh`. An operator who wants them
    gone removes them. A file that the implementation does not own is not
    touched. Otherwise a player keeps showing the speech of the earlier
    transcript.
  * A sidecar (§8.6.4) replaces STT, so this outcome never applies to a
    document whose transcript comes from a sidecar.

* **Coverage survives the transcript cache.** An implementation that caches
  transcripts (bs-002 §7.6; §8.6.7) MUST persist the coverage alongside the
  cached text and restore it on a cache hit. A cache hit that dropped the
  coverage would re-index the same partial transcript as a complete one on the
  next run, which is the defect this section exists to prevent. The coverage
  record MUST be written before the cached text it describes is published, and a
  coverage it cannot write MUST leave the text uncached: a cached transcript with
  no coverage claims to be whole. A **single-request** decode of bytes an earlier
  windowed decode cached MUST clear that entry's coverage record rather than
  inherit it.

* **A refusal retires what an earlier run indexed.** `skip` is evaluated on every
  run, not only the first. An operator who indexes a corpus with the floor off and
  then turns it on has transcript representations and chunks already persisted
  from the partial decode. Recording `status=skipped` while those stay live would
  produce the worst of both readings: a document that reports itself not indexed
  and still answers from the audio it never heard. On a refusal the implementation
  therefore MUST retire (tombstone) the refused track's transcript representations
  and their chunks, including any translations derived from that transcript
  (§8.6.2), before recording the skip. Representations from other sources
  (media chunks, recognition, a sidecar) are untouched: the refusal is scoped to
  the transcript it refused.

  The transcript **cache** entry is deliberately NOT purged. It is not a retrieval
  surface, and keeping it makes the refusal cheap and deterministic: the next run
  reads the same text and the same coverage, reaches the same verdict, and does
  not re-decode a recording the operator already declined.

* **A cache entry with no coverage record asserts nothing.** A transcript cached
  before an implementation recorded coverage has no coverage to restore, and
  nothing distinguishes it from a single-request decode. Such an entry records no
  `coverage` (§5.2 absence, "no assertion") and the floor **MUST NOT** be applied
  to it: an unknown fraction is not evidence of a low one, exactly as SPEC.md §8.2.1's
  floor does not apply when language coverage is undeclared. An implementation MAY
  re-decode to obtain a record; it MUST NOT refuse a transcript for lacking one.
* **A low-confidence window in another language is decoded again (spec
  0.88.0).** Under item scope with no language hint, a window decoded in another
  language than the item's, below `media.stt.redecode_below` (default `0.5`), is
  decoded once more with the item language. Stored transcripts are repaired by
  a later reconcile pass that decodes again only the affected windows, after an
  unhinted probe of each suspect window confirms the item language (spec
  0.89.0). SPEC.md §8.6.13 holds the rules.

### 8.6.14 Subtitle write-back (emitted sidecars)

> **Status: Planned.** Opt-in and **off by default**
> (`media.subtitles.emit.enabled: false`).

The write-back contract — what is written (VTT/SRT per transcript language, one
TTML per document, bilingual when a translation exists, never SMIL), where
(beside the media, or under `media.subtitles.emit.dir`), the cue identity with
§8.6.3/§8.6.10 export plus the VTT/TTML provenance marker, the
**ownership** rule that keeps a written file from being re-ingested as an
authored sidecar (§8.6.4) or changing the document's identity, the
`if_missing | refresh` overwrite policy, the SMIL caption patch and its
backups (which discovery never indexes, bs-002 §7.1), the atomic-write and
`SUBTITLE_WRITE_FAILED` (df-008) failure rules, the manifest `outputs` labels
(§8.6.11) and the single-pass / two-phase timing — is specified **normatively in
SPEC.md §8.6.14** and is not restated here, so there is one copy to maintain.
The ownership rows are the df-003 §5.6 `emitted_artifacts` table; the
configuration keys are listed in bs-011 §16.2.

## Changelog

- **0.20.0**: spec 0.112.0. Preserve the no-speech result independently of visual indexing. Clarify sidecar retry, reactivation and forced reindexing.
- **0.19.0** (spec 0.111.0). With discovery enabled, §8.6.4 retires transcripts, chunks and dependent summaries when their source sidecars disappear.
- **0.18.0**: spec 0.101.0: §8.6.7 states that imported `editorial` representations (SPEC.md §7.11) are not model-derived, as a sidecar transcript is not, and that their text never enters a transcript.
- **0.16.0**: spec 0.99.0: additions to the 0.15.0 no-speech rule. §8.6.6: under window scope a no-speech window is not gated, and the low-density check does not count no-speech windows in the duration. §8.6.13: a no-speech window adds no language, never joins the representation-language sum, and with no language from another signal does not change the continuity state. A failed window or a quality-gate refusal with every other window no-speech is an error; a failed window takes precedence over the `language_uncovered` skip when no window produced transcript text. Per track: a failed track with every other selected track no-speech makes the document `error`; `no_speech` needs every selected track no-speech and no other searchable representation, else the document stays `ok`; the cache guard covers no-speech tracks only, and a track that failed with a transport or provider error in a document that stays `ok` is retried on the next run. `dir2mcp_transcribe` follows the guard with `retranscribe=false` and decodes again with `retranscribe=true` (bs-007); `dir2mcp_open_file` returns `MEDIA_NO_TEXT` for a document with no transcript after no speech. An earlier transcript of the track is retired; subtitle files that write-back wrote stay.
- **0.15.0**: spec 0.98.0: §8.6.6 **Silence is an outcome**: STT that answered with no speech (or an item with no audio track) is `status=skipped`, `skip_reason="no_speech"`, not an error; the cached empty transcript keeps it from being sent to STT again until the content or STT identity changes.
- **0.14.0**: spec 0.96.0: §8.6.11 **Determinism** names the order `ingest.priority_list` sets (bs-002 §7.1).
- **0.13.0**: spec 0.91.0: §8.6.10 adds the **TTML layout**:
  `media.subtitles.ttml.layout` (`spans` default, or `divs`: one
  `<div xml:lang>` per language) and `media.subtitles.ttml.language_codes`
  (`bcp47` default, or `iso639_2`).
- **0.12.0**: spec 0.90.0: the §8.6.14 pointer names the SMIL caption patch
  and states that discovery never indexes its backups. Cross-reference only.
- **0.11.0**: spec 0.89.0: the §8.6.13 pointer names the probe check of the
  reconcile pass. Cross-reference only.
- **0.10.0**: spec 0.88.0: §8.6.13 pointer to the SPEC.md rule that decodes a
  low-confidence window in another language again. Cross-reference only.
- **0.9.0**: spec 0.87.0: §8.6.3 pointer to the SPEC.md rule that a translated
  broadcast cue is not timed across a source pause. Cross-reference only.
- **0.8.0**: spec 0.82.0: §8.6.7 points to the SPEC.md §8.2.4 rules for a
  route-fallback transcript. Cross-reference only.
- **0.7.0**: spec 0.78.0 added **subtitle write-back** (SPEC.md §8.6.14,
  opt-in, off by default): `media.subtitles.emit.*` writes VTT/SRT per
  transcript language and one TTML per document (bilingual when a translation
  exists) beside the media, with the cues of §8.6.3/§8.6.10 export and a
  provenance marker in VTT and TTML, under an ownership rule that keeps
  the written files from being re-ingested as authored sidecars. This document
  carries a cross-reference (§8.6.14) rather than a copy: SPEC.md is the one
  normative text for it.


- **0.6.0**: mirrors spec 0.71.0 (SPEC.md §8.2.2, optional, off by default).
  §8.6.1 gains a fourth chunk-window close rule, a language change; §8.6.13
  `coverage` gains `languages[]` (required under `window` scope) and
  `refused[]` (present when a window was refused) and is required for a
  one-window decode when a window was refused; §8.6.6 checks MAY run per window
  with a failing window recorded as a refused range. No change for a corpus on
  the default `language_scope: item`.

- **0.5.1**: §8.6.2 and §8.6.7 clarification, no contract change. The
  (source, target) pair rule already required a hint to come from a convention the
  implementation carries; the prose named only Russian to English, which stopped
  being the whole list when dir2mcp added Ukrainian to English (the national
  system of 2010). It now names both, states that a wrong pair produces a
  confidently wrong pin. §8.6.7 states the matching provenance rule: a
  translated transcript that carried hints records the convention that produced
  them, so a cache cannot serve it after the source language resolves to
  another convention.

- **0.5.0**: ratified, impl to spec, the keys dir2mcp `main` already ships
  without an entry: §8.6.2 **`media.translate.engine`** (`chat` default,
  `whisper` with its STT and target constraints); §8.6.3 **`segmentation`**
  (`chunk` default, `broadcast` from word timings, VTT/SRT only, never TTML or
  ingest) and the export-time cleaning family (`glossary`, `drop_urls`,
  `drop_phrases`, `scrub_phrases`, `collapse_repeats`) with a normative pass
  order and the ingest-parity rule (same drop/script/scrub/collapse rules at
  both points; `glossary` export-only). No behaviour change for dir2mcp; the
  gap was recorded in the 0.66.0 entry.

- **0.4.0**: §8.6.2: added **proper-noun spelling hints**
  (`media.translate.name_hints`, default `false`): derived `<source> -> <target>`
  spelling pairs prepended to the chat translate prompt, scoped to a (source,
  target) language pair the implementation carries a convention for, refused
  for an unknown source and for any name it cannot normalise with confidence.
  §8.6.3: named the **export-time cue cleaning** family and added
  **`media.subtitles.expect_script`** (default `""`): a cue with letters but none
  of the declared Unicode script is dropped; digits and one matching letter keep
  a cue; an unknown script name is `CONFIG_INVALID`. Spec-first, ahead of the
  dir2mcp ports of #904 and #985 to `main`.

- **0.3.0** — added **§8.6.13**: windowed decode and partial-transcript coverage.
  A transcript merged from several decode windows MUST record a `coverage` object
  (`windows_attempted`, `windows_decoded`, coalesced `ranges`, `decoded_ms`,
  `duration_ms`) on its `meta_json`, so a recording that decoded one window of
  eight is no longer indexed as a complete transcript. The optional floor
  (`media.stt.min_coverage`, default `0`; `media.stt.on_partial_transcript`,
  `warn|skip`, default `warn`) drops a transcript below the fraction as
  `skip_reason=transcript_partial`, retiring what an earlier run indexed from it.
  Coverage MUST survive the transcript cache, written before the text it
  describes; a cache entry with no record asserts nothing and the floor does not
  apply to it (dir2mcp #961).

- **0.2.0** — §8.6.1: added the **transcript chunk window**. Consecutive
  transcript segments (an STT breath group or a sidecar's authored cue) merge
  into retrieval chunks under a duration rule (`media.transcript_chunk_sec`,
  default 40 s), a silence rule (`media.transcript_chunk_gap_sec`, default 6 s)
  and a speaker-change rule; `0` restores one chunk per segment. A merged chunk
  records the boundaries it merged, and §8.6.3 export cuts them back, so subtitle
  output is unchanged and an authored sidecar cue survives a round trip
  (dir2mcp #955).

- **0.1.0** — Migrated from SPEC.md §8.6 (subsections 8.6.1–8.6.11), preserving
  every normative requirement verbatim. External cross-references rewired to
  stable doc IDs: §1→df-000, §5/§5.2/§5.4→df-003 (transcript `meta_json` +
  diarization speaker storage) with the `time` `Span` shape pointing to df-005,
  §7/§7.6/§7.7/§7.8/§7.9→bs-002, §7.4(.C)→td-004, §8.1.4/§8.5→td-001,
  §8.1.7→td-002, §9.2/§9.3→bs-003, §14.4→df-008, §16.2→bs-011. Intra-section
  `§8.6.x` references are retained as in-document subsection anchors. Cross-doc
  IDs are written as bare IDs (matching df-003/df-005), since several targets
  (bs-002, td-001, td-002) are not yet migrated.
- **Drift note:** the search and open-media-clip tool surfaces (`§15.2`,
  `§15.11`) are cited inline by tool name; their behavior is specified in
  [bs-007](../behavior/bs-007-tool-specifications.md) and their schemas in df-007.
