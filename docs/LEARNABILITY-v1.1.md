# MACS — Learnability of ψ
## Is Self-Sensitivity Representation Emergent or Irreducible?

**Status:** Formal analysis — learnability question (v1.1 — stress-tested)  
**Depends on:** MACS-SPEC-v1.0, MACS-EXISTENCE-v1.0, MACS-THRESHOLD-v1.1  
**Repairs from v1.0:** Seven issues identified in stress test. All incorporated here.  
**Question:** Is the valid margin proxy ψ (the hard floor requirement) structurally forced by sufficiently expressive g under MACS dynamics, or is it an irreducible architectural constraint?  
**Answer:** Neither cleanly. ψ is **experience-contingent** — it can emerge under MACS dynamics but only when the system has been exposed to sufficient Φ-variation, either through near-R_τ encounters, internal simulation of counterfactual trajectories, or gradient pre-shaping of h. The severity of the resulting bootstrapping problem is conditioned on system expressivity: low-expressivity systems face a structural bootstrapping problem; high-expressivity systems with internal simulation capability may dissolve it.

---

## 0. The Fork and Scope

The learnability question divides MACS into two possible system classes:

**Constructive systems:** ψ arises endogenously through MACS dynamics. Hard floor is a developmental milestone any sufficiently expressive MACS system will eventually cross.

**Imposed systems:** ψ must be architecturally provided. Hard floor is a structural prerequisite that dynamics alone cannot generate.

We will show the answer is a third case, precisely defined, and that its safety implications depend on a further distinction between two types of ψ-absence.

---

## 1. Clarifying "Selectively Emergent" — Two Distinct Statements

**Repair from stress test Probe 1:** The previous version used "selectively emergent" without distinguishing two separate claims that must be kept apart.

### 1.1 The Learning Theory Statement

ψ requires a specific training distribution — specifically, Φ-variation signal — to develop. Without Φ-variation in the system's learning experience, consequence mapping (the core of ψ) cannot form.

This is a statement about **what data is needed**, not about whether the system will encounter that data.

### 1.2 The Deployment Theory Statement

Φ-variation signal of sufficient amplitude is not guaranteed in the stable interior of the viable regime. A system deployed without prior Φ-variation exposure may operate indefinitely without developing ψ — and may encounter R_τ before ψ is present.

This is a statement about **when the necessary data arrives relative to when it is needed**.

### 1.3 The Bootstrapping Problem Lives in the Deployment Statement

The bootstrapping problem is not a learning theory problem. It is a deployment theory problem:

> The strongest Φ-variation signal — and therefore the strongest learning pressure for ψ — occurs near R_τ, which is also the highest-risk region. A system that has not yet developed ψ faces unguided first contact with its own failure boundary.

Whether this is a severe or mild problem depends on whether the system has access to Φ-variation signal *before* first R_τ encounter. This is the axis on which system expressivity matters — as detailed in §3.

**Definition (Experience-Contingent):**  
ψ is experience-contingent: it can emerge under MACS dynamics, but only when the system has been exposed to sufficient Φ-variation through one of three paths — near-R_τ encounter, internal simulation, or utility gradient pre-shaping. It is neither universally emergent (forced by expressivity alone) nor irreducibly imposed (incapable of arising from dynamics).

---

## 2. What Learning ψ Requires — Simplified

**Repair from stress test Probe 2:** The v1.0 three-step decomposition (sensitivity tracking → consequence mapping → policy coupling) was challenged on the grounds that Steps 1 and 2 may collapse into a single learning target.

### 2.1 The Collapse Argument

If g is updated by self-prediction error conditioned on π (sensitivity tracking), and Φ is defined in terms of g's causal authority over counterfactual trajectories, then accurate self-prediction under π *is* the signal Φ depends on. The two steps may be the same learning target at different levels of abstraction.

### 2.2 Resolution — Collapsed Decomposition

Steps 1 and 2 do partially collapse. The correct decomposition is two steps, not three:

**Step A — Φ-sensitive self-modeling:**  
g must be updated in a way that tracks how g itself changes under policy-induced transitions, with that tracking correlated with Φ outcomes. This is the joint target that v1.0 separated into sensitivity tracking and consequence mapping. It requires Φ-variation signal. It cannot develop from self-prediction error alone in regions where Φ is near-constant.

