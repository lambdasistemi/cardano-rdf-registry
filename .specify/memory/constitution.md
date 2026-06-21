# cardano-rdf-registry Constitution

A trustless registry for RDF "books" rooted on the MPFS smart contract:
human names resolve to on-chain books (MPFS cages), and the assets a
book carries (RDF asset bundles — CIP-57 blueprints, SHACL shapes,
metadata schemas, overlays) are content-addressed and verified offline.

## Core Principles

### I. Pure Verifier Core, Impure Shell
All resolution and verification logic is expressed as pure, total
functions: no `IO`, networking, filesystem, clock, or other
non-determinism on any verifier path. Effects (chain reads, IPFS
fetches, wallet calls) live only in a thin shell that feeds
proof-bearing facts into the pure core. A client given the same facts
must always reach the same verdict.

### II. Trust-Minimized by Construction
Exactly one link in the resolution chain requires authority: a name
claim is authoritative only when its carrying transaction bears the
book's `stateOwner` key (a vkey witness, or an owner-authorized state
spend — Boot/Update/Reject/End). Everything below the book identity
(the cage's thread token) is mathematics: script hashes are derived,
asset bundles are content-addressed, and any party can re-verify them.
A requester/retract spend is never accepted as ownership. No curator,
indexer, or server is trusted for integrity — only, at most, for
availability.

### III. Content-Addressed Distribution
Off-chain artifacts (blueprints, shapes, schemas, graphs) are
referenced by content hash. A pointer is valid only if the fetched
bytes reproduce the referenced hash; for parameterized scripts the
verifier re-applies the parameters to the blueprint template and
recomputes the on-chain script hash. Human-readable annotations carried
alongside content are advisory unless separately owner-signed.

### IV. Cross-Target Portability (Principle IX)
Every dependency on a verifier path must cross-compile to native GHC,
GHC-WASM, and GHC-JS before it is admitted. The same verifier runs in
the browser SPA (wasm/js), in a CLI, and in tests with no behavioural
divergence. RDF query/validate is delegated to the shipped
`rdf-shapes-wasm` engine (SPARQL 1.1 via Oxigraph, SHACL Core via
rudof); RDF graph emission to `cardano-rdf` (`cq-rdf`); on-chain fact
verification to `cardano-mpfs-client`. We integrate these, we do not
re-implement them.

### V. Ledger-Native Types
Use `cardano-ledger`-native Cardano representations. Do not introduce
shadow ledger types. Encodings (CBOR claim records, trie hashing,
datum/redeemer shapes) must stay byte-compatible with the MPFS
on-chain validators and with the consuming RDF tooling.

### VI. Design Phase First (Discussion → Lean → Docs)
No implementation before invariants are stable and formally proved.
Each invariant gets a Lean 4 predicate and a preservation theorem
(state, actions, predicates), compiling with no `sorry` and no custom
axioms. Every Lean action maps to a pure Haskell function of the same
shape, and every preservation theorem maps to a QuickCheck property.
The `lean/` directory is a standalone Lake project and is never moved
or restructured.

## Additional Constraints

- **Spec-Driven Development**: every change goes through
  `specify → plan → tasks → implement`. The constitution gates planning
  and is re-checked after design.
- **Reuse over rebuild**: prefer integrating `cardano-mpfs-client`,
  `cardano-rdf`, and `rdf-shapes-wasm` to writing new RDF, proof, or
  tx-building code.
- **Atomicity**: any persisted index over chain facts must update
  consistently; a partially-applied fold is a bug.

## Development Workflow

- **Nix-first**: one `flake.nix` provides every build tool; CI and local
  use the same `nix develop` shell. CI is `nix develop -c just ci` on the
  self-hosted `nixos` runner.
- **PRs only**: never push directly to `main` (except the sanctioned
  bootstrap). Linear history via rebase-merge. Conventional Commits;
  small, single-concern, bisect-safe commits.
- **Verification before claims**: run the real gate (`just ci`) and read
  its output before reporting success. No "should pass".
- **CI gates**: build, unit tests, `format-check`, `hlint`, and the
  wasm/js cross-build of verifier paths must all be green before merge.

## Governance

This constitution supersedes other practices on conflict. Amendments
require a PR documenting the change and its rationale; complexity must be
justified against these principles. All PRs verify compliance, and the
plan's Constitution Check must pass before and after design.

**Version**: 1.0.0 | **Ratified**: 2026-06-21 | **Last Amended**: 2026-06-21
