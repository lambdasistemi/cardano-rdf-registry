# Book naming (v1)

The first epic. **Resolve a human name to an on-chain book (an MPFS
cage), via an owner-bound claim that any client re-verifies offline.**
This is the smallest coherent trust-minimized slice: it delivers the
single trusted link of the resolution chain and nothing below it.

Scope is strictly naming. Blueprint distribution and the RDF graph store
are later epics; this page assumes only the
[trust model](trust-model.md).

## The claim record

A name claim is a tiny piece of transaction metadata. It binds a name to
a book and, optionally, vouches for a specific root.

```
label 1694                       # to be registered via CIP-10
{
  "t":    "book",                # record discriminator
  "name": "Elaborate",           # the name being claimed
  "cage": <policyId ++ assetName>,   # the thread token = book id (32B + name)
  "root": <32 bytes>             # OPTIONAL: the root the owner vouches for
}
```

- `cage` is the book's identity (its thread token), **not** a script hash.
- `root` is optional; when present it lets a resolver pin the name to a
  specific book state the owner explicitly endorsed.
- The record is carried by an ordinary transaction. It carries **no
  authority on its own** — authority comes entirely from how that
  transaction is witnessed (below).

The CBOR encoding is byte-stable and ledger-native; golden tests fix the
wire format. The metadata label is reserved through CIP-10; until then a
placeholder in the registered-experimental range is used and documented.

## How a name is claimed

Because authority reduces to the owner key, claiming is the **easy
pubkey case** — no contract, no locked value, just a witnessed
transaction. Any of these is a valid claim of `name → B`:

- **Self-tx (cheapest).** The owner spends any UTxO at their own address,
  attaches the claim metadata, and signs. The vkey witness *is* the
  proof.
- **At boot.** Include the claim in the `Boot` transaction that creates
  the cage — the booter becomes `stateOwner`, so the claim is owner-
  authorized atomically with creation.
- **Riding an owner op.** Attach the claim to a normal `Update`/`Reject`/
  `End` transaction, which already spends the state UTxO under the owner
  signature.

Re-claim, rename, and revoke are just more claims; resolution
(below) settles conflicts by slot. No special revoke record is needed in
v1 — a later valid claim supersedes an earlier one.

## The verifier (pure, wasm/js)

The core of the epic is one pure, total function:

```haskell
verifyBookClaim
    :: Claim            -- the decoded metadata record
    -> CarryingTxFacts  -- the tx that carried it: witnesses + any state spend
    -> OwnerFact        -- B.stateOwner, from a cardano-mpfs-client-verified fact
    -> Verdict          -- Valid | Invalid <reason>
```

It returns `Valid` iff the [authority predicate](trust-model.md#authority-predicate-the-one-trusted-link)
holds: the carrying tx bears a vkey witness equal to `stateOwner`, **or**
it spends `B`'s state UTxO under `Boot`/`Update`/`Reject`/`End`. It
returns `Invalid` for a requester/retract spend, a spend at the bare
script hash, or metadata with no qualifying witness.

No `IO`, no clock, no network. `OwnerFact` is supplied by the
`cardano-mpfs-client` fact verifier; the function itself is a decision
over data, so it runs identically in the browser, a CLI, and tests. Its
QuickCheck properties mirror the Lean theorems from the design-first pass
(#3).

## Resolution — name → cage

A directory is a **fold over all valid claims**:

```
resolve(name) =
    among all claims c with c.name == name and verifyBookClaim(c, …) == Valid,
    take the one with the greatest block slot   -- last-valid-by-slot
    → c.cage
```

- **Last-valid-by-slot** gives deterministic conflict resolution and
  free rename/revoke: the most recent owner-authorized claim wins.
- The fold is pure; it consumes already-verified claims, so it too
  cross-compiles to wasm/js and is the entry point the SPA calls.

## Namespacing and squatting

Because metadata is free, anyone can emit `name = "Elaborate"`. The
resolution policy decides what that means. Three options, in order of how
much trust they require:

1. **Credential-namespaced (recommended default).** A name is always
   `(owner-credential, label)`. No collisions, no squatting — you can
   only ever name within your own namespace, and the UI shows the owner.
   This matches MPFS's single-owner book model exactly and is the v1
   default.
2. **Global flat names.** A single global "Elaborate". Requires
   first-seen-by-slot + tie-breaks + transfer/revoke rules and invites
   squatting unless bonded — which breaks "free". Not in v1.
3. **Curated global overlay.** A global directory with a verification
   badge / trust-on-first-use, where the UI shows "claimed by credential
   Z" and lets the user judge. A later, optional layer on top of (1).

v1 ships **credential-namespaced** as the trustless base. A global
overlay, if added, still carries each entry's independent claim proof so
the curator can omit but never forge — the same trust-minimized hybrid
described for the [RDF graph store](rdf-graph-store.md).

## Out of scope for v1

- Distributing the book's *assets* by hash → [Blueprint distribution](blueprint-distribution.md).
- Reading the book's *contents* (triples, proofs) → [RDF graph store](rdf-graph-store.md).
- The Books SPA UI.

## Invariants to formalize (feeds #3)

Stated precisely so the Lean pass can turn them into predicates +
preservation theorems:

- **Authority soundness.** `verifyBookClaim` returns `Valid` only if the
  carrying tx satisfies the authority predicate; in particular a
  requester/retract-only or bare-script-hash spend is always `Invalid`.
- **Resolution determinism.** For a fixed set of claims, `resolve(name)`
  is a function (single result), equal to the `cage` of the
  highest-slot valid claim, and `⊥` when no valid claim exists.
- **Monotone supersession.** Adding a strictly-later valid claim for
  `name` can only change `resolve(name)` to that claim's `cage`.
