# Trust model

The registry is *trust-minimized by construction*: of the whole
resolution chain, **exactly one link requires authority**, and it is the
weakest possible — a single key. Everything else is re-derivable
mathematics. This page states precisely what is trusted, what is proven,
and — just as important — what is **not** authority.

## The free primitive, restated

The ledger binds metadata to nothing by itself. What it guarantees is:

- a transaction `T` was included in a valid block, and
- the ledger checked `T`'s witness set `C` (vkey witnesses; native/Plutus
  script conditions it actually evaluated).

So the only thing you can build on is **co-occurrence under a checked
witness set**. A registry record is a piece of metadata; it becomes
*authoritative* only when the transaction carrying it was authorized by
the credential that controls the thing the record points at.

## What identifies a book, and who controls it

| Concept | On-chain representation |
|---|---|
| Book identity | the **thread token** `(policyId, assetName)` — the state NFT, asset name derived from the boot seed `OutputReference` |
| Book owner | `stateOwner` in the state datum — a **payment key hash** (28 bytes) |
| Book state | the **root** in the state datum (commits the book's contents) |

A book is its thread token. The owner is a key. This is what makes naming
the *easy* case: authority over a book reduces to a vkey signature.

## Authority predicate (the one trusted link)

A registry record about book `B` is **authoritative** iff its carrying
transaction demonstrates control of `B`'s `stateOwner`, in one of these
ways:

1. it bears a **vkey witness equal to `B.stateOwner`** (a self-signed
   transaction is enough — no MPFS operation required); **or**
2. it **spends `B`'s state UTxO** (the one carrying `B`'s thread token)
   under an **owner-authorized redeemer**: `Boot`, `Update`, `Reject`, or
   `End` — each of which the validator gates on the owner signature.

That is the entire trusted surface. The owner vouches for the *meaning*;
nothing else is taken on faith.

## What is explicitly NOT authority

These are the traps the verifier must reject. Each is a real on-chain
action that looks tempting but proves nothing about ownership:

!!! danger "Not authority"
    - **A requester / retract spend.** Anyone may create a request UTxO
      at the (permissionless) request script, and the requester may
      `Retract` it. A transaction touching the request script proves only
      *"someone proposed to B"* — never ownership. A claim bound to a
      request or retract is invalid.
    - **Spending "at the MPFS script hash."** The state script hash is
      **shared by every book in the world** and the request script is
      spendable by non-owners. "Saw a spend at script `H`" tells you
      neither *which* book nor *who*. Authority is the thread token + the
      owner key, never the script hash.
    - **Mere presence of metadata.** Metadata is free; anyone can emit
      `name = "Elaborate"`. Presence is not a claim until bound to the
      authority predicate above.

## Two tiers of trust for distributed assets

For content fetched off-chain (blueprints, shapes, schemas, graphs),
separate two things that are easy to conflate:

- **Code / data identity — trustless.** A pointer is honored only if the
  fetched bytes reproduce the referenced content hash, and (for
  parameterized scripts) the re-applied parameters reproduce the on-chain
  script hash. Pure math; no signature needed; anyone may publish the
  pointer. See [Blueprint distribution](blueprint-distribution.md).
- **Human annotations — advisory.** Titles, descriptions, and the
  *meaning* ascribed to fields are not bound to any hash. They are hints
  unless separately **owner-signed** (the same authority predicate). The
  recomputed hash is ground truth; prose is a convenience.

## Availability is the only residual dependency

A curator/indexer can *omit* records or *unpin* content, but can never
*forge* either — every record re-verifies against the authority
predicate, and every blob re-verifies against its hash. So the trust
floor is availability, not integrity. The mitigations are operational
(pin what you resolve; use multiple sources), not cryptographic. See the
[RDF graph store](rdf-graph-store.md) for the trust-minimized hybrid where
a curated index still carries each record's independent proof.

## Why this stays inside a pure WASM verifier

Every check above is decidable from proof-bearing facts with no `IO`:

- the authority predicate needs the tx witness set + the book's current
  `stateOwner` (a fact verified by `cardano-mpfs-client`);
- the content checks need the fetched bytes + a hash function.

No Plutus evaluation, no clock, no network on the verifier path — so the
same verdict is reached in the browser (wasm/js), in a CLI, and in tests.
This is the constitution's *pure verifier core* applied to naming.
