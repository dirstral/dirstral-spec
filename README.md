# Elsefind specification

Elsefind lets people and agents search independently hosted archives. A publisher
runs `dir2mcp` to index a collection and decides which excerpts and metadata it
shares. The `elsefind` CLI can query several publishers and combine results with
citations.

This repository defines the [MCP contracts](docs/SPEC.md) for interoperable
servers and clients. The change from Dirstral to Elsefind preserves the
`dir2mcp` command, existing schema identifiers and MCP tool names.

## Scope

The specification covers the following areas.

- protocol and tool contracts
- schema and error taxonomy
- versioning and compatibility policy
- x402 extension contract
- [Search shares v1](spec/shares/v1/README.md), an experimental stateless MCP endpoint for federated retrieval

## Layout

- `docs/` human-facing normative and explanatory docs
- `spec/` machine-oriented contract artifacts and indexes

## Governance

- Spec changes require maintainer review.
- Breaking changes require a major version bump in `spec/versioning.md`.
- Implementations must not diverge from this repo without explicit version negotiation.
