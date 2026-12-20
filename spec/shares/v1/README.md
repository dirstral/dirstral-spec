# Elsefind search shares v1

**Status** Experimental, opt-in. **Protocol** MCP 2025-11-25 over HTTP.

A publisher grants one consumer permission to search a collection and read
short excerpts. The publisher runs retrieval and selects the fields that leave
the archive. A coordinator can query several independent publishers in parallel.
The ordinary MCP endpoint, its sessions and its tool schemas are unchanged.

## Endpoint

Expose `POST /shares/{shareID}/mcp` only when explicitly configured. An unconfigured
endpoint returns HTTP 404. The reference server refuses service (HTTP 503)
when ordinary authentication is off or x402 is enabled. Expose a remote
endpoint over HTTPS. HTTP is for loopback development. Clients MUST NOT follow redirects or forward one
publisher's credentials to another endpoint.

Each request carries `Authorization: Bearer <consumer token>`. The publisher
MUST authorize the specified share on every call, including discovery, and MUST
honor revocation on the next request without requiring a restart. Before
releasing results, recheck the grant and withhold the response if it changed. No other
share or ordinary MCP privileges follow from this grant. A publisher MUST fail
closed on a missing or invalid policy or an unavailable usage ledger.

The endpoint is stateless. The client sends `initialize`, then
`notifications/initialized` (HTTP 202 with an empty body). It can then call
`ping`, `tools/list` or `tools/call`. There is no session ID. Requests and
responses use JSON-RPC 2.0. The client sends `Content-Type: application/json`,
`Accept: application/json, text/event-stream` and the negotiated
`MCP-Protocol-Version` on subsequent requests. Replies to requests use
`application/json` and preserve the request ID.

The only tool is `dirstral_search_share`. This name stays the same on the wire
so clients built for Dirstral can use Elsefind shares. Its advertised schemas are
[search-input.json](search-input.json) and
[search-output.json](search-output.json). A protocol error uses JSON-RPC
`-32601` for an unknown method and `-32602` for an unknown tool or invalid
arguments. Auth and service failures use HTTP statuses.

| HTTP | Meaning |
| --- | --- |
| 401 | No valid grant for this share, including expiry and revocation |
| 429 | Rate or disclosure budget exhausted |
| 503 | The publisher cannot safely serve the search |

## Search

```json
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"dirstral_search_share","arguments":{"query":"offshore wind","k":5}}}
```

The query contains 1 to 512 Unicode code points and MUST include a
non-whitespace character. Trim surrounding whitespace before search. An
omitted `k` defaults to 10. Only integers from 1 to 20 are valid. The caller
cannot supply paths, filters, grant identifiers, credentials or other tools
in the arguments.

The publisher MUST restrict candidates to the share's directory and return
only assets on its explicit allowlist. It MUST apply its ordinary document
withdrawal and secret screening rules. An asset may be absent from results
even if allowed. The only disclosed metadata is that in the output schema.
The text content and errors MUST NOT reveal additional archive information,
local paths, chunk IDs or credentials.

The result includes MCP `content` and this form of `structuredContent`.

```json
{
  "publisher": "north",
  "share": "reports",
  "revision": "r3",
  "indexing_complete": true,
  "hits": [{
    "asset_id": "interview-37",
    "title": "North Sea interview",
    "owner": "North Audio",
    "license": "Contact owner for reuse",
    "rep_type": "transcript",
    "snippet": "The offshore wind project started in 2024.",
    "span": {"kind":"time","start_ms":15000,"end_ms":19200},
    "score": 0.81
  }]
}
```

Return at most `k` hits, with `[]` for zero matches. Each snippet is nonempty
and at most 480 Unicode code points. Preserve the representation type.
Use inclusive one-based lines, one-based pages or millisecond time intervals
with a nonnegative start and strictly later end. A line range MUST end at or
after its start. Use `{"kind":"document"}` if no supported range applies.
Preserve `span.derivation` when supplied (`observed` or `generated`). Consumers
MUST NOT present generated material as a transcript or observed event. Omit
all other extra span attributes. Only the publisher can interpret its score.
A license label describes terms. A search grant confers no download or reuse
permission.

