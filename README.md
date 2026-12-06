# Millennium Problems 2.0: a monthly tracker

In 2000 the Clay Mathematics Institute named seven problems worth a million dollars each. By late 2026, AI-assisted work had produced claimed proofs or major progress on several of them. [Millennium Problems 2.0](docs/full.md) is a list of what comes next: 18 precisely stated problems and 2 open-ended challenges.

This repository tracks how much of that list AI-assisted mathematics has solved, month by month, starting from the list's release in December 2026.

## Status board

Last updated: **December 2026** (baseline). Each month's changes are in [`progress/`](progress/).

| # | Problem | In one line | Status |
| --- | --- | --- | --- |
| 1 | Langlands | Is there a dictionary between equations and symmetric waves? | Open |
| 2 | Riemann and friends | Do all the "notes" behind the primes lie on one line? | Progress |
| 3 | P vs NP and more | Are some problems easy to check but hard to solve? | Open |
| 4 | Hodge and Tate | Can every special hole in a shape be drawn by equations? | Progress |
| 5 | Rational points | Which equations have fraction solutions? | Open |
| 6 | Cryptography | Can unbreakable encryption exist, even against quantum computers? | Open |
| 7 | Yang–Mills | Why can't quarks escape a proton? | Progress |
| 8 | Quantum gravity (model) | Can gravity and quantum physics be joined in a model universe? | Open |
| 9 | Prime patterns | Twin primes and Goldbach, with exact counts | Progress |
| 10 | Special numbers | Are e, π and their relatives truly unrelated? | Open |
| 11 | Repairing shapes | Can every damaged shape be repaired and sorted? | Open |
| 12 | Shape fingerprints | Do algebraic invariants identify a shape, even in 4D? | Open |
| 13 | Cosmic censorship | Are black-hole breakdowns always hidden? | Open |
| 14 | Turbulence | Do typical fluid flows stay smooth, and why is turbulence the way it is? | Open |
| 15 | States of matter | Why do crystals, superfluids and superconductors form? | Open |
| 16 | Quantum proofs | Do some facts need a quantum certificate? | Open |
| 17 | Chaos and order | Where does order end and chaos begin? | Progress |
| 18 | Tipping points | 3D critical points, universality and spin glasses | Open |
| A | Real quantum gravity | A full theory for a universe like ours | Open |
| B | Ladder of infinity | Inner models and Woodin's HOD dichotomy | Open |

**What the labels mean**

- **Open:** no significant result on the stated problem.
- **Progress:** a proven or claimed result on a special case or a stepping stone, but not on any full part.
- **Partly claimed:** at least one full part has a claimed proof, possibly still under review.
- **Claimed:** every part has a claimed proof or disproof, under review.
- **Solved:** every part resolved and accepted (Lean-checked and confirmed by experts).

## Documents

| | Markdown | PDF |
| --- | --- | --- |
| Full list (background, exact statements, significance) | [full.md](docs/full.md) | [PDF](docs/pdf/full.pdf) |
| Exact statements only | [statements.md](docs/statements.md) | [PDF](docs/pdf/statements.pdf) |
| Plain-language version | [explained.md](docs/explained.md) | [PDF](docs/pdf/explained.pdf) |

## How updates work

Once a month, add a file `progress/YYYY-MM.md` (copy [`progress/TEMPLATE.md`](progress/TEMPLATE.md)) and update the status board above. A result counts only if it addresses a problem *as stated in the list*. Related results go in the "nearby" section of the monthly file.

Claims are recorded as claims. A status moves to **Solved** only after independent checking.
