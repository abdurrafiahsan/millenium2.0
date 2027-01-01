# Millennium Problems 2.0

A tracker for the [Millennium Problems 2.0](docs/full.md) list, released in December 2026. It has 20 problems. Most are split into parts (a), (b) and so on, and each part is tracked under its problem. Updated once a month. Notes for each month are in [progress](progress/). Expected timelines for each part are in [forecast](forecast.md).

Last update: 2 January 2027.

Problems: 0 solved, 2 claimed, 9 with partial results, 9 open (20 in all, split into 70 parts).

Parts: 0 solved, 16 claimed, 6 partial, 48 open.

List revised 9 December 2026: part 5(e), Zilber–Pink, was added. It was added two days after a claim of it, so it entered as Claimed; see the [December notes](progress/2026-12.md).

## Status

Open means no full resolution. Partial means a special case was proved or claimed from 2026 on (older partial results are background, not progress). Claimed means a full proof or disproof has been announced but not yet independently confirmed. Solved means confirmed. A disproof counts the same as a proof and is marked as such. A problem counts as solved only when all of its parts are, as claimed when every part is at least claimed, and otherwise as partial when any part has moved.

### Tier S

| Problem / part | Question | Status | Notes | Sources |
| --- | --- | --- | --- | --- |
| **1. Langlands** | | **Partial** | | |
| &nbsp;&nbsp;(a) | Langlands functoriality | Partial | Alpöge, 29 Dec 2026 (`gln`, ~18M lines of Lean): full functoriality for GL(n) and products of Weil restrictions of GL(m) over finite extensions Eᵢ/F (algebraic and Weil-form L-group lifts, arbitrary base change, automorphic induction, tensor products, symmetric/exterior/Asai lifts, including non-algebraic forms), plus Arthur's Ramanujan form for split reductive groups; passes MIT checks with standard axioms only (no human write-up or audit yet). OpenAI, 30 Dec 2026 (released 31 Dec; manuscripts, not in Lean): transfer from every connected reductive H to quasi-split G of classical type or G₂, and a reduction of all other targets to two statements about split E₈, which stay open | [Alpöge (gln)](https://github.com/constantterm/gln), [MIT gln checks](https://math.mit.edu/~drew/gln/), [Rubinstein guide](https://www.math.uwaterloo.ca/~mrubinst/langlands_gln/), [OpenAI transfer](https://github.com/openai/math/tree/main/preprints/The-arithmetic-tensor-curve-December-30-2026/XXII), [OpenAI E₈ reduction](https://github.com/openai/math/tree/main/preprints/The-arithmetic-tensor-curve-December-30-2026/XXIV) |
| &nbsp;&nbsp;(b) | Langlands reciprocity (Fontaine–Mazur–Langlands) | Claimed | Alpöge, 29 Dec 2026 (`gln`, ~18M lines of Lean, no human write-up): full Fontaine–Mazur–Langlands reciprocity for GL(n) over every number field (plus reverse reciprocity, local-global compatibility, strong Artin, and automorphy of motives). The Lean statement matches this part in full generality and passes MIT independent machine checks with standard axioms only; the 37,779-line `Challenge.lean` definitions and mathematics have not yet been audited by experts. Second proof, by another route: OpenAI, 30 Dec 2026 (released 31 Dec), whose Lean statement also matches this part; not yet independently checked. Earlier special cases: OpenAI prime-2 pro-modularity (Oct 2026) and Artin holomorphy (Dec 2026) | [Alpöge (gln)](https://github.com/constantterm/gln), [MIT gln checks](https://math.mit.edu/~drew/gln/), [Rubinstein guide](https://www.math.uwaterloo.ca/~mrubinst/langlands_gln/), [OpenAI reciprocity](https://github.com/openai/math/tree/main/preprints/The-arithmetic-tensor-curve-December-30-2026/VIII), [OpenAI prime 2](https://github.com/openai/math/tree/main/preprints/Unrestricted-pro-modularity-at-the-prime-two-October-6-2026) |
| **2. Riemann and friends** | | **Partial** | | |
| &nbsp;&nbsp;(a) | Grand Riemann Hypothesis | Claimed | Alpöge, 29 Dec 2026 (`gln`): Grand Riemann Hypothesis for all cuspidal automorphic representations of GL(n, 𝔸_F) with unitary central character over every number field (including non-algebraic forms), plus isobaric sums, Rankin–Selberg pairs, functorial lifts, and motivic L-functions. Statement matches this part in full and passes MIT independent machine checks with standard axioms only; definitions and mathematics not yet audited by experts. Second proof: OpenAI, 30 Dec 2026 (released 31 Dec), for the same L-functions; its Lean statement covers the Euler product with finitely many factors removed, and is not yet independently checked. Earlier milestones: degree 1 over ℚ certified Nov 2026; OpenAI and Alpöge ERH (Dec 12–14); OpenAI elliptic curves (Dec 19) | [Alpöge (gln)](https://github.com/constantterm/gln), [MIT gln checks](https://math.mit.edu/~drew/gln/), [Rubinstein guide](https://www.math.uwaterloo.ca/~mrubinst/langlands_gln/), [OpenAI GRH](https://github.com/openai/math/tree/main/preprints/The-arithmetic-tensor-curve-December-30-2026/VII), [Rubinstein (RH)](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/), [MIT ERH checks](https://math.mit.edu/~drew/erh/) |
| &nbsp;&nbsp;(b)1 | L(1/2, χ) ≠ 0 for all primitive characters | Open | Function-field analogue for 100% of quadratic characters, Sep 2026 | [arXiv](https://arxiv.org/abs/2609.11855) |
| &nbsp;&nbsp;(b)2 | Zeros of Dirichlet L-functions are simple and never shared | Open |  |  |
| &nbsp;&nbsp;(b)3 | Zero heights are linearly independent over ℚ | Open |  |  |
| **3. P vs NP and beyond** | | **Open** | | |
| &nbsp;&nbsp;(a)1 | NP ⊄ P/poly | Open |  |  |
| &nbsp;&nbsp;(a)2 | PromiseBPP = PromiseP | Open |  |  |
| &nbsp;&nbsp;(a)3 | Exponential circuit lower bound for NP ∩ E | Open | ETH refuted (OpenAI, Anthropic, Oct 2026) and VP ≠ VNP claimed (Nov 2026); neither settles a part | [arXiv](https://arxiv.org/abs/2611.11832), [Quanta](https://www.quantamagazine.org/update/169766/) |
| &nbsp;&nbsp;(a)4(i) | NP ≠ coNP | Open |  |  |
| &nbsp;&nbsp;(a)4(ii) | No optimal proof system | Open |  |  |
| &nbsp;&nbsp;(a)5 | The polynomial hierarchy is infinite | Open |  |  |
| &nbsp;&nbsp;(b)1 | BPP ≠ BQP | Open | A "P = BQP" rumor (Dec 4) was denied; no proof either way | [Aaronson](https://scottaaronson.blog/?p=10454) |
| &nbsp;&nbsp;(b)2 | BQP ⊄ PH | Open |  |  |

### Tier A

| Problem / part | Question | Status | Notes | Sources |
| --- | --- | --- | --- | --- |
| **4. Hodge and Tate** | | **Partial** | | |
| &nbsp;&nbsp;(a) | Hodge conjecture | Partial | CM abelian varieties, claimed Oct 2026, under audit | [openai/math](https://github.com/openai/math), [FT via FourWeekMBA](https://fourweekmba.com/ai-openais-ai-hodge-proof-is-still-unverified-ft-reports/) |
| &nbsp;&nbsp;(b) | Tate conjecture and Frobenius semisimplicity | Partial | Abelian fourfolds over finite fields (Broe, Aug 2026); all abelian varieties claimed (OpenAI, Oct 2026). Tate for divisors (codimension 1) on all smooth proper varieties over finitely generated fields of characteristic p claimed by OpenAI, 19 Dec; Lean covers surfaces over finite fields, not yet independently checked. Higher codimension and semisimplicity open | [arXiv](https://arxiv.org/abs/2608.28651), [OpenAI](https://github.com/openai/math/tree/main/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026) |
| **5. Rational points** | | **Claimed** | | |
| &nbsp;&nbsp;(a) | Uniformly computable effective abc | Claimed | Alpöge and a colleague, with Claude: statements 7 Dec, Lean proofs released 12–14 Dec; all 41 statements pass Sutherland's independent checks with standard axioms only. The statements match this part (explicit constant in terms of degree and discriminant, so one algorithm covers all fields). Code released with scrambled names; experts have not reviewed the mathematics. OpenAI (12 Dec) also has a checked Lean proof over ℤ | [MIT check of Alpöge's proofs](https://math.mit.edu/~drew/alpoge-anon-claude/), [MIT abc checks](https://math.mit.edu/~drew/abc/), [Vibe Math Lab](https://vibemathlab.com/news/alpoge-abc-lean-proofs-sutherland-check-all-41-pass-2026-12) |
| &nbsp;&nbsp;(b)1 | Bloch–Kato for modular forms | Claimed | OpenAI, 30 Dec 2026 (released 31 Dec): for every geometric Galois representation of a number field, and at every integer, the order of vanishing of the L-function is given by the Bloch–Kato Selmer group. For the representation of a newform this is exactly this part. OpenAI's Lean library states it at every integer, but the version packaged for outside checking covers only the central point (m = k/2). No independent check or expert review yet | [OpenAI](https://github.com/openai/math/tree/main/preprints/The-arithmetic-tensor-curve-December-30-2026/XIII), [Lean scope](https://github.com/openai/math/blob/main/lean/docs/389.md), [Lean theorem](https://github.com/openai/math/blob/main/lean/OAI/NumberTheory/Langlands/BlochKato/OrdersOfVanishing.lean) |
| &nbsp;&nbsp;(b)2 | Birch–Swinnerton-Dyer in full | Claimed | OpenAI, 25 Dec 2026 (merged 27 Dec): rank = order of vanishing, finiteness of Ш, and the exact leading-term formula for every elliptic curve over ℚ and every abelian variety over every number field, via synthetic arithmetic cohomology (8 manuscripts + Lean). Both `StrongBSD.lean` and `FCStrongBSD.lean` match this part's exact normalizations; 88/88 independent checks across 11 challenges pass at MIT with standard axioms only (with minor author patches on 9 challenges). No expert review of the mathematics yet | [OpenAI (ℚ)](https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026), [OpenAI (abelian varieties)](https://github.com/openai/math/tree/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026), [Lean scope](https://github.com/openai/math/blob/main/lean/docs/387.md), [MIT full-BSD checks](https://math.mit.edu/~drew/full-bsd/) |
| &nbsp;&nbsp;(c) | Bombieri–Lang | Claimed | Named in the 7 Dec announcement as part of the Vojta result. The Lean statement matches the part and also covers singular varieties. Lean proofs from both Alpöge (released 12–14 Dec) and OpenAI (12 Dec) pass independent checks; OpenAI's statement not yet compared with this part | [Raw Story](https://www.rawstory.com/number-theory/), [explainx](https://explainx.ai/blog/levent-alpoge-abc-conjecture-vojta-claude-lean-statements-only-claimed-vs-verified-december-2026) |
| &nbsp;&nbsp;(d) | Vojta's main conjecture | Claimed | Announced 7 Dec 2026 with abc. The Lean statement matches the part in full generality (normal crossings divisor, big rather than ample) and adds points of bounded degree. Lean proofs from both Alpöge (released 12–14 Dec) and OpenAI (12 Dec) pass independent checks; OpenAI's statement not yet compared with this part | [Raw Story](https://www.rawstory.com/number-theory/), [explainx](https://explainx.ai/blog/levent-alpoge-abc-conjecture-vojta-claude-lean-statements-only-claimed-vs-verified-december-2026) |
| &nbsp;&nbsp;(e) | Zilber–Pink for mixed Shimura varieties | Claimed | Added 9 Dec 2026. Claimed in effective form in the 7 Dec announcement. The Lean statement builds Shimura varieties from scratch and has not yet been checked against Pink's definition. Lean proofs from both Alpöge (released 12–14 Dec) and OpenAI (12 Dec) pass independent checks; OpenAI's statement not yet compared with this part | [Raw Story](https://www.rawstory.com/number-theory/), [explainx](https://explainx.ai/blog/levent-alpoge-abc-conjecture-vojta-claude-lean-statements-only-claimed-vs-verified-december-2026) |
| **6. Cryptography** | | **Open** | | |
| &nbsp;&nbsp;(a) | One-way functions exist | Open |  |  |
| &nbsp;&nbsp;(b) | Post-quantum one-way functions exist | Open |  |  |
| &nbsp;&nbsp;(c) | Post-quantum public-key encryption exists | Open | Quasi-polynomial quantum attack on module lattices (Anthropic, Dec 2026) | [QCR](https://quantumcomputingreport.com/anthropic-publishes-ai-discovered-quasi-polynomial-quantum-algorithm-for-structured-lattices/) |
| **7. Yang–Mills** | | **Partial** | | |
| &nbsp;&nbsp;(a)1 | Yang–Mills mass gap | Open | Continuum theory constructed in Lean, Oct 2026. Uniqueness of the limit disputed | [YM group](https://github.com/yang-mills-group/YM), [Woit](https://www.math.columbia.edu/~woit/wordpress/?p=16018) |
| &nbsp;&nbsp;(a)2 | Nontrivial scattering | Open |  |  |
| &nbsp;&nbsp;(a)3 | Confinement (positive string tension) | Open |  |  |
| &nbsp;&nbsp;(b) | Chiral SU(5) gauge theory | Partial | Existence claimed for SU(5) with fermions (OpenAI, Oct 2026). Assessments incomplete and disputed | [OpenAI](https://openai.com/index/building-scientific-understanding-with-academic-communities/), [Woit](https://www.math.columbia.edu/~woit/wordpress/?p=16018) |
| **8. Quantum gravity in AdS** | | **Open** | | |
| &nbsp;&nbsp;(a) | Scale-separated AdS₄ quantum gravity | Open |  |  |
| &nbsp;&nbsp;(b) | Pure AdS₄ Einstein gravity | Open | Related bootstrap results in AdS₃ and AdS₅ (Anthropic, Nov 2026) | [eWeek](https://www.eweek.com/news/anthropic-claude-black-hole-physics-explained/) |

### Tier B

| Problem / part | Question | Status | Notes | Sources |
| --- | --- | --- | --- | --- |
| **9. Prime patterns** | | **Open** | | |
| &nbsp;&nbsp;(a) | Bateman–Horn (includes twin primes) | Open | Bounded prime gap lowered to 186, Sep 2026 | [Science News](https://www.sciencenews.org/article/human-math-record-twin-primes-openai) |
| &nbsp;&nbsp;(b) | Goldbach with Hardy–Littlewood count | Open |  |  |
| **10. Transcendental numbers** | | **Partial** | | |
| &nbsp;&nbsp;(a) | Schanuel's conjecture | Claimed | OpenAI, 12 Dec 2026: 21-page proof and a 1.4-million-line Lean proof. The Lean statement is exactly this part, and the proof passes independent kernel replays with standard axioms only. Expert review just starting | [openai/math](https://github.com/openai/math/blob/main/CONTENTS.md), [MIT Schanuel checks](https://math.mit.edu/~drew/schanuel/), [Mad Robot](https://madrobot.blog/2026/12/13/openai-abc-schanuel-riemann-proofs-lean/) |
| &nbsp;&nbsp;(b) | Kontsevich–Zagier period conjecture | Partial | OpenAI, 12 Dec 2026: the period conjecture for abelian varieties over number fields (transcendence degree of the period matrix equals the dimension of the Mumford–Tate group), extended to 1-motives; and for multiple zeta values: π, ζ(3), ζ(5), … algebraically independent, with the Hoffman basis over ℚ̄. The zeta results are in Lean; the abelian-variety result is not. A broader claim on Hexagon (Goel, 13 Dec, AI-generated, no expert response) is not counted | [OpenAI](https://github.com/openai/math/tree/main/preprints/The-Mumford-Tate-conjecture-for-abelian-varieties-December-11-2026), [OpenAI zeta](https://github.com/openai/math/tree/main/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026), [Lean scope](https://github.com/openai/math/blob/main/lean/docs/382.md) |
| **11. Birational geometry** | | **Partial** | | |
| &nbsp;&nbsp;(a) | Resolution of singularities in char p and over ℤ | Claimed | Anonymous 4.5-million-line Lean proof, posted 6 Dec 2026 by Bhatt and Kollár; it compiles. Stated for perfect fields of characteristic p and for schemes over ℤ, with a log-resolution form. Whether it covers imperfect fields and the exact embedded form asked here is still to be checked | [Bhatt–Kollár](https://www.math.ias.edu/~bhatt/resolutions/overview.pdf), [Emergent](https://emergent.sh/news/anonymous-4-5m-line-lean-proof-targets) |
| &nbsp;&nbsp;(b)1 | Termination of flips | Partial | OpenAI, Oct 2026: termination for projective log canonical fourfolds in characteristic 0 (dimension 4 only) | [OpenAI](https://github.com/openai/math/tree/main/preprints/Termination-for-projective-log-canonical-fourfolds-with-rational-boundary-September-24-2026) |
| &nbsp;&nbsp;(b)2 | Abundance | Claimed | OpenAI, Oct 2026: log abundance in every dimension over fields of characteristic 0, using its own proof of Iitaka subadditivity. Covers this part. No Lean proof of abundance; no expert assessment found. Missed in the list and earlier sweeps | [OpenAI](https://github.com/openai/math/tree/main/preprints/Log-abundance-in-characteristic-zero-September-24-2026), [subadditivity](https://github.com/openai/math/tree/main/preprints/Orbifold-and-logarithmic-Iitaka-subadditivity-September-26-2026) |
| **12. Classification by invariants** | | **Partial** | | |
| &nbsp;&nbsp;(a) | 11/8 conjecture | Open |  |  |
| &nbsp;&nbsp;(b)1 | Smooth 4D Poincaré conjecture | Claimed (disproof) | Two independent Lean disproofs: OpenAI (4 Dec) and Alpöge with Claude (posted by Manolescu and other topologists, 7 Dec). Both pass independent machine checks. The topologists say they do not yet understand the proof; expert review ongoing | [MIT checks](https://math.mit.edu/~drew/exotic4sphere/), [Manolescu repo](https://github.com/manolesc/ExoticFourSphere), [OfficeChai](https://officechai.com/ai/openai-says-it-has-disproved-the-smooth-4d-poincare-conjecture-the-last-open-piece-of-maths-most-famous-shape-problem/) |
| &nbsp;&nbsp;(b)2 | Deciding when two simply connected 4-manifolds are the same | Open |  |  |
| &nbsp;&nbsp;(c)1 | Novikov conjecture | Open |  |  |
| &nbsp;&nbsp;(c)2 | Farrell–Jones conjecture | Open |  |  |
| &nbsp;&nbsp;(d)1 | Quasidiagonality of faithful traces | Open |  |  |
| &nbsp;&nbsp;(d)2 | UCT for nuclear C*-algebras | Open |  |  |
| **13. Cosmic censorship** | | **Claimed (disproof)** | | |
| &nbsp;&nbsp;(a) | Weak cosmic censorship | Claimed (disproof) | OpenAI, 30 Dec 2026 (released 31 Dec): a nonempty open set of smooth vacuum data that collapse without forming a black hole and leave future null infinity incomplete, ending at a finite Bondi time in every direction. It includes data that are exactly Schwarzschild far out, so it is open and nonempty in this part's data space, and no dense set can avoid it. Lean proof posted; one reader reports replaying it, but there is no MIT check or expert verdict yet | [OpenAI](https://github.com/openai/math/tree/main/preprints/Vacuum-gravitational-collapse-I-Failure-of-weak-and-strong-cosmic-censorship-in-vacuum-December-30-2026), [Lean scope](https://github.com/openai/math/blob/main/lean/docs/390.md), [Lean statement](https://github.com/openai/math/blob/main/lean/ComparatorChallenges/CosmicCensorship.lean), [alphaXiv](https://www.alphaxiv.org/abs/2612.cosmic-censorship) |
| &nbsp;&nbsp;(b) | Strong cosmic censorship | Claimed (disproof) | The same data: spacetime continues smoothly past its Cauchy horizon, in infinitely many inequivalent ways. This part says generic data allow not even a rough (H¹) extension, so a smooth one on an open set contradicts it. Same Lean theorem, same lack of review. OpenAI's Sep 2026 result, that this part holds for generic data near each rotating subextremal Kerr black hole, concerns other data, so the two do not conflict | [OpenAI](https://github.com/openai/math/tree/main/preprints/Vacuum-gravitational-collapse-I-Failure-of-weak-and-strong-cosmic-censorship-in-vacuum-December-30-2026), [Lean scope](https://github.com/openai/math/blob/main/lean/docs/390.md), [OpenAI near Kerr](https://github.com/openai/math/tree/main/preprints/Generic-Future-Inextendibility-with-Square-Integrable-Connection-Near-a-Fixed-Kerr-Spacetime-September-23-2026) |
| **14. Turbulence** | | **Partial** | | |
| &nbsp;&nbsp;(a) | Generic Navier–Stokes regularity | Claimed (disproof) | OpenAI, 28 Dec 2026 (released 31 Dec): at every positive viscosity, finite-time blowup for every starting velocity in an open H³ ball around a smooth, compactly supported field. The ball contains an open set of this part's data, so the regular data cannot be dense. The Lean statement matches the theorem; no independent check or expert verdict yet. The blowups claimed in Sep and Nov 2026 were special solutions | [OpenAI](https://github.com/openai/math/tree/main/preprints/Robust-blowup-in-unforced-3D-Navier-Stokes-IV-Stability-of-a-self-sustaining-cascade-December-28-2026), [Lean scope](https://github.com/openai/math/blob/main/lean/docs/388.md), [Lean statement](https://github.com/openai/math/blob/main/lean/ComparatorChallenges/NavierStokesStableBlowup.lean), earlier: [OpenAI, Sep](https://openai.com/index/navier-stokes-solution/), [audit](https://arxiv.org/abs/2610.08144), [Alpöge–Buckmaster, Nov](https://github.com/tristanbuckmaster/navier-stokes) |
| &nbsp;&nbsp;(b) | Weak zeroth law | Open |  |  |
| &nbsp;&nbsp;(c) | 4/5 law and intermittency | Open |  |  |
| **15. States of matter** | | **Partial** | | |
| &nbsp;&nbsp;(a) | 3D crystallization at positive temperature | Open | 2D Coulomb lattice result, Nov 2026 | [full list](docs/full.md#problem-15-condensed-matter-crystallization-boseeinstein-condensation-and-superconductivity) |
| &nbsp;&nbsp;(b) | Bose–Einstein condensation at fixed density | Claimed | OpenAI, Sep 2026: for every bounded, nonnegative, finite-range interaction, condensation at all small densities and all temperatures from 0 up to the square of the density, which is this part. Lean covers only the hard-sphere ground state. Missed in the list and earlier sweeps | [OpenAI](https://github.com/openai/math/tree/main/preprints/A-density-uniform-condensate-bound-for-dilute-Bose-gases-September-27-2026), [Lean scope](https://github.com/openai/math/blob/main/lean/docs/267.md) |
| &nbsp;&nbsp;(c) | d-wave superconductivity in the Hubbard model | Open |  |  |

### Tier C

| Problem / part | Question | Status | Notes | Sources |
| --- | --- | --- | --- | --- |
| **16. Quantum proofs** | | **Open** | | |
| &nbsp;&nbsp;(a) | QCMA ≠ QMA | Open | Oracle separation, STOC 2026 | [Columbia](https://www.cs.columbia.edu/2026/understanding-why-quantum-proofs-can-be-more-powerful-than-classical-ones/) |
| &nbsp;&nbsp;(b) | Quantum PCP | Open |  |  |
| **17. Chaos and order** | | **Open** | | |
| &nbsp;&nbsp;(a) | Chaos for small perturbations of twist maps | Open | Standard map at very large kicks, Oct–Nov 2026 | [arXiv](https://arxiv.org/abs/2611.09361) |
| &nbsp;&nbsp;(b)1 | Furstenberg ×2 ×3 | Open |  |  |
| &nbsp;&nbsp;(b)2 | Littlewood's conjecture | Open |  |  |
| &nbsp;&nbsp;(b)3 | Margulis measure rigidity on SL₃ | Open |  |  |
| &nbsp;&nbsp;(c)1 | Mandelbrot set is locally connected | Open |  |  |
| &nbsp;&nbsp;(c)2 | Hyperbolic rational maps are dense | Open |  |  |
| **18. 3D statistical mechanics** | | **Open** | | |
| &nbsp;&nbsp;(a) | 3D Ising conformal field theory | Open | 3D percolation shown continuous at criticality (Anthropic, Sep 2026); not part of the list | [Scientific American](https://www.scientificamerican.com/article/ai-solves-a-holy-grail-problem-from-probability-theory/) |
| &nbsp;&nbsp;(b) | 3D universality | Open |  |  |
| &nbsp;&nbsp;(c) | 3D spin-glass phase | Open |  |  |

### Part II

| Problem / part | Question | Status | Notes | Sources |
| --- | --- | --- | --- | --- |
| **A. Quantum gravity with Λ ≥ 0** | | **Open** | | |
| &nbsp;&nbsp;1 | Observables and semiclassical limit | Open |  |  |
| &nbsp;&nbsp;2 | Flat-space scattering | Open |  |  |
| &nbsp;&nbsp;3 | Black-hole evaporation and entropy | Open |  |  |
| &nbsp;&nbsp;4 | De Sitter horizons | Open |  |  |
| **B. Large cardinals and HOD** | | **Open** | | |
| &nbsp;&nbsp;1 | Inner models with a supercompact cardinal | Open |  |  |
| &nbsp;&nbsp;2 | Woodin's HOD dichotomy | Open |  |  |

## Documents

- [Full list](docs/full.md) ([PDF](docs/pdf/full.pdf)): background, exact statements, significance.
- [Statements only](docs/statements.md) ([PDF](docs/pdf/statements.pdf)).
- [Plain-language version](docs/explained.md) ([PDF](docs/pdf/explained.pdf)).

## Rules for updates

A result counts only if it settles a part as stated in the list, or a special case of it. Anything related but off target goes in the month's notes, not the table. A claim stays "Claimed" until it has been checked independently, by Lean and by experts. Claims are counted only when they come from recognized researchers or AI labs, or arrive with a formal proof that experts are examining. Unvetted preprints are noted in the monthly file but do not move a status.
