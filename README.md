# Computational Physics Portfolio — Kiruba CV

Two independent projects. Each starts from a physical question, derives the
governing equations by hand (then verifies them symbolically), integrates or
diagonalizes numerically, and validates the result against limiting cases and
real parameters. Code is the check on the derivation, not a substitute for it.

## Projects

### 1. tidal-lagrange — Can tidal dissipation alone drive Mercury into 3:2?
Rotating-frame Lagrangian for a triaxial body on an eccentric orbit, with
gravitational-gradient torque and constant-time-lag dissipation. Coupled
spin–orbit integration, run with JPL orbital elements for Mercury and
Didymos–Dimorphos. Outputs: despinning curves, phase portrait, capture map.
Validation: angular-momentum conservation, point-mass limit (B=A → τ=0),
Mercury 3:2 recovery.

### 2. hall-crystal-band — Does tight-binding reproduce graphene's Dirac cone
### and the Hall sign reversal?
Tight-binding Hamiltonians (1D chain, square, honeycomb, triangular, simple
cubic), Bloch bands, Fermi contours, semiclassical Boltzmann transport, and
Hall-coefficient fitting on synthetic-with-ground-truth data.
Validation: free-electron → Drude R_H, Dirac slope → analytical v_F, fitted
n and μ recover injected ground truth.

## Repository layout
- `derivation/` — handwritten derivations + SymPy verification scripts
- `src/` — physics and numerics, separated
- `tests/` — validation gates (the limiting-case checks above)
- `data/` — JPL elements / Hall datasets, with source citations
- `figures/` — outputs, each with a one-line interpretation
- `results/` — 3-page writeup per project

## Tools
Python 3, NumPy, SciPy, SymPy, Matplotlib, Jupyter.

## Status
- [x] tidal-lagrange — core integration + Mercury run
- [ ] tidal-lagrange — capture map, binary-asteroid run
- [x] hall-crystal-band — band structures + Dirac validation
- [ ] hall-crystal-band — Boltzmann Hall + data fitting

*Kiruba CV — high school, class of 2026–28*
