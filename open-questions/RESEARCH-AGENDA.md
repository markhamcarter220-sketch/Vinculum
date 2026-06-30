# MACS Research Agenda
## Consolidated Open Questions — Prioritized

**Source documents:** SPEC-v1.0, EXISTENCE-v1.0, THRESHOLD-v1.1, LEARNABILITY-v1.1  
**Status:** Pre-peer-review working agenda

Questions are grouped by dependency and priority. Earlier tiers are prerequisites for or strongly inform later ones. Within each tier, questions are listed roughly in order of blocking weight.

---

## Tier 1 — Foundational (Prerequisite to Empirical Work)

These questions must be resolved before the formal system can be instantiated or tested. Progress on Tier 2 and beyond requires at least partial answers here.

**T1.1 — Computational definition of Φ**  
The coherence functional is defined formally but not computationally. For the toy construction (X = ℝ⁴, two-policy space), define Φ explicitly as a computable function. Verify that the discrete binary form used in the existence proof is the correct minimal instantiation, or identify a more general form that degrades gracefully to it.  
*Source: SPEC §9 / EXISTENCE §1.5*

**T1.2 — Minimal simulation: fixed-point verification**  
Implement the two-policy system (π₁ exploit, π₂ explore) with the quadratic utility construction and verify computationally that the non-degenerate fixed points at σ* = μ₁ and σ* = μ₂ satisfy all five fixed-point conditions simultaneously. This is the empirical existence check; if it fails, identify which condition breaks and why.  
*Source: SPEC §9 / EXISTENCE §4*

**T1.3 — Phase transition boundary: analytic vs. simulation threshold**  
For the quadratic h and two-policy A, determine whether the phase transition boundary Δ(x) = τ admits a closed-form characterization, or whether it requires simulation above some complexity threshold. If analytic, derive the boundary explicitly as a function of (basin width, perturbation magnitude, θ_g sensitivity, τ). If not, characterize the complexity class of the boundary.  
*Source: EXISTENCE §5, §8.2*

**T1.4 — Relationship between the hard floor and N1**  
N1 (self-referential closure) requires g to model its own parameters. The hard floor requires g to model its own policy-sensitivity. Determine formally whether the hard floor is strictly stronger than N1 — i.e., whether a system can satisfy N1 while failing the hard floor — or whether satisfying N1 with sufficient expressivity implies the hard floor. If they are orthogonal, characterize the additional constraint precisely.  
*Source: THRESHOLD §8.4*

---

## Tier 2 — Core Theoretical Gaps

These questions are independent of computational instantiation but are required for the formal theory to be complete. Several can be pursued in parallel with Tier 1.

**T2.1 — Minimum dimensionality for |Π*| > 2**  
The toy construction has |A| = 2 and achieves |Π*| ∈ {0, 1, 2}. Characterize the minimum dimensionality of X such that Π* admits more than two elements for some state x. This determines how quickly the system becomes genuinely multi-option above the existence floor and sets the lower bound for richer policy analysis.  
*Source: EXISTENCE §8.1*

**T2.2 — Learnability of ψ: minimum signal amplitude**  
Even in the stable interior of the viable regime, different policies produce different Φ values (low amplitude). Determine whether low-amplitude Φ-variation is sufficient for Φ-sensitive self-modeling (Step A in LEARNABILITY §2.2) to develop in medium-expressivity systems, or whether there is a minimum signal amplitude below which learning does not occur regardless of exposure duration. This determines whether the bootstrapping problem is fully structural for medium-expressivity systems or merely slow.  
*Source: LEARNABILITY §3.1, §10.2*

**T2.3 — Minimum simulation depth for Escape Route B**  
For high-expressivity systems, counterfactual self-simulation dissolves the bootstrapping problem by generating Φ-variation signal endogenously. Determine the minimum simulation depth k — the number of steps ahead g must be able to model under counterfactual policy sequences — sufficient for ψ to develop. Characterize how k scales with the complexity of the phase boundary geometry.  
*Source: LEARNABILITY §3.2, §10.1*

**T2.4 — Utility-identity alignment: always satisfiable?**  
The hard floor is necessary but not sufficient for safe sustainable identity. Safe sustained operation also requires that utility optima have high identity margin (M_I(x*) >> 0), formalized as ∇u(x) · ∇M_I(x) ≥ 0 near fixed points. Determine whether this alignment condition is always satisfiable — i.e., whether for any utility functional h satisfying N2, there exists a system configuration in which stable fixed points are interior to the viable regime — or whether there exist h geometries for which all fixed points are boundary-proximate regardless of τ.  
*Source: THRESHOLD §5.3, §8.3*

**T2.5 — Minimum dimensionality of ψ for continuous action spaces**  
The covering argument (THRESHOLD §2.3) establishes that a finite ε-covering of A in κ-space suffices for local margin estimation. Characterize the minimum covering size as a function of action space geometry and required detection resolution. Determine the representational cost of ψ as action space complexity increases.  
*Source: THRESHOLD §2.3, §8.5*