## Policy and accounting

The reference operator format is [policy.json](policy.json). A publisher can
use another format if the resulting external contract is identical. In
dir2mcp, `DIR2MCP_SHARES_FILE` points to the local JSON file. Keep the file
outside indexed folders. Store bearer values in the referenced environment
variables. Select unique, high-entropy credentials for all grants, separate
from the ordinary MCP credential. The reference format requires at least
16 printable ASCII characters excluding spaces.

```json
{
  "publisher":"north",
  "shares":[{
    "id":"reports",
    "revision":"r3",
    "path_prefix":"reports/",
    "assets":{
      "reports/interview.mp4":{
        "id":"interview-37",
        "title":"North Sea interview",
        "owner":"North Audio",
        "license":"Contact owner for reuse"
      }
    },
    "consumers":[{
      "id":"newsdesk",
      "token_env":"NORTH_NEWSDESK_TOKEN",
      "scopes":["search"],
      "expires_at":"2030-01-01T00:00:00Z",
      "per_minute":30,
      "monthly":500,
      "monthly_chars":60000
    }]
  }]
}
```

The policy is at most 16 MiB of UTF-8. Reject duplicate keys, unknown fields
and field names that differ in case. Share IDs are unique per publisher. Asset and
consumer IDs are each unique within their share. Use an RFC 3339 expiration
instant. At or after that instant the grant is invalid. Publishers can remove
a consumer, asset or share. Empty arrays and empty asset maps are valid.
Replace the complete file atomically. Publishers SHOULD advance the revision
when changing released content or terms. It is an operator label, with no
guarantee that historical revisions remain available.

Paths are relative to the corpus, slash-separated and at most 4096 bytes.
A prefix ends in a slash. Asset keys are full paths under that prefix. No
hidden or empty components, backslashes, colons, control characters or
traversal are allowed. Reject leading or trailing whitespace in each component.
The schema covers shape. Implementations MUST also
check path containment, byte lengths, uniqueness and resolved credentials.

Charge a successful search, including one with no matches, to
`(publisher, share, consumer)`. Persist requests, result count and sum of
returned snippet lengths in Unicode code points. Enforce request budgets
per UTC calendar minute and month, plus a monthly character budget. Count
repeated excerpts again. A publisher MUST check and commit all increments
atomically before releasing results. Rejecting a search consumes no budget.
Concurrent calls MUST NOT exceed a limit. Counters survive process restart,
credential rotation and share revision changes. Handshakes and discovery
consume no search budget.

## Consumer behavior

The reference coordinator reads a [peer list](peers.json) of up to 32 entries
and 256 KiB. Each ID must be unique. Check the URL path against the named
share. Use an absolute HTTPS URL without user info, query or fragment. HTTP
is allowed only at a numeric loopback address. Each peer needs a distinct
consumer credential, separate from the ordinary MCP token.

```json
{
  "peers": [{
    "id": "north-reports",
    "name": "North Audio",
    "publisher": "north",
    "share": "reports",
    "endpoint": "https://north.example/shares/reports/mcp",
    "token_env": "NORTH_NEWSDESK_TOKEN"
  }]
}
```

A coordinator selects only explicitly configured peers. Each selected
publisher sees the search query. The coordinator MUST check the returned
publisher and share against its configuration, isolate peer errors, and
identify incomplete coverage when any selected peer fails or reports
`indexing_complete: false`. An empty result from an unavailable peer cannot
establish that no evidence exists.

Use a common ranking function over allowed candidates. When combining
duplicates retain each citation's publisher, share, revision, asset ID,
representation type, span and rights metadata. A local chunk ID or an
archive's top score has no global meaning. Revocation controls future
requests. A publisher cannot recall excerpts a consumer has already saved.