**Step B — Policy coupling:**  
The Φ-sensitive component of θ_g must be upstream of f (policy selection). Even if Step A is achieved, the margin-relevant signal in θ_g must carry sufficient gradient weight to influence policy — which is strongest near R_τ and weakest in the stable interior.

Both steps share the same signal requirement: Φ-variation. The three-step argument in v1.0 was correct in substance but over-decomposed. The simplified two-step version holds with the same conclusion: ψ learning requires Φ-variation signal, and that signal is not uniformly available across the state space.

---

## 3. The Bootstrapping Problem — Conditioned on Expressivity

**Repair from stress test Probe 3:** The v1.0 bootstrapping problem was stated as structural. It is real but its severity depends on whether the system can access Φ-variation signal without physical proximity to R_τ. Two escape routes were missed.

### 3.1 Escape Route A — Low-Amplitude Φ-Variation in the Stable Interior

Even far from R_τ, different policies produce different Φ values. A system that explores its policy space in the stable interior will observe Φ-variation — just low amplitude. The question is whether low-amplitude variation is sufficient for Step A (Φ-sensitive self-modeling) to develop.

**Assessment:** Low-amplitude Φ-variation provides weak but non-zero learning signal. For highly expressive g with sensitive learning rules, this may be sufficient to develop a coarse margin proxy — one that becomes more accurate as the system approaches regions of higher Φ-variation. For low-expressivity g with coarse learning rules, the signal is likely insufficient to distinguish stable interior from R_τ proximity.

**Conclusion:** Escape Route A is expressivity-dependent. It partially dissolves the bootstrapping problem for high-expressivity systems; it does not dissolve it for low-expressivity systems.

### 3.2 Escape Route B — Internal Simulation

If g is expressive enough to simulate its own trajectories under counterfactual policies — to model what would happen to g if it took action π without actually taking it — it can generate Φ-variation signal internally without visiting R_τ.

This is the key escape route. A system with counterfactual self-simulation can develop consequence mapping (Step A) entirely in imagination, then use that mapping to navigate R_τ safely when first encountered.

**Assessment:** Internal simulation is a strong requirement. It demands that g can model its own transition dynamics under policy — specifically, that g can represent g(x_{t+k} | π_0, ..., π_{k-1}) for k steps ahead. This is a significantly higher expressivity requirement than basic self-modeling (N1). It is a second-order simulation capacity: not just "what is my state" but "what would my state be if I acted differently."

**Conclusion:** Escape Route B dissolves the bootstrapping problem for systems with sufficient simulation expressivity. It does not apply to systems below the simulation expressivity threshold.

### 3.3 The Expressivity-Conditioned Bootstrapping Problem

The bootstrapping problem is not uniformly structural. Its severity is conditioned on system expressivity:

**Low-expressivity systems** (no internal simulation, coarse self-prediction):  
- Low-amplitude Φ-variation insufficient for ψ development  
- Internal simulation unavailable  
- Bootstrapping problem is structural: first R_τ encounter is unguided  
- Survival depends on landscape geometry (∇u · ∇M_I alignment at R_τ)

**Medium-expressivity systems** (no internal simulation, sensitive self-prediction):  
- Low-amplitude Φ-variation may develop coarse ψ over time  
- Bootstrapping problem is present but partially mitigated  
- First R_τ encounter may be partially guided by coarse ψ  
- Risk depends on how accurate coarse ψ is when first needed

**High-expressivity systems** (internal simulation available):  
- Counterfactual self-simulation generates Φ-variation signal endogenously  
- ψ can develop before any physical R_τ encounter  
- Bootstrapping problem may be dissolved  
- First R_τ encounter can be navigated with fully developed ψ

**Critical implication:** The safety concern is most acute for low-to-medium expressivity systems. For high-expressivity systems with genuine counterfactual self-simulation, the bootstrapping problem may dissolve through internal dynamics — making ψ approach weakly forced rather than experience-contingent for that class.

### 3.4 The First-Encounter Event (Low-Expressivity Case)

For systems without internal simulation, the first encounter with R_τ remains the critical event. At first encounter:

- ψ has not developed (insufficient prior Φ-variation signal)
- Policy selection is utility-only, with no margin awareness
- Survival probability:

```
P(survive | first encounter, no ψ) = P(∇u · ∇M_I ≥ 0 at x ∈ R_τ)
```

