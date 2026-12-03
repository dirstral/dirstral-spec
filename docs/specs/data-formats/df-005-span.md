# df-005: Span

- **ID:** df-005
- **Version:** 0.7.0
- **Status:** Draft
- **Supersedes:** —
- **Superseded-by:** —
- **Source:** SPEC.md §15.1.1 (migrated verbatim; one normative clarification added, see Changelog)

## Scope

A `Span` is the provenance coordinate for a citation: a line range, a page, a
time range, a page-region with a bounding box, or a whole document. It is a
shared type referenced by [df-006 (`Hit`/`Citation`)](df-006-hit-citation.md)
and by the `open_file` tool output.

## Specification (normative)

### Recognition metadata on a `time` span

A span produced by the recognition capability MAY carry the attribution the
recognizer recorded:

* `entities`, an array of entity ids;
* `event`, the producer's event token.

These are the values `dir2mcp_search` and `dir2mcp_ask` filter on through their
`entities` and `events` arguments (bs-007). A served hit that carries them lets a
caller see WHY it matched rather than only that it did. The filter is otherwise
opaque: a caller who asks for `events: ["home_run"]` and receives five hits has
no way to confirm all five carry that event, nor to tell a filtered result from
an unfiltered one.

A span MAY also carry `derivation`, either `observed` or `generated`. It answers
a question a reader of the text cannot: whether the annotation RECORDS something
or DESCRIBES it.

* `observed` is a reading of something the source recorded: a play-by-play feed
  entry, text read off an on-screen overlay, a face matched against a bank.
* `generated` is a model's description of the media in its own words.

Absent means `observed`, which keeps every producer written before this field
correct without changing its output.

**A consumer MUST NOT present a `generated` annotation as the source's own
account of what happened.** The two are not interchangeable. "Ball, called
strike" read from a feed is a fact about the game; "the crowd erupts as the ball
clears the wall" is one model's reading of some pixels, and it can be
confidently wrong in a way a feed entry cannot. Fluency is why the rule is
needed: a confident sentence reads like evidence, so the more convincing a
description is, the more a reader needs to know it is one.

A span MAY also carry `sources`, an array naming the recognizers that
contributed to the annotation, for example `["scorebug"]` or
`["playbyplay", "face"]`.

`sources` and `derivation` answer different questions and neither replaces the
other. `derivation` says whether an annotation RECORDS or DESCRIBES, which is a
two-value judgement about kind. `sources` says WHICH component produced it,
which is what lets a client weigh one reading against another.

That difference is practical, not theoretical. Recognizers within one
implementation vary widely in reliability: a scorebug reader that covers most of
a broadcast and a face matcher that covers a fraction of it are both `observed`,
and a viewer asking "how do you know" deserves to be told which one spoke. A
client MAY therefore use `sources` to explain a hit or to weigh it.

**The vocabulary is producer-defined and NOT enumerated here.** The recognizers
an implementation runs are its own design, and freezing their names in this
document would make adding one a spec change. A client MUST therefore treat an
unrecognized tag as opaque and render it verbatim rather than error, which is
the same rule the skip-reason enum states for its own additive growth.

`sources` is provenance, not a relevance signal. An implementation MUST NOT
require a client to read it in order to rank or filter correctly.

All four fields are **optional and additive**, exactly as `speaker` is: a
consumer that does not recognize them MUST treat the span as it did before. A
shot caption chunk (SPEC.md §8.11) can carry `entities` and `attributes`, from
a structured caption answer, and never `event` or `sources`; its `derivation`
is `generated`. An on-screen text chunk (SPEC.md §8.12) can carry
`attributes` with the one key `role`, and never `entities`, `event` or
`sources`. It has no `derivation`: the backend read the text from the frames,
and absent means `observed`. A synopsis chunk (SPEC.md §8.13) uses the fields
of an editorial annotation (below), with `derivation` `generated` and never
`sources`. Any other chunk that is not a recognition or editorial annotation
carries none of them.

### Editorial annotation metadata on a `time` or `document` span

An `editorial` annotation (SPEC.md §7.11) is imported from an external source
that people wrote. Its span uses the same fields as a recognition annotation,
so the `entities`, `events`, `attributes` and `sources` filters apply to it
unchanged:

* `entities`: on a person annotation, `[<person id>]`, the normalized name
  (SPEC.md §7.11.4); absent on a segment or description annotation;
* `event`: `appears` (a person), `segment` (a timecoded segment) or
  `description` (the document-level text);
* `attributes`: `display_name` on a person annotation, and `role` when the
  record gives one; on every annotation, each match provenance value that the
  record has (`match_score`, `external_id`, `external_name`, `external_date`)
  each extra scalar `match` member as `match_<member>`, and each extra
  top-level scalar field of the record (SPEC.md §7.11.2);
* `sources`: `[<source name>]`, always present.

An `editorial` span carries no `derivation`. It is neither a reading of the
source nor a model's description: it is authored data, and the hit's
`rep_type: editorial` says so. A consumer MUST present it as an editor
annotation from the named source, never as transcript text and never as model
output.

