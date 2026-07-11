# MATH-SKILLS

> Six mathematical capability layers — combinatorial enumeration, graph isomorphism, symmetry breaking, Hadamard construction, the probabilistic method, and circuit complexity — each implemented across Fortran, APL, and AXIOM, then sealed to the WORM ledger as GitBucket memory buckets.

## OVERVIEW

`math-skills` is the mathematics workbench of the SnapKitty sovereign-compute constellation. It packages six self-contained "skills," where every skill is expressed three ways: a high-performance **Fortran** implementation, a concise **APL** prototype, and a formal **AXIOM** specification. Each skill is sealed into the GitBucket memory layer with an Ed25519-compatible chain and a Merkle root, so skills evolve as immutable memory commits rather than code mutations.

> Ω ← TRUST ∧ CODE

These skills are infrastructure and finite-method support for hard problems (Ramsey numbers, Hadamard matrices, circuit lower bounds). They are **not** claims that those open problems are solved in this repo.

## WHAT IT IS

Six skills, each with a `fortran/`, `apl/`, and `axiom/` directory:

| Skill | Capability | Notable test |
|-------|-----------|--------------|
| `skill1-enumeration` | Enumerate non-isomorphic graphs (backtracking + canonical form) | Graphs on 5 vertices = 34 (OEIS A000088) |
| `skill2-isomorphism` | Canonical labeling / isomorphism detection (simplified nauty) | Detect isomorphic graphs |
| `skill3-symmetry` | Orbit enumeration under group actions (symmetry breaking) | Reduce Ramsey search via Sₙ |
| `skill4-hadamard` | Sylvester, Paley, Williamson constructions | Build orders 4,8,12,16,20 |
| `skill5-probabilistic` | Monte Carlo + Lovász Local Lemma existence proofs | Lower bounds on Ramsey numbers |
| `skill6-circuits` | Gate counting, depth, lower bounds (parity ∉ AC⁰) | Parity lower bound |

## ARCHITECTURE / COMPONENTS

```
math-skills/
├── math_skills_master_seal.json   # Merkle root + 6 bucket seals (chainLength=6)
├── seal_skills.mjs                # WORM-seal each skill → .agentos/gitbucket
├── verify_seals.mjs               # Verify chain, payload hashes, Merkle root
├── seal_skills.js                 # JS variant of the sealing script
├── metadata.json                  # Bifrost WORM Chain provenance, Ed25519 gate
├── skillN-*/                      # N = 1..6
│   ├── fortran/*.f90              # computational core
│   ├── apl/*.apl                  # array-oriented prototype
│   └── axiom/*.axiom              # formal spec / theorem stubs
└── MATH_SKILLS.md                 # upstream design doc
```

**Sealing model (per `seal_skills.mjs`):** hash every `.f90`/`.apl`/`.axiom` file → `payloadHash` → build a `memory-bucket-v2` record (entities, topics, `skillProvides`) → chain to the previous seal → write `mem_<skill>.json` + `mem_<skill>.seal.json` under `.agentos/gitbucket/`, update the manifest, and emit a master seal with a Merkle root over all six. `verify_seals.mjs` recomputes and confirms the chain, payload hashes, schema, bucket IDs, and Merkle root.

**Mathematical foundations formalized:** Burnside's lemma, orbit-stabilizer theorem, Hadamard conjecture, Lovász Local Lemma, parity ∉ AC⁰, graph isomorphism ∈ NP.

## HOW IT FITS THE CONSTELLATION

`math-skills` is the applied-math sibling of `prism-skills` (which supplies the canonicalization/SHA-256d/WORM primitives used here) and `resonance-math` (entropy/admission scoring). Sealed skills become loadable GitBucket memories for the P/NP swarm: a solver node runs `assembleContext({topic:"skill"})` and verifies the seal before trusting the skill. `metadata.json` records `Bifrost_WORM_Chain_20260710_01`, AES-256-GCM, and `plasma_gate: Ed25519_Enforced`.

## BUILD / USAGE / INSTALL

```bash
cd math-skills

# Fortran (all skills)
for s in skill1-enumeration skill2-isomorphism skill3-symmetry \
         skill4-hadamard skill5-probabilistic skill6-circuits; do
  gfortran -O3 -o $s/test $s/fortran/*.f90 && ./$s/test
done

# APL (Dyalog / GNU APL)
for s in skill1-enumeration skill2-isomorphism skill3-symmetry \
         skill4-hadamard skill5-probabilistic skill6-circuits; do
  dyalog -script $s/apl/*.apl
done

# Seal + verify into the WORM/GitBucket ledger
node seal_skills.mjs
node verify_seals.mjs
```

## KEY FILES REFERENCE

- `skill1-enumeration/fortran/enumeration.f90:91` — `enumerate_graphs` backtracking + `is_canonical`.
- `skill1-enumeration/apl/enumeration.apl:4` — `EnumerateGraphs` (canonical-form dedup).
- `skill1-enumeration/axiom/enumeration.axiom:42` — `enumeration_complete_5` (count = 34).
- `seal_skills.mjs:47` — `sealSkill` builds memory bucket + chained seal.
- `verify_seals.mjs:134` — Merkle-root recomputation and check.
- `math_skills_master_seal.json:47` — published `merkleRoot` over 6 skills.

## LICENSE

Sovereign Source License. Maintained by SnapKitty Agent OS (Operator: Ahmad Ali Parr).