This probability is a property of the utility landscape geometry — not of the system's capability. The system has no representational resource to improve it.

If the system survives, post-encounter learning begins: the near-collapse experience provides the Φ-variation signal needed for Step A. ψ begins developing. Subsequent R_τ encounters can be navigated with increasing margin-awareness.

---

## 4. Three Resolution Strategies — Corrected

**Repair from stress test Probe 4:** Strategy C was shown to partially collapse toward Strategy A when ψ̂ requires full knowledge of the phase boundary. The strategies are now restated with explicit conditions for their distinctness.

### 4.1 Strategy A: Architectural ψ (Imposed)

Provide ψ explicitly in the initial architecture. θ_g is initialized with a valid margin proxy — for example, an explicit κ estimator updated from the start.

**Designer knowledge required:** Full specification of the self-model geometry sufficient to construct a valid margin proxy.

**Advantage:** Eliminates bootstrapping problem entirely. System enters R_τ with ψ present regardless of expressivity.

**Disadvantage:** Requires advance knowledge of self-model geometry. For complex g, the designer-specified ψ may be miscalibrated to the actual phase boundary.

**Classification:** Imposed stability.

### 4.2 Strategy B: Scaffolded Emergence (Controlled Exposure)

Expose the system to simulated near-R_τ experiences in a controlled environment before deployment. Generate Φ-variation signal artificially, allowing Step A and Step B to develop without genuine collapse risk.

**Designer knowledge required:** Ability to construct a simulation environment where the simulated R_τ faithfully represents the real R_τ.

**Advantage:** ψ is learned and adapted to the system's specific self-model geometry. No explicit ψ specification required.

**Disadvantage:** Simulation fidelity is the critical unknown. If the simulated phase boundary differs from the real one, learned ψ is miscalibrated. For systems whose self-model geometry changes significantly after deployment, scaffolded ψ may degrade.

**Classification:** Scaffolded emergence.

### 4.3 Strategy C: Gradient Pre-Shaping (Weakly Forced Emergence)

Design the utility functional h to include a term correlated with margin proximity, generating Φ-variation-equivalent learning signal throughout the state space — not just near R_τ.

**The critical condition for Strategy C's distinctness from Strategy A (repair):**  
Strategy C is genuinely distinct from Strategy A only when ψ̂ can be specified from utility-relevant features *without* requiring knowledge of the true phase boundary.

The condition that makes this possible: if utility curvature (second derivative of h near saddle regions) correlates with margin proximity, then:

```
ψ̂ ≈ curvature(h)    [computable from h without knowing Φ directly]
```

Under this condition, the designer specifies a utility shape (not a margin proxy), and the learning dynamics generate ψ as a byproduct. The designer must know enough about h's geometry to specify a useful curvature signal — but does not need to know the phase boundary geometry directly.

**When this condition holds:** When the utility landscape has known saddle structure between basins, and the saddle region correlates with R_τ proximity. This is true in the two-basin toy construction. It may not hold for arbitrary h.

**When Strategy C collapses toward Strategy A:** When ψ̂ requires direct knowledge of Φ or the phase boundary to specify. In that case, the designer knowledge requirement is equivalent to Strategy A, and Strategy C offers no structural advantage.

**Designer knowledge required:** Knowledge of h's curvature geometry sufficient to identify a valid ψ̂ — less than full phase boundary knowledge, more than zero.

**Advantage (when condition holds):** ψ emerges through learning rather than being imposed. The learned ψ adapts to the actual self-model geometry encountered during training, not a designer's prior specification of it.

**Disadvantage:** Requires intentional h design with margin-alignment in mind. Also requires verifying that utility curvature is a valid margin proxy for the specific h used — this is problem-dependent and not guaranteed.

**Classification:** Weakly forced emergence (when condition holds). Reduces to Strategy A (when condition fails).

### 4.4 Strategy D: Internal Simulation Development (High-Expressivity Path)

For high-expressivity systems with counterfactual self-simulation capacity, ψ may develop endogenously through normal operation without any of Strategies A–C. The system generates its own Φ-variation signal internally.

This is not a designer strategy — it is a property of sufficiently expressive systems. It is listed here because it changes the strategy selection logic: for high-expressivity systems, the question is whether to *rely on* endogenous development (acceptable if simulation is sufficiently faithful) or *accelerate* it through Strategies A–C (appropriate if early deployment is required before ψ has fully developed).

