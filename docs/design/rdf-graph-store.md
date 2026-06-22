# RDF graph store

!!! note "Later epic"
    Designed-but-not-yet-scheduled. This is where MPFS earns its keep
    beyond "a name": a book *is* a verifiable named RDF graph.

A book is a **named RDF graph**, stored as entries in its MPFS trie, with
the on-chain **root** committing to the whole graph. Readers verify
triples — membership *and* non-membership — offline, then query and
validate them with [`rdf-shapes-wasm`](https://github.com/lambdasistemi/rdf-shapes-wasm).

## Triples as trie entries

Each RDF triple `(s, p, o)` becomes a key→value entry:

```
key   = blake2b_256( rdf_canon(s) ‖ rdf_canon(p) ‖ rdf_canon(o) )
value = 0x01            # presence marker (triple-as-key, closed-world semantics)
```

The book's state-datum **root** then commits to the entire graph. The
script hash is just the protocol; the per-book **root is the real trust
anchor** — the honest reading of "rooted on MPFS".

## Membership *and* non-membership, for free

This is the property off-chain RDF cannot give:

- **Inclusion proof** ⇒ "graph `G` asserts `⟨s,p,o⟩`."
- **Exclusion proof** ⇒ "graph `G` does **not** assert `⟨s,p,o⟩`."

Both come straight from the MPF primitives in `cardano-mpfs-client`, with
no server trust. That makes verifiable, closed-world-ish queries possible
from a light client.

## Reserved keys

Book metadata lives as ordinary entries under reserved keys, so it ships
*with proofs* in the same bundle a resolver already fetches:

| Key | Meaning |
|---|---|
| `@name` | the book's self-asserted name (cross-check against the [name claim](book-naming.md)) |
| `@blueprint` | `ipfs://CID` of the asset bundle (see [blueprint distribution](blueprint-distribution.md)) |
| `@schema` | metadata/datum schema reference |
| `@license`, `@prev` | license; prior root(s) for history |

A light client resolving a book gets name, code reference, and schema in
one MPF inclusion-proof bundle — no separate metadata scan.

## The role model is a curation model

The MPFS validator's roles map cleanly onto a curated graph:

```mermaid
flowchart LR
  req["requesters<br/>(anyone)"] -->|"propose triples<br/>(request-insert/delete)"| queue["proposal queue<br/>(request UTxOs)"]
  queue -->|"Update (commit)"| owner["owner<br/>(maintainer)"]
  queue -->|"Reject"| owner
  req -->|"Retract un-accepted"| queue
  owner -->|"new root"| committed["committed graph<br/>(state UTxO root)"]
  committed -->|"read + verify (inclusion/exclusion)"| world["the world<br/>(readers)"]
```

- **requesters** = contributors who *propose* triples — permissionless,
  so anyone can suggest.
- **owner** = maintainer who *commits* proposals (`Update`) or refuses
  them (`Reject`); requesters can `Retract` un-accepted proposals.
- **the world** = readers verifying triples against the on-chain root.

So a book is a **permissioned-write, public-read, cryptographically-
verifiable RDF graph with an open proposal queue.**

## Query and validate — client-side

Once the triples are verified against the root, the SPA hands the graph
to `rdf-shapes-wasm`:

- **SPARQL 1.1** (Oxigraph) answers cross-triple questions — "is this
  triple asserted?", lattice queries over the graph.
- **SHACL Core** (rudof) validates the graph against the book's shapes —
  the same shapes act as an author gate (pre-commit) and an auditor
  classifier (post-hoc), exactly as in `cq-rdf`.

All client-side, in wasm, over a graph whose every triple carries a
proof.

## Trust-minimized index hybrid

For discovery across many books, an index can be a **curated MPFS
registry book** where each entry carries its original self-signed claim
proof. The curator is then just an indexer: it can include or omit, but
cannot forge, because every entry is independently re-verifiable. This is
the same hybrid noted in the [trust model](trust-model.md#availability-is-the-only-residual-dependency)
— light-client proofs *and* permissionless authority.

## Where naming meets the graph

The [name claim](book-naming.md) (`name → cage`) is the cross-book
directory; the reserved `@name` key is the book's own self-assertion.
A resolver cross-checks them: the trusted, owner-signed claim is
authority; the in-trie `@name` is a convenience that should agree.