### Synopsis metadata on a `time` or `document` span

A synopsis (SPEC.md §8.13) is a record in the editorial record shape that a
text model writes. Its chunks use the editorial mapping of SPEC.md §7.11.4 and
the span kinds below, with three differences:

* `derivation` is `generated` on every span, also on the `document` span. A
  consumer MUST present a synopsis hit as a generated summary of the
  recording, never as an editor annotation and never as transcript text.
* `sources` is never present: a synopsis has no import source.
* `attributes` holds `display_name`, `role` when the record gives one and
  `main` (the string `true` or `false`) when the record gives one, on a person
  annotation only. No match provenance and no extra field is added.

`rep_type: synopsis` on the hit also tells a synopsis from an `editorial`
record. SPEC.md §8.13.6 is the normative text.

Span kinds, per annotation:

* a person annotation: the whole-media `time` span `[0, duration_ms]` when the
  media duration is known, otherwise the `document` span;
* a segment annotation: a `time` span;
* a description annotation: always the `document` span.

The `document` span therefore also MAY carry `entities`, `event`,
`attributes` and `sources`. SPEC.md §7.11.4 is the normative text.


A `Span` is exactly one of five variants, selected by `kind`. Each variant is
`additionalProperties: false`.

```json
{
  "type": "object",
  "oneOf": [
    {
      "additionalProperties": false,
      "properties": { "kind": { "const": "lines" }, "start_line": { "type": "integer" }, "end_line": { "type": "integer" } },
      "required": ["kind", "start_line", "end_line"]
    },
    {
      "additionalProperties": false,
      "properties": { "kind": { "const": "page" }, "page": { "type": "integer" } },
      "required": ["kind", "page"]
    },
    {
      "additionalProperties": false,
      "properties": {
        "kind": { "const": "time" },
        "start_ms": { "type": "integer" },
        "end_ms": { "type": "integer" },
        "speaker": { "type": "string", "description": "Optional (td-003): stable per-transcript speaker id on a diarized transcript." },
        "speaker_label": { "type": "string", "description": "Optional human-readable speaker name (td-003)." },
        "entities": { "type": "array", "items": { "type": "string" }, "description": "Optional (bs-007 design 0004): entity ids the recognizer attributed to this span." },
        "attributes": { "type": "object", "additionalProperties": { "type": "string" }, "propertyNames": { "not": { "pattern": "^dir2mcp:" } }, "description": "Optional (SPEC.md §9.10): producer-defined key/value scopes of the annotation. Present in common.json since spec 0.59.0; listed here from 0.4.0." },
        "event": { "type": "string", "description": "Optional (bs-007 design 0004): the producer's event token for this span. Vocabulary is producer-defined." },
        "derivation": { "type": "string", "enum": ["observed", "generated"], "description": "Optional: whether this span records something observed or something a model generated. Absent means observed." },
        "sources": { "type": "array", "items": { "type": "string" }, "description": "Optional: the recognizers that contributed to this annotation. Producer-defined tags." }
      },
      "required": ["kind", "start_ms", "end_ms"]
    },
    {
      "additionalProperties": false,
      "properties": {
        "kind": { "const": "region" },
        "start_page": { "type": "integer" },
        "end_page": { "type": "integer" },
        "bbox": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "page": { "type": "integer" },
            "l": { "type": "number" }, "t": { "type": "number" },
            "r": { "type": "number" }, "b": { "type": "number" },
            "coord_origin": { "enum": ["TOPLEFT", "BOTTOMLEFT"] }
          },
          "required": ["page", "l", "t", "r", "b", "coord_origin"]
        },
        "section": { "type": "array", "items": { "type": "string" } }
      },
      "required": ["kind", "start_page", "end_page", "bbox"]
    },
    {
      "additionalProperties": false,
      "properties": {
        "kind": { "const": "document" },
        "entities": { "type": "array", "items": { "type": "string" }, "description": "Optional (SPEC.md §7.11): entity ids of a whole-document annotation." },
        "attributes": { "type": "object", "additionalProperties": { "type": "string" }, "propertyNames": { "not": { "pattern": "^dir2mcp:" } }, "description": "Optional (SPEC.md §7.11, §9.10): attributes of a whole-document annotation." },
        "event": { "type": "string", "description": "Optional (SPEC.md §7.11): the annotation's event token." },
        "derivation": { "type": "string", "enum": ["observed", "generated"], "description": "Optional (SPEC.md §8.13): generated on a synopsis chunk. Absent means observed." },
        "sources": { "type": "array", "items": { "type": "string" }, "description": "Optional (SPEC.md §7.11): the annotation's sources." }
      },
      "required": ["kind"]
    }
  ]
}
```

A producer **MUST** emit exactly one of the five defined `kind` values. A chunk
that lacks finer provenance **MUST** be serialized as a `page` span (when a page
is known) or a `document` span — **never** with an empty or unrecognized `kind`.
A `Span` whose `kind` is absent, empty, or outside the enum is non-conforming
and **MUST** be rejected by a strict client (it matches no `oneOf` branch). *(This
clarification codifies the fix for dir2mcp #397: a BM25 hit lacking span
metadata previously serialized `{"kind":""}`, which a strict MCP client rejects
as "Failed to call tool"; the corrected behavior is a `document` fallback.)*

