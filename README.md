# Millennium Problems 2.0

A tracker for the [Millennium Problems 2.0](docs/full.md) list, released in December 2026. It has 20 problems. Most are split into parts (a), (b) and so on, and each part is tracked under its problem. Updated once a month. Notes for each month are in [progress](progress/).

Last update: 6 December 2026.

Problems: 0 solved, 0 claimed, 4 with partial results, 16 open (20 in all, split into 69 parts).

Parts: 0 solved, 1 claimed, 4 partial, 64 open.

## Status

Open means no full resolution. Partial means a special case was proved or claimed from 2026 on (older partial results are background, not progress). Claimed means a full proof or disproof has been announced but not yet independently confirmed. Solved means confirmed. A disproof counts the same as a proof and is marked as such. A problem counts as solved only when all of its parts are, and as partial when any part has moved.

### Tier S

| Problem / part | Question | Status | Notes |
| --- | --- | --- | --- |
| **1. Langlands** | | **Open** | |
| &nbsp;&nbsp;(a) | Langlands functoriality | Open |  |
| &nbsp;&nbsp;(b) | Langlands reciprocity (Fontaine–Mazur–Langlands) | Open |  |
| **2. Riemann and friends** | | **Partial** | |
| &nbsp;&nbsp;(a) | Grand Riemann Hypothesis | Partial | Degree 1 over ℚ (RH and Dirichlet GRH), Lean-certified Nov 2026 |
| &nbsp;&nbsp;(b)1 | L(1/2, χ) ≠ 0 for all primitive characters | Open | Function-field analogue for 100% of quadratic characters, Sep 2026 |
| &nbsp;&nbsp;(b)2 | Zeros of Dirichlet L-functions are simple and never shared | Open |  |
| &nbsp;&nbsp;(b)3 | Zero heights are linearly independent over ℚ | Open |  |
| **3. P vs NP and beyond** | | **Open** | |
| &nbsp;&nbsp;(a)1 | NP ⊄ P/poly | Open |  |
| &nbsp;&nbsp;(a)2 | PromiseBPP = PromiseP | Open |  |
| &nbsp;&nbsp;(a)3 | Exponential circuit lower bound for NP ∩ E | Open | ETH refuted (OpenAI, Anthropic, Oct 2026) and VP ≠ VNP claimed (Nov 2026); neither settles a part |
| &nbsp;&nbsp;(a)4(i) | NP ≠ coNP | Open |  |
| &nbsp;&nbsp;(a)4(ii) | No optimal proof system | Open |  |
| &nbsp;&nbsp;(a)5 | The polynomial hierarchy is infinite | Open |  |
| &nbsp;&nbsp;(b)1 | BPP ≠ BQP | Open | A "P = BQP" rumor (Dec 4) was denied; no proof either way |
| &nbsp;&nbsp;(b)2 | BQP ⊄ PH | Open |  |

### Tier A

| Problem / part | Question | Status | Notes |
| --- | --- | --- | --- |
| **4. Hodge and Tate** | | **Partial** | |
| &nbsp;&nbsp;(a) | Hodge conjecture | Partial | CM abelian varieties, claimed Oct 2026, under audit |
| &nbsp;&nbsp;(b) | Tate conjecture and Frobenius semisimplicity | Partial | Abelian fourfolds over finite fields, Aug 2026 |
| **5. Rational points** | | **Open** | |
| &nbsp;&nbsp;(a) | Uniformly computable effective abc | Open |  |
| &nbsp;&nbsp;(b)1 | Bloch–Kato for modular forms | Open |  |
| &nbsp;&nbsp;(b)2 | Birch–Swinnerton-Dyer in full | Open |  |
| &nbsp;&nbsp;(c) | Bombieri–Lang | Open |  |
| &nbsp;&nbsp;(d) | Vojta's main conjecture | Open |  |
| **6. Cryptography** | | **Open** | |
| &nbsp;&nbsp;(a) | One-way functions exist | Open |  |
| &nbsp;&nbsp;(b) | Post-quantum one-way functions exist | Open |  |
| &nbsp;&nbsp;(c) | Post-quantum public-key encryption exists | Open | Quasi-polynomial quantum attack on module lattices (Anthropic, Dec 2026) |
| **7. Yang–Mills** | | **Partial** | |
| &nbsp;&nbsp;(a)1 | Yang–Mills mass gap | Open | Continuum theory constructed in Lean, Oct 2026. Uniqueness of the limit disputed |
| &nbsp;&nbsp;(a)2 | Nontrivial scattering | Open |  |
| &nbsp;&nbsp;(a)3 | Confinement (positive string tension) | Open |  |
| &nbsp;&nbsp;(b) | Chiral SU(5) gauge theory | Partial | Existence claimed for SU(5) with fermions (OpenAI, Oct 2026). Assessments incomplete and disputed |
| **8. Quantum gravity in AdS** | | **Open** | |
| &nbsp;&nbsp;(a) | Scale-separated AdS₄ quantum gravity | Open |  |
| &nbsp;&nbsp;(b) | Pure AdS₄ Einstein gravity | Open | Related bootstrap results in AdS₃ and AdS₅ (Anthropic, Nov 2026) |

### Tier B

