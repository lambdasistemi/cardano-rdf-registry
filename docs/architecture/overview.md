# Architecture

The registry is a thin layer over three shipped systems. Its own job is
small and sharp: **define the records that bind names and assets to
on-chain books, and verify them with pure functions that run anywhere.**

## Layers

```mermaid
flowchart TB
  subgraph UI["Inspector SPA (browser)"]
    books["Books view"]
  end
  subgraph REG["cardano-rdf-registry (this repo)"]
    claim["claim records<br/>(name → cage, blueprint pointer)"]
    verify["pure verifier + resolution fold"]
  end
  subgraph REUSE["Reused engines"]
    mpfs["cardano-mpfs-client<br/>(MPFS fact verifier)"]
    cqrdf["cardano-rdf / cq-rdf<br/>(tx → RDF graph, asset bundles)"]
    shapes["rdf-shapes-wasm<br/>(SPARQL 1.1 + SHACL Core)"]
  end
  chain["Cardano chain<br/>(MPFS cages + metadata)"]
  ipfs["IPFS<br/>(content-addressed bundles)"]

  books --> verify
  verify --> claim
  verify --> mpfs
  books --> cqrdf
  books --> shapes
  mpfs --> chain
  claim --> chain
  claim --> ipfs
```

Everything in the **REG** box is pure and cross-target (native + wasm +
js). Effects — reading the chain, fetching from IPFS, talking to a wallet
— live only in the SPA/CLI shell and feed proof-bearing facts into the
pure core.

## What each reused engine provides

### `cardano-mpfs-client` — the proof verifier

MPFS books are the on-chain substrate. `cardano-mpfs-client` is the pure,
offline verifier that confirms proof-bearing facts (snapshot + UTxOs with
CSMT proofs + MPF facts) against a trusted root, with no `IO`. It already
cross-compiles to wasm/js (the cage-helper/wasm work). The registry uses
it to learn, trustlessly, a book's current owner and root.

### `cardano-rdf` (`cq-rdf`) — graph emission and the asset-bundle model

`cq-rdf` turns any Cardano transaction into a deterministic RDF graph, and
— crucially — already defines the **asset bundle** an application ships to
give that graph meaning:

| Asset | Slot | Parametrizes |
|---|---|---|
| overlay | `cq-rdf overlay` | the app's entities, labels, attestations |
| blueprints | `cq-rdf blueprint` | typed datum/redeemer decode (CIP-57) |
| metadata schemas | `cq-rdf metadata` | typed interpretation of metadata labels |
| shapes | `cq-rdf shacl` | SHACL conformance + hygiene constraints |

These bundles are exactly the "books" the registry distributes. The
registry does not invent a new asset format — it names and content-
addresses the bundles `cq-rdf` already consumes.

### `rdf-shapes-wasm` — query and validation, in the browser

A shipped Rust engine exposing `query` (SPARQL 1.1, Oxigraph) and
`validate` (SHACL Core, rudof) over in-memory Turtle, compiled to browser
wasm (plus native FFI and CLI). The Inspector SPA runs real SPARQL
queries and SHACL validation client-side against a verified graph — no
server, no JVM/Jena.

## The registry's own surface

Only two things are genuinely new here, and both are pure:

1. **Records** — small, self-verifying on-chain records (a name claim; a
   blueprint pointer) plus reserved-key conventions inside a book's trie.
   See [Book naming](../design/book-naming.md) and
   [Blueprint distribution](../design/blueprint-distribution.md).
2. **Verifier + resolution** — pure functions that decide whether a record
   is authoritative (the [trust model](../design/trust-model.md)) and fold
   the valid ones into a `name → cage` directory.

## MPFS substrate facts that shape the design

Two facts about the MPFS validator drive every design decision; both are
established from the on-chain code, not assumed:

- **There are two script addresses.** The **state/cage** script (the book
  itself) is spent owner-only (Update/Reject/End). The **request** script
  (proposals) is spent by requesters (Retract) or consumed during the
  owner's Update/Reject. Boot and request-creation are permissionless.
- **The state script hash is shared across all books.** It is one
  unparameterized validator; books are distinguished only by a **thread
  token** `(policyId, assetName)`, the asset name derived from the boot
  seed `OutputReference`. The request script *is* parameterized per
  `(policyId, cageTokenName)`, so one blueprint backs many applied hashes.

The consequence — central to the whole project — is that the script hash
is **not** a book's identity and spending at it is **not** owner
authority. The book's identity is its **thread token**; its authority is
the **`stateOwner` key**. The [trust model](../design/trust-model.md)
makes this precise.