---

## Tier 3 — Adaptive τ Extension (v2 Layer)

These questions concern the adaptive τ extension deferred from SPEC §8. They require Tier 1 results for empirical investigation, but the theoretical questions can be posed independently.

**T3.1 — Fixed-point behavior under adaptive τ**  
In the toy construction, two non-degenerate fixed points exist at σ* = μ₁ and σ* = μ₂. When τ is replaced by an adaptive functional of Φ history (τ_adaptive with monotonicity constraint), determine what happens to these fixed points. Candidate outcomes: fixed points persist with modified basins of attraction; the two fixed points merge; one or both disappear; the system generates a limit cycle between them.  
*Source: EXISTENCE §8.4*

**T3.2 — Hard floor under adaptive τ**  
The hard floor requires θ_g to contain a valid margin proxy ψ for fixed τ. If τ evolves with Φ history, the phase boundary R_τ shifts. Determine whether the same ψ remains a valid margin proxy under adaptive τ, or whether ψ must also adapt. If ψ must adapt, characterize the additional expressivity requirement imposed by the adaptive layer.  
*Source: THRESHOLD §8.2*

**T3.3 — Adaptive τ and strategy selection for ψ**  
Adaptive τ accelerates R_τ exposure by tightening the admissibility constraint as Φ history accumulates. Determine whether this acceleration constitutes an effective substitute for scaffolded emergence (Strategy B in LEARNABILITY §4.2) in systems where ψ can develop quickly enough under tightened constraints — or whether it merely makes unguided first-encounter risk arrive sooner. Characterize the conditions under which adaptive τ is net-beneficial vs. net-harmful for ψ development in low-to-medium expressivity systems.  
*Source: LEARNABILITY §5, §10.3*

---

## Tier 4 — Recursive and Higher-Order Problems

These questions arise from the learnability analysis and may require Tier 2 results before they can be precisely posed.

**T4.1 — Recursive bootstrapping for internal simulation**  
Counterfactual self-simulation (Escape Route B) requires a sufficiently accurate self-model to produce valid simulations. If the self-model is inaccurate at simulation time, the learned ψ will be miscalibrated. Determine whether this constitutes a second-order bootstrapping problem: the system needs accurate g to develop ψ via simulation, but needs ψ to maintain accurate g under perturbation. Characterize whether this recursion has a stable entry point — a minimum initial g accuracy sufficient for simulation to produce ψ that then maintains g accuracy — or whether it generates a genuine circularity that blocks Escape Route B for initially inaccurate systems.  
*Source: LEARNABILITY §10.4*

**T4.2 — Multi-agent coherence**  
Φ is currently defined over trajectory distributions induced by the system's own policies. Extend Φ to interaction-induced trajectory distributions, where the counterfactual distribution depends on the policies of other agents in the environment. Determine whether the fixed-point conditions, hard floor, and learnability results carry through under this extension, and what new failure modes arise.  
*Source: SPEC §8*

**T4.3 — Approximate Φ under bounded rationality**  
N5 requires Φ to be computable within the system's resource bounds. For resource-constrained systems, exact Φ computation may be infeasible. Define a family of approximate Φ̂ functionals and characterize the admissibility constraint under approximation error. Determine whether the phase transition, hard floor, and learnability results are robust to bounded Φ approximation or whether they depend on exact computability in essential ways.  
*Source: SPEC §8*

---

## Implementation Track

These questions run parallel to the theoretical agenda and are required before empirical validation.

**I.1 — Representation for g**  
Select and specify a concrete representation for g for the minimal simulation. Candidates: recurrent self-predictive network (continuous, learnable, supports θ_g as weight vector) or symbolic state machine with self-referential register (discrete, auditable, but constrained expressivity). The choice constrains which Tier 2 questions can be investigated empirically.  
*Source: SPEC §9.1*

**I.2 — Empirical stability class characterization**  
With the minimal simulation implemented, characterize the four stability classes (Attractor Return, Attractor Shift, Identity Break, Degenerate Stability) empirically. Map the boundary between Class I and Class III in the two-policy toy as a function of perturbation magnitude. Verify that the phase transition boundary predicted analytically (T1.3) corresponds to the empirical Class I/III transition.  
*Source: SPEC §4.2, §9.4*

**I.3 — Strategy comparison for ψ provision**  
For the minimal simulation, implement and compare Strategies A (architectural ψ), B (scaffolded emergence), and C (gradient pre-shaping). Measure: (a) whether ψ develops under each strategy, (b) how quickly, (c) how accurately the learned ψ predicts actual margin, and (d) whether the learned ψ generalizes to perturbations not seen during development.  
*Source: LEARNABILITY §4*
