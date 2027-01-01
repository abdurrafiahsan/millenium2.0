# Millennium Problems 2.0

Dec 4, 2026 · @Researcher

*Revised 9 December 2026: Problem 5(e), the Zilber–Pink conjecture, was added. The reasons, and the candidates that were considered and left out, are in the note on exclusions at the end of Part I.*

## Preface

Of the seven problems the Clay Mathematics Institute chose in 2000, one is solved, four have machine-checked proofs or partial proofs under human audit, and two remain open in general (one with special cases under audit). Status as of 2 January 2027:

- **Poincaré conjecture:** solved by Grigori Perelman in 2002–03. He declined the prize in 2010.
- **Navier–Stokes existence and smoothness:** blowup claimed in both forced and unforced regimes, under audit. On September 8, 2026, [OpenAI published](https://openai.com/index/navier-stokes-solution/) a claimed proof of finite-time blowup with a Lean formalization, using a smooth external force allowed by Clay's statement; human checking of the 166-page write-up continues ([Science News](https://www.sciencenews.org/article/ai-math-puzzle-navier-stokes-openai)), and a formal audit argues that the Lean specification diverges from the paper's physical statement ([Bastounis, Circelli and Hansen](https://arxiv.org/abs/2610.08144)). On November 20, 2026, Tristan Buckmaster and Levent Alpöge posted a 79-page preprint and ~600,000-line Lean 4 repository (developed with Claude; numerical interval-arithmetic certificates still pending independent audit) claiming finite-time blowup for the **unforced** 3D Navier–Stokes equations (alongside unforced 3D Euler with Matei Coiculescu); the certificate data and checking program were released on December 31. The same day OpenAI posted a separate claim, with a Lean formalization, of unforced blowup that persists on an open set of initial velocities ([OpenAI](https://github.com/openai/math/tree/main/preprints/Robust-blowup-in-unforced-3D-Navier-Stokes-IV-Stability-of-a-self-sustaining-cascade-December-28-2026)). Neither has been independently confirmed.
- **Yang–Mills existence and mass gap:** existence claimed; mass gap open. On October 28, 2026, OpenAI released a 1.1-million-line Lean package constructing continuum quantum field theories satisfying the Wightman axioms as scaling limits of four-dimensional Wilson lattice gauge theory for any compact simple gauge group. An assessment panel chaired by David Gross verified the scaling-limit existence proof on November 10 ([Yang–Mills Working Group](https://github.com/yang-mills-group/YM)), while noting that infinite-volume uniqueness and the mass gap remain open.
- **Riemann hypothesis:** proof claimed. On November 20, 2026, Anthropic mathematician Levent Alpöge released a Lean proof, developed with Claude, of RH and of GRH for Dirichlet $L$-functions. The Lean FRO and the Mathlib Initiative certified it on November 21, and a shortened 300,000-line version by Luke Sernau and colleagues also passes independent kernel checks. Partial expositions have appeared, though no complete human-readable proof exists yet ([Rubinstein](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/); [analysis](https://akmaier.substack.com/p/a-claimed-proof-of-the-riemann-hypothesis)). On December 12–14, OpenAI and Alpöge both released Lean-checked proofs of ERH for Dedekind zeta functions of all number fields, and on December 29 Alpöge released [`constantterm/gln`](https://github.com/constantterm/gln) claiming GRH for all cuspidal automorphic representations of $\mathrm{GL}_n(\mathbb{A}_F)$ with unitary central character ([MIT checks](https://math.mit.edu/~drew/gln/)). OpenAI posted a second proof of the same statement on December 31 ([OpenAI](https://github.com/openai/math/tree/main/preprints/The-arithmetic-tensor-curve-December-30-2026/VII)).
- **Birch and Swinnerton-Dyer:** proof claimed. After claiming the rank equality for elliptic curves over $\mathbb{Q}$ on December 19, [OpenAI](https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026) released eight manuscripts and Lean formalizations on December 25 claiming the full leading-term formula for every elliptic curve over $\mathbb{Q}$ and every abelian variety over every number field ([MIT checks](https://math.mit.edu/~drew/full-bsd/)).
- **Hodge conjecture, P vs NP:** open (OpenAI's October 2026 Lean proof of the rational Hodge conjecture for CM abelian varieties remains under audit).

The events of 2026 exposed two vulnerabilities in the 2000 list—and in classical single-target conjectures more broadly, as automated and AI-assisted Lean claims in late 2026 also swept across Valiant's $\mathrm{VP} \neq \mathrm{VNP}$, Khot's Unique Games Conjecture, local smoothing and Fourier restriction, the 2D gapped entanglement area law, the Erdős–Szemerédi sunflower conjecture, and Sidorenko's conjecture: narrow targets can fall to large-scale formal search once an analytic or combinatorial entry point exists, and any quantifier slip, missing irreducibility hypothesis, or unrenormalized divergence in a natural-language statement invites specification gaming when translated into Lean 4.

This list proposes **eighteen successor problems in Part I** spanning pure mathematics, theoretical computer science, and mathematical physics—chosen on three criteria with **no exceptions**—followed by **two meta-axiomatic challenges in Part II** that lie strictly outside fixed ZFC/Lean 4 specifications:

1. **Precision.** Every problem in Part I has a self-contained mathematical statement inside standard ZFC/type-theoretic foundations, explicitly hardened against Lean 4 specification gaming, with an unambiguous pass/fail test—no open definitions left to the solver, and disproofs explicitly counted wherever truth is not guaranteed.
2. **Synthesis-scale difficulty and impact.** Complementary halves of each foundational barrier are paired so a solution requires building the underlying theory rather than finding an isolated trick, estimate chain, or finite counterexample. Where sub-parts form a one-way implication ladder in the positive direction (Problems 3(a), 3(b), 5(c–d), 6, 8, 12(c), 12(d), 14(b–c), and 17(b)), requiring all rungs blocks disproofs of upper rungs from collapsing the problem.
3. **Independence.** No problem in Part I is known to reduce to another, so solving one leaves the other seventeen open.

**Ordering by tier.** Part I is ordered by combined difficulty and impact, from the most foundational to the most contained, in four tiers. Within a tier, problems run from number theory and geometry through computation to physics.

- **S tier (Problems 1–3): master keys.** Each would reorganize an entire discipline and settle hundreds of downstream conjectures at once.
- **A tier (Problems 4–8): central pillars.** Each is the defining open problem of a major field, with consequences well beyond that field.
- **B tier (Problems 9–15): field-defining frontiers.** Each anchors a major subfield and resists every known method, with more contained reach.
- **C tier (Problems 16–18): deep but concentrated.** Each meets the list's bar for difficulty and precision, with impact centred on one area.

Tiers are a judgment, not a theorem: difficulty across fields cannot be compared rigorously. Placement weighs breadth of downstream consequences first, then the depth of the barrier.

**AI outlook.** Each entry also gives an editorial estimate of when AI-assisted work could fully resolve it, meaning a proof or disproof of every part that passes Lean kernel checking and survives expert audit. The estimates were revised on 9 December 2026 to treat AI capability, not any one research group, as the driving variable. In 2026 alone, AI-assisted work produced a Lean-certified proof of the Riemann Hypothesis, finite-time blowup constructions for Navier–Stokes, a Lean construction of continuum Yang–Mills, claimed exotic four-spheres, and an announced proof of abc and Vojta's conjecture, and next year will bring more labs, more researchers and stronger models aimed at problems like these. The windows weigh three things: whether a concrete technical entry point exists (such problems now fall within months), whether known barriers block every current method (these resist compute as much as cleverness), and whether a disproof by explicit construction is plausible. They date acceptance, not first claims, which in 2026 often arrived years earlier; the [tracker](../README.md) keeps a separate claim forecast with three scenarios. They are judgment calls, not forecasts with error bars, and the main uncertainty is in the direction of faster.

Each entry follows Clay's format (background, statement, significance) and adds an **expected answer**. Most answers are ones experts would bet on, so each problem's value lies mainly in the methods a proof would force.

---

## Part I: Eighteen ZFC / Lean-4-Verifiable Problems, by Tier

## Problem 1: The Langlands Program: Functoriality and Reciprocity

*Tier S · Field: number theory and representation theory*

**Background.** Automorphic representations generalize modular forms to any reductive group, and each carries $L$-functions built from local data at every prime. In a 1967 letter to André Weil and in work that followed, Robert Langlands predicted two kinds of correspondence. Functoriality transfers automorphic representations between groups, and reciprocity matches them with Galois representations, the symmetries of algebraic numbers. Over function fields in characteristic $0$, the geometric analogue is now a theorem (Gaitsgory, Raskin and collaborators, 2024). Over number fields, many special cases are major theorems:

- base change for $\mathrm{GL}(n)$ along cyclic extensions (Arthur and Clozel, 1989)
- the symmetric square, cube and fourth power for $\mathrm{GL}(2)$ (Gelbart–Jacquet 1978; Kim–Shahidi 2002; Kim 2003), and every symmetric power of a holomorphic modular form over $\mathbb{Q}$ (Newton and Thorne, 2021)
- transfer from classical groups to $\mathrm{GL}(n)$ (Arthur, 2013)
- class field theory, which is reciprocity for $n = 1$ (Artin, 1927; Weil, 1956)
- modularity of every elliptic curve over $\mathbb{Q}$ (Wiles and Taylor–Wiles, 1995; Breuil, Conrad, Diamond and Taylor, 2001) and over real quadratic fields (Freitas, Le Hung and Siksek, 2015)
- Artin's conjecture for odd two-dimensional representations over $\mathbb{Q}$, through Serre's modularity conjecture (Khare and Wintenberger, 2009)

The general arithmetic cases are open.

**Statement.** Prove or disprove each part:

**(a) Functoriality.** For every number field $F$ with adele ring $\mathbb{A}_F$, every pair of connected reductive groups $H$ and $G$ over $F$ with $G$ quasi-split, and every continuous $L$-homomorphism $\varphi: {}^L H \to {}^L G$ between their Weil-form $L$-groups whose restriction $\varphi|_{\hat{H}}: \hat{H} \to \hat{G}$ is a morphism of complex algebraic groups and for which $\varphi(w)$ is **semisimple** for every $w \in W_F$ (meaning its projection to the complex algebraic group $\hat{G} \rtimes \operatorname{Gal}(K/F)$ is semisimple for a finite Galois splitting field $K/F$ of $G$), every cuspidal automorphic representation $\pi$ of $H(\mathbb{A}_F)$ admits an automorphic representation $\Pi$ of $G(\mathbb{A}_F)$ such that, at all but finitely many finite places $v$ of $F$, $H_v, G_v, \varphi|_{W_{F_v}}, \pi_v$, and $\Pi_v$ are unramified and the Satake $\hat{G}$-conjugacy class of $\Pi_v$ in $\hat{G} \rtimes \operatorname{Frob}_v$ equals the $\hat{G}$-conjugacy class generated by $\varphi(s(\pi_v))$ (i.e., contains $\varphi(s(\pi_v))$).

**(b) Reciprocity (Fontaine–Mazur–Langlands).** For every number field $F$, every integer $n \ge 1$, every prime $\ell$, every field isomorphism $\iota: \overline{\mathbb{Q}}_\ell \xrightarrow{\sim} \mathbb{C}$ (equipping $\overline{\mathbb{Q}}_\ell$ with the $\ell$-adic valuation metric topology), and every continuous irreducible representation $\rho: \operatorname{Gal}(\overline{F}/F) \to \mathrm{GL}_n(\overline{\mathbb{Q}}_\ell)$ that is unramified at all but finitely many places of $F$ and de Rham at every place $w \mid \ell$ (on a finite-degree $\mathbb{Q}_\ell$-subspace $E^n$ containing $\operatorname{im}\rho$, guaranteed by Baire category), there exists a cuspidal automorphic representation $\pi$ of $\mathrm{GL}_n(\mathbb{A}_F)$ (not restricted to be unitary) such that, at all but finitely many finite places $v$ of $F$, both $\rho$ and $\pi_v$ are unramified and their local Euler factors agree as rational functions in $q_v^{-s}$ (with $\operatorname{Frob}_v$ denoting geometric Frobenius):

$$\det\big(I_n - q_v^{-s}\iota(\rho(\operatorname{Frob}_v))\big)^{-1} = L(s, \pi_v).$$

*(In (a), requiring $\varphi(w)$ to be semisimple is Borel's admissibility condition; without it, unipotent twists such as $\varphi(w) = (\begin{smallmatrix} 1 & \log|w| \\ 0 & 1 \end{smallmatrix}, w)$ for $H = \{1\}, G = \mathrm{GL}_2$ produce trivial counterexamples because Satake parameters are semisimple. In (b), matching local Euler factors fixes eigenvalue multiplicities, and leaving $\pi$ non-unitary absorbs Tate shifts across arbitrary Hodge–Tate weights.)*

**Significance.**

- **Automorphic $L$-functions.** Taking $G = \mathrm{GL}_N$ in (a) turns every automorphic $L$-function $L(s, \pi, r)$ into a standard $L$-function of $\mathrm{GL}_N$, which already has analytic continuation and a functional equation (Godement–Jacquet, 1972). Through symmetric powers, (a) also implies the Ramanujan–Petersson conjecture for cuspidal representations of $\mathrm{GL}_n$ and Selberg's eigenvalue conjecture ($\lambda_1 \ge 1/4$ for congruence quotients of the hyperbolic plane).
- **$L$-functions of varieties.** The $\ell$-adic étale cohomology of a smooth projective variety over $F$ supplies the representations in (b). So (b) gives every Hasse–Weil $L$-function analytic continuation and a functional equation, proves Artin's holomorphy conjecture, and makes every elliptic curve and abelian variety over every number field modular. Together with Problem 2(a), it puts the zeros of all these $L$-functions on the critical line.
- **How the parts overlap.** For automorphic representations with attached Galois representations, (b) yields instances of functoriality; that is how Newton and Thorne proved symmetric powers of modular forms. Part (a) still reaches non-algebraic representations where (b) says nothing, such as general Maass forms. Neither part implies the other.

It is a master key for a field rather than a single lock.

**Expected answer:** both parts true. Almost no one doubts either part.

**AI outlook (revised 2 January 2027):** (b) claimed on 29 December 2026; (a) 2028–2032. The geometric version fell in 2024. On 29 December 2026 Alpöge released [`constantterm/gln`](https://github.com/constantterm/gln), an ~18-million-line Lean formalization claiming full Fontaine–Mazur–Langlands reciprocity (1(b)) and full functoriality for $\mathrm{GL}_n$ and products of Weil restrictions (covering a major share of 1(a)), together with the global Langlands group, Arthur's Ramanujan condition for split reductive groups, Ramanujan–Petersson, Selberg's $\lambda_1 \ge 1/4$ conjecture, weight–monodromy in characteristic 0, and Hasse–Weil for smooth proper varieties. Independent machine checks pass with standard axioms only ([MIT checks](https://math.mit.edu/~drew/gln/)), with human audit of the definitions and proofs still ahead. On 31 December OpenAI posted a second proof of (b) and claimed (a) for every connected reductive $H$ when $\hat{G}$ has only classical or $G_2$ simple factors ([Paper XXII](https://github.com/openai/math/tree/main/preprints/The-arithmetic-tensor-curve-December-30-2026/XXII)). It also showed that all remaining cases of (a) follow from two statements about split $E_8$, which it leaves open ([Paper XXIV](https://github.com/openai/math/tree/main/preprints/The-arithmetic-tensor-curve-December-30-2026/XXIV)).

---

## Problem 2: Automorphic Zeros: Grand Riemann and Grand Simplicity

*Tier S · Field: analytic number theory*

**Background.** In 1859 Riemann conjectured that every nontrivial zero of $\zeta(s)$ has real part $1/2$. Two deep questions govern the zeros of $L$-functions: their **horizontal** alignment on the critical line (Sarnak's Grand Riemann Hypothesis) and their **vertical** algebraic independence along that line (Rubinstein and Sarnak's Grand Simplicity Hypothesis, 1994). Over finite fields, the horizontal statement is Deligne's 1974 theorem. Over number fields, no case of either statement had been proven before 2026.

2026 transformed the horizontal picture for $n = 1$ over $\mathbb{Q}$:

- **August:** an unreleased Claude model raised the proven share of zeta zeros on the critical line from $41.6\%$ to $67.2\%$, with a Lean formalization ([Anthropic](https://www.anthropic.com/research/riemann-zeta)).
- **October:** OpenAI announced a proof of a "quasi-Riemann hypothesis," confining nontrivial zeta zeros to a strictly narrower strip ([Quanta](https://quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019)).
- **November:** Levent Alpöge released a Lean proof, developed with Claude, of RH and of GRH for Dirichlet $L$-functions, certified by the Lean FRO and Mathlib Initiative on November 21 ([analysis](https://akmaier.substack.com/p/a-claimed-proof-of-the-riemann-hypothesis); [Rubinstein](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)).

Even with the November breakthrough, every higher-degree and number-field case of GRH remains open—and **nothing** is proved about the vertical $\mathbb{Q}$-linear independence of zeta or Dirichlet zeros, where positivity inequalities give zero leverage.

**Statement.** Prove or disprove each part.

**(a) The Grand Riemann Hypothesis.** Let $F$ be a number field, let $n \ge 1$, and let $\pi$ be a cuspidal automorphic representation of $\mathrm{GL}_n(\mathbb{A}_F)$ with unitary central character. Every zero of the completed standard $L$-function $\Lambda(s, \pi)$ (including the archimedean gamma factors) has real part $1/2$.

**(b) The Grand Simplicity Hypothesis (Rubinstein–Sarnak).** Identify each primitive Dirichlet character with a function $\chi: \mathbb{Z} \to \mathbb{C}$ induced by a primitive character of $(\mathbb{Z}/q\mathbb{Z})^\times$ for its unique conductor $q \ge 1$ (including $q = 1$, $\chi \equiv 1$, corresponding to $\zeta(s)$), and define its completed $L$-function

$$\Lambda(s, \chi) = \Big(\frac{q}{\pi}\Big)^{\frac{s + \mathfrak{a}_\chi}{2}} \Gamma\Big(\frac{s + \mathfrak{a}_\chi}{2}\Big) L(s, \chi),$$

where $\mathfrak{a}_\chi \in \{0, 1\}$ satisfies $\chi(-1) = (-1)^{\mathfrak{a}_\chi}$. Then for every primitive Dirichlet character $\chi$:

1. $L(\tfrac{1}{2}, \chi) \neq 0$ (Chowla's conjecture);
2. every zero of $\Lambda(s, \chi)$ with $\operatorname{Im}(s) > 0$ is simple, and no two distinct primitive Dirichlet characters share a zero with $\operatorname{Im}(s) > 0$; and
3. the set $\{\gamma > 0 : \exists \text{ primitive } \chi \text{ with } \Lambda(\tfrac{1}{2} + i\gamma, \chi) = 0\}$ is linearly independent over $\mathbb{Q}$.

*(Part (b) is stated for primitive Dirichlet characters because higher-degree self-dual $L$-functions—such as elliptic curves of rank $r \ge 2$—can vanish to higher order at $s = 1/2$.)*

**Significance.**

- **Primes and effective Chebotarev.** Part (a) gives square-root cancellation for prime ideals across all number fields, settles Hooley's conditional proof of Artin's primitive root conjecture (which requires Dedekind zeta functions of non-abelian Kummer fields), and eliminates Siegel zeros over every number field.
- **Prime number races and Chebyshev's bias.** Part (b) completely governs the limiting distributions and symmetries of prime-counting races $\pi(x; q, a_1) - \pi(x; q, a_2)$ (Rubinstein and Sarnak, 1994), forcing spectral or transcendence tools wholly orthogonal to horizontal zero-free regions.
- **Independence from Problem 1 and Problem 10.** Analytic continuation on $\mathrm{GL}_n$ is already unconditional (Godement–Jacquet); Problem 1 reduces *other* $L$-functions to $\mathrm{GL}_n$, and zeta ordinates $\gamma$ are neither Kontsevich–Zagier periods nor values of $e^z$ at algebraic points, keeping Part (b) independent of Problem 10.

**Expected answer:** both parts true.

**AI outlook (revised 2 January 2027):** (a) claimed on 29 December 2026; (b) 2030–2040. After the November degree-1 proof over $\mathbb{Q}$, OpenAI's 12 December ERH proof, and OpenAI's 19 December claim for elliptic curves over $\mathbb{Q}$ and their symmetric powers, Alpöge's 29 December Lean release ([`constantterm/gln`](https://github.com/constantterm/gln)) claims the full Grand Riemann Hypothesis for all unitary cuspidal representations of $\mathrm{GL}_n(\mathbb{A}_F)$ over every number field (including non-algebraic forms), passing independent machine checks at MIT ([MIT checks](https://math.mit.edu/~drew/gln/)). Expert audit of the definitions and proof remains pending. OpenAI posted a second proof, by a different route, on 31 December. Part (b) asks whether zeros are related to each other, which these methods do not touch. It needs a second idea, though AI-scale exploration has repeatedly found second ideas sooner than expected.

---

## Problem 3: Computational Complexity: Circuits, Derandomization, Proof Complexity, and Quantum Advantage

*Tier S · Field: theoretical computer science (complexity theory)*

**Background.** Even if every cryptographic assumption in Problem 6 holds, three foundational questions of computation remain completely untouched by average-case cryptographic primitives:

- **Non-uniform circuit lower bounds and derandomization:** One-way functions imply $\mathrm{P} \neq \mathrm{NP}$, yet fail to rule out $\mathrm{NP} \subseteq \mathrm{P/poly}$ or establish $\mathrm{PromiseBPP} = \mathrm{PromiseP}$. By Impagliazzo and Wigderson (1997) and Impagliazzo, Kabanets and Wigderson (2002), full derandomization ($\mathrm{PromiseBPP} = \mathrm{PromiseP}$) is inextricably bound to proving superpolynomial (indeed exponential) non-uniform boolean circuit lower bounds. The two directions are asymmetric: a superpolynomial lower bound for $\mathrm{NP}$ does not by itself derandomize anything, while an *exponential*, almost-everywhere lower bound for a language in $\mathrm{NP} \cap \mathrm{E}$ yields both $\mathrm{NP} \not\subseteq \mathrm{P/poly}$ and $\mathrm{PromiseBPP} = \mathrm{PromiseP}$ at once. Meanwhile, Anthropic's November 2026 Lean claim separating Valiant's algebraic classes ($\mathrm{VP} \neq \mathrm{VNP}$) relies on polynomial degree and symmetry invariants that boolean gates destroy in a single layer.
- **Propositional proof complexity and $\mathrm{NP} \neq \mathrm{coNP}$:** Neither one-way functions (Problem 6) nor non-uniform lower bounds ($\mathrm{NP} \not\subseteq \mathrm{P/poly}$) imply $\mathrm{NP} \neq \mathrm{coNP}$: in relativized worlds, one-way permutations and public-key encryption coexist with $\mathrm{NP} = \mathrm{coNP}$ (Brassard, 1979), while $\mathrm{NP} = \mathrm{coNP} = \mathrm{EXP} \not\subseteq \mathrm{P/poly}$ satisfies worst-case circuit lower bounds yet violates $\mathrm{NP} \neq \mathrm{coNP}$. By **Cook and Reckhow (1979)**, $\mathrm{NP} \neq \mathrm{coNP}$ is *equivalent* to proving superpolynomial proof-length lower bounds for **every** polynomial-time verifiable propositional proof system $P: \{0,1\}^* \twoheadrightarrow \mathrm{TAUT}$—immediately subsuming Frege, **Extended Frege**, and every $\mathrm{TAUT}$-sound computably axiomatizable formal theory. (Stating raw lower bounds directly for $\mathrm{ZFC}$ without conditioning on $\mathrm{TAUT}$-soundness implies $\mathrm{Con}(\mathrm{ZFC})$ and is unprovable inside $\mathrm{ZFC}$ by Gödel's Second Incompleteness Theorem.) Pairing $\mathrm{NP} \neq \mathrm{coNP}$ with **Krajíček and Pudlák's (1989)** conjecture that no optimal propositional proof system exists (which implies $\mathrm{NEXP} \neq \mathrm{coNEXP}$ and $\mathrm{NP} \neq \mathrm{coNP}$) completes classical proof complexity inside ZFC.
- **Unconditional quantum computational advantage:** Shor's factoring algorithm (1994) and Aaronson–Ambainis / Raz–Tal oracle separations suggest that quantum mechanics strictly outperforms randomized classical computation ($\mathrm{BPP} \subsetneq \mathrm{BQP}$). Yet even a complete proof of Problem 6 (say via a post-quantum LWE scheme that happens to resist both classical and quantum polynomial time) says nothing about whether $\mathrm{BQP}$ actually exceeds $\mathrm{BPP}$ on any decision problem.

Like Problem 6, every separation here is simultaneously obstructed by relativization, natural proofs, and algebrization.

**Statement.** Define $\mathrm{P/poly}$, $\mathrm{PromiseP}$, $\mathrm{PromiseBPP}$, $\mathrm{BPP}$, and $\mathrm{BQP}$ using uniform quantum circuits over the finite gate set $\mathcal{G} = \{\mathrm{H}, \mathrm{T}, \mathrm{CNOT}\}$ with completeness $\ge 2/3$ and soundness $\le 1/3$. Prove or disprove each part:

**(a) Classical worst-case circuits, derandomization, and propositional proof complexity.**

1. $\mathrm{NP} \not\subseteq \mathrm{P/poly}$ (there exists a language in $\mathrm{NP}$ admitting no polynomial-size family of boolean circuits over $\{\land, \lor, \neg\}$);
2. $\mathrm{PromiseBPP} = \mathrm{PromiseP}$ (every promise problem decidable by a probabilistic polynomial-time Turing machine with two-sided error $\le 1/3$ is decidable by a deterministic polynomial-time Turing machine);
3. *(Exponential non-uniform hardness)* Let $\mathrm{E} = \bigcup_{c \ge 1} \mathrm{DTIME}(2^{cn})$ (deterministic multitape Turing machines), and measure the size of a boolean circuit over $\{\land, \lor, \neg\}$ with fan-in $\le 2$ by its number of $\land$, $\lor$, $\neg$ gates (input and constant nodes are free). There exist a language $L \in \mathrm{NP} \cap \mathrm{E}$ and a real constant $\varepsilon > 0$ such that **for all sufficiently large $n$**, every such circuit computing the indicator function $\mathbf{1}_L$ on $\{0,1\}^n$ has size greater than $2^{\varepsilon n}$;
4. Let $\mathrm{TAUT} \subset \{0,1\}^*$ be the $\mathrm{coNP}$-complete language of binary-encoded propositional tautologies over $\{\land, \lor, \neg\}$, and define a *Cook–Reckhow propositional proof system* to be a deterministic polynomial-time computable surjection $P: \{0,1\}^* \twoheadrightarrow \mathrm{TAUT}$. Then (i) $\mathrm{NP} \neq \mathrm{coNP}$—equivalently (Cook–Reckhow), no Cook–Reckhow propositional proof system is polynomially bounded: for every $P: \{0,1\}^* \twoheadrightarrow \mathrm{TAUT}$ and every $c \ge 1$, there exists $\tau \in \mathrm{TAUT}$ such that every $\pi \in \{0,1\}^*$ with $P(\pi) = \tau$ satisfies $|\pi| > (|\tau|+1)^c$ (subsuming superpolynomial proof-length lower bounds for Frege, Extended Frege, and every $\mathrm{TAUT}$-sound computably axiomatizable formal theory); **and** (ii) **no optimal Cook–Reckhow propositional proof system exists** (Krajíček–Pudlák): there is no $P^*: \{0,1\}^* \twoheadrightarrow \mathrm{TAUT}$ such that for every $Q: \{0,1\}^* \twoheadrightarrow \mathrm{TAUT}$ there exist constants $C, d \ge 1$ mapping every $\pi \in \{0,1\}^*$ to some $\pi^* \in \{0,1\}^*$ with $P^*(\pi^*) = Q(\pi)$ and $|\pi^*| \le C(|\pi|+1)^d$; **and**
5. *(Infinite polynomial hierarchy)* For $k \ge 0$, let $\Sigma_k^{\mathrm{P}}$ be the class of languages $L \subseteq \{0,1\}^*$ for which there exist a polynomial $q$ and a relation $R$ decidable by a deterministic Turing machine in time polynomial in its total input length, such that for every $x \in \{0,1\}^*$: $x \in L \iff \exists y_1\, \forall y_2\, \exists y_3 \cdots \mathsf{Q}_k y_k\; R(x, y_1, \dots, y_k)$, with every $y_i$ ranging over $\{0,1\}^{\le q(|x|)}$ and $\mathsf{Q}_k = \exists$ for odd $k$, $\forall$ for even $k$ (so $\Sigma_0^{\mathrm{P}} = \mathrm{P}$ and $\Sigma_1^{\mathrm{P}} = \mathrm{NP}$). Then $\Sigma_k^{\mathrm{P}} \neq \Sigma_{k+1}^{\mathrm{P}}$ for every $k \ge 0$.

**(b) Unconditional quantum computational advantage.**

1. $\mathrm{BPP} \subsetneq \mathrm{BQP}$ (there exists a decision language $L \subseteq \{0,1\}^*$ decidable in bounded-error polynomial quantum time but in no bounded-error polynomial classical randomized time); **and**
2. *(Quantum advantage beyond the polynomial hierarchy)* $\mathrm{BQP} \not\subseteq \mathrm{PH}$: there exists a language $L \in \mathrm{BQP}$ such that $L \notin \Sigma_k^{\mathrm{P}}$ for every $k \ge 0$, with $\Sigma_k^{\mathrm{P}}$ as defined in (a.5).

*(In (a), positively **(a.3) $\Rightarrow$ (a.1) $\wedge$ (a.2)**: (a.1) directly, and (a.2) by Impagliazzo–Wigderson (1997), whose pseudorandom generator also derandomizes promise problems. Requiring $L \in \mathrm{E}$ is essential, because $\mathrm{NP} \subseteq \mathrm{E}$ is unknown and padding an $\mathrm{NTIME}(n^c)$ language into $\mathrm{E}$ degrades $2^{\varepsilon n}$ hardness to $2^{\varepsilon n^{1/c}}$, which yields only quasi-polynomial derandomization. Requiring the bound for all sufficiently large $n$, rather than infinitely many $n$, blocks an exploit that yields only infinitely-often derandomization. Measuring hardness in input length rather than in a natural parameter (such as the number of variables of a CNF, whose binary encoding costs a $\log$ factor) is deliberate: this is the form the hardness-to-randomness theorem consumes. The statement is expected to be true because a pseudorandom generator $G: \{0,1\}^n \to \{0,1\}^{2n}$ secure against $2^{\delta n}$-size circuits for all sufficiently large $n$ places $L_G = \{x : \text{the first } 2\lfloor |x|/2 \rfloor \text{ bits of } x \text{ lie in } \mathrm{range}(G)\} \in \mathrm{NP} \cap \mathrm{E}$ with circuit complexity above $2^{\delta (|x|-1)/2}$ at every large input length (any circuit for $L_G$ accepts every output of $G$ but at most a $2^{-n}$ fraction of uniform strings, so it breaks $G$); Problem 6 asks only for polynomial security against uniform adversaries, so it neither implies nor is implied by (a.3). Disproving (a.3) leaves (a.1) and (a.2) open. Likewise **(a.5) $\Rightarrow$ (a.1) $\wedge$ (a.4)(i)**: $\mathrm{NP} \subseteq \mathrm{P/poly}$ gives $\Sigma_2^{\mathrm{P}} = \Pi_2^{\mathrm{P}}$ and hence $\Sigma_2^{\mathrm{P}} = \Sigma_3^{\mathrm{P}}$ (Karp–Lipton, 1980), and $\mathrm{NP} = \mathrm{coNP}$ gives $\Sigma_1^{\mathrm{P}} = \Sigma_2^{\mathrm{P}}$. Neither (a.3) nor (a.5) is known to imply the other, (a.5) implies neither (a.2) nor (a.4)(ii), and a collapse of the hierarchy at level $\ge 3$ leaves (a.1) and (a.4)(i) open. Defining $\Sigma_k^{\mathrm{P}}$ by bounded alternating quantifiers avoids formalizing oracle machines. In (a.4), positively **(ii) $\Rightarrow$ (i)** because any polynomially bounded proof system is trivially optimal; if an optimal system exists, (i) still forces resolving $\mathrm{NP} \neq \mathrm{coNP}$. Defining proof systems as surjections onto $\mathrm{TAUT}$ avoids Gödel's Second Incompleteness barrier while unconditionally implying Extended Frege lower bounds. In (b), positively **(b.2) $\Rightarrow$ (b.1)**: $\mathrm{BPP} \subseteq \Sigma_2^{\mathrm{P}} \cap \Pi_2^{\mathrm{P}}$ unconditionally (Sipser–Gács and Lautemann, 1983) and $\mathrm{BPP} \subseteq \mathrm{BQP}$, so a $\mathrm{BQP}$ language outside $\mathrm{PH}$ lies outside $\mathrm{BPP}$. Because $\mathrm{BQP} \subseteq \mathrm{PSPACE}$ (Bernstein–Vazirani, 1997), (b.2) also implies $\mathrm{PH} \neq \mathrm{PSPACE}$ and hence $\mathrm{P} \neq \mathrm{PSPACE}$, a consequence shared with (a.4)(i) but not a reduction between them. (b.2) is only known relative to oracles (Raz–Tal, 2018); disproving it ($\mathrm{BQP} \subseteq \mathrm{PH}$) leaves (b.1) open.)*

**Significance.**

- **Structural and proof complexity vs. cryptographic complexity.** Part (a) settles the central non-cryptographic pillars of classical complexity theory—exponential and superpolynomial worst-case non-uniform circuit hardness of $\mathrm{NP}$ (collapsing the polynomial hierarchy by Karp–Lipton if the latter is false), full derandomization of $\mathrm{PromiseBPP}$ (obtained in one stroke from (a.3) via hardness versus randomness), and universal superpolynomial propositional proof-length lower bounds and non-optimality across all Cook–Reckhow systems (settling $\mathrm{NP} \neq \mathrm{coNP}$ and Extended Frege lower bounds simultaneously). Part (b) decides unconditionally whether quantum computers possess asymptotic decision power beyond classical randomized algorithms and, through (b.2), beyond the entire polynomial hierarchy, an advantage that would survive even $\mathrm{P} = \mathrm{NP}$.
- **Independence from Problem 6 and Problem 16.** In a complexity world where $\mathrm{P} = \mathrm{BPP} = \mathrm{BQP} \subsetneq \mathrm{NP} = \mathrm{coNP} = \mathrm{QCMA} = \mathrm{QMA}$ with classical OWFs and PKE (or with $\mathrm{NP} \neq \mathrm{coNP}$ failing), all of Problem 6 and Quantum PCP (Problem 16(b)) can hold while Parts (a.4) and (b) fail; conversely, in Impagliazzo's Pessiland with $\mathrm{P} = \mathrm{BPP} \subsetneq \mathrm{BQP} \not\subseteq \mathrm{PH}$, $\mathrm{NP} \cap \mathrm{E}$ requiring $2^{\varepsilon n}$-size circuits almost everywhere (worst-case hardness without average-case one-wayness), an infinite polynomial hierarchy, and $\mathrm{NEXP} \neq \mathrm{coNEXP}$ (and no optimal proof system or OWFs), all of Problem 3 holds while all of Problem 6 fails.

**Expected answer:** (a.1, a.2, a.4(i), a.5, b.1) true; (a.3, a.4(ii), b.2) probably true.

**AI outlook (revised 9 December 2026):** 2029–2040 (earliest part: (a.2), 2027–2030). Relativization, natural proofs and algebrization still rule out whole families of arguments, for machines as much as for people. But 2026 brought the refutation of the Exponential Time Hypothesis and claimed proofs of $\mathrm{VP} \neq \mathrm{VNP}$, and Scott Aaronson now says a proof of $\mathrm{P} \neq \mathrm{NP}$ may not be far off. Derandomization (a.2) remains the likeliest first rung. The barrier-bound separations, with (b.2), are likely among the last parts of the whole list to fall.

---

## Problem 4: Motives: The Hodge and Tate Conjectures

*Tier A · Field: algebraic geometry*

**Background.** Grothendieck envisioned motives, universal building blocks behind every shape defined by polynomial equations, through which all cohomology theories would factor. To build that category unconditionally, algebraic geometry must characterize which cohomology classes come from algebraic subvarieties. Two conjectures supply that characterization, one over $\mathbb{C}$ and one in positive characteristic:

- **Over $\mathbb{C}$,** Hodge (1950) conjectured that rational classes of Hodge type $(r, r)$ are $\mathbb{Q}$-linear combinations of algebraic cycle classes. It holds for divisors ($r = 1$, Lefschetz, 1924), and Hodge loci are known to be algebraic (Cattani, Deligne and Kaplan, 1995). The integral version fails (Atiyah and Hirzebruch, 1962). In October 2026, OpenAI released a preprint and Lean package claiming the rational Hodge conjecture for CM abelian varieties ([`openai/math`](https://github.com/openai/math)), currently under community audit.
- **In characteristic $p$,** Tate (1963) conjectured that algebraic cycle classes span the $\ell$-adic cohomology classes fixed by the Galois group. It holds for divisors on abelian varieties over finite fields (Tate, 1966), for K3 surfaces over finite fields (Nygaard, Ogus, Charles, Madapusi Pera, Maulik, and Kim–Madapusi Pera), and for abelian fourfolds over finite fields (Matt Broe, August 2026).

**Statement.** Prove or disprove each part.

**(a) The Hodge conjecture.** For every smooth projective **integral** variety $X$ over $\mathbb{C}$ and every integer $r \ge 0$, identifying $H^{2r}_{\mathrm{sing}}(X(\mathbb{C}), \mathbb{Q})$ with its image in $H^{2r}_{\mathrm{dR}}(X(\mathbb{C}), \mathbb{C}) = \bigoplus_{p+q=2r} H^{p,q}(X(\mathbb{C}))$ via de Rham integration:

$$H^{2r}_{\mathrm{sing}}(X(\mathbb{C}), \mathbb{Q}) \cap H^{r,r}(X(\mathbb{C})) = \operatorname{span}_{\mathbb{Q}}\big\{\, [Z] : Z \subset X \text{ integral closed subscheme of codimension } r \,\big\}.$$

**(b) The Tate conjecture and Frobenius semisimplicity in characteristic $p$.** Let $k$ be a finitely generated field of characteristic $p > 0$ with separable closure $k^{\mathrm{sep}}$, let $X$ be a smooth projective **integral** variety over $k$, and let $\ell \neq p$ be a prime. For every integer $r \ge 0$, the $\ell$-adic cycle class map is surjective onto Galois-invariant classes:

$$\mathbb{Q}_\ell \otimes_{\mathbb{Z}} Z^r(X) \twoheadrightarrow H^{2r}_{\text{ét}}\big(X_{k^{\mathrm{sep}}}, \mathbb{Q}_\ell(r)\big)^{\operatorname{Gal}(k^{\mathrm{sep}}/k)},$$

and when $k$ is finite, geometric Frobenius acts semisimply on $H^i_{\text{ét}}(X_{k^{\mathrm{sep}}}, \mathbb{Q}_\ell)$ for every $i \ge 0$.

*(Requiring $X$ to be integral eliminates disconnected unequal-dimension schemes such as $\operatorname{Spec}\mathbb{C} \sqcup \mathbb{P}^1_{\mathbb{C}}$ at $r = 0$, and using $k^{\mathrm{sep}}$ avoids Galois-group ill-posedness over imperfect fields such as $\mathbb{F}_p(t)$.)*

**Significance.**

- **Motives in characteristic $0$.** Part (a) identifies which topological cycles arise from algebraic equations and implies the Lefschetz standard conjecture in characteristic $0$, making Grothendieck's pure motives over $\mathbb{C}$ a semisimple Tannakian category.
- **Motives in characteristic $p$.** Part (b) implies Grothendieck's Lefschetz and Hodge standard conjectures over finite fields (Milne) and implies that homological and numerical equivalence coincide there (Tate, 1994), completing pure motives in positive characteristic.
- **BSD over function fields.** For a surface fibred over a curve over a finite field, the Tate conjecture for divisors is equivalent to the Birch–Swinnerton-Dyer conjecture for the Jacobian of the generic fibre (Tate, 1966; Milne, 1975). Part (b) therefore settles BSD for abelian varieties over every global function field.

By Milne (1999), the rational Hodge conjecture for CM abelian varieties over $\mathbb{C}$ implies the Tate conjecture for all abelian varieties over finite fields; beyond abelian-type varieties, neither (a) nor (b) is known to imply the other. Explicitly permitting disproof covers the real possibility of transcendental rational $(r, r)$-classes in higher codimension.

**Expected answer:** (a) probably true, though expert confidence is notably lower than on most entries here; (b) true, including semisimplicity.

**AI outlook (revised 20 December 2026):** 2028–2035 (special cases: already arriving). Tate is proved for abelian fourfolds and claimed for all abelian varieties over finite fields, Hodge is claimed for CM abelian varieties, and on 19 December OpenAI claimed the Tate conjecture for divisors on all smooth proper varieties in characteristic $p$. Extending these to all varieties needs a way to manufacture algebraic cycles from Hodge or Tate classes. If (a) is false, a search for a transcendental class could settle it sooner.

---

## Problem 5: Rational Points on Varieties: Effective $abc$, Bloch–Kato and Birch–Swinnerton-Dyer, Bombieri–Lang, Vojta, and Zilber–Pink

*Tier A · Field: arithmetic geometry*

**Background.** Understanding rational solutions of polynomial equations splits by dimension and Kodaira geometry, and every regime past genus-$0$ curves awaits a foundational theorem:

- **Curves of genus $1$:** $E(\mathbb{Q})$ is finitely generated (Mordell, 1922), and Birch and Swinnerton-Dyer conjectured that its rank and leading arithmetic invariants are read off from $L(E, s)$ at $s = 1$. The rank formula holds when $\operatorname{ord}_{s=1} L(E, s) \le 1$ (Gross–Zagier 1986; Kolyvagin 1988).
- **Motives of modular forms (Bloch–Kato):** Bloch and Kato (1990) extended BSD from elliptic curves to every motive, replacing $E(\mathbb{Q})$ by a Galois-cohomological Selmer group and predicting that its dimension equals the order of vanishing of the motive's $L$-function at every integer. For modular forms, partial cases are theorems: Heegner-cycle results at the central point in higher weight (Nekovář, 1995; Zhang, 1997), Kato's Euler system for non-vanishing critical values (Kato, 2004), and the Iwasawa main conjecture for $\mathrm{GL}_2$ (Skinner and Urban, 2014). Analytic rank $\ge 2$ at the central point, and the non-critical integers, where the conjecture becomes an $\ell$-adic form of Beilinson's conjectures, are open.
- **Curves of genus $g \ge 2$:** Faltings (1983) proved $C(K)$ is finite, but all known proofs fail to bound point heights and give no halting search algorithm. Elkies (1991) proved that a uniformly computable effective $abc$ conjecture over number fields bounds the heights and supplies the missing algorithm. Mochizuki's 2012 claimed proof of ineffective $abc$ remains unaccepted; in July 2026, the LANA project reported that it had not reconstructed a Lean proof of a contested step ([LANA report](https://ncatlab.org/nlab/files/LANAProject-Report-July2026.pdf)).
- **Higher-dimensional varieties of general type ($\dim X \ge 2$):** While general multivariable Diophantine equations over $\mathbb{Q}$ encode undecidable computation, geometry predicts that on any smooth projective variety of *general type* (the higher-dimensional analogue of $g \ge 2$), rational points are severely sparse—clustering on a proper closed subvariety rather than filling $X$ densely (Bombieri, 1980; Lang, 1986). Over function fields of characteristic $0$, partial geometric cases have fallen (Xie–Yuan, 2025–26), while over number fields even surfaces in $\mathbb{P}^3$ of degree $d \ge 5$ are wide open.
- **Special points and unlikely intersections:** Torsion points on abelian varieties and CM points on Shimura varieties are "special". The Manin–Mumford conjecture (Raynaud, 1983), the Mordell–Lang conjecture (Faltings, 1991; Vojta, 1996; McQuillan, 1995) and the André–Oort conjecture (completed in 2021–22 by Pila, Shankar and Tsimerman, with Esnault–Groechenig and Binyamini–Schmidt–Yafaev) each say that a subvariety meets special subvarieties only for a structural reason. Zilber (2002), Bombieri, Masser and Zannier (1999–2007) and Pink (2005) proposed one conjecture containing all of them. Curves in algebraic tori are known (Maurin, 2008), and the abelian case drew claims in 2025–26, but already for curves in the moduli space $\mathcal{A}_g$ of abelian varieties it is open.

**Statement.** Prove or disprove each part.

**(a) Uniformly computable effective $abc$ over every number field.** There exists a single total computable function (halting Turing machine) $M$ which, given any monic irreducible polynomial $P \in \mathbb{Z}[x]$ of degree $\ge 1$ and any rational $\varepsilon > 0$, outputs a positive rational number $C = M(P, \varepsilon) \in \mathbb{Q}_{>0}$ such that in the number field $K = \mathbb{Q}[x]/(P(x))$, all $a, b, c \in K^\times$ with $a + b = c$ satisfy:

$$H_K(a,b,c) < C\,\operatorname{rad}_K(a,b,c)^{1+\varepsilon}.$$

Here the local valuations $\|\cdot\|_v$ are fixed canonically by $\|x\|_v = |\sigma_v(x)|$ at real places, $\|x\|_v = |\sigma_v(x)|^2$ at complex places, and $\|x\|_{\mathfrak{p}} = N(\mathfrak{p})^{-\operatorname{ord}_{\mathfrak{p}}(x)}$ at finite primes $\mathfrak{p}$ (so $\prod_v \|x\|_v = 1$ with no exponent ambiguity); $H_K(a, b, c) = \prod_v \max(\|a\|_v, \|b\|_v, \|c\|_v)$; and $\operatorname{rad}_K(a, b, c)$ is the product of the norms $N(\mathfrak{p})$ of all primes $\mathfrak{p}$ of $\mathcal{O}_K$ at which $\|a\|_{\mathfrak{p}}, \|b\|_{\mathfrak{p}}, \|c\|_{\mathfrak{p}}$ are not all equal.

*(Quantifying the Turing machine $M$ outside $\forall (P, \varepsilon)$ prevents collapsing effective $abc$ to ineffective $abc$ via per-instance constant machines.)*

**(b) Bloch–Kato for modular forms, with Birch–Swinnerton-Dyer in full.**

1. *(Bloch–Kato order of vanishing)* Let $f = \sum_{n \ge 1} a_n q^n$ be a normalized cuspidal newform of weight $k \ge 2$, level $N \ge 1$ and nebentypus $\chi$, with coefficient field $E_f = \mathbb{Q}(\{a_n\}_{n \ge 1}) \subset \mathbb{C}$, and let $L(f, s)$ be the entire continuation of $\sum_{n \ge 1} a_n n^{-s}$. For every prime $\lambda$ of $E_f$, lying over a rational prime $\ell$, let $V = V_{f,\lambda}$ be the unique (up to isomorphism) two-dimensional continuous semisimple representation of $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ over $E_{f,\lambda}$ (the dual of Deligne's arithmetically normalized representation) that is unramified outside $N\ell$ and satisfies $\det\big(1 - X\,\rho_V(\operatorname{Frob}_p)\big) = 1 - a_p X + \chi(p)p^{k-1}X^2$ for every prime $p \nmid N\ell$ (with $\operatorname{Frob}_p$ a geometric Frobenius). Then for every integer $m \in \mathbb{Z}$,

$$\operatorname{ord}_{s=m} L(f, s) = \dim_{E_{f,\lambda}} H^1_f\big(\mathbb{Q},\, V^*(1-m)\big),$$

where $V^*(1-m) = \operatorname{Hom}_{E_{f,\lambda}}(V, E_{f,\lambda}) \otimes \varepsilon_\ell^{1-m}$ ($\varepsilon_\ell$ the $\ell$-adic cyclotomic character), and for a finite-dimensional continuous representation $W$ the **Bloch–Kato Selmer group** $H^1_f(\mathbb{Q}, W) \subseteq H^1_{\mathrm{cont}}(G_{\mathbb{Q}}, W)$ consists of the classes whose restriction to $G_{\mathbb{Q}_p}$ lies in the image of $H^1(G_{\mathbb{Q}_p}/I_p,\, W^{I_p})$ for every prime $p \neq \ell$ and in $\ker\big(H^1(G_{\mathbb{Q}_\ell}, W) \to H^1(G_{\mathbb{Q}_\ell}, W \otimes_{\mathbb{Q}_\ell} B_{\mathrm{cris}})\big)$ at $\ell$; **and**

2. *(Birch–Swinnerton-Dyer in full)* For every elliptic curve $E$ over $\mathbb{Q}$, let $r = \operatorname{ord}_{s=1} L(E, s)$. Then $\operatorname{rank} E(\mathbb{Q}) = r$, the Tate–Shafarevich group $\text{Ш}(E/\mathbb{Q})$ is finite, and

$$\lim_{s \to 1} \frac{L(E,s)}{(s-1)^r} = \frac{\Omega_E \,\operatorname{Reg}_E \,\#\text{Ш}(E/\mathbb{Q}) \prod_p c_p}{\big(\#E(\mathbb{Q})_{\mathrm{tors}}\big)^2},$$

where $\Omega_E = \int_{E(\mathbb{R})} |\omega|$ integrates a global minimal Néron differential $\omega$ over *all* real connected components of $E(\mathbb{R})$, $\operatorname{Reg}_E = \det(\langle P_i, P_j \rangle_{1 \le i,j \le r})$ is the determinant of the canonical bilinear Néron–Tate height pairing $\langle P, Q \rangle = \hat{h}(P+Q) - \hat{h}(P) - \hat{h}(Q)$ on a $\mathbb{Z}$-basis of $E(\mathbb{Q})/E(\mathbb{Q})_{\mathrm{tors}}$ (with $\hat{h}(P) = \tfrac{1}{2}\lim_{m\to\infty} 4^{-m} h(x(2^m P))$, $\operatorname{Reg}_E = 1$ when $r = 0$, $x: E \to \mathbb{P}^1_{\mathbb{Q}}$ a Weierstrass $x$-coordinate morphism, and logarithmic height $h([x_0:x_1]) = \log\max(|x_0|, |x_1|)$ for coprime integers $x_0, x_1$), and $c_p = [E(\mathbb{Q}_p) : E_0(\mathbb{Q}_p)]$ are the Tamagawa numbers.

*(In (b.1), the general Bloch–Kato formula subtracts $\dim H^0(\mathbb{Q}, V^*(1-m))$, which vanishes here because $V$ is irreducible (Ribet). Quantifying over every integer $m$, not only the central point, is deliberate: for $1 \le m \le k-1$ (the critical strip) it is the higher-weight analogue of BSD's rank formula; for $m \le 0$, where $L(f, s)$ has a simple trivial zero from the poles of $\Gamma(s)$, it predicts a Selmer group of dimension exactly $1$, the $\ell$-adic form of Beilinson's conjecture; and for $m > (k+1)/2$, where the Euler product converges and $L(f, m) \neq 0$, it predicts that the Selmer group vanishes. By the functional equation relating $L(f, s)$ to $L(\bar f, k - s)$ and the Bloch–Kato/Fontaine–Perrin-Riou Euler-characteristic formula for Selmer groups, the predictions at $m$ for $f$ and at $k - m$ for $\bar f$ are equivalent, so the quantification over all $m$ carries no content beyond $m \ge k/2$ (stating it for every $m$ is harmless and avoids a convention-dependent cut). The Frobenius convention is load-bearing: with arithmetic Frobenius in the defining polynomial, $V$ would be replaced by its dual and the formula would become false (at $m = 1$ it would predict rank $0$ for every elliptic curve). Quantifying over every $\lambda$ requires the dimension to be independent of $\ell$. For the newform $f_E$ of an elliptic curve $E/\mathbb{Q}$ (modular by Wiles, Taylor–Wiles and Breuil–Conrad–Diamond–Taylor), $V = H^1_{\text{ét}}(E_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)$ and at $m = 1$ the Selmer group $H^1_f(\mathbb{Q}, V_\ell E)$ contains $E(\mathbb{Q}) \otimes \mathbb{Q}_\ell$, with equality exactly when $\text{Ш}(E/\mathbb{Q})[\ell^\infty]$ is finite. So neither rung implies the other: (b.2) gives the rank, finiteness of $\text{Ш}$ and the leading term for weight-$2$ forms with rational coefficients, which (b.1) does not, while (b.1) covers every weight, level, nebentypus and integer, which (b.2) does not.)*

**(c) The Arithmetic Bombieri–Lang Conjecture.** Let $K$ be a number field and let $X$ be a smooth projective geometrically integral variety over $K$ of dimension $\dim X \ge 1$ and of general type (meaning its canonical invertible sheaf $\omega_X$ is big). Then the set of $K$-rational points $X(K)$ is not Zariski dense in $X$.

*(Requiring $\dim X \ge 1$ excludes the zero-dimensional counterexample $X = \operatorname{Spec} K$, where $\omega_X = \mathcal{O}_X$ is ample and $X(K) = X$ is Zariski dense.)*

**(d) Vojta's Main Conjecture.** Let $K$ be a number field, $S$ a finite set of places of $K$ containing every archimedean place, $X$ a smooth projective geometrically integral variety over $K$, $K_X$ a canonical divisor of $X$, $A$ an ample divisor on $X$, and $D$ a **normal crossings divisor** on $X$ (a reduced effective divisor whose base change to $\overline{K}$ is defined, in the completed local ring at every closed point, by a product $t_1 \cdots t_m$ ($m \ge 0$) of part of a regular system of parameters). Let $h_{K_X}$ and $h_A$ be Weil height functions on $X(K)$ relative to $K$, normalized by the absolute values $\|\cdot\|_v$ of (a), and let $m_S(D, x) = \sum_{v \in S} \lambda_{D, v}(x)$, where $\lambda_{D, v}$ are local Weil functions for $D$ (Bombieri and Gubler, *Heights in Diophantine Geometry*, 2006, Ch. 2); all of these are determined up to bounded functions. Then for every $\varepsilon > 0$ there exist a proper Zariski-closed subset $Z \subsetneq X$ and a constant $C \in \mathbb{R}$ such that

$$m_S(D, x) + h_{K_X}(x) \le \varepsilon\, h_A(x) + C \qquad \text{for all } x \in X(K) \setminus \big(Z \cup \operatorname{Supp} D\big).$$

*(Because every height and Weil function is fixed only up to a bounded function, the constant $C$ absorbs all choices, so the statement is independent of them. Positively, **(d) $\Rightarrow$ (c)**: take $D = 0$; bigness of $\omega_X$ gives $h_{K_X} \ge \delta h_A - O(1)$ off a proper closed subset, so the inequality with $\varepsilon < \delta$ confines $X(K)$ to a proper closed subset plus a set of bounded height, which is finite by Northcott's theorem. Part (d) also implies the $abc$ conjecture over $\mathbb{Q}$ with an ineffective constant (Vojta, 1999) and the Lang–Vojta conjecture for integral points on varieties of log general type. It is **not** claimed to imply (a): no reduction from a uniformly effective form of (d) to the uniformly computable constant of (a) is established, so (a) remains a separate rung. Disproving (d) leaves (c) open.)*

**(e) The Zilber–Pink conjecture for mixed Shimura varieties.** Let $S$ be a mixed Shimura variety over $\mathbb{C}$ in the sense of Pink (1989), and let $Z \subseteq S$ be an irreducible closed subvariety that is **Hodge generic**, that is, not contained in any proper special subvariety of $S$. Then

$$Z \;\cap \bigcup_{\substack{S' \subseteq S \text{ special} \\ \operatorname{codim}_S S' \,>\, \dim Z}} S'$$

is not Zariski dense in $Z$. Here the special subvarieties of $S$ are the irreducible components of Hecke translates of images of morphisms of mixed Shimura varieties into $S$ (Pink, *A combination of the conjectures of Mordell–Lang and André–Oort*, 2005).

*(Points of $S'$ with $\operatorname{codim} S' > \dim Z$ lie on $Z$ only by an "unlikely" coincidence, since a dimension count predicts the intersection $Z \cap S'$ to be empty. Pink showed that (e) implies the André–Oort conjecture, the Mordell–Lang conjecture for semiabelian varieties and hence the Manin–Mumford conjecture; families of semiabelian varieties appear as mixed Shimura varieties, which is why the mixed setting is needed to contain Mordell–Lang. The abelian case alone, which drew claims in 2025–26, is excluded as a target in its own right; the difficulty of (e) lies in Shimura varieties such as $\mathcal{A}_g$, where special points are CM points and the needed lower bounds for Galois orbits are themselves open. No implication between (e) and (a)–(d) is known in either direction: (a)–(d) bound the heights of rational points, while (e) restricts where special points can accumulate over $\mathbb{C}$, although the known proofs of special cases combine heights, o-minimality and the Ax–Schanuel theorem.)*

**Significance.**

- **Complete algorithmic solution for curves + qualitative control in all dimensions.** Parts (a) and (b) provide halting algorithms to compute rational points on every curve of every genus over $\mathbb{Q}$ (settling two-variable Hilbert's tenth over $\mathbb{Q}$, effective Mordell, Szpiro's conjecture, and Tunnell's congruent-number criterion). Part (c) extends Mordell/Faltings to every dimension $\dim X \ge 2$ and implies uniform bounds on rational points of curves of fixed genus $g \ge 2$ (Caporaso, Harris and Mazur, 1997). Part (d) is the master height inequality of Diophantine geometry, the arithmetic counterpart of the Second Main Theorem of Nevanlinna theory: it implies (c), ineffective $abc$, and the Lang–Vojta conjecture for integral points.
- **$L$-values count arithmetic objects in every weight.** Part (b.1) is the form of BSD that extends beyond elliptic curves: the order of vanishing of $L(f, s)$ at each integer counts independent classes in a Selmer group, the "rational points" of the motive of $f$. At the central point of higher weight it governs algebraic cycles on Kuga–Sato varieties (Heegner cycles); at negative integers it is the $\ell$-adic shadow of Beilinson's conjectures on special values and regulators; and it is the base case of the Bloch–Kato conjecture for all motives, which Problem 1(b) would make statable everywhere.
- **Pairwise independence.** In dimension $1$, Part (c) reduces to Faltings's *ineffective* 1983 theorem, so (c) does not imply effective $abc$ (a); conversely, one-dimensional effective $abc$ (a) does not control surfaces or higher dimensions where Jacobian embeddings fail, and neither touches genus-$1$ curves or the Selmer groups of modular forms (b), where $\omega_E$ is trivial and the question is about $L$-values rather than heights. Part (d) sits above (c) and above *ineffective* $abc$, so it explains why (a) and (c) belong together, but it gives neither (a)'s computable constant nor anything about (b). Part (e) is independent of all four.
- **Unlikely intersections.** Part (e) is the single statement behind Manin–Mumford, Mordell–Lang and André–Oort: a subvariety meets the special subvarieties of a mixed Shimura variety in a dense set only when it lies inside a smaller special subvariety. It governs where torsion points, CM points and their mixtures can cluster, and through Ax–Schanuel it links Problem 5 to the transcendence questions of Problem 10.

**Expected answer:** (a, b, c, e) true; (d) probably true.

**AI outlook (revised 2 January 2027):** 2027–2029 (all six parts claimed in Dec 2026). On 7 December 2026 Alpöge and a colleague announced, with Claude, uniform abc over number fields, effective Roth and Mordell, Vojta's conjecture with Bombieri–Lang, and (added on 9 December) effective Zilber–Pink for all mixed Shimura varieties; on 12–14 December Alpöge released his 14.6-million-line Lean proofs and all 41 statements passed independent machine checks. On 12 December OpenAI independently claimed effective abc over $\mathbb{Z}$ (not computable over general number fields), Vojta with strong Bombieri–Lang, and effective Zilber–Pink. On 19 December OpenAI claimed the rank part of BSD for elliptic curves over $\mathbb{Q}$ and finiteness of Ш for abelian varieties, and on 25 December released eight manuscripts and Lean proofs claiming the full BSD leading-term formula for every elliptic curve over $\mathbb{Q}$ and every abelian variety over every number field (88/88 independent MIT checks pass across 11 challenges, with minor author patches on 9 challenges; expert mathematical review pending). On 31 December OpenAI claimed (b)1 as well: it gives the order of vanishing of the $L$-function of every geometric Galois representation over a number field, at every integer, in terms of its Bloch–Kato Selmer group ([Paper XIII](https://github.com/openai/math/tree/main/preprints/The-arithmetic-tensor-curve-December-30-2026/XIII)). No part has been accepted by experts yet.

---

## Problem 6: Foundations of Cryptography: Classical and Post-Quantum One-Way Functions and Public-Key Encryption

*Tier A · Field: theoretical computer science (cryptography)*

**Background.** Modern digital infrastructure rests on two distinct tiers of computational hardness—and faces both classical and quantum adversaries:

- **Minicrypt (symmetric cryptography):** One-way functions (OWFs) are necessary and sufficient for pseudorandom generators, private-key encryption, commitments, digital signatures, and zero-knowledge proofs for $\mathrm{NP}$ (Impagliazzo and Luby, 1989; Håstad, Impagliazzo, Levin and Luby, 1999; Rompel, 1990), and have exact characterizations via average-case and boundary time-bounded Kolmogorov complexity $K^t$ (Liu and Pass, 2020, 2025–26).
- **Cryptomania (public-key cryptography):** Public-key encryption and key exchange cannot be built from one-way functions by black-box reductions (Impagliazzo and Rudich, 1989). Moreover, quantum computers already break classical public-key pillars like RSA and elliptic curves (Shor, 1994), leaving post-quantum schemes (such as lattice cryptography based on Learning With Errors) resting on unproved structured conjectures.

All known lower-bound techniques are blocked simultaneously by relativization, Razborov–Rudich natural proofs, and algebrization—and against quantum adversaries, by destructive interference of complex amplitudes.

**Statement.** Fix the finite universal quantum gate set $\mathcal{G} = \{\mathrm{H}, \mathrm{T}, \mathrm{CNOT}\}$. Define a **uniform polynomial-time quantum algorithm** with polynomial output bound $m(N)$ to be a deterministic polynomial-time Turing machine mapping a classical input $z$ of length $N$ to a quantum circuit $C_N$ over $\mathcal{G}$ acting on $|z\rangle \otimes |0\rangle^{\otimes s(N)}$ ($s(N) \le \mathrm{poly}(N)$), followed by computational-basis measurement of $m(N)$ designated output qubits decoded as a self-delimiting binary string in $\{0, 1\}^{\le m(N)}$ (or a single bit when $m(N) = 1$). Prove or disprove each of the three parts:

**(a) Classical one-way functions.** There exists a deterministic polynomial-time computable function $f: \{0,1\}^* \to \{0,1\}^*$ such that for every **classical probabilistic** polynomial-time Turing machine $A$ and every positive polynomial $p$, for all sufficiently large $n$:

$$\Pr_{x \leftarrow \{0,1\}^n,\, r_A}\Big[\, f\big(A(1^n, f(x); r_A)\big) = f(x) \,\Big] < \frac{1}{p(n)}.$$

**(b) Post-quantum one-way functions.** There exists a deterministic polynomial-time computable function $f: \{0,1\}^* \to \{0,1\}^*$ satisfying the inversion bound in (a) against every **uniform polynomial-time quantum algorithm** $A$ returning self-delimiting strings in $\{0, 1\}^*$ (with probability taken jointly over $x \leftarrow \{0,1\}^n$ and the measurement outcomes of $A$).

**(c) Post-quantum public-key encryption.** There exists a classical probabilistic polynomial-time public-key encryption scheme $(\mathrm{KeyGen}, \mathrm{Enc}, \mathrm{Dec})$ for single-bit messages $b \in \{0,1\}$ with negligible decryption error—for every $b \in \{0,1\}$ and all sufficiently large $n$,

$$\Pr_{(pk, sk) \leftarrow \mathrm{KeyGen}(1^n),\, r_{\mathrm{Enc}},\, r_{\mathrm{Dec}}}\big[\mathrm{Dec}_{sk}(\mathrm{Enc}_{pk}(b; r_{\mathrm{Enc}}); r_{\mathrm{Dec}}) = b\big] \ge 1 - 2^{-n}$$

—that is IND-CPA secure against every **uniform polynomial-time quantum algorithm** $A$ with single-bit output ($m = 1$): for every positive polynomial $p$ and all sufficiently large $n$,

$$\Big|\,\Pr\big[A(1^n, pk, \mathrm{Enc}_{pk}(0; r_{\mathrm{Enc}})) = 1\big] - \Pr\big[A(1^n, pk, \mathrm{Enc}_{pk}(1; r_{\mathrm{Enc}})) = 1\big]\,\Big| < \frac{1}{p(n)},$$

where both probabilities are taken jointly over $(pk, sk) \leftarrow \mathrm{KeyGen}(1^n)$, $r_{\mathrm{Enc}}$, and the quantum measurement outcomes of $A$.

*(Fixing $\mathcal{G} = \{\mathrm{H}, \mathrm{T}, \mathrm{CNOT}\}$ excludes uncomputable $\mathrm{BQP}_{\mathbb{C}}$ transition amplitudes capable of deciding halting problems, and specifying string output in (b) blocks 1-bit decision-class exploits on $f(x) = x$. In the positive direction, **(c) $\Rightarrow$ (b) $\Rightarrow$ (a)** unconditionally—a classical PKE scheme secure against uniform quantum algorithms implies a post-quantum OWF via Impagliazzo–Luby, and $\mathrm{BPP} \subseteq \mathrm{BQP}$ gives (b) $\Rightarrow$ (a), so **proving (c) true settles all three parts at once.** However, the converses fail: **disproving** (c) leaves (b) open [Quantum Minicrypt], and **disproving** (b) leaves (a) open [Classical Minicrypt, Quantum Pessiland]. Requiring all three forces a complete resolution even if upper rungs collapse.)*

**Significance.**

- **Complexity separations.** Part (a) implies $\mathrm{NP} \not\subseteq \mathrm{BPP}$ and $\mathrm{P} \neq \mathrm{NP}$; Part (b) additionally implies $\mathrm{NP} \not\subseteq \mathrm{BQP}$ (quantum computers cannot solve all of $\mathrm{NP}$).
- **Civilizational security.** Part (c) makes no mention of lattices, codes, or isogenies—it asks intrinsically whether **any** secure classical public-key cryptography can survive quantum computation. A proof of (c) places internet-scale security in **Post-Quantum Cryptomania** as an unconditional mathematical theorem; disproving (c), (b), or (a) identifies the exact boundary at which cryptography breaks.

**Expected answer:** all three parts true.

**AI outlook (revised 9 December 2026):** 2030–2042. Proving (a) already implies $\mathrm{P} \neq \mathrm{NP}$, so this problem inherits the barriers of Problem 3. AI has so far moved the attack side faster, with a quasi-polynomial quantum algorithm for structured lattices in 2026. A proof of (c) needs both a lower-bound breakthrough and a scheme that survives quantum attack, so it is likely to trail Problem 3 slightly.

---

## Problem 7: Four-Dimensional Gauge Physics: Yang–Mills Confinement and Chiral Gauge Theory

*Tier A · Field: mathematical physics (quantum field theory)*

**Background.** The Standard Model of particle physics rests on two non-abelian four-dimensional pillars that lack complete mathematical constructions: **confining vector-like gauge fields** (quantum chromodynamics) and **strictly chiral gauge couplings** (where left- and right-handed fermions carry inequivalent gauge representations). Scalar four-dimensional $\varphi^4_4$ and Ising scaling limits fail via triviality (Aizenman and Duminil-Copin, 2021).

In October 2026, OpenAI's 1.1-million-line Lean formalization proved continuum Wightman existence for scaling limits of 4D pure Wilson lattice gauge theory ([Yang–Mills Working Group](https://github.com/yang-mills-group/YM)), while leaving **infrared confinement and the mass gap** completely open. Meanwhile, chiral gauge theories face an even deeper wall: the Nielsen–Ninomiya theorem (1981) forbids naive chiral lattice fermions, and even with late-2026 finite-lattice chiral measure constructions (Craig, October 2026), complex fermion-determinant phases destroy Euclidean probabilistic reflection positivity in the continuum limit. To avoid $\mathrm{U}(1)$ hypercharge Landau poles, the cleanest standalone chiral target is Georgi–Glashow $\mathrm{SU}(5)$ with left-handed Weyl fermions in $\bar{\mathbf{5}} \oplus \mathbf{10}$, which is both anomaly-free and asymptotically free.

**Statement.** Resolve both parts.

**(a) Pure Yang–Mills mass gap, scattering, and confinement.** Prove or disprove that for every compact, connected, simply connected simple Lie group $G$, four-dimensional Euclidean Wilson lattice gauge theory with gauge group $G$ admits a continuum scaling limit (with lattice spacing $a(\beta) \to 0^+$ as inverse lattice coupling $\beta \to \infty$) satisfying the Osterwalder–Schrader axioms whose reconstructed Minkowski Wightman theory satisfies:
1. **Mass gap:** unique Poincaré-invariant vacuum $\Omega$, zero spectral weight in $0 < p^2 < \Delta^2$ for some $\Delta > 0$, and an isolated one-particle glueball hyperboloid $p^2 = \Delta^2$;
2. **Nontrivial scattering:** Haag–Ruelle scattering matrix $S \neq I$; and
3. **Confinement:** whenever the center $Z(G)$ is nontrivial and $\rho$ is a finite-dimensional irreducible representation nontrivial on $Z(G)$, the physical-scale Creutz ratio of rectangular Wilson loops along the scaling trajectory has strictly positive string tension for every fixed physical step $\ell_0 > 0$:

$$\sigma_\rho := \liminf_{L, T \to \infty} \liminf_{\beta \to \infty} -\frac{1}{\ell_0^2} \log \frac{\langle W_{\rho,\mathrm{lat}}(\lfloor L/a\rfloor, \lfloor T/a\rfloor)\rangle_\beta \,\langle W_{\rho,\mathrm{lat}}(\lfloor (L-\ell_0)/a\rfloor, \lfloor (T-\ell_0)/a\rfloor)\rangle_\beta}{\langle W_{\rho,\mathrm{lat}}(\lfloor L/a\rfloor, \lfloor (T-\ell_0)/a\rfloor)\rangle_\beta \,\langle W_{\rho,\mathrm{lat}}(\lfloor (L-\ell_0)/a\rfloor, \lfloor T/a\rfloor)\rangle_\beta} > 0.$$

*(Using Creutz ratios cancels the 4D linear perimeter and logarithmic $90^\circ$-corner cusp UV divergences that make unrenormalized sharp continuum rectangular loops $W_\rho(L, T)$ vanish identically even in free 4D Maxwell theory.)*

**(b) Continuum four-dimensional chiral gauge theory.** Prove or disprove that for every integer $1 \le N_g \le 13$, there exists a four-dimensional Minkowski quantum field theory satisfying the Wightman axioms that realizes asymptotically free $\mathrm{SU}(5)$ chiral gauge theory with $N_g$ generations of left-handed Weyl fermions in $R = (\bar{\mathbf{5}} \oplus \mathbf{10})^{\oplus N_g}$: specifically, possessing local gauge-invariant composite Wightman fields—including the $\mathrm{SU}(5)$-singlet Dimopoulos–Raby–Susskind spin-$1/2$ composite $\epsilon_{ijklm}(\psi_{\bar{5}}^\dagger)_{\dot{\alpha}}^i (\varepsilon_{\beta\gamma}\psi_{10}^{\beta, jk}\psi_{10}^{\gamma, lm})$ (of $\mathbb{Z}_5$ center charge $+1 + 2 + 2 \equiv 0 \pmod 5$) and conserved $\mathrm{SU}(N_g)_{\bar{5}} \times \mathrm{SU}(N_g)_{10} \times \mathrm{U}(1)$ flavor currents for $N_g \ge 2$—whose smeared short-distance correlation functions at Euclidean momentum scale $\mu \to \infty$ admit as an **asymptotic expansion to every finite loop order $M \ge 1$** the renormalized perturbation series of the classical $\mathrm{SU}(5)$ chiral Lagrangian with running coupling

$$g(\mu)^2 \sim \frac{8\pi^2}{\beta_0 \log \mu}, \qquad \beta_0 = \frac{55 - 4N_g}{3} > 0,$$

and whose connected four-point functions do not vanish.

**Significance.**

- **Both halves of gauge physics.** Part (a) settles Clay's mass-gap problem while ruling out free infrared limits ($S \neq I$) and proving quark confinement ($\sigma_\rho > 0$). Part (b) conquers nonperturbative chiral fermions without relying on real positive Euclidean path-integral weights—the decisive mathematical barrier between pure glue and the real Standard Model.
- **Pairwise independence.** Pure Yang–Mills (a) uses real positive lattice Boltzmann weights and says nothing about complex-phase chiral fermion determinants; chiral $\mathrm{SU}(5)$ with $N_g = 1$ (b) is expected by ’t Hooft anomaly matching to have massless composite fermions in the infrared rather than a pure glueball mass gap.

**Expected answer:** both parts true.

**AI outlook (revised 9 December 2026):** (a) 2027–2030; (b) 2027–2030. The continuum Yang–Mills theory was constructed in Lean in October 2026, and existence of the chiral $\mathrm{SU}(5)$ theory was claimed at the same time, though its assessments are incomplete and disputed. The mass gap and confinement are now the obvious next targets for teams that already have the machinery, and the remaining generation counts in (b) are extensions rather than new methods.

---

## Problem 8: Four-Dimensional Quantum Gravity via $\mathrm{AdS}_4/\mathrm{CFT}_3$

*Tier A · Field: mathematical physics (quantum gravity and conformal field theory)*

**Background.** Unifying four-dimensional quantum mechanics (Problem 7) with dynamical general relativity (Problem 13) runs into perturbative two-loop non-renormalizability of Einstein–Hilbert gravity (Goroff and Sagnotti, 1986) and the loss of fixed causal lightcones. For zero or positive cosmological constant ($\Lambda \ge 0$, treated in Part II as Meta-Problem A), no settled boundary axiom system exists yet, and OpenAI's September 2026 BFSS bound-state claim addresses only supersymmetric $(0+1)$-dimensional matrix quantum mechanics rather than $(3+1)$-dimensional Einstein locality.

For negative cosmological constant ($\Lambda = -3L_{\mathrm{AdS}}^{-2} < 0$), however, Maldacena's $\mathrm{AdS}/\mathrm{CFT}$ correspondence (1997) and Heemskerk, Penedones, Polchinski and Sully (2009) allow non-perturbative $(3+1)$-dimensional quantum gravity to be locked inside the already-settled axioms of unitary three-dimensional conformal field theory on the timelike boundary $\mathbb{R} \times S^2$ (or Euclidean $S^3$), where OPE associativity and reflection positivity forbid stitching ad hoc high-energy state counters onto semiclassical gravity. Known 3D holographic examples such as $\mathcal{N} = 6$ ABJM theory on $S^3$ carry an infinite tower of light Kaluza–Klein harmonics from $\mathrm{AdS}_4 \times S^7$ and heavy supersymmetry. Whether pure Einstein $\mathrm{AdS}_4$ quantum gravity—or *any* non-supersymmetric, scale-separated 4D quantum gravity without Kaluza–Klein extra dimensions or stringy higher-spin towers—exists as an exact unitary 3D CFT is wide open and sharply contested by Swampland conjectures.

**Statement.** Work inside the axioms of unitary, reflection-positive three-dimensional conformal field theories $\mathcal{T}$ on the unit round sphere $S^3$: each theory has a radial-quantization Hilbert space $\mathcal{H}$ on unit $S^2$ carrying a unitary representation of $\widetilde{\mathrm{SO}}_0(3,2)$ with dilatation generator $D \ge 0$, $\mathrm{Spin}(3) = \mathrm{SU}(2)$ spins $\ell \in \tfrac{1}{2}\mathbb{N}_0$, a unique vacuum $\Omega$ with $D\Omega = 0$, and a **unique** conserved symmetric traceless spin-$2$ primary stress-energy tensor $T_{\mu\nu}$ of $(\Delta, \ell) = (3, 2)$ normalized canonically by the translation and dilatation Ward identities. Setting $L_{\mathrm{AdS}} = 1$, let $I_{\mathrm{EH}}^{\mathrm{ren}}[\gamma;\, G_N]$ denote the renormalized four-dimensional Euclidean Einstein–Hilbert action

$$I_{\mathrm{EH}}^{\mathrm{ren}}[\gamma;\, G_N] = -\frac{1}{16\pi G_N}\int_M \big(R_{\mathbf{g}} + 6\big)\,\mathrm{vol}_{\mathbf{g}} - \frac{1}{8\pi G_N}\int_{\partial M} \Big(K - 2 - \frac{1}{2}R_h\Big)\,\mathrm{vol}_h$$

evaluated on the Graham–Lee Poincaré–Einstein fill-in $\mathbf{g}[\gamma]$ of a smooth conformal boundary metric $(S^3, \gamma)$ near the unit round metric $\gamma_0$, with connected stress-tensor correlators on $(S^3, \gamma_0)$ defined in the standard partition-function convention $\langle T_{\mu_1\nu_1}(x_1)\cdots T_{\mu_n\nu_n}(x_n)\rangle_{\mathcal{T}, c} = \prod_{j=1}^n \big(-\frac{2}{\sqrt{\gamma(x_j)}}\frac{\delta}{\delta\gamma^{\mu_j\nu_j}(x_j)}\big)\log Z_{\mathcal{T}}[\gamma]\big|_{\gamma=\gamma_0}$ (matching functional derivatives of $-I_{\mathrm{EH}}^{\mathrm{ren}}[\gamma;\, 1]$). Prove or disprove each part:

**(a) Scale-Separated Non-Supersymmetric $\mathrm{AdS}_4$ Quantum Gravity.** There exist an integer $M_0 \ge 0$, a sequence of unitary 3D CFTs $\{\mathcal{T}_k\}_{k \ge 1}$ as above having **no conserved spin-$3/2$ supercurrents** (no primary with $(\Delta, \ell) = (5/2, 3/2)$), constants $G_N^{(k)} \to 0^+$ satisfying conditions 2 and 3 of (b) below, and $m \le M_0$ pairs $(\Delta_1, \ell_1), \dots, (\Delta_m, \ell_m)$ with spins $\ell_j \le 2$ and $\Delta_j$ at or above the 3D unitarity bound such that, for every cutoff $\Delta_{\max} > 0$ outside the countable set of multi-trace sums of $3$ and $\{\Delta_j\}$, for all sufficiently large $k$ there is a spin-preserving bijection between the primary spectrum of $\mathcal{T}_k$ in $(0, \Delta_{\max}]$ and that of the Generalized Free Field Fock space generated by $T_{\mu\nu}$ together with $\{(\Delta_j, \ell_j)\}_{j=1}^m$ under which $\max |\Delta^{(k)} - \Delta^{\mathrm{GFF}}| \to 0$.

**(b) Pure $\mathrm{AdS}_4$ Einstein Quantum Gravity.** There exist a sequence of unitary 3D CFTs $\{\mathcal{T}_k\}_{k \ge 1}$ as above and positive constants $G_N^{(k)} \to 0^+$ as $k \to \infty$ such that:
1. *(Pure 4D spin-$2$ low-energy spectrum)* for every non-integer cutoff $\Delta_{\max} \in (0, \infty) \setminus \mathbb{Z}$, for all sufficiently large $k$ there is a spin-preserving bijection between the primary quantum numbers $\{(\Delta, \ell) : 0 < \Delta \le \Delta_{\max}\}$ of $\mathcal{T}_k$ and those of the Generalized Free Field multi-trace Fock space generated solely by $T_{\mu\nu}$ ($\Delta = 3, \ell = 2$) under which the scaling dimensions converge uniformly ($\max |\Delta^{(k)} - \Delta^{\mathrm{GFF}}| \to 0$ as $k \to \infty$);
2. *(Semiclassical Einstein–Hilbert bulk)* for every $n \ge 2$, the rescaled non-coincident connected stress-tensor correlators $(G_N^{(k)})^{n-1}\langle T(x_1)\cdots T(x_n)\rangle_{\mathcal{T}_k, c}$ on $S^3_{\neq}$ converge as $k \to \infty$ to the exact tree-level $\mathrm{AdS}_4$ vacuum Einstein–Hilbert correlators generated by $-I_{\mathrm{EH}}^{\mathrm{ren}}[\gamma;\, 1]$; and
3. *(Hawking–Page transition and Bekenstein–Hawking entropy)* for every inverse temperature $\beta \in (0, \pi)$ (above the $\mathrm{AdS}_4$ Hawking–Page temperature $T_{\mathrm{HP}} = 1/\pi$), the $S^1_\beta \times S^2$ thermal partition function $\operatorname{Tr}_{\mathcal{H}_k}(e^{-\beta D}) < \infty$ satisfies

$$\lim_{k \to \infty} G_N^{(k)} \log \operatorname{Tr}_{\mathcal{H}_k}\!\big(e^{-\beta D}\big) = \frac{\pi\, r_+(\beta)^2\big(r_+(\beta)^2 - 1\big)}{1 + 3 r_+(\beta)^2}, \qquad r_+(\beta) := \frac{2\pi + \sqrt{4\pi^2 - 3\beta^2}}{3\beta}$$

(whose Legendre transform $(1 - \beta\partial_\beta)$ yields the exact Schwarzschild–$\mathrm{AdS}_4$ Bekenstein–Hawking horizon entropy $S_{\mathrm{BH}} = \pi r_+^2 / G_N^{(k)} = A(r_+)/(4 G_N^{(k)})$).

*(Requiring a unique $(\Delta, \ell) = (3, 2)$ primary excludes trivial uncoupled tensor powers $\mathcal{T}_1^{\otimes k}$; bounding the low-lying generators by a fixed finite $M_0$ of spin $\ell \le 2$ forces both stringy higher-spin towers ($\ell \ge 3$) and extra-dimensional Kaluza–Klein towers ($M_0 = \infty$) to decouple to $\Delta \to \infty$. Positively, **(b) $\Rightarrow$ (a)** with $M_0 = 0$; if spinning-bootstrap positivity disproves pure gravity (b), resolving (a) still forces either constructing scale-separated non-supersymmetric 4D quantum gravity or proving the AdS Scale-Separation Swampland Conjecture as an unconditional CFT theorem.)*

**Significance.**

- **Non-perturbative UV-complete 4D quantum gravity—or a rigorous Swampland no-go theorem.** A positive proof of (b) or (a) constructs the first UV-complete, background-independent-in-the-bulk four-dimensional quantum gravity that resolves black-hole evaporation unitarily and recovers classical Einstein equations in the $\hbar, G_N \to 0$ limit; a disproof of (a) proves directly from 3D unitarity and crossing symmetry that consistent four-dimensional quantum gravity *cannot* exist as pure field theory or scale-separated 4D gravity, forcing stringy higher-spin towers or macroscopic extra dimensions.
- **Independent of Problems 7, 13, and 18.** Problem 7 builds asymptotically free gauge QFTs on flat 4D Minkowski space without gravity; Problem 13 governs classical $\hbar = 0$, $\Lambda = 0$ Einstein PDEs; and Problem 18 studies a single $O(1)$-central-charge 3D CFT without a $G_N^{(k)} \to 0$ bulk semiclassical limit or spin-$2$ gap.

**Expected answer:** genuinely open; (b) is widely suspected false by string theorists, while (a) is sharply contested between non-supersymmetric flux compactifications and Swampland scale-separation conjectures.

**AI outlook (revised 9 December 2026):** 2028–2036 (a bootstrap no-go for (b): 2027–2029). Rigorous conformal bootstrap with interval arithmetic suits AI-scale computation, and Anthropic reported bootstrap results in $\mathrm{AdS}_3$ and $\mathrm{AdS}_5$ in November 2026, so a no-go for pure gravity could come quickly. A positive answer to (a) requires building a new family of 3D conformal field theories, or proving the scale-separation conjecture outright.

---

## Problem 9: Prime Patterns: Bateman–Horn and Quantitative Goldbach

*Tier B · Field: analytic and additive number theory*

**Background.** In 1837 Dirichlet proved that $an + b$ ($\gcd(a, b) = 1$, $a \ge 1$) represents infinitely many primes. For nonlinear one-variable polynomials and infinite-complexity linear shifts, even infinitude is open: neither $n^2 + 1$ (Landau, 1912) nor twin primes $n, n + 2$ nor binary Goldbach ($N = p + q$ for even $N \ge 4$, 1742) is proved, though ternary Goldbach for odd integers holds (Helfgott, 2013).

Hardy and Littlewood (1923) and Bateman and Horn (1962) predicted exact asymptotic counts across all polynomial and binary prime patterns. Partial advances surround both:

- **Bounded prime gaps:** Zhang (2013) proved bounded gaps unconditionally; in August–September 2026 the bound dropped from $246$ to $240$ (Stadlmann), $212$ (Axiom Math) and $186$ (OpenAI's GPT-6 Astra) ([Science News](https://www.sciencenews.org/article/human-math-record-twin-primes-openai)).
- **Finite-complexity linear constellations:** Prime progressions obey Hardy–Littlewood asymptotics (Green and Tao, 2008; with Ziegler, 2010–12), whereas twin primes and binary Goldbach have Cauchy–Schwarz complexity $\infty$.
- **Two-variable polynomials and almost-primes:** Infinitely many primes have the form $x^2 + y^4$ (Friedlander–Iwaniec, 1998) and $x^3 + 2y^3$ (Heath-Brown, 2001), and large even integers satisfy $N = p + P_2$ (Chen, 1973).

Both conjectures are blocked by **Selberg's parity barrier**: classical sieves cannot separate integers with an odd number of prime factors from those with an even number.

**Statement.** Prove or disprove each part.

**(a) Bateman–Horn.** Let $k \ge 1$, and let $f_1, \dots, f_k \in \mathbb{Z}[x]$ be distinct, non-constant irreducible polynomials in $\mathbb{Z}[x]$ with positive leading coefficients and degrees $d_1, \dots, d_k \ge 1$. Suppose that for every prime $p$ some integer $n$ satisfies $p \nmid f_1(n)\cdots f_k(n)$. Let $Q(x)$ count the **positive integers $1 \le n \le x$** at which $f_1(n), \dots, f_k(n)$ are all positive rational primes, and let $N(p) = \#\{n \bmod p : f_1(n)\cdots f_k(n) \equiv 0 \pmod p\}$. Then as $x \to \infty$,

$$Q(x) \sim \frac{C}{d_1 \cdots d_k} \int_2^x \frac{dt}{(\log t)^k},
\qquad
C = \lim_{P \to \infty} \prod_{p \le P} \Big(1 - \frac{1}{p}\Big)^{-k} \Big(1 - \frac{N(p)}{p}\Big).$$

*(The singular series constant $C$ must be defined as the ordered prime limit $\lim_{P \to \infty} \prod_{p \le P}$, because whenever $\max_i d_i \ge 2$ the product converges only conditionally via the Prime Ideal Theorem and diverges in the unordered finite-subset topology.)*

**(b) Quantitative binary Goldbach.** Let $r(N)$ be the number of ordered pairs of positive primes $(p, q)$ with $p + q = N$, and define

$$\mathfrak{S}(N) = 2C_2 \prod_{\substack{p \mid N \\ p > 2}} \frac{p-1}{p-2},
\qquad
C_2 = \prod_{p > 2} \Big(1 - \frac{1}{(p-1)^2}\Big).$$

Then

$$\lim_{\substack{N \to \infty \\ 2 \mid N}} \frac{r(N)}{\mathfrak{S}(N)\,N/(\log N)^2} = 1,$$

and $r(N) \ge 1$ for every even integer $N \ge 4$.

**Significance.**

- **Every polynomial prime constellation and Goldbach.** Part (a) settles twin primes, Sophie Germain primes, prime $k$-tuples, and $n^d + 1$ for arbitrary $d$; Part (b) settles Goldbach with Hardy and Littlewood's asymptotic formula.
- **Breaking the parity barrier across sparse and additive regimes.** Neither part implies the other, and neither reduces to GRH/GSH (Problem 2) or Elliott–Halberstam.

**Expected answer:** both parts true.

**AI outlook (revised 9 December 2026):** 2027–2032. AI systems cut the bounded-gap record to 186 in 2026. Both parts are blocked by the parity barrier, which needs a conceptual break rather than better sieve optimization. The 2026 number-theory results show that such breaks now arrive in clusters; once one exists, carrying it through every polynomial pattern is the kind of work AI does quickly.

---

## Problem 10: Transcendental Numbers: Schanuel and Kontsevich–Zagier Periods

*Tier B · Field: transcendental number theory and geometry*

**Background.** Almost every real or complex number is transcendental, yet proving algebraic independence among fundamental constants remains notoriously out of reach: Lindemann (1882) proved $\pi$ and $e$ are transcendental, Gelfond and Schneider (1934) proved $e^\pi$ is transcendental, and Apéry (1978) proved $\zeta(3)$ is irrational, yet whether **$e + \pi$**, **$e\pi$**, or **$\zeta(5)$** is even irrational remains open.

Two master conjectures govern virtually all transcendental constants arising across mathematics and quantum physics:

- **Exponentials and logarithms:** Schanuel's conjecture (1966) captures every algebraic relation among values of the complex exponential function, subsuming Hermite–Lindemann, Gelfond–Schneider, Baker's theorem on linear forms in logarithms, and the Four and Six Exponentials conjectures.
- **Algebraic integrals (periods):** Kontsevich and Zagier (2001) observed that constants from geometry, number theory, and perturbative quantum field theory Feynman diagrams—including $\pi$, logarithms of algebraic numbers, elliptic integrals, and all multiple zeta values $\zeta(s_1, \dots, s_k)$—belong to the countable ring $\mathcal{P}$ of **periods**, and conjectured that *every* equality among period integrals is explained by elementary integral calculus.

**Statement.** Prove or disprove each part.

**(a) Schanuel's Conjecture.** Let $z_1, \dots, z_n \in \mathbb{C}$ ($n \ge 1$) be linearly independent over $\mathbb{Q}$. Then the field extension $\mathbb{Q}(z_1, \dots, z_n, e^{z_1}, \dots, e^{z_n})$ has transcendence degree at least $n$ over $\mathbb{Q}$:

$$\operatorname{tr.deg}_{\mathbb{Q}}\,\mathbb{Q}\big(z_1, \dots, z_n, e^{z_1}, \dots, e^{z_n}\big) \ge n.$$

**(b) The Kontsevich–Zagier Period Conjecture.** Fix $\overline{\mathbb{Q}} = \{z \in \mathbb{C} : z \text{ is algebraic over }\mathbb{Q}\} \subset \mathbb{C}$. Following Huber and Müller-Stach, let $\widetilde{\mathcal{P}}^{\mathrm{eff}}$ be the **$\mathbb{Q}$-vector space** generated by quadruple symbols $(X, Y, \omega, \gamma)$—where $X$ is a quasi-projective variety of dimension $d \ge 0$ over $\overline{\mathbb{Q}}$, $Y \subset X$ is a closed $\overline{\mathbb{Q}}$-subvariety (allowing singular $X$ and singular boundary strata $Y$), $\omega \in H^d_{\mathrm{dR}}(X, Y)$ is a relative algebraic de Rham cohomology class, and $\gamma \in H_d^{\mathrm{sing}}(X(\mathbb{C}), Y(\mathbb{C}); \mathbb{Q})$ is a rational singular relative homology class—modulo **bilinearity** in $(\omega, \gamma)$, **functoriality** under $\overline{\mathbb{Q}}$-morphisms of pairs $(X, Y) \to (X', Y')$, and the **Stokes coboundary relation** $(X, Y, \delta_{\mathrm{dR}}\alpha, \gamma) = (Y, Z, \alpha, \partial\gamma)$ for closed subvariety triples $Z \subset Y \subset X$ and $\alpha \in H^{d-1}_{\mathrm{dR}}(Y, Z)$, equipped with the commutative $\mathbb{Q}$-algebra multiplication induced by the Künneth Cartesian product and multiplicative unit $(\operatorname{Spec}\overline{\mathbb{Q}}, \emptyset, 1, [\mathrm{pt}])$. Prove or disprove that the period evaluation ring homomorphism

$$\mathrm{ev}: \widetilde{\mathcal{P}}^{\mathrm{eff}} \longrightarrow \mathbb{C}, \qquad (X, Y, \omega, \gamma) \longmapsto \int_\gamma \omega$$

is **injective** (equivalently, injective on the localized ring $\widetilde{\mathcal{P}} = \widetilde{\mathcal{P}}^{\mathrm{eff}}[\mathbf{t}^{-1}]$ at $\mathbf{t} = (\mathbb{G}_m, \emptyset, dz/z, [S^1])$ with $\mathrm{ev}(\mathbf{t}) = 2\pi i \neq 0$).

*(Permitting general closed pairs $(X, Y)$ rather than only smooth $X$ with SNCD $D$ is essential: whenever $D = D_1 \cup D_2$ has intersecting components, $D$ is singular, so restricting generators to smooth ambient varieties omits Stokes relations on polytopes and simplices and renders $\mathrm{ev}$ non-injective. Huber and Müller-Stach proved that $\widetilde{\mathcal{P}}^{\mathrm{eff}}$ coincides canonically with Kontsevich and Zagier's elementary ring of absolutely convergent algebraic integrals over $\overline{\mathbb{Q}}$-semialgebraic domains modulo linearity, change of variables, and Stokes's formula.)*

**Significance.**

- **Settling classical transcendence in full.** Setting $(z_1, z_2) = (1, i\pi)$ in Part (a) proves $e$ and $\pi$ are algebraically independent (hence $e + \pi$, $e\pi$, $e^e$, and $\pi^e$ are transcendental), and upgrades Baker's linear independence of algebraic logarithms to full algebraic independence. Part (b) projects Francis Brown's 2012 motivic theorem onto $\mathbb{R}$, proving that $\pi, \zeta(3), \zeta(5), \zeta(7), \dots$ are algebraically independent over $\overline{\mathbb{Q}}$, certifies minimal basis reductions for multi-loop Feynman integrals in particle and gravitational-wave physics, and proves Grothendieck's Period Conjecture across Nori's category of mixed motives.
- **Pairwise independence and non-redundancy with #2 and #4.** Part (a) governs $e$ and $e^\pi$ (conjectured not to be periods) while saying nothing about $\zeta(3)$ or $\zeta(5)$; Part (b) governs $\zeta(2k+1)$ and geometric periods while saying nothing about $e$. Injectivity of $\mathrm{ev}$ identifies period relations with *Nori-motivic* relations rather than algebraic subvarieties, so neither Part (b) nor the Hodge Conjecture in Problem 4(a) implies the other.

**Expected answer:** both parts true.

**AI outlook (revised 14 December 2026):** (a) claimed on 12 December 2026; (b) 2027–2030. OpenAI posted a 21-page proof of Schanuel's conjecture with a Lean proof whose statement is exactly (a) and which passes independent kernel checks; expert review has just begun. This had been rated one of the parts most likely to outlast a general rise in AI capability, so the forecast for (b) moved earlier too. The same batch claims two special cases of (b): the period conjecture for abelian varieties over number fields, and for multiple zeta values (π, ζ(3), ζ(5), … algebraically independent). The full conjecture still needs every period of every variety.

---

## Problem 11: Birational Geometry and Singularity Resolution: Characteristic-$p$ Resolution, Termination of Flips, and Abundance

*Tier B · Field: birational and algebraic geometry*

**Background.** Smooth projective and simple normal crossings models underpin cohomology, arithmetic geometry, and period theory (Problems 4(b), 5(c), and 10(b)), while the Minimal Model Program (MMP) classifies algebraic varieties up to birational equivalence—forming the algebro-geometric twin of manifold classification (Problem 12). Both foundations are complete in characteristic $0$ for singularity resolution (Hironaka, 1964) and in dimension $\le 3$ for birational geometry (Mori, Kawamata, Miyaoka, Shokurov), and Birkar, Cascini, Hacon and McKernan (2010) proved existence of minimal models for klt varieties of log general type over $\mathbb{C}$.

Yet two monumental barriers halt the global theory in dimension $\ge 4$:

- **Positive and mixed characteristic singularities:** Purely inseparable Frobenius phenomena ($x^p + t y^p + \dots$) destroy maximal contact hypersurfaces and cause classical resolution invariants to plateau or jump upward under blowups, leaving resolution of singularities open in dimension $\ge 4$ over fields of characteristic $p > 0$ and over $\mathbb{Z}$ (where Cossart–Piltant settled dimension $3$).
- **Higher-dimensional MMP over $\mathbb{C}$:** Outside the log-general-type setting ($\kappa = \dim X$), the MMP stalls at **termination of flips** in dimension $\ge 4$ and at the **Abundance Conjecture**, which asserts that a numerically positive (nef) log canonical divisor $K_X + \Delta$ produces global pluricanonical sections and a semiample fibration—especially at Kodaira dimension $\kappa = 0$, where analytic and multiplier-ideal methods vanish identically.

**Statement.** Prove or disprove each part.

**(a) Strong Resolution of Singularities in Positive and Mixed Characteristic (Grothendieck–Hironaka).** For every integral scheme $X$ of arbitrary finite dimension that is separated and of finite type over $\mathbb{Z}$ or over a field $k$ of characteristic $p > 0$, and every reduced proper closed subscheme $D \subsetneq X$, there exists a projective birational morphism $\pi: \widetilde{X} \to X$ such that $\widetilde{X}$ is a regular scheme, $\pi$ restricts to an isomorphism over $X_{\mathrm{reg}} \setminus D$, and $(\pi^{-1}(D \cup X_{\mathrm{sing}}))_{\mathrm{red}}$ is a strict normal crossings divisor on $\widetilde{X}$ (meaning its irreducible components $E_1, \dots, E_m$ are regular effective Cartier divisors whose local defining equations at every point $x \in \widetilde{X}$ form part of a regular system of parameters in $\mathcal{O}_{\widetilde{X}, x}$).

**(b) Completion of the Minimal Model Program (Termination of Flips and Abundance).** Let $X$ be a normal projective variety over $\mathbb{C}$ of dimension $n \ge 1$ and $\Delta = \sum_i d_i D_i$ an effective $\mathbb{Q}$-divisor on $X$ such that the pair $(X, \Delta)$ is Kawamata log terminal ($K_X + \Delta$ is $\mathbb{Q}$-Cartier and every exceptional or boundary divisor discrepancy on a log resolution of $(X, \Delta)$ is strictly greater than $-1$).

1. *(Termination of flips)* Every sequence of $(K_X + \Delta)$-flips starting from $(X, \Delta)$ terminates after finitely many steps; and
2. *(Abundance)* Whenever $K_X + \Delta$ is nef ($((K_X + \Delta) \cdot C) \ge 0$ for every irreducible projective curve $C \subset X$), $K_X + \Delta$ is $\mathbb{Q}$-semiample (there exists an integer $m \ge 1$ such that $m(K_X + \Delta)$ is Cartier and the linear system $|m(K_X + \Delta)|$ is basepoint-free).

**Significance.**

- **Unconditional foundations across geometry and arithmetic.** Part (a) supplies smooth projective and strict normal crossings compactifications over arbitrary arithmetic bases $\operatorname{Spec}\mathbb{Z}$ and $\mathbb{F}_p$, removing de Jong's alteration workaround across étale cohomology, $p$-adic Hodge theory, and arithmetic intersection theory.
- **Complete birational classification in all dimensions.** Part (b) finishes Mori's Minimal Model Program over $\mathbb{C}$, organizing every complex projective variety via canonical fibrations into Fano, Calabi–Yau, and canonically polarized building blocks, and yielding finite generation of log canonical rings in full generality.
- **Pairwise independence.** Part (a) is driven by purely inseparable local algebra in characteristic $p$ and mixed characteristic, whereas Part (b) lives over $\mathbb{C}$ (where Hironaka resolution is already known) and turns on global positivity, vanishing theorems, and Shokurov's special termination. Neither implies the other.

**Expected answer:** both parts true.

**AI outlook (revised 14 December 2026):** (a) claimed on 6 December 2026; (b) 2027–2030. An anonymous 4.5-million-line Lean proof of resolution of singularities and semistable reduction in positive and mixed characteristic, posted by Bhatt and Kollár, compiles; whether its statements cover imperfect base fields and the exact embedded form of (a) is still being checked. OpenAI's October 2026 release claims abundance in every dimension in characteristic 0, via its own proof of Iitaka subadditivity, which covers (b.2), and termination of flips for log canonical fourfolds. For (b.1) in general: resolution in dimension 4 in positive characteristic and termination of flips in dimension 4 are long, structured case analyses, the kind of work AI with Lean now handles at scale. The general case needs new invariants, but the gap between dimension 4 and all dimensions is the kind that sustained autonomous research narrows quickly.

---

## Problem 12: Classification by Invariants: Smooth Four-Manifolds, Assembly Rigidity, and the UCT

*Tier B · Field: differential and geometric topology; operator algebras*

**Background.** Classifying closed manifolds up to isomorphism is largely complete in dimensions $n \le 3$ (via Thurston–Perelman geometrization) and for simply connected manifolds in dimensions $n \ge 5$ (via Smale's $h$-cobordism theorem, Kervaire–Milnor surgery, and Nabutovsky–Weinberger's proof that simply connected smooth manifolds of dimension $n \ge 5$ are algorithmically recognizable).

All three frontiers below ask the same question in different settings, **whether algebraic invariants completely determine the geometric object**, and two genuine frameworks connect them. Surgery theory links the first two: Wall's surgery exact sequence controls manifolds through $L$-groups, which Farrell–Jones computes, while smooth surgery breaks down in dimension $4$, where the Whitney trick fails. The isomorphism conjectures link the last two: Farrell–Jones and Baum–Connes both assemble $K$-theory from simple pieces, Baum–Connes implies Novikov, and in Meyer and Nest's reformulation (2006) it is a localization statement in Kasparov's $KK$-category of the same form as the UCT. A third thread, the index theory of the Dirac operator in $K$-theory, runs through the first, second and third frontiers alike. The spin hypothesis of the $11/8$ conjecture is what equips a $4$-manifold with a Dirac operator, whose index already yields Rokhlin's theorem; Furuta proved the $10/8$ theorem by combining a finite-dimensional approximation of the Seiberg–Witten equations with $\mathrm{Pin}(2)$-equivariant $K$-theory (2001), Lin extended the method with $\mathrm{Pin}(2)$-equivariant $KO$-theory (2015), and Hopkins, Lin, Shi and Xu sharpened the bound through $\mathrm{Pin}(2)$-equivariant stable homotopy theory (2018). Higher signatures are indices with values in the $K$-theory of group C\*-algebras, which is how Mishchenko and Kasparov attacked the Novikov conjecture, and Kasparov built $KK$-theory, whose computability from $K$-groups is exactly the UCT, as the home of such indices. The threads meet at positive scalar curvature: a spin manifold with positive scalar curvature has vanishing Dirac index, refined by Rosenberg (1983) to an obstruction in the $KO$-theory of the group C\*-algebra, while in dimension four Seiberg–Witten invariants supply further obstructions (Witten, 1994), including where no Dirac obstruction is available; accordingly the Gromov–Lawson–Rosenberg conjecture, itself false in general (Schick, 1998), is posed only from dimension five on. The smooth $4$-dimensional Poincaré conjecture marks where all of these invariants go blind, since gauge-theoretic and index-theoretic invariants vanish on homotopy $4$-spheres. Each frontier resists all known machinery:

1. **Simply connected smooth $4$-manifolds ($\pi_1 = 1$, $n = 4$):** Topologically, Freedman (1982) classified them completely by their intersection form $Q_M$. Smoothly, both **existence** and **uniqueness/classification** fail to match topology: Donaldson (1983) ruled out non-diagonalizable definite forms, leaving **Matsumoto's $11/8$ Conjecture** (1982; Furuta proved $10/8 + 2$ in 2001) as the last barrier to knowing which intersection forms admit a smooth structure; meanwhile, gauge invariants vanish on homotopy $4$-spheres, leaving the **smooth four-dimensional Poincaré conjecture** ($|\mathcal{S}_4| = 1$), the connected-sum monoid $\mathcal{S}_4$ of exotic $4$-spheres, and **algorithmic decidability of smooth $4$-manifold diffeomorphism** wide open.
2. **Aspherical rigidity, group rings, and higher signatures ($\pi_1$ infinite):** For closed aspherical manifolds, Davis, Hayden, Huang, Ruberman and Sunukjian (*Annals of Mathematics*, September 2026) disproved the *smooth* Borel conjecture in dimension $4$, and in October 2026 OpenAI's [`openai/math`](https://github.com/openai/math) Result 320 claimed a counterexample to the *topological* 4D Borel conjecture for a word-hyperbolic fundamental group (where 4D Freedman–Teichner topological surgery fails even though Bartels–Lück–Reich 2008 proved assembly for hyperbolic groups). Consequently, the surviving universal algebraic/homotopical frontier across all dimensions and discrete groups is the **Farrell–Jones Conjecture** on algebraic $K$- and $L$-theory assembly maps (surveyed by Wolfgang Lück, [`arXiv:2507.11337`](https://arxiv.org/abs/2507.11337)) paired with the **Novikov Conjecture** on homotopy invariance of higher Pontryagin/$L$-signatures.
3. **Operator $K$-theory of nuclear C\*-algebras:** The Elliott classification of simple separable nuclear C\*-algebras is complete except for the standing assumption that every such algebra satisfies the Rosenberg–Schochet Universal Coefficient Theorem (the **UCT problem**). The UCT holds for every nuclear C\*-algebra ever constructed, and for all nuclear algebras of amenable groupoids (Tu, 1999), but is unproved in general; Skandalis showed it fails for some exact, non-nuclear algebras. Two reformulations show what is at stake: the UCT is equivalent to every Kirchberg algebra admitting a Cartan subalgebra, that is, arising from a twisted étale groupoid (Barlak–Li, 2017, with Kirchberg and Spielberg), so it asks whether every such noncommutative space secretly comes from topological dynamics; and it implies that faithful traces on nuclear C\*-algebras are quasidiagonal, approximable by finite matrices (Tikuisis–White–Winter, 2017), a question open without it.

No single conjecture sits above these, because every natural way to merge them is already refuted or has no mechanism: Baum–Connes with arbitrary coefficients, which would carry Novikov and the UCT together, is false (Higson, Lafforgue and Skandalis, 2002); the UCT fails for some exact, non-nuclear algebras (Skandalis, 1988); the strong form of Baum–Connes, which contains the UCT for the trivial group, fails for infinite groups with Kazhdan's property (T); and the $4$-dimensional questions are attacked with gauge theory and equivariant stable homotopy theory, which share no known mechanism with $K$-theoretic assembly. A statement provably implying every part would therefore reduce to their conjunction, so the problem poses them side by side.

**Statement.** Prove or disprove each of the four parts:

**(a) Existence of smooth spin $4$-manifolds (Matsumoto's $11/8$ Conjecture).** Every smooth, closed, connected, simply connected spin $4$-manifold $M$ satisfies

$$b_2(M) \ge \frac{11}{8}\,|\sigma(M)|,$$

where $b_2(M) = \operatorname{rank} H_2(M; \mathbb{Z})$ and $\sigma(M)$ is the signature of the intersection form on $H_2(M; \mathbb{Z})$.

**(b) Smooth $4$-spheres and algorithmic diffeomorphism of simply connected $4$-manifolds.**
1. *(Smooth $4$-dimensional Poincaré conjecture)* Every smooth, closed, connected $4$-manifold homotopy equivalent to $S^4$ is diffeomorphic to $S^4$ (equivalently, the connected-sum monoid $\mathcal{S}_4$ of oriented smooth homotopy $4$-spheres is trivial); **and**
2. *(Algorithmic smooth classification)* There exists a halting Turing machine which, given two finite simplicial complexes $K_1, K_2$ certified to be **closed, connected combinatorial piecewise-linear $4$-manifolds** (every vertex link PL-homeomorphic to $\partial\Delta^4$), equipped with **explicit coherent orientations of their $4$-simplices** and finite null-homotopy certificates of $\pi_1(K_i) = 1$, halts and decides whether $K_1$ and $K_2$ admit an **orientation-preserving PL-homeomorphism** (which by Cairns–Whitehead and Cerf's theorem $\Gamma_4 = 0$ corresponds bijectively on isomorphism classes to oriented smooth diffeomorphism of smooth closed connected $4$-manifolds).

*(Specifying coherent orientations in the input is essential: unoriented triangulations cannot decide oriented diffeomorphism on chiral manifolds such as $\mathbb{CP}^2$. Because Pachner bistellar moves recursively enumerate all PL-homeomorphic oriented pairs, decidability in (b.2) holds **if and only if** there exists a complete computable smooth invariant separating all oriented simply connected closed smooth $4$-manifolds—including all elements of $\mathcal{S}_4$ if (b.1) is false, as well as all exotic $K3$ and elliptic surfaces!)*

**(c) Group-ring assembly and higher signatures (Novikov and Farrell–Jones Conjectures).**
1. *(Novikov Conjecture)* For every finitely presented group $\pi$, every pair of closed, oriented smooth manifolds $X, X'$ with continuous maps $u: X \to B\pi$ and $u': X' \to B\pi$, every orientation-preserving homotopy equivalence $h: X' \to X$ satisfying $u' \simeq u \circ h$, and every cohomology class $\alpha \in H^*(B\pi; \mathbb{Q})$, their higher signatures coincide: $\langle \mathcal{L}(X') \smile (u')^*(\alpha), [X'] \rangle = \langle \mathcal{L}(X) \smile u^*(\alpha), [X] \rangle \in \mathbb{Q}$; **and**
2. *(Farrell–Jones Conjecture)* For every discrete group $G$ and every integer $n \in \mathbb{Z}$, both the algebraic $K$-theoretic assembly map and the quadratic $L$-theoretic assembly map from the equivariant homology of the classifying space $\mathcal{E}_{\mathcal{VCyc}}(G)$ for the family of virtually cyclic subgroups,

$$H_n^G\big(\mathcal{E}_{\mathcal{VCyc}}(G); \mathbf{K}_{\mathbb{Z}}\big) \xrightarrow{\ \sim\ } K_n(\mathbb{Z}[G]), \qquad H_n^G\big(\mathcal{E}_{\mathcal{VCyc}}(G); \mathbf{L}_{\mathbb{Z}}^{\langle -\infty \rangle}\big) \xrightarrow{\ \sim\ } L_n^{\langle -\infty \rangle}(\mathbb{Z}[G]),$$

are isomorphisms.

*(In (c), Farrell–Jones unconditionally implies Novikov—as well as topological Borel rigidity in all dimensions $n \ge 5$, Whitehead group vanishing $\mathrm{Wh}(G) = 0$ for torsion-free $G$, and Kaplansky's idempotent conjecture for $\mathbb{Q}[G]$—whereas disproving integral Farrell–Jones via torsion obstructions still leaves rational Novikov open.)*

**(d) Matrix approximation and the Universal Coefficient Theorem for nuclear C\*-algebras.**
1. *(Quasidiagonality of faithful traces)* For every separable nuclear C\*-algebra $A$ and every faithful tracial state $\tau$ on $A$, $\tau$ is quasidiagonal: there exist integers $k_n \ge 1$ and completely positive contractive maps $\varphi_n: A \to M_{k_n}(\mathbb{C})$ such that $\|\varphi_n(ab) - \varphi_n(a)\varphi_n(b)\| \to 0$ and $\operatorname{tr}_{k_n}(\varphi_n(a)) \to \tau(a)$ as $n \to \infty$ for all $a, b \in A$, where $\|\cdot\|$ is the operator norm and $\operatorname{tr}_{k}$ the normalized trace on $M_k(\mathbb{C})$; **and**
2. *(Universal Coefficient Theorem)* Every separable nuclear C\*-algebra $A$ satisfies the Rosenberg–Schochet Universal Coefficient Theorem: for every separable C\*-algebra $B$ and each $i \in \mathbb{Z}/2$, the natural map

$$\gamma_i: KK_i(A, B) \to \operatorname{Hom}\big(K_0(A), K_i(B)\big) \oplus \operatorname{Hom}\big(K_1(A), K_{i+1}(B)\big)$$

induced by the Kasparov product with topological $K$-theory is surjective, and the natural map

$$\kappa_i: \ker \gamma_i \to \operatorname{Ext}^1_{\mathbb{Z}}\big(K_0(A), K_{i+1}(B)\big) \oplus \operatorname{Ext}^1_{\mathbb{Z}}\big(K_1(A), K_i(B)\big)$$

is an isomorphism (Rosenberg–Schochet, 1987; Blackadar, *K-Theory for Operator Algebras*, Ch. 23). Equivalently, $A$ is $KK$-equivalent to a separable commutative C\*-algebra $C_0(X)$, with $X$ locally compact, Hausdorff and second countable.

*(In (d), positively **(d.2) $\Rightarrow$ (d.1)** by Tikuisis–White–Winter (2017), while a disproof of (d.2) by an explicit non-UCT algebra leaves (d.1) open. Equivalently to (d.2), every Kirchberg algebra admits a Cartan subalgebra (Barlak–Li, 2017; Kirchberg; Spielberg). Part (d) is logically independent of (a)–(c): it concerns Kasparov's operator $KK$-theory of nuclear C\*-algebras rather than smooth $4$-manifolds or the algebraic $K$- and $L$-theory of group rings, and no implication in either direction is known. Defining $\kappa_i$ on $\ker\gamma_i$, rather than as a map out of $\mathrm{Ext}^1$, keeps the statement non-circular, since a canonical map $\mathrm{Ext}^1 \to KK$ exists only once the UCT holds; stating each degree $i \in \mathbb{Z}/2$ separately removes any ambiguity about gradings; and requiring the commutative model to be separable keeps it inside the domain where the Kasparov product is defined. The analytic Baum–Connes assembly map, which links operator $K$-theory to the Novikov Conjecture and, through Tu's work on amenable groupoids, yields the UCT for large classes of algebras, is deliberately not added as a bridging rung: Baum–Connes with coefficients is known to fail, and the version without coefficients would add a further open conjecture without creating an implication to (d). Bundling (d.2) with (d.1) and with (a)–(c) keeps a single explicit construction from resolving the problem.)*

**Significance.**

- **Locating exactly where algebraic invariants determine the object.** Each part asks whether computable algebraic invariants pin down a geometric or analytic object, at the places where that question is still open: intersection forms and smoothability in (a), smooth structures and diffeomorphism types in (b), higher signatures and group-ring $K$- and $L$-theory in (c), and the $K$-theory of nuclear C\*-algebras in (d). Positive answers would complete the classification-by-invariants programme in each setting; a disproof of any part would mark precisely where invariants go blind.
- **Subsuming smooth $S^4$ inside a complete $4$-manifold theory.** Unlike Smooth 4D Poincaré alone—which could fall overnight to a single lucky knot/handlebody counterexample without explaining $4$-manifolds—Part (b) demands *both* resolving $|\mathcal{S}_4| = 1$ (which if true also implies the 4D smooth Schoenflies conjecture via $\Gamma_4 = 0$) *and* producing a **complete computable smooth invariant** across $\mathcal{S}_4$ and all simply connected $4$-manifolds (or else proving the landmark theorem that simply connected smooth $4$-manifold diffeomorphism is Turing-undecidable!).
- **Completing existence and higher-dimensional rigidity.** Part (a) finishes the classification of which intersection forms are smoothable in dimension $4$; Part (c) settles the universal $K$-/$L$-theory assembly conjecture across all discrete groups (immune to 4D topological surgery failures) and rational homotopy invariance of characteristic numbers; Part (d) removes the last standing hypothesis from the Elliott classification of simple separable nuclear C\*-algebras, completing a decades-long programme, shows that every nuclear noncommutative space has a dynamical model, and settles the trace case of the Blackadar–Kirchberg quasidiagonality problem.
- **Pairwise independence.** Part (a) concerns spin manifolds with $\sigma \neq 0$ and says nothing about $S^4$ or distinguishing exotic structures sharing the same $(b_2, \sigma)$ in (b); Parts (a) and (b) assume $\pi_1 = 1$, whereas Part (c) governs infinite $\pi_1$ and Part (d) governs operator $K$-theory, where no manifold appears at all.

**Expected answer:** (a, c.1, d.1, d.2) probably true; (b) genuinely unknown; (c.2) open for general exotic finitely presented groups (such as Gromov monsters).

**AI outlook (revised 14 December 2026):** 2028–2035; (b.1) claimed false on 4 December 2026; (b.2) 2030–2040. OpenAI claimed exotic four-spheres through Khovanov homology and nonabelian monopoles, and on 7 December topologists posted a second, independent Lean disproof produced by Alpöge with Claude; both Lean proofs pass independent checks, and expert checking is pending. If the claim holds, (b.2) gets harder, because an algorithm must then separate exotic spheres from the standard one, or be proved impossible. Novikov will likely precede full Farrell–Jones, which may fail for exotic groups. The UCT (d.2) has been reduced to crossed products by finite cyclic groups, a concrete target for AI-scale structural search, and the 11/8 bound is a natural target for equivariant stable homotopy computation.

---

## Problem 13: Cosmic Censorship for the Vacuum Einstein Equations

*Tier B · Field: gravitational physics and geometric partial differential equations*

**Background.** General relativity predicts breakdown of classical geometry inside gravitational collapse (Penrose, 1965; Hawking, 1966). To preserve physical predictability outside quantum-Planck regimes, Roger Penrose (1969, 1979) conjectured **Weak Cosmic Censorship** (singularities of generic collapse are hidden behind event horizons) and **Strong Cosmic Censorship** (generic spacetimes cannot be deterministically extended across Cauchy horizons).

Nongeneric counterexamples exist even in pure vacuum: Rodnianski and Shlapentokh-Rothman (2023) constructed naked singularities for $(3+1)$ vacuum Einstein equations from fine-tuned imploding gravitational waves. Meanwhile, Dafermos and Luk (2017) disproved the naive $C^0$ formulation of Strong Cosmic Censorship for vacuum Kerr interiors, showing the metric remains continuous across the Cauchy horizon while leaving Christodoulou's physical formulation—blowup of locally square-integrable Christoffel symbols ($\Gamma \in L^2_{\mathrm{loc}}$), halting weak solutions of Einstein's equations—wide open.

**Statement.** Fix $\delta = 1/4$, and let $\mathcal{M}_{\mathrm{vac}}$ be the space of smooth, asymptotically flat $(3+1)$-dimensional vacuum initial data $(\Sigma, g, k)$ on $\Sigma = \mathbb{R}^3$ satisfying the Einstein vacuum constraint equations

$$R_g - |k|_g^2 + (\operatorname{tr}_g k)^2 = 0, \qquad \operatorname{div}_g k - d(\operatorname{tr}_g k) = 0,$$

and the asymptotic falloff conditions

$$\lim_{|x| \to \infty} \Big[(1+|x|)^{\frac{1}{2}+\delta+|\alpha|}\big|\partial^\alpha(g_{ij}(x)-\delta_{ij})\big| + (1+|x|)^{\frac{3}{2}+\delta+|\alpha|}\big|\partial^\alpha k_{ij}(x)\big|\Big] = 0 \qquad (\forall \alpha \in \mathbb{N}_0^3),$$

equipped with the weighted $C^\infty$ Fréchet topology defined by these supremum seminorms (permitting arbitrary ADM mass and linear momentum). For each $(\Sigma, g, k) \in \mathcal{M}_{\mathrm{vac}}$, let $(M, \mathbf{g})$ be its unique smooth maximal globally hyperbolic development solving $\operatorname{Ric}(\mathbf{g}) = 0$ (Choquet-Bruhat and Geroch, 1969), time-oriented so the future unit timelike normal $T$ to $\Sigma$ satisfies $k_{ij} = \tfrac{1}{2}(\mathcal{L}_T\mathbf{g})_{ij}$. Prove or disprove each part:

**(a) Weak Cosmic Censorship (Christodoulou–Dafermos intrinsic completeness of $\mathcal{I}^+$).** There exists an open dense subset $\mathcal{U}_W \subset \mathcal{M}_{\mathrm{vac}}$ such that for every initial data set in $\mathcal{U}_W$, $(M, \mathbf{g})$ possesses a complete future null infinity $\mathcal{I}^+$ in Christodoulou's intrinsic sense of **infinite Bondi retarded time**: there exists a future-directed timelike curve $\gamma: [0, \infty) \to M$ parametrized by proper time (hence of infinite future proper length $\int_0^\infty \sqrt{-\mathbf{g}(\dot{\gamma}, \dot{\gamma})}\,d\tau = +\infty$) escaping to the asymptotically flat exterior such that, from every point $\gamma(\tau)$ ($\tau \ge 0$), all future-directed outgoing null geodesics directed into the asymptotic end are future-complete (extend to infinite affine parameter in $M$), and the Bondi-normalized retarded time along the resulting future null infinity $\mathcal{I}^+$ is unbounded above ($u \to +\infty$).

**(b) Strong Cosmic Censorship (Christodoulou $H^1_{\mathrm{loc}}$ formulation).** There exists an open dense subset $\mathcal{U}_S \subset \mathcal{M}_{\mathrm{vac}}$ such that for every initial data set in $\mathcal{U}_S$, $(M, \mathbf{g})$ admits no future extension $(\widetilde{M}, \widetilde{\mathbf{g}}, \iota)$ consisting of a connected **smooth ($C^\infty$)** $4$-manifold $\widetilde{M}$, a Lorentzian metric $\widetilde{\mathbf{g}} \in C^0_{\mathrm{loc}}(\widetilde{M}) \cap H^1_{\mathrm{loc}}(\widetilde{M})$ (with respect to the smooth atlas of $\widetilde{M}$, equivalently $\widetilde{\Gamma} \in L^2_{\mathrm{loc}}$ in the smooth charts of $\widetilde{M}$), and a **$C^1$ isometric open embedding** $\iota: (M, \mathbf{g}) \hookrightarrow (\widetilde{M}, \widetilde{\mathbf{g}})$ under which some future-inextendible causal curve in $M$ acquires a future endpoint in $\widetilde{M}$.

*(Defining $\mathcal{I}^+$ intrinsically avoids Penrose's $C^3$ conformal compactification, which fails generically due to logarithmic peeling failures; and evaluating $\widetilde{\mathbf{g}} \in H^1_{\mathrm{loc}}$ on $\widetilde{M}$'s smooth atlas while allowing $\iota$ to be $C^1$ blocks the trivial $C^1$ coordinate-transition exploit while preserving Dafermos–Luk's regularity class.)*

**Significance.**

- **Determinism of classical spacetime.** Part (a) ensures distant observers never witness naked breakdown of general relativity; Part (b) ensures generic black-hole interiors destroy Cauchy horizons via singular tidal forces ("mass inflation") rather than branching into non-unique continuations. A disproof of (a) would mean macroscopic gravitational collapse can expose Planck-scale physics directly to distant telescopes.
- **Large-data geometric hyperbolic PDEs.** Moving beyond small-data stability of Minkowski and Kerr spacetimes requires mastering arbitrary **large-data** $(3+1)$ Lorentzian PDE dynamics with zero symmetry.

**Expected answer:** both parts were widely expected to be true in the stated topology. Both are claimed false as of 31 December 2026.

**AI outlook (revised 2 January 2027):** (a) and (b) claimed false on 31 December 2026; acceptance 2027–2029. OpenAI claims a nonempty open set of smooth, asymptotically flat vacuum data on which both parts fail ([Paper I](https://github.com/openai/math/tree/main/preprints/Vacuum-gravitational-collapse-I-Failure-of-weak-and-strong-cosmic-censorship-in-vacuum-December-30-2026)). For these data no black hole forms, $\mathcal{I}^+$ ends at a finite Bondi time in every direction, and the spacetime extends smoothly past its Cauchy horizon in infinitely many inequivalent ways. The set is open in a coarser topology than that of $\mathcal{M}_{\mathrm{vac}}$ and contains data that are exactly Schwarzschild near infinity, so it meets $\mathcal{M}_{\mathrm{vac}}$ in a nonempty open set, which no dense $\mathcal{U}_W$ or $\mathcal{U}_S$ can avoid. Both failures are stated in one Lean theorem ([scope](https://github.com/openai/math/blob/main/lean/docs/390.md)), which has not been checked at MIT, and no expert verdict has appeared. Earlier versions of this outlook assumed that an engineered example would be too fine-tuned to matter here; the new claim is that the example survives small changes of the data.

---

## Problem 14: Three-Dimensional Fluid Dynamics and Turbulence: Generic Navier–Stokes Regularity, Anomalous Dissipation, and Intermittency

*Tier B · Field: partial differential equations, probability, and fluid dynamics*

**Background.** In 2026, two claimed Lean 4 proofs of finite-time blowup for the three-dimensional incompressible Navier–Stokes equations—OpenAI's forced blowup (September 2026; semantic specification audit ongoing by Bastounis, Circelli and Hansen, `arXiv:2610.08144`) and Buckmaster–Alpöge's unforced blowup (November 2026; numerical interval-arithmetic certificates still under audit)—mirrored Rodnianski and Shlapentokh-Rothman's fine-tuned naked singularities in vacuum general relativity (Problem 13): even if special unstable initial data blow up, whether **generic** smooth three-dimensional flows remain globally regular (analogous to Cosmic Censorship) was untouched until 31 December 2026, when OpenAI claimed blowup on an open set of initial velocities (see the outlook below).

Beyond individual trajectories lies the deeper mathematical chasm of **fully developed 3D hydrodynamic turbulence**. Experimental and numerical flows obey Kolmogorov's 1941 **Zeroth Law** (anomalous kinetic energy dissipation as viscosity $\nu \to 0^+$) and exact **$4/5$ Law** (proved conditionally on sub-Stokes kinetic energy scaling $o(\nu^{-1})$ by Bedrossian, Coti Zelati, Punshon-Smith and Weber, 2019), while exhibiting **multifractal intermittency**: the inertial-range second-order structure function scales as $S_2(\ell) \sim \ell^{\zeta_2}$ with $\zeta_2 > 2/3$, deviating strictly from Kolmogorov's monofractal $p/3$ law while remaining strictly below the $\zeta_2 = 1$ vortex-sheet/Burgers-shock exponent—even allowing for possible slow large-scale energy condensate growth on wall-free $\mathbb{T}^3$ ([Iyer, Drivas, Eyink and Sreenivasan, 2025](https://arxiv.org/abs/2504.13298)). At the same time, convex-integration constructions for stochastic 3D Navier–Stokes (Hofmanová, Zhu and Zhu, 2023–24) produce spurious non-unique invariant laws unless one selects genuine viscous-Galerkin limits: **Romito (2004)** proved that every finite-dimensional Fourier Galerkin truncation driven by low-mode noise possesses a **unique** invariant Borel probability measure $\mu_{\nu, N}$.

**Statement.** Prove or disprove each of the three parts:

**(a) Generic Unforced 3D Navier–Stokes Global Regularity.** Let $\mathcal{S}_{\mathrm{div}}(\mathbb{R}^3)$ be the closed Fréchet subspace of smooth, divergence-free Schwartz vector fields $u_0 \in \mathcal{S}(\mathbb{R}^3; \mathbb{R}^3)$ ($\nabla \cdot u_0 = 0$). There exists an open dense subset $\mathcal{U}_{\mathrm{NS}} \subset \mathcal{S}_{\mathrm{div}}(\mathbb{R}^3)$ such that for every $u_0 \in \mathcal{U}_{\mathrm{NS}}$, the unforced incompressible Navier–Stokes Cauchy problem

$$\partial_t u + (u \cdot \nabla)u + \nabla p = \Delta u, \qquad \nabla \cdot u = 0, \qquad u(\cdot, 0) = u_0$$

admits a global smooth solution $u \in C^\infty(\mathbb{R}^3 \times [0, \infty); \mathbb{R}^3)$ satisfying $u(\cdot, t) \in \bigcap_{s \ge 0} H^s(\mathbb{R}^3)$ for every $t \ge 0$.

**Setup for (b) and (c).** On $\mathbb{T}^3 = (\mathbb{R}/2\pi\mathbb{Z})^3$ with spatial average $\langle f \rangle_{\mathbb{T}^3} = (2\pi)^{-3}\int_{\mathbb{T}^3} f(x)\,dx$, let $\mathcal{K}_0 = \{k \in \mathbb{Z}^3 : 1 \le |k|^2 \le 4\}$ ($|\mathcal{K}_0| = 32$), and define the spatially smooth, mean-zero, divergence-free Wiener process

$$W_t(x) = \frac{1}{4\sqrt{2}} \sum_{k \in \mathcal{K}_0} \Big(I_3 - \frac{k \otimes k}{|k|^2}\Big)\Big(\cos(k \cdot x)\,B_t^{(k, 1)} + \sin(k \cdot x)\,B_t^{(k, 2)}\Big),$$

where $\{B_t^{(k, 1)}, B_t^{(k, 2)}\}_{k \in \mathcal{K}_0}$ are independent standard $\mathbb{R}^3$-valued Brownian motions (fixing unit mean energy injection rate per unit volume $\varepsilon_0 = \tfrac{1}{2}\mathbf{E}[\langle |W_1|^2\rangle_{\mathbb{T}^3}] = 1$). For each viscosity $\nu > 0$ and integer cutoff $N \ge 2$, let $P_N$ be the $L^2$-orthogonal projector onto $H_N = \{u(x) = \sum_{1 \le |k| \le N} \hat{u}_k e^{ik\cdot x} : \hat{u}_{-k} = \overline{\hat{u}_k},\; k\cdot\hat{u}_k = 0\}$, let $\mu_{\nu, N}$ be the unique invariant Borel probability measure on $H_N$ (Romito, 2004) of the finite-dimensional SDE

$$du_{\nu, N} + \big[P_N\big((u_{\nu, N}\cdot\nabla)u_{\nu, N}\big) - \nu\Delta u_{\nu, N}\big]\,dt = dW_t,$$

and let $\mathcal{M}_{\mathrm{Gal}}(\nu)$ be the (non-empty) set of weak-$^*$ cluster points of $\{\mu_{\nu, N}\}_{N \ge 2}$ as $N \to \infty$ on the $L^2$-closure $L^2_{\mathrm{div}}(\mathbb{T}^3) = \overline{\bigcup_{N \ge 2} H_N}$. For $\mu_\nu \in \mathcal{M}_{\mathrm{Gal}}(\nu)$ and $\ell > 0$, define the spherically averaged longitudinal third-order and absolute second-order structure functions (with $\sigma$ the area measure on unit $S^2$, $\int_{S^2} d\sigma = 4\pi$, and spatial shifts taken modulo $2\pi\mathbb{Z}^3$):

$$S_3^{\parallel}(\ell; \mu_\nu) := \mathbf{E}_{u \sim \mu_\nu}\!\left[\frac{1}{4\pi}\int_{S^2} \big\langle ((u(\cdot + \ell\hat{n}) - u(\cdot))\cdot\hat{n})^3 \big\rangle_{\mathbb{T}^3}\,d\sigma(\hat{n})\right],$$

$$S_2(\ell; \mu_\nu) := \mathbf{E}_{u \sim \mu_\nu}\!\left[\frac{1}{4\pi}\int_{S^2} \big\langle |u(\cdot + \ell\hat{n}) - u(\cdot)|^2 \big\rangle_{\mathbb{T}^3}\,d\sigma(\hat{n})\right].$$

**(b) Weak Zeroth Law and Kolmogorov's Exact $4/5$ Law.** As $\nu \to 0^+$,

$$\lim_{\nu \to 0^+} \sup_{\mu_\nu \in \mathcal{M}_{\mathrm{Gal}}(\nu)} \nu\,\mathbf{E}_{u \sim \mu_\nu}\!\big[\langle |u|^2 \rangle_{\mathbb{T}^3}\big] = 0$$

(equivalently, kinetic energy grows strictly slower than laminar Stokes $O(\nu^{-1})$ scaling, which implies Kolmogorov's $4/5$ law over an expanding inertial range $[\ell_0(\nu), \ell_I(\nu)]$).

**(c) Inertial-Range Multifractal Intermittency ($\frac{2}{3} < \zeta_2 < 1$).** There exist constants $\frac{2}{3} < \zeta_2^- \le \zeta_2^+ < 1$ and scale functions $0 < \ell_0(\nu) < \ell_I(\nu)$ ($\nu > 0$) with $\lim_{\nu \to 0^+} \ell_I(\nu) = 0$ and $\lim_{\nu \to 0^+} \frac{\ell_I(\nu)}{\ell_0(\nu)} = +\infty$ such that

$$\lim_{\nu \to 0^+} \sup_{\mu_\nu \in \mathcal{M}_{\mathrm{Gal}}(\nu)} \sup_{\ell \in [\ell_0(\nu),\, \ell_I(\nu)]} \left|\frac{S_3^{\parallel}(\ell; \mu_\nu)}{\ell} + \frac{4}{5}\right| = 0,$$

and across widely separated inertial scales ($\Lambda \to +\infty$),

$$\zeta_2^- \le \liminf_{\Lambda \to +\infty} \liminf_{\nu \to 0^+} \inf_{\mu_\nu \in \mathcal{M}_{\mathrm{Gal}}(\nu)} \inf_{\substack{\ell_0(\nu) \le \ell < \ell' \le \ell_I(\nu) \\ \ell'/\ell \ge \Lambda}} \frac{\log\big(S_2(\ell'; \mu_\nu) / S_2(\ell; \mu_\nu)\big)}{\log(\ell' / \ell)} \le \limsup_{\Lambda \to +\infty} \limsup_{\nu \to 0^+} \sup_{\mu_\nu \in \mathcal{M}_{\mathrm{Gal}}(\nu)} \sup_{\substack{\ell_0(\nu) \le \ell < \ell' \le \ell_I(\nu) \\ \ell'/\ell \ge \Lambda}} \frac{\log\big(S_2(\ell'; \mu_\nu) / S_2(\ell; \mu_\nu)\big)}{\log(\ell' / \ell)} \le \zeta_2^+.$$

*(Fixing $W_t$ and restricting to Galerkin cluster measures $\mathcal{M}_{\mathrm{Gal}}(\nu)$ eliminates convex-integration wild solutions and 1D Burgers-shock engineering; $S_2(\ell; \mu_\nu) \in (0, \infty)$ is finite in $L^2$ for every $\ell > 0$ without assuming $p > 2$ moment regularity; taking scale ratios over $\ell_I(\nu) \to 0^+$ cancels any slow large-scale $\log(1/\nu)$ energy growth on wall-free $\mathbb{T}^3$; $\zeta_2^- > 2/3$ rules out monofractal K41 scaling while $\zeta_2^+ < 1$ rules out laminar/viscous ($\zeta_2 = 2$) and isolated vortex-sheet ($\zeta_2 = 1$) scaling; and positively **(c) $\Rightarrow$ (b)** via Kolmogorov's $4/5$ relation, while requiring both ensures that a disproof of intermittency (c) leaves the $4/5$-law barrier (b) live.)*

**Significance.**

- **Generic predictability vs. open blowup.** Part (a) settles for incompressible 3D fluids what Problem 13 settles for vacuum spacetime: whether finite-time singularities (if real) are codimension-$\ge 1$ instabilities invisible to generic initial conditions, or open-set instabilities that destroy classical fluid predictability.
- **First-principles theory of turbulence and intermittency.** Parts (b) and (c) derive Kolmogorov's universal $4/5$ cascade law and genuine non-Gaussian multifractal intermittency directly from the 3D Navier–Stokes dynamics, bridging non-equilibrium PDE analysis and statistical field theory outside the equilibrium CFT regime of Problem 18.

**Expected answer:** (a) open, claimed false as of 31 December 2026; (b, c) true.

**AI outlook (revised 2 January 2027):** (a) claimed false on 31 December 2026; (b, c) 2028–2035. OpenAI claims that at every positive viscosity some smooth, compactly supported, divergence-free field has an open $H^3$ ball of initial velocities around it that all blow up in finite time ([Paper IV](https://github.com/openai/math/tree/main/preprints/Robust-blowup-in-unforced-3D-Navier-Stokes-IV-Stability-of-a-self-sustaining-cascade-December-28-2026)). That ball meets $\mathcal{S}_{\mathrm{div}}(\mathbb{R}^3)$ in a nonempty open set, so the globally regular data cannot be dense. The theorem has a matching Lean statement ([scope](https://github.com/openai/math/blob/main/lean/docs/388.md)) that has not been independently checked. Parts (b) and (c) concern the statistics of randomly forced flow and are not touched by this. The $4/5$ law (b) is the likeliest next part.

---

## Problem 15: Condensed Matter: Crystallization, Bose–Einstein Condensation, and Superconductivity

*Tier B · Field: mathematical physics (classical and quantum statistical mechanics)*

**Background.** Ordinary matter at low temperature is either a periodic crystal or, for light bosonic atoms such as helium-4, a superfluid. Both are phases with **long-range order that breaks a continuous symmetry in the continuum**: crystals break the translation group $\mathbb{R}^3$ down to a lattice, and Bose–Einstein condensates break the global $\mathrm{U}(1)$ phase symmetry through off-diagonal long-range order. Neither phase has ever been derived from a microscopic Hamiltonian in three-dimensional continuum space:

- **Crystallization (classical, positional order).** The crystallization conjecture (surveyed by Blanc and Lewin, 2015) asks why identical particles with an isotropic pair interaction arrange themselves periodically. One-dimensional results are classical; in two dimensions, zero-temperature crystallization is known for special short-range potentials (Theil, 2006), and in November 2026 Muratov and Simon gave a computer-assisted proof that triangular lattices minimize the planar Coulomb (Wigner) energy among competitors in compatible periodic boxes. In three dimensions only special models are settled (for example face-centred cubic crystallization for tailored three-body interactions, Flatley and Theil, 2015), the Kepler packing theorem (Hales, 2005; formalized 2017) leaves uncountably many non-periodic densest packings, and local optimality results (such as Aydin and Iacobelli's October 2026 BCC result for quantization) assume configurations near a lattice. At positive temperature, Mermin (1968) showed that two-dimensional systems cannot have true positional order, and no continuum Gibbs state with positional long-range order has been constructed for any standard pair potential in any dimension.
- **Bose–Einstein condensation (quantum, off-diagonal order).** Lieb (1998) formulated the problem of proving condensation for an interacting Bose gas in the thermodynamic limit. Long-range order is known for hard-core bosons on a lattice at half filling through reflection positivity (Dyson, Lieb and Simon, 1978), and complete condensation is proved in scaling limits where the interaction range shrinks with the particle number (Lieb and Seiringer, 2002; Boccato, Brennecke, Cenatiempo and Schlein, 2019–20; Deuchert, Seiringer and Yngvason at positive temperature, 2019). The dilute ground-state energy is known to second (Lee–Huang–Yang) order (Yau and Yin, 2009; Fournais and Solovej, 2020–22). But at fixed positive density in the thermodynamic limit, condensation remains unproved at every temperature, including zero.
- **Superconductivity from repulsion (quantum, lattice fermions).** The cuprate high-temperature superconductors (1986) pair electrons that repel one another, with a sign-changing $d$-wave pair wavefunction. The two-dimensional Hubbard model is the standard minimal model, yet whether it superconducts at all is unsettled: large-scale numerics disagree on its ground state, and rigorous results so far only exclude pairing order at positive temperature in two dimensions (Su and Suzuki, 1998, for $d$-wave pairing). No superconducting order has been proved for the standard repulsive Hubbard model at any parameters.

All three parts are blocked by the same structural fact: every tool that produces long-range order in statistical mechanics (Peierls arguments, Pirogov–Sinai theory, infrared bounds from reflection positivity) relies on a lattice or on positivity that the continuum interacting system does not provide; part (c) has a lattice but loses the reflection positivity and sign-free structure that lattice methods need once repulsive fermions are doped away from half filling.

**Statement.** Prove or disprove each part.

**(a) Three-dimensional crystallization at positive temperature.** Let $V(r) = 4(r^{-12} - r^{-6})$ be the Lennard–Jones potential on $(0, \infty)$, with $V(0) = +\infty$. Let $\Omega$ be the set of locally finite subsets $\omega \subset \mathbb{R}^3$, with the $\sigma$-algebra generated by the counting maps $\omega \mapsto |\omega \cap B|$ for bounded Borel $B$, and let $\Omega_{\mathrm{temp}} \subset \Omega$ be Ruelle's tempered configurations: those $\omega$ for which there is $C(\omega) < \infty$ with $\sum_{k \in \mathbb{Z}^3 \cap [-\ell, \ell]^3} |\omega \cap (k + [0,1)^3)|^2 \le C(\omega)(1 + \ell)^3$ for all $\ell > 0$. For a bounded Borel set $\Lambda \subset \mathbb{R}^3$, a finite set $\eta \subset \Lambda$ and $\xi \in \Omega_{\mathrm{temp}}$, set

$$H_\Lambda(\eta \mid \xi) = \sum_{\{x, y\} \subset \eta} V(|x - y|) + \sum_{x \in \eta,\ y \in \xi \setminus \Lambda} V(|x - y|) \in (-\infty, +\infty],$$

where the second sum converges absolutely. For $\beta > 0$ and activity $z > 0$, a **Gibbs measure** is a probability measure $\mu$ on $\Omega$ with $\mu(\Omega_{\mathrm{temp}}) = 1$ such that for every bounded Borel $\Lambda$ and every bounded measurable $F: \Omega \to \mathbb{R}$,

$$\int F \, d\mu = \int \mu(d\xi)\, \frac{1}{Z_\Lambda(\xi)} \int \pi_\Lambda(d\eta)\, z^{|\eta|} e^{-\beta H_\Lambda(\eta \mid \xi)} F\big(\eta \cup (\xi \setminus \Lambda)\big),$$

where $\pi_\Lambda$ is the unit-intensity Poisson point process on $\Lambda$, $e^{-\infty} = 0$, and $Z_\Lambda(\xi)$ is the normalizing constant. Write $\mathrm{Stab}(\mu) = \{t \in \mathbb{R}^3 : \mu \circ \tau_t^{-1} = \mu\}$ for its translation stabilizer, where $\tau_t \omega = \omega + t$. Then there exists $\beta_0 < \infty$ such that for every $\beta > \beta_0$ there exist $z > 0$ and a Gibbs measure $\mu$ for $(V, \beta, z)$ whose stabilizer $\mathrm{Stab}(\mu)$ is a **lattice**: a discrete subgroup of $\mathbb{R}^3$ generated by three linearly independent vectors.

**(b) Bose–Einstein condensation of the dilute interacting Bose gas.** Let $v: [0, \infty) \to [0, \infty)$ be any bounded measurable function that is not almost everywhere zero and vanishes on $[R_v, \infty)$ for some $R_v < \infty$. For $L > 2R_v$, let $\Lambda_L = (\mathbb{R}/L\mathbb{Z})^3$ with torus distance $d_L$, and for $N \ge 1$ let

$$H_{N, L} = \sum_{i=1}^N (-\Delta_{x_i}) + \sum_{1 \le i < j \le N} v\big(d_L(x_i, x_j)\big)$$

act on the symmetric subspace $L^2_{\mathrm{sym}}(\Lambda_L^N)$, self-adjoint on the domain of the periodic Laplacian. For $\beta \in (0, \infty)$ let $\omega_{\beta}(A) = \operatorname{Tr}(A e^{-\beta H_{N,L}}) / \operatorname{Tr}(e^{-\beta H_{N,L}})$, and let $\omega_\infty$ be the normalized trace on the lowest eigenspace of $H_{N,L}$. With $\varphi_0 \equiv L^{-3/2}$ the zero-momentum mode and $P_0^{(i)}$ the projection onto $\varphi_0$ acting on the $i$-th particle, define the condensate occupation $n_0(\beta, N, L) = \omega_\beta\big(\sum_{i=1}^N P_0^{(i)}\big)$. Then there exists $\rho_0 > 0$ (depending on $v$) such that for every density $\rho \in (0, \rho_0)$ there exists $\beta_0(\rho) < \infty$ with

$$\liminf_{L \to \infty} \frac{n_0\big(\beta, \lfloor \rho L^3 \rfloor, L\big)}{\lfloor \rho L^3 \rfloor} > 0 \qquad \text{for every } \beta \in (\beta_0(\rho), \infty].$$

**(c) $d$-wave superconductivity from pure repulsion (two-dimensional Hubbard model).** For an integer $L \ge 3$ let $\Lambda_L = (\mathbb{Z}/L\mathbb{Z})^2$ with unit vectors $e_1, e_2$, and let $c_{x\sigma}, c^\dagger_{x\sigma}$ ($x \in \Lambda_L$, $\sigma \in \{\uparrow, \downarrow\}$) be the canonical fermionic annihilation and creation operators on the finite-dimensional Fock space $\mathcal{F}_L = \bigwedge^{\bullet} \mathbb{C}^{\Lambda_L \times \{\uparrow, \downarrow\}}$, with $n_{x\sigma} = c^\dagger_{x\sigma} c_{x\sigma}$ and $N = \sum_{x, \sigma} n_{x\sigma}$. For $t' \in \mathbb{R}$ and $U > 0$ let

$$H_L = -\sum_{x, \sigma} \sum_{e \in \{e_1, e_2\}} \big(c^\dagger_{x\sigma} c_{x+e, \sigma} + c^\dagger_{x+e, \sigma} c_{x\sigma}\big) - t' \sum_{x, \sigma} \sum_{e \in \{e_1 + e_2,\, e_1 - e_2\}} \big(c^\dagger_{x\sigma} c_{x+e, \sigma} + c^\dagger_{x+e, \sigma} c_{x\sigma}\big) + U \sum_{x} n_{x\uparrow} n_{x\downarrow},$$

let $\omega_{L, N}$ be the normalized trace on the lowest eigenspace of $H_L$ restricted to the $N$-particle subspace, and let

$$\Delta_x = \sum_{e \in \{\pm e_1\}} \big(c_{x\uparrow} c_{x+e, \downarrow} - c_{x\downarrow} c_{x+e, \uparrow}\big) - \sum_{e \in \{\pm e_2\}} \big(c_{x\uparrow} c_{x+e, \downarrow} - c_{x\downarrow} c_{x+e, \uparrow}\big)$$

be the $d_{x^2-y^2}$ singlet pair operator. Then there exist $t' \in \mathbb{R}$, $U > 0$ and $\rho \in (0, 2)$ such that, with $N_L = 2\lfloor \rho L^2 / 2 \rfloor$, the ground states have $d$-wave off-diagonal long-range order:

$$\liminf_{L \to \infty} \frac{1}{L^4} \sum_{x, y \in \Lambda_L} \omega_{L, N_L}\big(\Delta_x^\dagger \Delta_y\big) > 0.$$

*(In (a), working with positive-temperature Gibbs states rather than ground states is deliberate: densest hard-sphere packings and many zero-temperature problems have degenerate, non-periodic minimizers, and restricted "best among periodic boxes" statements are now within reach of computer-assisted calibration. Requiring all sufficiently large $\beta$ makes the order a low-temperature phase rather than an isolated parameter. Requiring $\mathrm{Stab}(\mu)$ to be a lattice, rather than merely $\mu$ being periodic and non-invariant, excludes interface states, layered (smectic) or columnar states whose stabilizers contain lines or planes, and quasicrystalline states with trivial stabilizer. Restricting to tempered configurations makes the $r^{-6}$ tail of every conditional energy absolutely convergent. Dimension three is essential, since Mermin's theorem forbids positional order in two dimensions. In (b), the density restriction is essential: bosons with strong short-range repulsion are expected to solidify at high density, as helium-4 does under pressure. Quantifying over every bounded, compactly supported, non-negative $v$ prevents tuning the interaction; the hard-core potential is excluded only to avoid domain technicalities. Including $\beta = \infty$ makes ground-state condensation, itself open, part of the statement. In (c), the zero-temperature formulation is essential, because Mermin–Wagner-type theorems exclude superconducting long-range order at any positive temperature in two dimensions. Normalizing by $L^4$ makes the $O(L^2)$ diagonal terms vanish, so the limit is positive only with genuine long-range order; the sign pattern of $\Delta_x$ fixes $d_{x^2-y^2}$ symmetry, so $s$-wave order or excited $\eta$-pairing states cannot satisfy it; and fixing even $N_L$ allows singlet ground states. Quantifying existentially over $(t', U, \rho)$ asks only that some repulsive Hubbard model superconduct; since numerics favour $d$-wave order for some $t' \neq 0$ but not at $t' = 0$, a disproof is a live possibility and counts.)*

**Significance.**

- **Why matter is solid.** Part (a) would be the first derivation of a crystal phase from a realistic isotropic pair interaction, grounding crystallography, elasticity and solid-state physics in equilibrium statistical mechanics, and the first continuum Gibbs state with positional long-range order in any dimension.
- **Why matter is superfluid.** Part (b) would establish off-diagonal long-range order for a genuinely interacting continuum quantum system at fixed density, validating Bogoliubov theory, the physics of superfluid helium-4 and dilute ultracold gases, and the general mechanism of continuous-symmetry breaking in quantum many-body systems without reflection positivity.
- **Why some materials superconduct.** Part (c) would show that electrons that repel each other can still pair and carry current without resistance, the central unexplained fact of high-temperature superconductivity forty years after its discovery, and would settle which minimal model captures it.
- **Independence.** Part (a) is classical and concerns positional order; part (b) is quantum and concerns phase coherence of bosons; part (c) concerns pairing of repulsive fermions on a lattice at zero temperature. None implies another. Problem 18 concerns classical lattice spin models, at the ferromagnetic critical point where correlations decay as power laws and, in part (c), in a frustrated disordered phase, while Problem 15 concerns symmetry-broken phases far below any critical point in the continuum, where lattice methods are unavailable. Problems 7, 8 and 14 involve gauge fields, holography and non-equilibrium flows respectively.

**Expected answer:** (a, b) true; (c) genuinely open, leaning true for some $t' \neq 0$.

**AI outlook (revised 14 December 2026):** (b) claimed (OpenAI, September 2026); (a) 2029–2037; (c) 2030–2042. An OpenAI manuscript of 27 September 2026 proves condensation for every bounded, nonnegative, finite-range interaction at small density and all low temperatures including zero, which is (b) as stated; only the hard-sphere ground state is formalized in Lean, and no expert assessment has appeared. Also, Anthropic's 2026 proof that 3D percolation is continuous shows that AI can now handle hard 3D statistical mechanics. Crystallization at positive temperature first needs the 3D ground state. Part (c) faces the fermion sign problem; the likeliest route is a rigorous weak-coupling renormalization-group proof of the Kohn–Luttinger mechanism, long but structured.

---

## Problem 16: Quantum Proofs and Entanglement: $\mathrm{QCMA}$ vs. $\mathrm{QMA}$ and the Quantum PCP Conjecture

*Tier C · Field: quantum complexity theory and many-body physics*

**Background.** The classical PCP theorem (Arora, Lund, Motwani, Sudan and Szegedy, 1992) transformed computer science by proving unconditionally that every $\mathrm{NP}$ proof can be encoded so a verifier checks only $O(1)$ random bits—equivalently, approximating maximum constraint satisfaction within a constant fraction is $\mathrm{NP}$-hard.

In quantum verification and many-body physics, entanglement creates two distinct hardness barriers:

- **Classical vs. quantum witnesses ($\mathrm{QCMA}$ vs. $\mathrm{QMA}$):** Can every efficiently verifiable quantum proof be replaced by a polynomial-length classical bit string without losing verification power? In 2026 Bostanci, Haferkamp, Nirkhe and Zhandry won a STOC Best Paper Award for separating $\mathrm{QMA}$ from $\mathrm{QCMA}$ relative to a classical oracle via *Spectral Forrelation*, while the unconditional (non-oracle) separation $\mathrm{QCMA} \subsetneq \mathrm{QMA}$ remains wide open.
- **Constant-energy-density entanglement (Quantum PCP):** Kitaev (1999) proved that approximating the ground-state energy of a $k$-local Hamiltonian on $n$ qubits to precision $1/\mathrm{poly}(n)$ is $\mathrm{QMA}$-complete. Whether hardness survives at **constant relative error**—corresponding to **macroscopic energy densities and nonzero-temperature scales**—is the **Quantum PCP Conjecture** (Aharonov, Arad, Landau and Vazirani, 2009). In 2022 Anshu, Breuckmann and Yuen proved the **No Low-Energy Trivial States (NLTS) theorem**, showing that families of local Hamiltonians exist whose low-energy states all require non-constant-depth quantum circuits. Yet full Quantum PCP remains wide open because the **no-cloning theorem** and **monogamy of entanglement** break every classical proof-composition and local-consistency check.

**Statement.** Define uniform polynomial-time quantum algorithms over the finite gate set $\mathcal{G} = \{\mathrm{H}, \mathrm{T}, \mathrm{CNOT}\}$ as in Problem 6. Prove or disprove each part:

**(a) Strictly Quantum Witnesses ($\mathrm{QCMA} \subsetneq \mathrm{QMA}$).** There exists a decision language $L \subseteq \{0,1\}^*$ in $\mathrm{QMA} \setminus \mathrm{QCMA}$: that is, $L$ is decided with completeness $\ge 2/3$ and soundness $\le 1/3$ by a uniform polynomial-time quantum verifier receiving an arbitrary $\mathrm{poly}(n)$-qubit quantum witness state $|\psi\rangle$, yet no uniform polynomial-time quantum verifier restricted to $\mathrm{poly}(n)$-bit classical string witnesses $w \in \{0,1\}^{\mathrm{poly}(n)}$ decides $L$ with completeness $\ge 2/3$ and soundness $\le 1/3$.

**(b) The Quantum PCP Conjecture.** For fixed integer $k \ge 2$ and rational constants $0 \le a < b \le 1$, an instance of the promise problem $\mathrm{LH}(k, a, b)$ is a binary tuple $(1^n, m, (S_i, \widehat{H}_i)_{i=1}^m)$ with $n \ge k$, $m \ge 1$, subsets $S_i \subseteq \{1, \dots, n\}$ of size $|S_i| \le k$, and Hermitian matrices $\widehat{H}_i \in \mathrm{Mat}_{2^{|S_i|}}(\mathbb{Q}(i))$ in binary encoding satisfying $0 \le \widehat{H}_i \le I$ (with input size $N$ equal to the total bit-length of the tuple), defining the $n$-qubit Hamiltonian

$$H = \frac{1}{m} \sum_{i=1}^m \big(\widehat{H}_i \otimes I_{\{1,\dots,n\} \setminus S_i}\big).$$

The promise is that the lowest eigenvalue $\lambda_{\min}(H)$ satisfies either $\lambda_{\min}(H) \le a$ (YES) or $\lambda_{\min}(H) \ge b$ (NO). Prove or disprove that there exist an integer $k \ge 2$ and rationals $0 \le a < b \le 1$ such that $\mathrm{LH}(k, a, b)$ is **$\mathrm{PromiseQMA}$-hard under uniform polynomial-time quantum many-one reductions**: a uniform polynomial-time quantum algorithm $x \mapsto R(x)$ mapping every instance $x$ of a $\mathrm{PromiseQMA}$ problem $\Pi$ to an instance of $\mathrm{LH}(k, a, b)$ such that $\Pr[\lambda_{\min}(R(x)) \le a] \ge 2/3$ for $x \in \Pi_{\mathrm{YES}}$ and $\Pr[\lambda_{\min}(R(x)) \ge b] \ge 2/3$ for $x \in \Pi_{\mathrm{NO}}$.

*(Specifying many-one reductions blocks the 1-query Kitaev threshold-rescaling exploit that trivializes naive $\mathrm{BQP}$ oracle reductions. By Aharonov, Arad, Landau and Vazirani, this Hamiltonian formulation is equivalent to $\mathrm{QMA} = \mathrm{QPCP}[O(1)]$, where a verifier measures only $O(1)$ qubits of a polynomial-size quantum witness.)*

**Significance.**

- **Quantum witnesses and room-scale entanglement.** Part (a) settles whether genuine quantum entanglement in a witness is strictly required for verifying quantum proofs, while Part (b) settles whether $\mathrm{QMA}$-hard multipartite entanglement persists up to constant energy density above the ground state (blocking classical or low-entanglement approximations for finite-energy-density quantum chemistry and condensed matter unless $\mathrm{BQP} = \mathrm{QMA}$).
- **Relationship between the parts and to Problems 3 and 6.** Neither (a) nor (b) is known to imply the other: in a classical-collapse world ($\mathrm{P} = \mathrm{NP} = \mathrm{QCMA} = \mathrm{QMA}$), classical PCP makes (b) true while (a) is false; conversely, entanglement could be necessary at $1/\mathrm{poly}(n)$ spectral gaps while vanishing at constant energy density. Notice that *disproving* (b) unconditionally proves $\mathrm{PromiseBQP} \neq \mathrm{PromiseQMA}$, though it still leaves Problems 3, 6, and 16(a) open.

**Expected answer:** (a) true; (b) genuinely open, leaning slightly toward true after NLTS (2022).

**AI outlook (revised 9 December 2026):** (b) 2027–2031; (a) 2030–2042. Quantum PCP (b) is a construction problem in quantum error-correcting codes, where AI search over code families is already productive. An unconditional proof of (a) implies $\mathrm{P} \neq \mathrm{PSPACE}$, so it shares the barriers and the timescale of Problem 3.

---

## Problem 17: Deterministic Dynamics: Near-Integrable Hamiltonian Chaos, Measure Rigidity, and Complex Hyperbolicity

*Tier C · Field: dynamical systems, ergodic theory, and classical statistical mechanics*

**Background.** Deterministic differential equations and iterated maps split into three archetypal regimes—**conservative Hamiltonian chaos**, **rigid algebraic symmetries**, and **holomorphic dynamics**—and in each regime a foundational barrier remains open:

- **Near-integrable Hamiltonian chaos:** Classical statistical mechanics assumes that smooth conservative mechanical systems near integrability exhibit sensitive dependence on initial conditions across regions of **positive phase-space volume** alongside Kolmogorov–Arnold–Moser (KAM) invariant tori. In October–November 2026, OpenAI ([`openai/math`](https://github.com/openai/math)) and Siniša Slijepčević ([`arXiv:2611.09361`](https://arxiv.org/abs/2611.09361)) proved Sinai's conjecture for the Chirikov–Taylor standard map in the **anti-integrable large-parameter regime**, establishing $h_m(T_K) = \log K + O(1) > 0$ for $K \ge \exp(2^{50000})$. However, large-$K$ uniform cone-field expansion completely bypasses the genuine mixed-phase-space frontier: proving positive Kolmogorov–Sinai metric entropy for arbitrarily small non-integrable perturbations $\varepsilon \to 0^+$ where KAM tori occupy area $1 - O(\sqrt{\varepsilon})$.
- **Zero-entropy higher-rank measure rigidity:** When higher-rank commuting algebraic maps act simultaneously, invariant measures are conjectured to be purely algebraic. Einsiedler, Katok and Lindenstrauss (2006) proved both Furstenberg's $\times 2, \times 3$ conjecture and Margulis's $\mathrm{SL}_3(\mathbb{R})/\mathrm{SL}_3(\mathbb{Z})$ measure-rigidity conjecture under **positive entropy**—and deduced that exceptions to Littlewood's Diophantine approximation conjecture have Hausdorff dimension $0$—leaving the zero-entropy residual cases completely untouched.
- **Holomorphic hyperbolicity:** Fatou (1920) conjectured that hyperbolic dynamics is dense among complex rational maps of every degree $d \ge 2$. For quadratic polynomials $z \mapsto z^2 + c$, Douady and Hubbard (1982) proved that Fatou's conjecture follows from local connectivity of the Mandelbrot set (**MLC**), proved for finitely renormalizable parameters by Yoccoz (1990s) and partially for satellite towers via Avila–Kahn–Lyubich–Shen, while both MLC and full degree-$d$ Fatou hyperbolicity remain open.

**Statement.** Prove or disprove each of the three parts:

**(a) Near-integrable Hamiltonian chaos for generic periodic twist maps.** For every non-constant real trigonometric polynomial $V(x) = \sum_{j=1}^N (a_j \cos 2\pi j x + b_j \sin 2\pi j x)$ on $\mathbb{R}/\mathbb{Z}$ (which defines a non-integrable twist family by Suris, 1989) and every $\varepsilon_0 > 0$, define for $\varepsilon \in (0, \varepsilon_0)$ the exact area-preserving diffeomorphism $T_{\varepsilon V}: \mathbb{T}^2 \to \mathbb{T}^2$ on $\mathbb{T}^2 = (\mathbb{R}/\mathbb{Z})^2$ with normalized Lebesgue measure $m = dx\,dy$ by

$$T_{\varepsilon V}(x, y) = \big(x + y + \varepsilon V'(x),\; y + \varepsilon V'(x)\big) \bmod 1,$$

and let $h_m(T_{\varepsilon V}) = \int_{\mathbb{T}^2} \lambda^+(p)\,dm(p)$ denote its Kolmogorov–Sinai metric entropy. Prove or disprove that the near-integrable chaotic parameter set $\{\varepsilon \in (0, \varepsilon_0) : h_m(T_{\varepsilon V}) > 0\}$ has strictly positive one-dimensional Lebesgue measure in $(0, \varepsilon_0)$.

**(b) Higher-rank measure rigidity and Littlewood's conjecture.**
1. *(Furstenberg's $\times 2, \times 3$ Conjecture)* Every Borel probability measure on $\mathbb{R}/\mathbb{Z}$ that is invariant under both $x \mapsto 2x \bmod 1$ and $x \mapsto 3x \bmod 1$ and ergodic for the $\mathbb{N}^2$-semigroup action they generate is either Lebesgue measure or uniformly supported on a single finite $\langle \times 2, \times 3\rangle$-orbit in $\mathbb{Q}/\mathbb{Z}$;
2. *(Littlewood's Conjecture)* For all real numbers $\alpha, \beta \in \mathbb{R}$, writing $\|t\| = \min_{k \in \mathbb{Z}} |t - k|$,

$$\liminf_{\substack{n \in \mathbb{Z}_{>0} \\ n \to \infty}} n\,\|n\alpha\|\,\|n\beta\| = 0;$$
3. *(Margulis Measure Rigidity on $\mathrm{SL}_3(\mathbb{R})/\mathrm{SL}_3(\mathbb{Z})$)* Let $A = \{\operatorname{diag}(e^{t_1}, e^{t_2}, e^{-t_1-t_2}) : t_1, t_2 \in \mathbb{R}\} \subset \mathrm{SL}_3(\mathbb{R})$. Every $A$-invariant, $A$-ergodic Borel probability measure on $\mathrm{SL}_3(\mathbb{R})/\mathrm{SL}_3(\mathbb{Z})$ is homogeneous (the $L$-invariant probability measure on a single closed orbit $L \cdot x$ for some closed connected subgroup $L \subset \mathrm{SL}_3(\mathbb{R})$ containing $A$).

*(In (b), Margulis measure rigidity (b.3) unconditionally implies Littlewood's conjecture (b.2) via Cassels–Swinnerton-Dyer isolation [Einsiedler–Katok–Lindenstrauss, 2006], whereas disproving (b.3) via an exotic zero-entropy invariant measure leaves (b.2) open, and (b.1) is independent of both.)*

**(c) Complex hyperbolicity (MLC and Fatou's Conjecture).**
1. *(Mandelbrot local connectivity)* For $f_c(z) = z^2 + c$ on $\mathbb{C}$, the Mandelbrot set $\mathcal{M} = \{c \in \mathbb{C} : \sup_{n \ge 1} |f_c^{\circ n}(0)| < \infty\}$ is locally connected in the Euclidean subspace topology; **and**
2. *(Fatou's Hyperbolicity Conjecture)* For every integer $d \ge 2$, hyperbolic rational maps (those for which every critical point in $\mathbb{CP}^1$ lies in the basin of an attracting periodic cycle) form a dense (hence open and dense) subset of the complex manifold $\mathrm{Rat}_d(\mathbb{CP}^1)$ of degree-$d$ holomorphic maps $\mathbb{CP}^1 \to \mathbb{CP}^1$.

**Significance.**

- **Rigorous foundation of near-integrable deterministic chaos.** Unlike large-$K$ anti-integrable estimates or noise-driven fluid models, Part (a) tests whether *purely deterministic, arbitrarily weakly perturbed* Hamiltonian systems generate positive-measure chaos coexisting inside KAM elliptic-island seas across an entire family of non-integrable potentials.
- **Measure rigidity and complex dynamics.** Part (b) conquers the zero-entropy abyss of homogeneous dynamics and multiplicative Diophantine approximation; Part (c) yields a complete combinatorial model of quadratic Julia sets while settling Fatou's density of hyperbolicity across all degrees $d \ge 2$ rather than the quadratic slice alone.
- **Pairwise independence.** Near-integrable KAM/homoclinic tangles in (a), zero-entropy arithmetic rigidity in (b), and holomorphic puzzle/Mating geometry in (c) use disjoint mathematical mechanisms, and none reduces to any other problem in Part I.

**Expected answer:** (a, b, c.2) true; (c.1) probably true.

**AI outlook (revised 9 December 2026):** 2027–2031. Renormalization arguments for the Mandelbrot set and positive-entropy estimates in (a) rest on long computer-assisted bounds, a core strength of AI with interval arithmetic, and the large-parameter case of (a) fell in 2026. The zero-entropy rigidity cases in (b) are likely last.

---

## Problem 18: Three-Dimensional Statistical Mechanics: Ising Criticality, Universality, and the Spin-Glass Phase

*Tier C · Field: probability and statistical mechanics*

**Background.** Near a continuous phase transition, wildly different microscopic systems—boiling water at its critical point, uniaxial ferromagnets, binary alloys, and $\varphi^4_3$ field theory—exhibit **identical critical exponents** to every measured decimal place. Kenneth Wilson's renormalization group (1971) explained this **universality** heuristically via convergence to a scale- and conformally invariant fixed point, and the numerical **3D Conformal Bootstrap** (Rattazzi, Rychkov, Tonni and Vichi, 2008; El-Showk, Paulos, Poland, Rychkov, Simmons-Duffin and Vichi, 2012–24) has cornered the putative 3D Ising scaling dimensions to $\Delta_\sigma \approx 0.5181489$ and $\Delta_\varepsilon \approx 1.412625$.

Mathematically, however, **dimension three is a total blind spot**:

- **Dimension $2$** was conquered via exact lattice integrability, discrete holomorphicity, and Schramm–Loewner Evolution (Onsager, 1944; Smirnov, 2010).
- **Dimensions $d \ge 4$** are Gaussian free fields at criticality (Aizenman, 1982; Aizenman and Duminil-Copin, 2021).
- **Dimension $3$**—the dimension of actual physical matter—has neither 2D holomorphicity/free-fermion Pfaffians (Jordan–Wigner strings become nonlocal 2D surfaces) nor 4D triviality. Even existence of a rotationally invariant continuum limit at $\beta_c$ is unproven.

Dimension three is blind in a second, deeper way once the couplings are random in sign. In the **Edwards–Anderson spin glass** (1975), neighboring spins are joined by independent couplings of random sign, so no configuration satisfies every bond (frustration). Experiments on dilute magnetic alloys such as CuMn and AuFe show a sharp freezing transition, and large-scale simulations of the 3D model with Gaussian couplings locate a transition near $T_c \approx 0.95$ (Marinari, Parisi and Ruiz-Lorenzo, 1998, and later work). For the mean-field Sherrington–Kirkpatrick model, Parisi's replica-symmetry-breaking solution (1979) was proved by Guerra (2003), Talagrand (2006) and Panchenko (2013), and the theory was recognized by the 2021 Nobel Prize in Physics. For short-range models, by contrast, no proof exists in any finite dimension that a low-temperature spin-glass phase exists at all, which Newman and Stein listed as an open problem in 1998. The ordinary Ising model has a phase transition by a one-page contour argument (Peierls, 1936), and frustration defeats that argument and every successor. The deepest rigorous results so far, by Chatterjee (2023), establish glassy features of the ground states at zero temperature.

**Statement.** On the cubic lattice $\mathbb{Z}^3$, let $\mathcal{J}$ be the class of finite-range, translation- and signed-permutation-invariant ferromagnetic couplings $J: \mathbb{Z}^3 \to [0, \infty)$ satisfying **$J(0) = 0$** and **irreducibility** (**$\operatorname{supp}(J)$ generates $\mathbb{Z}^3$ as an abelian group**). For each $J \in \mathcal{J}$, let $\langle \cdot \rangle_{J, \beta}$ denote the infinite-volume Gibbs state of the Hamiltonian $-\sum_{x, y \in \mathbb{Z}^3} J(x-y)\sigma_x \sigma_y$ ($\sigma_x \in \{\pm 1\}$) at its unique critical inverse temperature $\beta_c(J) \in (0, \infty)$, and write $\mathcal{E}_c(J) := \sum_{y \in \mathbb{Z}^3} J(y)\langle \sigma_0 \sigma_y \rangle_{J, \beta_c(J)}$. Prove or disprove all three parts:

**(a) Continuum 3D Ising Conformal Field Theory.** For the nearest-neighbor model ($J_{\mathrm{NN}}(x) = \mathbf{1}_{|x|=1}$), there exist scaling dimensions $\Delta_\sigma \in (\tfrac{1}{2}, 3)$ and $\Delta_\varepsilon \in (0, 3)$ such that, as the lattice spacing $\delta \to 0^+$, for every $n \ge 1$ and every tuple of smooth Schwartz test functions $f_1, \dots, f_n \in \mathcal{S}(\mathbb{R}^3)$ with pairwise disjoint compact supports, the smeared $n$-point correlation functions of the rescaled spin field $\Phi_\delta(x) = \delta^{-\Delta_\sigma} \sigma_{\lfloor x/\delta \rfloor}$ and centered energy field $E_\delta(x) = \delta^{-\Delta_\varepsilon}(\sum_{|y|=1}\sigma_{\lfloor x/\delta \rfloor}\sigma_{\lfloor x/\delta \rfloor + y} - \mathcal{E}_c(J_{\mathrm{NN}}))$ converge (up to finite positive multiplicative normalizations) to the non-coincident Schwinger distributions $S^{(n)}_{\mathcal{O}_1, \dots, \mathcal{O}_n} \in \mathcal{D}'(\mathbb{R}^{3n}_{\neq})$ of a **non-Gaussian** Euclidean field theory on $\mathbb{R}^3$ satisfying the three-dimensional Osterwalder–Schrader axioms **and** covariance as primary scalar fields under the conformal group $\mathrm{SO}^+(4, 1)$ (meaning the continuous extensions of $S^{(n)}$ to non-coincident configurations on the conformal sphere $S^3_{\neq}$ satisfy exact $\mathrm{SO}^+(4, 1)$ primary transformation laws with conformal dimensions $\Delta_\sigma, \Delta_\varepsilon$, equivalently the infinitesimal $\mathfrak{so}(4, 1)$ primary Ward identities on $\mathbb{R}^{3n}_{\neq}$).

**(b) Three-Dimensional Universality.** For *every* irreducible finite-range ferromagnetic coupling $J \in \mathcal{J}$, there exist positive constants $c_\sigma(J), c_\varepsilon(J) > 0$ such that the rescaled fields $c_\sigma(J)\delta^{-\Delta_\sigma}\sigma_{\lfloor x/\delta\rfloor}$ and $c_\varepsilon(J)\delta^{-\Delta_\varepsilon}\big(\sum_{y \in \mathbb{Z}^3} J(y)\sigma_{\lfloor x/\delta\rfloor}\sigma_{\lfloor x/\delta\rfloor + y} - \mathcal{E}_c(J)\big)$ at $\beta_c(J)$ converge as $\delta \to 0^+$, on all pairwise-disjointly supported Schwartz test functions, to the **exact same continuum Schwinger functions and critical exponents $(\Delta_\sigma, \Delta_\varepsilon)$** as the nearest-neighbor model in (a).

*(Requiring $J(0) = 0$ excludes constant Hamiltonians with $\beta_c = +\infty$, and requiring $\operatorname{supp}(J)$ to generate $\mathbb{Z}^3$ excludes decoupled sublattices such as $J = \mathbf{1}_{\{\pm 2e_1, \pm 2e_2, \pm 2e_3\}}$—whose $8$ independent $(2\mathbb{Z})^3$ cosets preserve $\beta_c \in (0, \infty)$ while rescaling the connected 4-point cumulant by $1/8$, falsifying universality whenever (a) is non-Gaussian. Restricting to non-coincident configurations avoids $\mathrm{SO}^+(4, 1)$ inversion poles on $\mathbb{R}^3$.)*

**(c) The Three-Dimensional Spin-Glass Phase.** Let $(J_e)_e$ be independent standard Gaussian random variables indexed by the nearest-neighbor edges $e = \{x, y\}$, $|x - y| = 1$, of $\mathbb{Z}^3$, with expectation $\mathbb{E}$. For $L \ge 1$ and $\Lambda_L = \{-L, \dots, L\}^3$, let $\langle \cdot \rangle_{L, \beta, J}$ denote the free-boundary Gibbs measure on $\{\pm 1\}^{\Lambda_L}$ with weights proportional to $\exp\big(\beta \sum_{\{x, y\} \subset \Lambda_L,\, |x - y| = 1} J_{xy}\sigma_x\sigma_y\big)$. Then there exists $\beta \in (0, \infty)$ such that
$$\inf_{x \in \mathbb{Z}^3}\ \liminf_{L \to \infty}\ \mathbb{E}\big[\langle \sigma_0\sigma_x \rangle_{L, \beta, J}^2\big] > 0.$$

*(The Gibbs measure is invariant under the global flip $\sigma \mapsto -\sigma$, so $\langle \sigma_0 \rangle = 0$ and order must be read from squared correlations, the Edwards–Anderson order parameter; Itoi, Mukaida and Tasaki (2023) relate this form of long-range order to the other standard characterizations. Everything is defined on finite boxes, so no choice of infinite-volume state or metastate enters. The statement is neutral between the replica-symmetry-breaking and droplet pictures, both of which predict it; it does not ask which picture is right. Positive temperature is essential: at $\beta = \infty$ the ground state is almost surely unique up to a global flip and every squared correlation equals $1$. The infimum over $x$ is what makes the claim long-range order, since each fixed $x$ gives a positive value. In dimension two the analogous statement is expected to be false, and at small $\beta$ correlations decay, so a proof must use both the dimension and the temperature.)*

**Significance.**

- **Mathematical foundation of phase transitions and the Conformal Bootstrap.** Part (a) constructs the archetype of an interacting, gapless, strongly coupled infrared conformal field theory in three dimensions (forcing $\Delta_\sigma > 1/2$ by unitarity) and justifies applying bootstrap crossing equations directly to the 3D lattice Ising model. Part (b) proves Wilsonian universality across a full open basin of microscopic Hamiltonians.
- **Order without symmetry: the glassy state of matter.** Part (c) would be the first proof that frustrated, disordered short-range systems freeze into a genuine thermodynamic phase, the ordered-but-random state that the mean-field theory of spin glasses describes and that underlies its applications to random optimization, inference, and neural networks. It would decide that a real three-dimensional magnet, not only an infinite-range idealization, has a true glass transition.
- **Independent of Problem 7.** Four-dimensional Yang–Mills (#7) is controlled in the UV by asymptotic freedom ($g \to 0$) and develops a mass gap in the IR; 3D Ising has no small parameter at its infrared fixed point and zero mass gap.
- **Independence of (c).** Parts (a) and (b) concern ferromagnetic models exactly at the critical point; part (c) concerns random-sign couplings in a low-temperature phase. Neither the critical theory nor universality says anything about frustrated disordered systems, and the existence of a spin-glass phase says nothing about the ferromagnetic critical point.

**Expected answer:** all three parts true.

**AI outlook (revised 9 December 2026):** (a, b) 2028–2036; (c) 2030–2040. Anthropic's 2026 proof that 3D percolation is continuous at criticality is the strongest sign yet that dimension three is no longer a blind spot. Rigorous bootstrap bounds may fix the Ising scaling dimensions soon, but constructing the continuum theory and proving universality still needs a non-perturbative 3D method. Part (c) has no proof of a spin-glass phase in any finite dimension, and frustration blocks every ferromagnet tool.

---

## Overview

| # | Tier | Problem | Field | Expected answer | AI window and why |
| --- | --- | --- | --- | --- | --- |
| 1 | S | Langlands functoriality and reciprocity | Number theory & representation theory | True (both parts) | (b) claimed Dec 2026 (Alpöge, then OpenAI); (a) 2028–2032: claimed for classical and $G_2$ targets, the rest reduced to split $E_8$ |
| 2 | S | Automorphic zeros: Grand Riemann and Grand Simplicity | Analytic number theory | True (both parts; GRH claimed in Lean Dec 2026) | (a) claimed Dec 2026 (Alpöge's `gln`, machine-checked at MIT; second proof by OpenAI); (b) 2030–40: no method for relations between zeros |
| 3 | S | $\mathrm{NP} \not\subseteq \mathrm{P/poly}$, $\mathrm{PromiseBPP} = \mathrm{PromiseP}$, exponential circuit hardness of $\mathrm{NP} \cap \mathrm{E}$, $\mathrm{NP} \neq \mathrm{coNP}$ & proof optimality, infinite $\mathrm{PH}$, $\mathrm{BPP} \subsetneq \mathrm{BQP}$, and $\mathrm{BQP} \not\subseteq \mathrm{PH}$ | Theoretical computer science (complexity) | (a.1, a.2, a.4(i), a.5, b.1) True; (a.3, a.4(ii), b.2) probably true | 2029–2040: barriers still stand, but ETH and VP ≠ VNP fell in 2026 |
| 4 | A | Motives: Hodge and Tate in characteristic $p$ | Algebraic geometry | (a) Probably true; (b) true | 2028–2035: Tate for abelian varieties and Hodge for CM ones claimed in 2026 |
| 5 | A | Rational points on varieties: effective $abc$, Bloch–Kato for modular forms with full BSD, Bombieri–Lang, Vojta, and Zilber–Pink | Arithmetic geometry | (a, b, c, e) True; (d) probably true | 2027–2029: all six parts claimed Dec 2026, none accepted yet |
| 6 | A | Classical & post-quantum OWFs and post-quantum PKE | Theoretical computer science (cryptography) | True (all three parts) | 2030–2042: implies P ≠ NP, so it shares Problem 3's barriers |
| 7 | A | 4D Yang–Mills confinement and continuum chiral $\mathrm{SU}(5)$ gauge theory | Mathematical physics (QFT) | True (both parts; pure YM UV scaling limit has a Lean proof) | (a) 2027–30: continuum theory built in 2026; (b) 2027–30: SU(5) existence claimed, disputed |
| 8 | A | 4D quantum gravity via $\mathrm{AdS}_4/\mathrm{CFT}_3$ | Mathematical physics (quantum gravity & CFT) | Open (both parts contested) | 2028–2036: a bootstrap no-go for (b) may come by 2029 |
| 9 | B | Prime patterns: Bateman–Horn and quantitative Goldbach | Analytic & additive number theory | True (both parts) | 2027–2032: parity barrier needs one conceptual break |
| 10 | B | Transcendental numbers: Schanuel and Kontsevich–Zagier periods | Transcendental number theory & geometry | True (both parts) | (a) claimed Dec 2026 with Lean proof; (b) 2027–2030, special cases claimed |
| 11 | B | Char-$p$/mixed resolution of singularities, flip termination, and abundance | Birational & algebraic geometry | True (both parts) | (a) claimed Dec 2026 with Lean proof; (b.2) claimed Oct 2026; (b.1) 2027–2030 |
| 12 | B | Classification by invariants: smooth $4$-manifolds ($11/8$, $\mathcal{S}_4$ & decidability), Novikov/Farrell–Jones, quasidiagonality and the UCT | Differential & geometric topology; operator algebras | (a, c.1, d) Probably true; (b, c.2) open | 2028–2035: (b.1) claimed false Dec 2026; (b.2) 2030–40 |
| 13 | B | Cosmic censorship for vacuum Einstein equations | Gravitational physics & geometric PDE | Expected true; both parts claimed false Dec 2026 | 2027–2029: open set of vacuum counterexamples claimed by OpenAI, review pending |
| 14 | B | 3D fluid dynamics & turbulence: generic Navier–Stokes, $4/5$ law, and intermittency | PDEs, probability & fluid dynamics | (a) Open, claimed false Dec 2026; (b, c) true | (a) blowup on an open set claimed Dec 2026; (b, c) 2028–2035: statistics of forced turbulence untouched |
| 15 | B | Condensed matter: 3D crystallization, dilute Bose–Einstein condensation, and Hubbard-model $d$-wave superconductivity | Mathematical physics (statistical mechanics) | (a, b) True; (c) open, leaning true | (b) claimed Sep 2026; (a) 2029–37; (c) 2030–42 |
| 16 | C | Quantum proofs: $\mathrm{QCMA} \subsetneq \mathrm{QMA}$ and Quantum PCP | Quantum complexity & many-body physics | (a) True; (b) open (leaning true) | (b) 2027–31: code-construction search; (a) 2030–42: implies P ≠ PSPACE |
| 17 | C | Deterministic dynamics: near-integrable twist chaos, Furstenberg–Littlewood–Margulis, and MLC/Fatou | Dynamical systems & ergodic theory | (a, b, c.2) True; (c.1) probably true | 2027–2031: computer-assisted bounds; large-parameter case fell in 2026 |
| 18 | C | 3D statistical mechanics: Ising conformal invariance, universality, and the spin-glass phase | Probability & statistical mechanics | True (all three parts) | (a, b) 2028–36: 3D is no longer a blind spot; (c) 2030–40: frustration blocks every tool |

**Independence.** No problem in Part I is known to reduce to another:

- **Problems 1, 2, 9 and 10** govern four mutually independent arithmetic/analytic layers: analytic continuation of automorphic/motivic $L$-functions (#1), horizontal and vertical independence of $L$-zeros (#2), parity-obstructed polynomial/binary prime patterns (#9), and algebraic independence of exponentials and period integrals (#10).
- **Problems 4, 5, 10 and 11** separate existence of algebraic cycles (#4), effective and higher-dimensional Diophantine sparsity, capped by Vojta's height inequality, together with Bloch–Kato Selmer ranks of modular forms and full BSD (#5, where 5d $\Rightarrow$ 5c), period/exponential transcendence (#10), and singularity resolution in positive/mixed characteristic and birational MMP completion (#11); injectivity of $\mathrm{ev}$ in #10(b) yields Nori-motivic relations rather than algebraic subvarieties, so #10(b) and #4(a) remain independent.
- **Problems 3, 6 and 16** separate superpolynomial and exponential circuit lower bounds and derandomization (#3(a.1–a.3), where a.3 $\Rightarrow$ a.1 $\wedge$ a.2), Cook–Reckhow propositional proof complexity and non-optimality (#3(a.4)), the infinite polynomial hierarchy (#3(a.5), where a.5 $\Rightarrow$ a.1 $\wedge$ a.4(i)), and $\mathrm{BPP} \subsetneq \mathrm{BQP}$ capped by $\mathrm{BQP} \not\subseteq \mathrm{PH}$ (#3(b), where b.2 $\Rightarrow$ b.1); cryptographic inversion/indistinguishability hardness (#6, where 6c $\Rightarrow$ 6b $\Rightarrow$ 6a); and quantum witnesses/constant-gap $\mathrm{QMA}$ reductions (#16, where disproving 16b implies $\mathrm{PromiseBQP} \neq \mathrm{PromiseQMA}$ without settling #3, #6, or #16a). In every chain, implications run positively upward while disproofs do not propagate downward.
- **Problems 7, 8, 13, 14, 15, 17 and 18** separate seven fundamental regimes of mathematical physics, dynamics, and PDEs: 4D asymptotically free confining and chiral gauge theories (#7), $G_N^{(k)} \to 0$ holographic 4D quantum gravity (#8, where 8b $\Rightarrow$ 8a), generic large-data $(3+1)$ Lorentzian gravitational collapse (#13), generic incompressible 3D Navier–Stokes regularity plus non-equilibrium multifractal turbulence cascades (#14), symmetry-breaking equilibrium phases of matter: classical positional order, bosonic off-diagonal order, and fermionic pairing from repulsion (#15), deterministic conservative/algebraic/holomorphic dynamics (#17), and three-dimensional classical lattice statistical mechanics: the strongly coupled $O(1)$-central-charge Ising critical point and its universality, plus the frustrated short-range spin-glass phase (#18, where 18c is independent of 18a–b).
- **Problem 12** stands completely independent of the analytic, arithmetic, algebraic, dynamical, physics, and complexity entries, uniting, under the question of whether algebraic invariants determine geometric objects, the $\pi_1 = 1$ smooth $4$-manifold frontier (existence via $11/8$, $\mathcal{S}_4$, and complete computable diffeomorphism invariants) with higher signatures, universal $K$-/$L$-theory group-ring assembly, and the UCT for nuclear C\*-algebras (#12c, where 12c.2 $\Rightarrow$ 12c.1, and #12d, where 12d.2 $\Rightarrow$ 12d.1, independent of #12c).

---

## Relation to the 2000 List

| 2000 Clay problem | Status (Jan 2027) | In Millennium 2.0 |
| --- | --- | --- |
| Poincaré conjecture | Solved (Perelman, 2002–03) | Upgraded to **Problem 12**: $11/8$ conjecture, smooth 4D Poincaré + algorithmic diffeomorphism of all simply connected smooth $4$-manifolds, Novikov/Farrell–Jones assembly, and the UCT |
| Navier–Stokes existence & smoothness | Forced blowup claimed by OpenAI (Sept 2026; semantic audit ongoing); unforced blowup claimed by Buckmaster–Alpöge (Nov 2026; certificate released Dec 31, audit ongoing) and, on an open set of data, by OpenAI (Dec 31, 2026; not yet checked) | Upgraded directly to **Problem 14** (generic unforced regularity, anomalous dissipation / $4/5$ law, and multifractal intermittency), complemented in relativistic geometric PDE by **Problem 13** (vacuum Cosmic Censorship) |
| Riemann hypothesis | Lean proof for $\zeta$ and Dirichlet $L$-functions certified Nov 21, 2026 (Alpöge–Claude); full $\mathrm{GL}_n$ GRH over number fields claimed Dec 29, 2026 (Alpöge, `constantterm/gln`); second proof claimed Dec 31, 2026 (OpenAI) | Contained in **Problem 2(a)**, paired with Grand Simplicity in **Problem 2(b)** |
| Yang–Mills & mass gap | Continuum Wightman existence verified in Lean (Oct–Nov 2026); mass gap open | Upgraded in **Problem 7(a)** (mass gap + $S \neq I$ + Creutz confinement) and paired with **4D chiral $\mathrm{SU}(5)$ gauge theory** in **Problem 7(b)** |
| P vs NP | Open | Implied by **Problem 6(a)**, upgraded to post-quantum OWFs **6(b)** and post-quantum PKE **6(c)**, and complemented by circuit lower bounds and derandomization, universal Cook–Reckhow propositional proof complexity ($\mathrm{NP} \neq \mathrm{coNP}$ & non-optimality), the infinite polynomial hierarchy, and $\mathrm{BQP}$ separations (**Problem 3**) plus $\mathrm{QCMA}$ vs. $\mathrm{QMA}$ + Quantum PCP (**Problem 16**) |
| Hodge conjecture | Open (CM abelian varieties under audit) | Contained in **Problem 4(a)**, paired with characteristic-$p$ Tate and semisimplicity in **Problem 4(b)** |
| Birch–Swinnerton-Dyer | Full leading-term formula claimed Dec 25, 2026 (OpenAI, 88/88 MIT Lean checks passed; under audit) | Contained in **Problem 5(b.2)** (full leading-term formula), extended by the Bloch–Kato conjecture for all modular forms at every integer in **5(b.1)**, and paired with uniformly computable effective $abc$ **5(a)**, Bombieri–Lang **5(c)**, Vojta **5(d)**, and Zilber–Pink **5(e)** |

*(Plus seven pillars absent from Clay's 2000 list altogether: **Problem 3** on circuit lower bounds, derandomization, proof complexity, the polynomial hierarchy, and quantum advantage, **Problem 8** on 4D quantum gravity via $\mathrm{AdS}_4/\mathrm{CFT}_3$, **Problem 10** on transcendental periods and exponentials, **Problem 11** on char-$p$/mixed singularity resolution and higher-dimensional MMP, **Problem 15** on crystallization, Bose–Einstein condensation, and superconductivity, **Problem 17** on near-integrable chaos, measure rigidity, and complex hyperbolicity, and **Problem 18** on three-dimensional critical statistical mechanics.)*

**Notably excluded from Part I (and why).**

- **Flat/cosmological $(3+1)$ quantum gravity ($\Lambda \ge 0$) and supercompact inner models / Woodin's $\mathrm{HOD}$ Dichotomy:** because they require either pre-axiomatic physical axioms ($\Lambda \ge 0$ gravity) or large-cardinal hypotheses strictly beyond ZFC consistency strength, they cannot sit inside Part I's Lean-4-verifiable roster and instead form **Part II (Meta-Problems A and B)** below. (On the string-theory side, OpenAI's September 2026 release already claimed a proof of the unique $\mathrm{SU}(N)$ BFSS zero-energy bound state.)
- **Canonical $\Pi^1_1$-ordinal analysis of $Z_2$ and $\mathrm{ZFC}$:** excluded on three grounds: (i) ordinal analyses reaching $\Pi^1_n\text{-CA}_0$ and full second-order arithmetic $Z_2$ were already developed by Arai (`arXiv:2311.12459`, 2023–25) and Towsner (2024); (ii) any $\Pi^1_1$-ordinal analysis of $\mathrm{ZFC}$ compresses $\mathrm{ZFC}$ onto a single countable ordinal $|\mathrm{ZFC}|_{\Pi^1_1} < \omega_1^{\mathrm{CK}}$, which by Shoenfield absoluteness satisfies $|\mathrm{ZFC}|_{\Pi^1_1} = |\mathrm{ZF} + V=L|_{\Pi^1_1} = |\mathrm{ZFC} + \mathrm{CH}|_{\Pi^1_1} = |\mathrm{ZFC} + \neg\mathrm{CH}|_{\Pi^1_1}$ and is completely blind to uncountable Power Set structure, forcing, and inner models (all addressed directly by Meta-Problem B); and (iii) syntactic notation systems for $\mathrm{ZFC}$ yield virtually no downstream theorems outside proof theory.
- **Collatz conjecture and $\mathrm{BB}(6)$ (*Antihydra*):** generalizing $(3n+1, n/2)$ to piecewise-linear residue-class maps hits Conway's (1972) and Kurtz–Simon's (2007) $\Pi^0_2$-completeness barrier, while reaching $1$ under $+1$ (unlike $3n-1$, which has three cycles) is a small-number accident; meanwhile, the genuine additive/multiplicative and $\times 2, \times 3$ orbit-rigidity principles are already captured in full generality by **Problem 5(a)** and **Problem 17(b.1)**.
- **Targets already hit or destabilized by the 2025–2026 wave:** unforced 3D Navier–Stokes and 3D Euler blowup (Buckmaster–Alpöge, Nov 2026), large-$K$ standard map entropy (OpenAI / Slijepčević `arXiv:2611.09361`), topological 4D Borel (`openai/math` Result 320), smooth 4D Borel (Davis–Hayden–Huang–Ruberman–Sunukjian, Sept 2026), local smoothing / Fourier restriction / Kakeya (Wang–Zahl `arXiv:2502.17655` and OpenAI Oct 2026), 2D gapped entanglement area law (OpenAI late 2026), Khot's Unique Games Conjecture (OpenAI Oct 2026), Valiant's $\mathrm{VP} \neq \mathrm{VNP}$ (Anthropic Nov 2026), free group factors isomorphism ($L(\mathbb{F}_2) \cong L(\mathbb{F}_3)$), the blockwise Alperin weight conjecture, Smale's 9th problem, abelian Zilber–Pink, the $n \ge 3$ Jacobian conjecture, the Erdős–Rado / Erdős–Szemerédi sunflower conjecture, Sidorenko's conjecture, Yau–Tian–Donaldson cscK equivalence, 3D Anderson extended states, Hilbert's 6th derivation of Navier–Stokes via Boltzmann (Deng–Hani–Ma, 2025), the uniform-boundedness half of Hilbert's 16th problem (OpenAI draft, October 6, 2026; ineffective and unformalized, leaving explicit bounds $H(n)$ and the topology of real algebraic curves open), and the Bochner–Riesz conjecture (implied by the claimed local smoothing result) have all received proofs, counterexamples, or formal claims in 2025–26.
- **The general Bloch–Kato Tamagawa Number Conjecture, Inverse Galois, Hilbert-space Invariant Subspace, Borel Normality, and Sum-Product / Exponential Ramsey:** Bloch–Kato's order-of-vanishing conjecture is included for modular forms in Problem 5(b.1), where analytic continuation is known; for general motives it requires Problem 1(b)'s meromorphic continuation just to state unconditionally, and its full leading-term (Tamagawa number) formula beyond BSD needs period and regulator machinery that a fixed Lean specification does not yet supply; Inverse Galois ($M_{23}$ fell in August 2026), Hilbert-space Invariant Subspace, and Borel Normality sit narrower in cross-field downstream impact; and Euclidean Sum-Product / Exponential Ramsey sit closer to near-term incidence and polynomial-partitioning automation.
- **Uniform boundedness of torsion on abelian varieties, Serre's uniformity question, and Parshin's arithmetic Bogomolov–Miyaoka–Yau inequality** (considered in the 9 December 2026 revision, when Problem 5(e) was added)**:** all three are hard and none follows from Problem 5, but the first two concern torsion and Galois images of abelian varieties and elliptic curves and are narrower in downstream impact than the parts of Problem 5, while the third matters mainly through effective Mordell and Szpiro, which Problem 5(a) already delivers.
- **The planar ($n = 2$) Jacobian conjecture:** still open after the July 2026 three-dimensional counterexample, which does not descend to two variables; excluded as a single-target statement that one explicit polynomial map could settle, with impact narrower than every entry here.
- **Empirical and interpretive foundations** (the cosmological constant problem and the nature of dark matter and dark energy, the quantum measurement problem, abiogenesis, consciousness, and a theory of general intelligence): open and profound, but with no agreed formal statement, so they fail Criterion 1 by design rather than by oversight. Where a precise model exists, as for unconventional superconductivity in the Hubbard model, the question is included (Problem 15(c)).

---

## Part II: Meta-Axiomatic Challenges (Outside Fixed ZFC / Lean 4 Specifications)

Part I restricts strictly to statements verifiable inside ZFC by a Lean 4 kernel with zero discretionary axioms. Two monumental problems outclass or rival Part I in raw difficulty and foundational impact precisely because they break that boundary: one requires inventing pre-axiomatic physical foundations, and the other operates above ZFC's Gödelian consistency horizon. They are recorded here separately because their verification requires human mathematical and physical adjudication beyond checking a fixed Lean signature.

---

### Meta-Problem A: Non-Perturbative $(3+1)$-Dimensional Quantum Gravity with Realistic Asymptotics ($\Lambda \ge 0$)

*Field: mathematical physics (quantum gravity)*

**Background.** Problem 8 isolates $(3+1)$-dimensional quantum gravity inside fixed 3D CFT axioms by choosing $\Lambda < 0$. Real-world cosmology has $\Lambda \approx 0$ at astrophysical scales and $\Lambda > 0$ asymptotically, where no rigid timelike conformal boundary exists, gravitational fluctuations destroy fixed lightcones and point-local observables, and perturbative quantization diverges at two loops (Goroff–Sagnotti, 1986).

**Challenge.** Formulate an exact, non-perturbative, background-independent axiomatic framework and construct a model realizing $(3+1)$-dimensional quantum gravity without supersymmetry for $\Lambda = 0$ and $\Lambda > 0$, satisfying four physical consistency conditions (which block stitched direct-sum counterfeits):

1. **Axiomatic locality and semiclassical Einstein recovery:** possess a well-defined space of diffeomorphism-invariant quantum observables and causal/algebraic factorization on semiclassical regimes whose $\hbar \to 0$ limit reproduces smooth solutions of $\operatorname{Ric}(\mathbf{g}) = \Lambda \mathbf{g}$ (Problem 13) while resolving classical black-hole and cosmological singularities via consistent unitary or completely positive quantum evolution;
2. **Infrared-safe $\Lambda = 0$ scattering:** for $\Lambda = 0$, yield finite, probability-conserving gravitational scattering observables (either inclusive cross-sections or dressed Faddeev–Kulish / celestial-amplitude state spaces compatible with Weinberg's 1965 soft-graviton theorem, avoiding the vanishing of bare Fock-space $S$-matrix elements) that reproduce perturbative Einstein–Hilbert tree amplitudes at $G_N E^2 \ll 1$;
3. **Unitary black-hole evaporation and $S_{\mathrm{BH}}$:** account for macroscopic transient black-hole formation and unitary Hawking evaporation in $\Lambda = 0$, deriving the Bekenstein–Hawking entropy $S_{\mathrm{BH}} = A / (4 G_N \hbar)$ from the microcanonical state density of the quantum theory; and
4. **De Sitter horizon thermodynamics ($\Lambda > 0$):** for $\Lambda > 0$, yield consistent gauge-invariant observer/static-patch operator algebras on compact spatial topology $S^3$ that avoid trivial Wheeler–DeWitt collapse, capture Schwarzschild–de Sitter black holes as metastable resonances, and reproduce the Gibbons–Hawking cosmological horizon entropy $S_{\mathrm{dS}} = A_{\mathrm{cosmo}} / (4 G_N \hbar)$.

---

### Meta-Problem B: Canonical Inner Models at Supercompact Cardinals and Woodin's $\mathrm{HOD}$ Dichotomy

*Field: mathematical logic and set theory*

**Background.** Inner model theory builds canonical, fine-structural universes $L[E]$ realizing large cardinals inside clean combinatorial hierarchies, but classical comparison techniques fail below a supercompact cardinal. In *The $\mathrm{AD}^+$ duality program, the $\mathrm{HOD}$ conjecture, and the $\mathrm{Ultimate}\text{-}L$ conjecture* (*Japan J. Math.*, August 2026), Woodin framed a structural dichotomy for $\mathrm{HOD}$ above an extendible cardinal $\delta$. Meanwhile, Aguilera, Bagaria and Lücke (2025) proved that strong structural-reflection large cardinals (*exacting* and *ultraexacting* cardinals above extendibles) imply $V \neq \mathrm{HOD}$, refuting unrestricted $\mathrm{HOD}$-universality conjectures.

**Challenge.** Working in $\mathrm{ZFC}$ augmented by large-cardinal axioms:

1. **Supercompact inner model theory:** formulate a canonical fine-structural inner-model axiom schema (generalizing extender models $L[E]$ or strategic $\mathrm{AD}^+$-based models) admitting a general comparison lemma, and prove that it accommodates a supercompact (and extendible) cardinal—or prove a structural impossibility theorem showing that fine-structural comparison breaks irreversibly at the supercompact level; and
2. **Woodin's $\mathrm{HOD}$ Dichotomy:** assuming $\mathrm{ZFC} + \text{"there exists an extendible cardinal }\delta\text{"}$, prove or disprove that every regular cardinal $\kappa \ge \delta$ is either $\omega$-strongly measurable in $\mathrm{HOD}$ or else $\mathrm{HOD}$ satisfies the covering/nearness dichotomy ($\mathrm{HOD}$-supercompactness), determining the exact boundary between inner-model rigidity and large-cardinal reflection principles such as ultraexacting cardinals.

*(Because the consistency of extendible and supercompact cardinals strictly exceeds $\mathrm{ZFC}$ and Lean 4's type-theoretic universe hierarchy, Gödel's Second Incompleteness Theorem forbids any proof of their consistency within $\mathrm{ZFC}$.)*

---

## Sources

These cover the 2025–2026 status claims and recent results; classical theorems are cited by author and year in the text.

- [OpenAI: On the Navier–Stokes Millennium Prize Problem](https://openai.com/index/navier-stokes-solution/) (September 8, 2026)
- [Science News: AI may have solved one of math's biggest puzzles, raising controversy](https://www.sciencenews.org/article/ai-math-puzzle-navier-stokes-openai)
- [Bastounis, Circelli and Hansen: Navier–Stokes lost in translation](https://arxiv.org/abs/2610.08144) (October 6, 2026)
- Tristan Buckmaster and Levent Alpöge: unforced 3D Navier–Stokes finite-time blowup preprint and Lean 4 formalization (November 20, 2026)
- [Yang–Mills Working Group: Assessment of OpenAI's 4D Wilson Lattice Scaling-Limit Formalization](https://github.com/yang-mills-group/YM) (November 10, 2026)
- [A Claimed Proof of the Riemann Hypothesis in 17 Million Lines of Lean: What Has Been Checked, and What Has Not](https://akmaier.substack.com/p/a-claimed-proof-of-the-riemann-hypothesis) (status as of November 22, 2026)
- [Michael Rubinstein: Exposition and verification of the Alpöge–Claude proof](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/) (November 2026)
- [Anthropic: Research note on the Riemann zeta function](https://www.anthropic.com/research/riemann-zeta) (August 10, 2026)
- [Quanta Magazine: AI Proved the Quasi-Riemann Hypothesis. What Happens Now?](https://quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019) (October 2026)
- [OpenAI Math GitHub Repository (`openai/math`)](https://github.com/openai/math) (October 2026)
- [LANA Project: First interim report on formalizing IUT in Lean](https://ncatlab.org/nlab/files/LANAProject-Report-July2026.pdf) (July 16, 2026)
- Matt Broe: *The Tate conjecture for abelian fourfolds over finite fields* (August 2026)
- Nathaniel Craig: *A gauge-invariant measure for lattice chiral fermions* (October 2026)
- John Bostanci, Jonas Haferkamp, Chinmay Nirkhe and Mark Zhandry: *A classical oracle separation of QMA and QCMA* (STOC 2026 Best Paper)
- Michael Davis, Kyle Hayden, Jingyin Huang, Daniel Ruberman and Nathan Sunukjian: *Exotic aspherical 4-manifolds* (*Annals of Mathematics*, September 2026)
- [Wolfgang Lück: Survey on the Farrell–Jones Conjecture](https://arxiv.org/abs/2507.11337) (July 2025)
- [Siniša Slijepčević: Positivity of metric entropy of the standard map at large parameters](https://arxiv.org/abs/2611.09361) (November 6, 2026)
- [Jacob Bedrossian, Michele Coti Zelati, Samuel Punshon-Smith and Franziska Weber: A sufficient condition for the Kolmogorov 4/5 law for stationary martingale solutions to the 3D Navier–Stokes equations](https://arxiv.org/abs/1803.09695) (2019)
- [Kartik P. Iyer, Theodore D. Drivas, Gregory L. Eyink and Katepalli R. Sreenivasan: Anomalous dissipation on the periodic torus](https://arxiv.org/abs/2504.13298) (2025)
- [Wang and Zahl: Volume estimates for unions of convex sets, and the Kakeya set conjecture in three dimensions](https://arxiv.org/abs/2502.17655) (February 2025)
- W. Hugh Woodin: *The $\mathrm{AD}^+$ duality program, the $\mathrm{HOD}$ conjecture, and the $\mathrm{Ultimate}\text{-}L$ conjecture* (*Japan Journal of Mathematics*, August 2026)
- Juan P. Aguilera, Joan Bagaria and Philipp Lücke: *Exacting and ultraexacting cardinals and $V \neq \mathrm{HOD}$* (2025)
- [Science News: A human set a new mathematical record. Then AI came for it](https://www.sciencenews.org/article/human-math-record-twin-primes-openai)
- [Strings 2000: Ten physics problems for the next millennium](https://preskill.caltech.edu/millennium.html)
- [Metaculus: When will an AI system solve a Millennium Prize Problem?](https://www.metaculus.com/questions/28536/when-will-ai-solve-a-millennium-problem) (community forecast, accessed December 2026)
- [Alpöge: Formalization of Langlands reciprocity and GRH for $\mathrm{GL}_n$ (`constantterm/gln`)](https://github.com/constantterm/gln) (December 29, 2026)
- [Andrew Sutherland: Independent Lean verification checks for `constantterm/gln`](https://math.mit.edu/~drew/gln/) (December 2026)
- [Michael Rubinstein: Reading guide to `constantterm/gln`](https://www.math.uwaterloo.ca/~mrubinst/langlands_gln/) (December 2026)
- [OpenAI: Strong Birch–Swinnerton-Dyer conjecture and abelian varieties over number fields (Family 387)](https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026) (December 25, 2026)
- [Andrew Sutherland: Independent Lean verification checks for OpenAI full BSD (`full-bsd`)](https://math.mit.edu/~drew/full-bsd/) (December 2026)
- [Wolfgang Lück and Thomas Schick: Perspectives concerning the conjectures of Bost, Baum–Connes, Farrell–Jones, and Novikov, and the Stable Gromov–Lawson–Rosenberg Conjecture](https://arxiv.org/abs/2612.09636) (December 2026)
- [OpenAI: Vacuum gravitational collapse I: Failure of weak and strong cosmic censorship in vacuum (Family 390)](https://github.com/openai/math/tree/main/preprints/Vacuum-gravitational-collapse-I-Failure-of-weak-and-strong-cosmic-censorship-in-vacuum-December-30-2026) (December 30, 2026)
- [OpenAI: Robust blowup in unforced 3D Navier–Stokes IV: Stability of a self-sustaining cascade (Family 388)](https://github.com/openai/math/tree/main/preprints/Robust-blowup-in-unforced-3D-Navier-Stokes-IV-Stability-of-a-self-sustaining-cascade-December-28-2026) (December 28, 2026)
- [OpenAI: The arithmetic tensor curve, table of papers (Family 389)](https://github.com/openai/math/blob/main/preprints/The-arithmetic-tensor-curve-December-30-2026/guide/README.md) (December 30, 2026)
- [Levent Alpöge and Tristan Buckmaster: Finite-time blow-up for the Navier–Stokes equations, with certificate and checking program](https://github.com/tristanbuckmaster/navier-stokes) (version of January 1, 2027)
