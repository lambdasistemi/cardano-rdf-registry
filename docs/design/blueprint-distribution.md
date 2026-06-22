# Blueprint distribution

!!! note "Later epic"
    This is a designed-but-not-yet-scheduled epic. It builds on the
    [trust model](trust-model.md) and is independent of
    [book naming (v1)](book-naming.md).

Distribute a book's **assets** — primarily the CIP-57 Plutus
**blueprint** (`plutus.json`), and by extension SHACL shapes, metadata
schemas, and overlays — so any client can find them **by script hash**
and verify them with **zero trust in the publisher**.

## Why this is the trustless case

Unlike naming (which needs the owner's vouch), blueprint distribution
needs **no authority at all**, because two content-addressing facts
stack:

1. **IPFS CIDs are content-addressed.** `ipfs://CID` cannot be tampered:
   the bytes you fetch *are* the bytes that hashed to that CID.
2. **The script hash is derivable from the blueprint.** A CIP-57
   blueprint contains the compiled validator (`compiledCode`).
   Recomputing `blake2b_224(languageTag ‖ compiledCode)` must equal the
   on-chain hash `H`.

So the on-chain footprint is a tiny **pointer**, and the verifier trusts
the publisher for nothing: fetch → recompute → compare. If it matches,
that blueprint *is* `H`'s blueprint, full stop. **Anyone** who interacts
with the script can publish the pointer and it is still trustless — the
permissionless "pending" request transaction is the ideal, leaderless
carrier, with every contributor re-announcing the same CID.

## The pointer record

```
label 1695                       # to be registered via CIP-10
{
  "t":      "blueprint",
  "h":      <28 bytes>,          # the applied script hash as seen on-chain
  "cid":    "ipfs://bafy…",      # content-addressed blueprint blob
  "params": [ <policyId>, <cageAssetName> ]   # [] for the unparameterized state script
}
```

Chain metadata holds only this pointer (small). IPFS holds the blueprint
blob (large). Never put `compiledCode` in metadata.

## The parameterization wrinkle (MPFS-specific)

This is why a pointer is not simply `H → CID`. From the
[architecture](../architecture/overview.md#mpfs-substrate-facts-that-shape-the-design):

- the **state** script is unparameterized → one hash, equal to the
  blueprint's compiled hash directly;
- the **request** script is **parameterized per `(policyId,
  cageTokenName)`** → a *different* applied hash for every book, all
  produced from *one* blueprint template.

So the verifier treats the blueprint as a **template** and reproduces any
book's applied hash:

```
verifyBlueprintPointer(h, cid, params):
    blob      = ipfs_fetch(cid)            # effect, in the shell
    template  = unapplied compiledCode from blob
    applied   = apply_params(template, params)
    return blake2b_224(0x03 ‖ applied) == h    # 0x03 = PlutusV3 language tag
```

`apply_params` is empty for the state script. One blueprint thereby backs
thousands of distinct on-chain request-script hashes, and each is still
independently self-verifying.

## Two tiers of trust (again)

Per the [trust model](trust-model.md#two-tiers-of-trust-for-distributed-assets):

- **Code identity — trustless.** `compiledCode`, parameter application,
  the recomputed hash. Pure math, WASM-checkable, no signature.
- **Annotations — advisory.** Titles, descriptions, and the meaning
  ascribed to datum/redeemer fields are *not* bound to the hash. A
  malicious blueprint can carry correct `compiledCode` (hash matches!)
  yet lying docs. Treat the recomputed hash as ground truth; treat prose
  as a hint that *optionally* gets an owner signature to mark it "the
  official annotated blueprint".

## Placement

- **Chain metadata** carries only the pointer (`h`, `cid`, `params`).
- **The book's trie** also stores `@blueprint → ipfs://CID` as a reserved
  key (see [RDF graph store](rdf-graph-store.md)), so the pointer travels
  *with* the book and ships with an MPF inclusion proof — a light client
  resolving a book gets its code reference in the same proof bundle.
- **Availability ≠ integrity.** The CID guarantees correct bytes, not
  that anyone still hosts them. Unpinned content vanishes. The inspector
  should pin (and cache) blueprints it resolves, ideally across ≥2
  pinning services. This is the one genuinely non-trustless operational
  concern.

## Verifier surface (pure)

```haskell
verifyBlueprintPointer
    :: BlueprintPointer  -- h, params
    -> BlueprintBlob     -- the fetched bytes (effect happens in the shell)
    -> Verdict           -- Valid | Invalid <reason>
```

The fetch is an effect in the shell; the *check* (apply params, recompute
hash, compare) is pure and cross-target, exactly like the naming
verifier.
