# cardano-rdf-registry

A **trustless registry for RDF "books"** rooted on the MPFS smart
contract. A human name resolves to an on-chain book (an MPFS *cage*); the
assets a book carries — RDF asset bundles (CIP-57 blueprints, SHACL
shapes, metadata schemas, overlays) — are content-addressed and verified
**offline**.

## The one idea

The chain already gives, for free, the only authority that matters:

> *metadata `M` appeared in a transaction `T`, and `T` was authorized by
> the witness set the ledger actually checked.*

That co-occurrence is the whole primitive. A registry is then an
**off-chain fold** over chain history:

> a record `name → referent` is **valid** iff it appeared in a
> transaction whose witnesses satisfy the referent's controlling
> credential.

Everything in this project is built on that sentence. No server, curator,
or indexer is trusted for integrity — at most for *availability*.

## The resolution chain

Resolving a name to verified code and data is a chain of links, of which
**exactly one needs trust** (the book owner's key); every link below it is
mathematics any client can re-check.

```mermaid
flowchart TB
  name["human name<br/>(Elaborate)"]
  cage["cage id<br/>(thread token = policyId + assetName)"]
  shashes["script hashes<br/>state (direct) + request (apply params)"]
  cid["ipfs://CID<br/>(content-addressed pointer)"]
  bp["verified blueprint<br/>(recompute hash == H)"]
  rdfgraph["RDF graph<br/>(triples, decoded via schemas)"]

  name -->|"owner-signed claim (TRUSTED link)"| cage
  cage -->|derive| shashes
  shashes -->|pointer record| cid
  cid -->|"math: hash matches"| bp
  bp -->|"typed decode"| rdfgraph
```

The single trusted link is the owner-signed claim. The *meaning* of a
book (its name) is vouched by its owner; the *machinery* of a book (its
code and data) is proven.

## What this repo is, and is not

This repository is **integration glue plus the registry-specific logic**.
It does not re-implement proof verification, RDF emission, or query
engines — it composes existing, shipped pieces:

| Dependency | Role |
|---|---|
| [`cardano-mpfs-client`](https://github.com/lambdasistemi/cardano-mpfs-offchain) | Pure, offline verifier of MPFS proof-bearing facts; cross-compiles to wasm/js. |
| [`cardano-rdf`](https://github.com/lambdasistemi/cardano-rdf) (`cq-rdf`) | Deterministic Cardano-tx → RDF graph, and the asset-bundle model (overlay / blueprint / metadata / shapes). |
| [`rdf-shapes-wasm`](https://github.com/lambdasistemi/rdf-shapes-wasm) | SPARQL 1.1 (Oxigraph) + SHACL Core (rudof), shipped to browser wasm. |

## Read next

- **[Architecture](architecture/overview.md)** — the layers and how the
  reused pieces fit together.
- **[Trust model](design/trust-model.md)** — what is proven vs vouched,
  and what is explicitly *not* authority.
- **[Book naming (v1)](design/book-naming.md)** — the first epic: the
  claim record, its verifier, and resolution.
- **[Blueprint distribution](design/blueprint-distribution.md)** and
  **[RDF graph store](design/rdf-graph-store.md)** — the later epics.
- **[Roadmap](roadmap.md)** — phasing.

The authoritative principles live in the
[constitution](https://github.com/lambdasistemi/cardano-rdf-registry/blob/main/.specify/memory/constitution.md).