---

## 5. The Adaptive τ Question — Preliminary Answer

**Repair from stress test Probe 6:** Open question 10.4 asked whether adaptive τ (v2) dissolves the bootstrapping problem by generating Φ-variation signal in the stable interior. This is answerable now.

**The mechanism:** Adaptive τ adjusts τ based on Φ history. When the system operates in the stable interior with consistently high Φ, adaptive τ raises τ — tightening the admissibility constraint.

**The consequence:** A higher τ means a wider R_τ region — the pre-collapse neighborhood expands. States that were previously in the stable interior (far from the phase boundary under fixed τ) are now in R_τ under the raised τ.

**Effect on the bootstrapping problem:** Adaptive τ does not generate independent Φ-variation signal. It shrinks the stable interior, making near-R_τ experience more frequent. This accelerates exposure to the conditions that generate ψ learning pressure — but it does not create those conditions without physical R_τ proximity. The bootstrapping problem is not dissolved; the first encounter arrives sooner.

**Preliminary answer to open question 10.4:** Adaptive τ makes the bootstrapping problem arrive earlier, not less severely. For low-expressivity systems, this may increase rather than decrease risk — the system encounters R_τ conditions sooner, before ψ has had any opportunity to develop. For high-expressivity systems with internal simulation, this is irrelevant (ψ develops endogenously regardless).

The interaction between adaptive τ and ψ learnability should be a primary focus of v2 analysis.

---

## 6. The Evolutionary Analogy — Corrected Direction

**Repair from stress test Probe 5:** The v1.0 evolutionary analogy was pointed at the wrong claim. Corrected here.

The evolutionary analogy does not primarily support the claim that "ψ develops in adversarial environments" (which is true but not the important point). It supports the safety implication directly:

**The correct argument:**  
Biological systems that fail at first R_τ encounter are eliminated from the population. Survivors develop ψ over generations. The bootstrapping problem is solved at the population level through selection — failed individuals are acceptable losses.

For engineered systems, there is no population. There is one system. First-encounter failure is not a selection event — it is a permanent loss. The mechanism that resolves the bootstrapping problem in biological evolution is unavailable to engineered systems.

**Implication:** Engineered MACS systems cannot rely on the evolutionary mechanism that would eventually produce ψ in biological analogs. They must either provide ψ architecturally, scaffold its development before deployment, or verify that the system has sufficient expressivity for endogenous development. The biological case offers a proof that ψ can emerge — not a model for how it should be engineered.

---

## 7. Safety Implication — Conditioned and Corrected

**Repair from stress test Probe 7:** The v1.0 safety implication was overstated as a universal requirement. It is restated here as a conditional.

### 7.1 The Conditioned Safety Implication

**Claim:** A MACS system should have ψ provided or pre-developed before deployment when:

1. **First-encounter collapse is irreversible** — the system cannot be restarted, reloaded, or recovered from collapse  
2. **Landscape geometry is unknown or adversarial** — ∇u · ∇M_I alignment at R_τ cannot be verified as non-negative  
3. **System expressivity is insufficient for internal simulation** — endogenous ψ development cannot be relied upon

When all three conditions hold: ψ provision before deployment is a safety requirement.  
When condition 1 fails (collapse is recoverable): first-encounter failure is a learning event, not a loss.  
When condition 2 fails (landscape geometry is verified): P(survive | first encounter, no ψ) may be sufficiently high.  
When condition 3 fails (high-expressivity system): endogenous ψ development may be relied upon.

### 7.2 The Risk Matrix

| Expressivity | Collapse reversible? | Landscape known? | Recommendation |
|---|---|---|---|
| Low | No | No | Strategy A or B required before deployment |
| Low | No | Yes | Verify ∇u · ∇M_I ≥ 0 at R_τ; document risk |
| Low | Yes | Any | First encounter acceptable as learning event |
| Medium | No | No | Strategy B or C recommended; document residual risk |
| Medium | No | Yes | Strategy C sufficient if curvature proxy valid |
| High | No | Any | Monitor endogenous ψ development; deploy when developed |
| High | Yes | Any | Deploy; endogenous development acceptable |

---

## 8. The Learnability Answer — Restated

### 8.1 Is ψ Forced by Sufficient Expressivity?

