# Thesis roadmap

**Question:** how good must a PET detector be to catch a dose error in ion therapy?

A living plan, recorded on 26 Dec 2026 from the roadmap board (<https://claude.ai/artifact/9a5mRg7hMmsxRz4H17APds>).
The decision tree is `plan/tree.jsonl` (written only with `job step`); this file is its prose.
Change both when the plan changes.

**The idea:** LuMOS stands in for the slow light simulation.
Prove it on one module, then use it for a small scanner.
That small scanner test decides whether the rest is worth doing.

## Order

An arrow on the board means "is needed for".

1. **LuMOS paper 1 and slab papers 1 and 2** (drafted; tree step `papers`).
   LuMOS paper 1: light and position.
   Slab paper 1: scattering and depth.
   Slab paper 2: timing and energy cost.
2. **LuMOS with timing, energy and scattering** (to build; `lumos2`).
   Needs step 1.
3. **LuMOS paper 2: one module against full Geant4** (to build; `module`).
4. **Small scanner test, three arms into dose** (to build; `scanner`).
   Also needs list-mode reconstruction (built, honours) and PET-to-dose (blind test running).
   The three arms, same phantom:
   1. full light simulation plus a real estimator: the reference;
   2. LuMOS: the fast stand-in;
   3. true hit positions: the ideal ceiling.
5. **Does detector quality move the dose error?** (`decide`)
   If no: rethink the scanner work (`rethink`).
6. **If yes: in-beam against off-beam, with a washout sweep** (later; `beam`).
   Slab paper 3 (multi-site and pile-up; `slab3`) adds overlapping hits: it helps, and does not block.
7. **The smallest dose error each scanner catches** (later; `floor`).

## Nothing blocks these now

- Clear slab paper 1's review.
- Get supervisor comments on LuMOS paper 1.
- Let the PET-to-dose blind test finish.
- Start on timing, energy and scattering in LuMOS.

## Around the roadmap

- **Supporting, not chapters:** fast QMD (finished), Celeritas.
- **Side list:** biological dose, GATE-RTion benchmark, other ions, NCEPT.