| Problem / part | Question | Status | Notes |
| --- | --- | --- | --- |
| **9. Prime patterns** | | **Open** | |
| &nbsp;&nbsp;(a) | Bateman–Horn (includes twin primes) | Open | Bounded prime gap lowered to 186, Sep 2026 |
| &nbsp;&nbsp;(b) | Goldbach with Hardy–Littlewood count | Open |  |
| **10. Transcendental numbers** | | **Open** | |
| &nbsp;&nbsp;(a) | Schanuel's conjecture | Open |  |
| &nbsp;&nbsp;(b) | Kontsevich–Zagier period conjecture | Open |  |
| **11. Birational geometry** | | **Open** | |
| &nbsp;&nbsp;(a) | Resolution of singularities in char p and over ℤ | Open |  |
| &nbsp;&nbsp;(b)1 | Termination of flips | Open |  |
| &nbsp;&nbsp;(b)2 | Abundance | Open |  |
| **12. Classification by invariants** | | **Partial** | |
| &nbsp;&nbsp;(a) | 11/8 conjecture | Open |  |
| &nbsp;&nbsp;(b)1 | Smooth 4D Poincaré conjecture | Claimed (disproof) | OpenAI preprints, 4 Dec 2026: exotic 4-spheres exist. Not yet checked by experts |
| &nbsp;&nbsp;(b)2 | Deciding when two simply connected 4-manifolds are the same | Open |  |
| &nbsp;&nbsp;(c)1 | Novikov conjecture | Open |  |
| &nbsp;&nbsp;(c)2 | Farrell–Jones conjecture | Open |  |
| &nbsp;&nbsp;(d)1 | Quasidiagonality of faithful traces | Open |  |
| &nbsp;&nbsp;(d)2 | UCT for nuclear C*-algebras | Open |  |
| **13. Cosmic censorship** | | **Open** | |
| &nbsp;&nbsp;(a) | Weak cosmic censorship | Open |  |
| &nbsp;&nbsp;(b) | Strong cosmic censorship | Open |  |
| **14. Turbulence** | | **Open** | |
| &nbsp;&nbsp;(a) | Generic Navier–Stokes regularity | Open | Special blowup solutions claimed Sep and Nov 2026 |
| &nbsp;&nbsp;(b) | Weak zeroth law | Open |  |
| &nbsp;&nbsp;(c) | 4/5 law and intermittency | Open |  |
| **15. States of matter** | | **Open** | |
| &nbsp;&nbsp;(a) | 3D crystallization at positive temperature | Open | 2D Coulomb lattice result, Nov 2026 |
| &nbsp;&nbsp;(b) | Bose–Einstein condensation at fixed density | Open |  |
| &nbsp;&nbsp;(c) | d-wave superconductivity in the Hubbard model | Open |  |

### Tier C

| Problem / part | Question | Status | Notes |
| --- | --- | --- | --- |
| **16. Quantum proofs** | | **Open** | |
| &nbsp;&nbsp;(a) | QCMA ≠ QMA | Open | Oracle separation, STOC 2026 |
| &nbsp;&nbsp;(b) | Quantum PCP | Open |  |
| **17. Chaos and order** | | **Open** | |
| &nbsp;&nbsp;(a) | Chaos for small perturbations of twist maps | Open | Standard map at very large kicks, Oct–Nov 2026 |
| &nbsp;&nbsp;(b)1 | Furstenberg ×2 ×3 | Open |  |
| &nbsp;&nbsp;(b)2 | Littlewood's conjecture | Open |  |
| &nbsp;&nbsp;(b)3 | Margulis measure rigidity on SL₃ | Open |  |
| &nbsp;&nbsp;(c)1 | Mandelbrot set is locally connected | Open |  |
| &nbsp;&nbsp;(c)2 | Hyperbolic rational maps are dense | Open |  |
| **18. 3D statistical mechanics** | | **Open** | |
| &nbsp;&nbsp;(a) | 3D Ising conformal field theory | Open | 3D percolation shown continuous at criticality (Anthropic, Sep 2026); not part of the list |
| &nbsp;&nbsp;(b) | 3D universality | Open |  |
| &nbsp;&nbsp;(c) | 3D spin-glass phase | Open |  |

### Part II

| Problem / part | Question | Status | Notes |
| --- | --- | --- | --- |
| **A. Quantum gravity with Λ ≥ 0** | | **Open** | |
| &nbsp;&nbsp;1 | Observables and semiclassical limit | Open |  |
| &nbsp;&nbsp;2 | Flat-space scattering | Open |  |
| &nbsp;&nbsp;3 | Black-hole evaporation and entropy | Open |  |
| &nbsp;&nbsp;4 | De Sitter horizons | Open |  |
| **B. Large cardinals and HOD** | | **Open** | |
| &nbsp;&nbsp;1 | Inner models with a supercompact cardinal | Open |  |
| &nbsp;&nbsp;2 | Woodin's HOD dichotomy | Open |  |

## Documents

- [Full list](docs/full.md) ([PDF](docs/pdf/full.pdf)): background, exact statements, significance.
- [Statements only](docs/statements.md) ([PDF](docs/pdf/statements.pdf)).
- [Plain-language version](docs/explained.md) ([PDF](docs/pdf/explained.pdf)).

## Rules for updates

A result counts only if it settles a part as stated in the list, or a special case of it. Anything related but off target goes in the month's notes, not the table. A claim stays "Claimed" until it has been checked independently, by Lean and by experts. Claims are counted only when they come from recognized researchers or AI labs, or arrive with a formal proof that experts are examining. Unvetted preprints are noted in the monthly file but do not move a status.