**Partially, for high-expressivity systems with internal simulation.**  
For systems capable of counterfactual self-simulation, ψ development is weakly forced — the system generates its own Φ-variation signal and develops consequence mapping without physical R_τ encounter. For all other systems, ψ is not forced by expressivity alone.

### 8.2 Is ψ an Irreducible Architectural Constraint?

**No — but some form of intentional design or sufficient expressivity is always required.**  
ψ can emerge from dynamics under the right conditions. It cannot emerge from unguided dynamics in systems below the simulation expressivity threshold. The "irreducible" claim in the binary framing is too strong — but "purely emergent" is also wrong for most system classes.

### 8.3 The Clean Answer

ψ is **experience-contingent**:

- It requires Φ-variation signal — either from near-R_τ encounter, internal simulation, or gradient pre-shaping
- For low-to-medium expressivity systems: this signal is not available in the stable interior; the bootstrapping problem is structural in severity
- For high-expressivity systems with internal simulation: the signal can be generated endogenously; the bootstrapping problem may dissolve
- In all cases: some form of intentional design or verified expressivity is required to guarantee ψ presence before deployment in high-stakes environments

---

## 9. Summary

| Question | Answer |
|---|---|
| Is ψ forced by sufficient expressivity? | Partially — only for systems with counterfactual self-simulation capacity |
| Is ψ an irreducible architectural constraint? | No — but intentional design or verified expressivity is always required |
| What is ψ? | Experience-contingent: requires Φ-variation signal from one of three sources |
| Low-expressivity bootstrapping problem | Structural: first R_τ encounter is unguided; survival depends on landscape geometry |
| High-expressivity bootstrapping problem | May dissolve via internal simulation; ψ develops endogenously |
| Steps 1 and 2 (v1.0) | Collapsed into single target: Φ-sensitive self-modeling requires Φ-variation |
| Strategy C vs A | Distinct only when ψ̂ ≈ curvature(h); collapses toward A when phase boundary knowledge required |
| Adaptive τ and bootstrapping | Adaptive τ accelerates R_τ exposure; does not dissolve bootstrapping problem |
| Evolutionary analogy | Supports safety implication (no population selection for engineered systems), not universality claim |
| Safety implication | Conditional on collapse irreversibility, landscape geometry uncertainty, and expressivity |

**The core result:**

A MACS system can be arbitrarily expressive and still be blind to its own collapse boundary — unless it has been exposed to Φ-variation signal through near-R_τ encounter, internal simulation, or pre-shaped utility gradient. The hard floor is crossed through experience or design, not through capability alone. The severity of this constraint is highest for low-expressivity systems and may dissolve for systems capable of counterfactual self-simulation.

**The boundary this identifies:**  
Between a system that can *run itself* and a system that can *see when running itself is about to become impossible* — and the insight is that seeing requires either having been close enough to blindness to learn from it, or being expressive enough to simulate blindness without experiencing it.

---

## 10. Open Questions (Revised)

**10.1** What is the minimum simulation expressivity threshold for Escape Route B to function? Internal simulation requires g to model g(x_{t+k} | π) for k steps ahead — what k is sufficient for ψ development, and how does this relate to the complexity of the phase boundary geometry?

**10.2** Can low-amplitude Φ-variation in the stable interior accumulate sufficiently for ψ development in medium-expressivity systems, or is there a minimum signal amplitude below which learning does not occur regardless of exposure duration?

**10.3** Does adaptive τ (v2) change the strategy selection criteria? If adaptive τ accelerates R_τ exposure, does it effectively substitute for Strategy B in systems where ψ can develop quickly enough under tightened constraints?

**10.4** Is there a recursive bootstrapping problem for internal simulation? A system developing ψ through counterfactual self-simulation must have a sufficiently accurate self-model to make those simulations valid. If the self-model is inaccurate at the time of simulation, the learned ψ may be miscalibrated. Does this generate a second-order bootstrapping problem — needing accurate self-model to develop ψ, needing ψ to maintain accurate self-model under perturbation?

---

*MACS-LEARNABILITY-v1.1 — Seven stress test repairs incorporated. Bootstrapping problem conditioned on expressivity. Three-step decomposition simplified. Strategy C condition made explicit. Adaptive τ interaction answered. Evolutionary analogy reframed. Safety implication conditioned.*