The `region` variant is emitted by structured document extraction (td-004). It
localizes a chunk to a page range (`start_page`/`end_page`, equal when
single-page) and always carries a bounding box (`bbox`); an element without
provenance is recorded as a `page` span instead, never a `region` span with a
missing `bbox`. The section breadcrumb (`section`) is optional (`[]` when none).
The `region` kind and its `section` field are **additive**: clients that do not
recognize the `region` kind, or that ignore `section`, **MUST** degrade
gracefully (treat as a page-level citation on `start_page`).

The `document` variant is emitted by `dir2mcp_open_file` when the requested
`rel_path` is a binary doc type (PDF, audio) and the caller did not supply
`page`, `start_ms`/`end_ms`, or `start_line`/`end_line`. It signals that
`content` is the full extracted / transcript representation rather than a paged
or timed slice. It is also the span of an `editorial` annotation with
whole-document scope (SPEC.md §7.11.4) and of a synopsis description chunk
(SPEC.md §8.13.6), with the optional annotation fields above.

## Examples

```json
{ "kind": "lines", "start_line": 10, "end_line": 18 }
{ "kind": "page", "page": 4 }
{ "kind": "time", "start_ms": 120000, "end_ms": 135000, "speaker": "S1", "speaker_label": "Anchor" }
{ "kind": "region", "start_page": 4, "end_page": 5,
  "bbox": { "page": 4, "l": 72.0, "t": 90.0, "r": 523.0, "b": 410.0, "coord_origin": "TOPLEFT" },
  "section": ["VIRGIN ISLANDS", "Power to provide assistance"] }
{ "kind": "document" }
{ "kind": "time", "start_ms": 4000, "end_ms": 72000, "event": "segment",
  "attributes": { "match_score": "1.25", "external_id": "X-2002" },
  "sources": ["example-catalogue"] }
{ "kind": "document", "event": "description",
  "attributes": { "match_score": "1.25" }, "sources": ["example-catalogue"] }
{ "kind": "time", "start_ms": 0, "end_ms": 1800000, "event": "appears",
  "entities": ["jane doe"], "derivation": "generated",
  "attributes": { "display_name": "Jane Doe", "role": "presenter", "main": "true" } }
{ "kind": "document", "event": "description", "derivation": "generated" }
```

## Changelog

- **0.7.0**: spec 0.108.0: a synopsis chunk (SPEC.md §8.13) uses the editorial span fields `entities`, `event` and `attributes` on a `time` or `document` span, with `derivation` `generated` and never `sources`. The `document` span gains the optional `derivation` field. Additive.
- **0.6.0**: spec 0.106.0: an on-screen text chunk (SPEC.md §8.12) uses the `time` span field `attributes` with the one key `role`, and no `derivation` (absent means `observed`). Additive.
- **0.5.0**: spec 0.105.0: a shot caption chunk (SPEC.md §8.11) uses the `time` span fields `entities` and `attributes`, from a structured caption answer, with `derivation` `generated`. Additive.
- **0.4.0**: spec 0.101.0: the `editorial` annotation (SPEC.md §7.11) uses the
  `time` span fields `entities`, `event`, `attributes` and `sources`, with fixed
  events `appears`, `segment` and `description` and no `derivation`. The
  `document` variant gains the same four optional fields, for an annotation with
  whole-document scope. Additive: a consumer that does not recognize them treats
  the span as before. The `time` variant block now lists `attributes`, which
  `common.json` and SPEC.md §15.1.1 have carried since spec 0.59.0 and this
  copy did not.
- **0.3.0**: added the optional `time` span field `sources`, an array naming
  the recognizers that contributed to an annotation. It is not what `derivation`
  says: `derivation` reports whether an annotation records or describes, and
  `sources` reports which component produced it, so a client can weigh a
  scorebug reading against a face match. The vocabulary is producer-defined and
  deliberately not enumerated, and a client MUST render an unrecognized tag
  verbatim. Provenance only, never required for ranking. Unblocks dir2mcp #861.
- **0.2.0**: added three optional `time` span fields. `entities` and `event`
  carry the attribution a recognizer recorded, which is what the `entities` and
  `events` filters match on, so a served hit can show WHY it matched.
  `derivation` (`observed` or `generated`) separates a reading of something
  recorded from a model's description of the media; absent means `observed`, so
  every earlier producer stays correct. All three are additive in the same way
  `speaker` is: a consumer that does not recognize them treats the span as it
  did before. This document is the source of truth for them, and SPEC.md points
  here. Unblocks dir2mcp #856; precondition for dir2mcp #860.
- **0.1.0** — Migrated from SPEC.md §15.1.1. Added the normative MUST that a
  producer emit a defined non-empty `kind` (codifies dir2mcp #397). Updated
  internal cross-references from `§8.6.8`/`§7.4.B` to `td-003`/`td-004`.
