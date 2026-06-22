# Roadmap

The registry is built bottom-up: the single trusted link first, then the
trustless layers below it, then the experience on top. Each phase is an
epic; each ships something independently verifiable.

## Phasing

```mermaid
flowchart LR
  d["Design + docs<br/>(this site)"] --> v1
  v1["Epic 1 — Book naming<br/>name → cage"] --> bp
  bp["Epic 2 — Blueprint distribution<br/>script hash → CID"] --> rdf
  rdf["Epic 3 — RDF graph store<br/>triples + proofs"] --> spa
  spa["Epic 4 — Inspector SPA<br/>Books view"]
```

### Phase 0 — Design + docs (current)

This site. The full design, published, before coding — so every later
ticket executes against a stable, written design. The immediately-
following step is the **Lean formalization** of the
[v1 invariants](design/book-naming.md#invariants-to-formalize-feeds-3),
per the constitution's design-first principle.

### Epic 1 — Book naming (v1)

The single trusted link of the [resolution chain](index.md#the-resolution-chain).
Tracked as [#1](https://github.com/lambdasistemi/cardano-rdf-registry/issues/1).

| Ticket | Scope |
|---|---|
| [#2](https://github.com/lambdasistemi/cardano-rdf-registry/issues/2) | repo bootstrap — flake, nixos CI, Lean skeleton |
| [#3](https://github.com/lambdasistemi/cardano-rdf-registry/issues/3) | design + Lean invariants for owner-bound name claims |
| [#4](https://github.com/lambdasistemi/cardano-rdf-registry/issues/4) | book-claim record schema (CBOR + metadata label) |
| [#5](https://github.com/lambdasistemi/cardano-rdf-registry/issues/5) | owner-bound claim verifier (pure, wasm/js) |
| [#6](https://github.com/lambdasistemi/cardano-rdf-registry/issues/6) | name→cage resolution fold |

Delivers: the claim record, the pure verifier, and the resolution fold.
See [Book naming (v1)](design/book-naming.md).

### Epic 2 — Blueprint distribution

Content-addressed, leaderless asset distribution: the
`script hash → ipfs://CID` pointer with the recompute-hash +
param-apply check. Trustless; no authority needed. See
[Blueprint distribution](design/blueprint-distribution.md).

### Epic 3 — RDF graph store

Triples in the MPF trie, inclusion/exclusion proofs, reserved keys, and
the propose/commit/read role model; query + validate via
`rdf-shapes-wasm`. See [RDF graph store](design/rdf-graph-store.md).

### Epic 4 — Inspector SPA

The Books view: resolve a name, verify the book, fetch + verify its
blueprint, decode and query its graph — all client-side. Shares the
browser-local, stateless-server, thin-verifying-client shell pattern of
the Amaru co-signing workbench.

## Principle ordering

The phasing mirrors the [trust model](design/trust-model.md): establish
the *one* place authority is needed (naming) first, then build only
math-checkable layers beneath it, so each addition lowers — never raises
— the trust floor.
