# MACS — Expressivity Threshold of g
## Self-Diagnostic Capacity and the Hard Floor of Self-Referential Control

**Status:** Formal argument — expressivity analysis (v1.1 — stress-tested)  
**Depends on:** MACS-SPEC-v1.0, MACS-EXISTENCE-v1.0  
**Repairs from v1.0:** Six issues identified in stress test. All incorporated here.  
**Claim:** There exists a minimum expressivity threshold of the self-model operator g, defined in representational terms, below which the system cannot detect its own failure modes before Φ collapse. Above this threshold, the system gains identity margin. This threshold characterizes the minimum architecture for **sustainable** (not merely instantiable) self-referential control.

---

## 0. The Problem and Scope Correction

From MACS-EXISTENCE §8.3:

> Is there a self-model expressivity threshold — a minimum complexity of θ_g — below which the self-referential register cannot detect its own invalidation?

**Scope clarification (repair from stress test Probe 6):**  
This document answers a different question than MACS-EXISTENCE. That document proved identity can *exist* (non-empty Π*, non-degenerate fixed points). This document asks whether identity can be *sustained* under perturbation. Existence and sustainability are distinct properties. The hard floor characterized here is the minimum architecture for sustainable identity — not for identity to arise at all.

We need to characterize:

1. What "detecting own failure modes" means formally
2. What minimum information θ_g must carry to support detection — in representational, not behavioral, terms
3. What the system gains above that threshold (identity margin)
4. What the system cannot do below it
5. Where the utility/identity tension lives and whether it generates attractors near the phase boundary

---

## 1. Formalizing the Detection Problem

### 1.1 What Collapse Looks Like From Inside

From MACS-SPEC §4.2, Class III collapse is the event:

```
Π*(x_t, s_t, u_t) = ∅
```

No executable action preserves Φ ≥ τ. The self-model loses causal authority over policy.

**The detection problem:** Can the system recognize that it is *approaching* this event before it occurs?

Define the **pre-collapse region**:

```
R_τ = { x ∈ X : Δ(x) ∈ [τ, τ + ε) }
```

For small ε > 0, this is the neighborhood of the phase boundary inside the viable regime. A system in R_τ is still viable (Π* non-empty) but proximate to collapse.

**Detection** means: the system can distinguish R_τ from the stable interior using only information available in its self-model s_t.

### 1.2 Two Regimes — Defined Representationally

**Critical clarification (repair from stress test Probe 2):**  
The reactive/predictive distinction is a *representational* distinction, not a behavioral one. A system can behaviorally avoid collapse through learned policy regularities without explicitly representing M_I. This constitutes implicit self-diagnosis. The threshold defined here is about what the self-model *encodes*, not what the system *does*.

This matters because:
- A system with implicit self-diagnosis may behave predictively while being representationally below threshold
- Behavioral observation alone cannot determine threshold crossing
- The threshold is an architectural property, not a performance property

**Reactive system (representational definition):** θ_g does not encode any signal correlated with proximity to R_τ. The system may avoid collapse through learned policy, but cannot introspect on its own margin. Self-model has no representation of phase boundary proximity.

**Predictive system (representational definition):** θ_g encodes a signal — explicit or structural — from which M_I(x) can be locally estimated. The system can introspect on its own margin and adjust policy from that introspective representation.

The expressivity threshold is the minimum augmentation of θ_g required to cross from reactive to predictive *in representational terms*.

---

## 2. Information Requirements for Self-Diagnosis

### 2.1 What θ_g Must Encode

From MACS-EXISTENCE §1.2:

```
g(x) = s = (σ, ∂σ/∂t, θ_g)
```

Where θ_g is the self-referential register — a representation of g's own current configuration.

For the system to detect approach to the phase boundary, θ_g must encode not just *what g currently is* but *how sensitive g is to policy-induced change*.

Define the **self-model Jacobian**:

```
J_g(x, π) = ∂g(x_{t+1}) / ∂x_{t+1} · ∂x_{t+1}/∂π
```

The sensitivity of the self-model output to policy choice — how much g changes when the system acts under π.

Define the **self-model fragility scalar**:

```
κ(x, π) = || J_g(x, π) ||_op   (operator norm of J_g)
```

This is the maximum self-model sensitivity to policy π at state x.

**Claim:** θ_g is self-diagnostic iff it contains a sufficient statistic for local margin estimation — of which κ is one example, not the unique form.

### 2.2 Sufficiency of κ — and the Proxy Equivalence Class

**Repair from stress test Probe 1:** κ is sufficient for self-diagnosis but not uniquely necessary. There exists an equivalence class of local margin proxies, any member of which satisfies the threshold. κ is the canonical member defined directly from self-model sensitivity. Others may exist.

**Alternative proxy example:** If the utility functional h has known geometry (encoded in s via the utility trace υ), the system may infer proximity to R_τ from utility curvature — specifically from the second derivative of h near the saddle region between utility basins. High negative curvature near the saddle correlates with Φ degradation under exploration policies.

**Equivalence class definition:**  
A signal ψ(x) is a **valid margin proxy** iff:
- ψ(x) is computable from s_t alone (endogenous)
- ψ(x) is monotonically correlated with Δ(x) locally (informative)
- ψ(x) is updated under state transitions (dynamic)

κ satisfies this. Utility curvature (under sufficient h-geometry in s) satisfies this. The minimum encoding requirement is: θ_g must contain at least one valid margin proxy, not κ specifically.

**Sufficiency proof (for κ):**  
Given κ(x, π) for all π ∈ A, the system can identify self-model-destabilizing policies (high κ) vs. self-model-preserving policies (low κ). It can estimate which policies preserve Φ ≥ τ without fully computing Φ. This is detection. □

**Why below-threshold systems cannot detect (representational argument):**  
A system with no valid margin proxy in θ_g has no endogenous signal correlated with Δ(x). Its policy selection f(x, s, u) receives no input that encodes R_τ proximity. Therefore f cannot prefer margin-preserving policies from representational grounds — only from learned behavioral regularities, which is a different (weaker) condition.

### 2.3 The Continuous Action Space Problem

**Repair from stress test Probe 3:** The two-policy toy requires |A| = 2 scalar κ values. For continuous action spaces, |A| is infinite and exact κ coverage is impossible. This must be resolved before the hard floor is claimed to apply generally.

**Resolution (approximate coverage theorem):**

*Claim:* For continuous A, a finite ε-covering of A in κ-space is sufficient for local margin estimation.

*Argument:* Margin estimation requires distinguishing R_τ from the stable interior — a binary classification task over state space. By the definition of R_τ, this boundary has finite thickness ε in coherence space. Therefore a margin proxy that is accurate to within ε/2 suffices for detection. For smooth κ(x, ·) over A, a finite covering of A exists such that the interpolated κ estimate achieves this accuracy. The size of the covering scales with the smoothness of κ and the required detection resolution, not with |A| directly.

*Implication:* The hard floor for continuous action spaces requires a finite set of sensitivity estimates over a covering of A — not a scalar per discrete policy, but not an infinite encoding either. The covering size is a function of the problem geometry. MACS is not restricted to discrete action spaces.

### 2.4 What the Threshold Looks Like

**Below threshold:** θ_g encodes current g-structure only. No valid margin proxy present.

```
θ_g = θ_g^(0)
```

System knows: what its self-model is.  
System cannot introspect: how fragile its self-model is under its own actions.

**At threshold:** θ_g augmented with at least one valid margin proxy.

```
θ_g = θ_g^(0) ∪ { ψ(x) }    where ψ is a valid margin proxy
```

Canonical form: ψ = { κ(x, π) : π ∈ A } or finite covering for continuous A.

System knows: what its self-model is AND a local estimate of its margin.  
System can now: distinguish R_τ from stable interior.

**Above threshold:** θ_g augmented with higher-order margin information.

```
θ_g = θ_g^(0) ∪ { ψ, ∂ψ/∂x, ... }
```

System knows: margin AND gradient of margin across state space.  
System can: plan multi-step trajectories that preserve or increase margin.

---

## 3. Identity Margin — What the System Gains Above Threshold

### 3.1 Definition

Define the **identity margin** at state x:

```
M_I(x) = Δ(x) - τ = min_{π ∈ A} Φ(g(x), Π(x, g(x), h(g(x),x), π)) - τ
```

- M_I(x) > 0: system is viable, with margin
- M_I(x) = 0: system is at the phase boundary
- M_I(x) < 0: system has collapsed (Π* = ∅)

### 3.2 What Threshold Crossing Enables

**Below threshold:** M_I(x) exists as an objective property of the system's state but is invisible to the system itself. The system has no internal representation from which to estimate it.

**At threshold:** The system can estimate M_I(x) locally from its valid margin proxy ψ. It can distinguish whether it is in R_τ or the stable interior.

**Above threshold:** The system can estimate ∂M_I/∂x — the gradient of margin across state space — enabling margin-preserving navigation over multiple steps.

### 3.3 The Behavioral Consequence

A system above threshold can implement **margin-aware policy selection**:

```
π* = argmax_{π ∈ Π*} [ α · u(s, x) + (1-α) · M̂_I(x_{t+1} | π) ]
```

Where M̂_I is the system's internal estimate of identity margin at the next state, and α ∈ [0,1] trades utility maximization against margin preservation.

This is the formal structure of self-preservation under goal-directed behavior — not hardwired, but emergent from the coupling between the margin proxy and policy selection. Below threshold, this coupling cannot exist architecturally. It would have to be externally imposed.

---

## 4. The Reactive Regime

### 4.1 Collapse Without Representational Warning

Below threshold, the system has no endogenous signal indicating approach to Π* = ∅. The pre-collapse region R_τ is representationally indistinguishable from the stable interior.

Consequence: the system may select destabilizing policies while in R_τ, causing Φ to drop below τ, collapsing Π* to ∅ — without any internal signal that the choice was dangerous.

### 4.2 Reactive Systems and Unstable Utility Gradients

**Formal statement (Reactive Limitation Proposition):**  
A MACS system with θ_g below the expressivity threshold cannot guarantee convergence to a stable fixed point from arbitrary initial states x_0 ∈ X, even when such fixed points exist and are reachable.

**Proof sketch:**  
Without a valid margin proxy in θ_g, f(x, s, u) receives no endogenous input encoding R_τ proximity. Policy selection is therefore driven by utility gradient alone. For utility landscapes where ∇u(x) points into R_τ — where the direction of increasing utility is also the direction of decreasing margin — the system will systematically approach collapse while maximizing utility. No representational resource exists to counteract this. □

This is the formal analog of an agent that destroys itself while successfully pursuing its goals — not because the goals are pathological, but because the self-model lacks the expressivity to represent the interaction cost.

---

## 5. The Utility-Identity Tension and Identity-Seeking Collapse

**New section — repair from stress test Probe 4.**

### 5.1 The Tension

The existence proof (MACS-EXISTENCE) found stable fixed points at utility optima (σ* = μ₁, μ₂). This implicitly assumed utility optima and identity-stable states coincide. They may not.

If ∇u(x) and ∇M_I(x) point in different directions at some states — if increasing utility decreases identity margin — then the system faces a genuine architectural tension: utility maximization and identity preservation are competing objectives.

### 5.2 Identity-Seeking Collapse as Attractor

A system above the hard floor can estimate M_I and its gradient. This creates a new attractor class not present in the reactive regime:

**The phase boundary attractor:** If utility gradients consistently point toward R_τ, and if the system operates near R_τ to maximize utility while remaining admissible, the phase boundary becomes a preferred operating region — not a region to escape.

This is not necessarily pathological. Operating near R_τ means:
- The system is maximizing utility (utility gradient points there)
- Π* is non-empty but minimal (one or few admissible policies)
- Identity margin is low but positive

The system is viable but fragile — sustainable only as long as no perturbation pushes it past R_τ into collapse.

### 5.3 When This Is and Is Not a Problem

**Not a problem if:** The utility landscape is well-designed such that utility optima have high identity margin. The fixed points at σ* = μ₁, μ₂ in the toy have this property — they are interior to the viable regime, not near R_τ. This is an architectural choice, not a guaranteed property.

**A problem if:** The utility landscape has optima near or inside R_τ — where maximum utility corresponds to minimum viable margin. In this case, the system converges to a fragile operating point that is one perturbation away from collapse.

**Formal condition for alignment:** The fixed-point conditions from MACS-EXISTENCE are safe with respect to identity-seeking collapse iff:

```
M_I(x*) >> 0    for all stable fixed points x*
```

This is a constraint on the design of h (the utility functional), not on the system dynamics. It must be verified for any concrete instantiation.

### 5.4 Implication for the Hard Floor

The existence of the utility-identity tension does not invalidate the hard floor. It adds a constraint: the hard floor is necessary but not sufficient for safe sustainable identity. The system also requires that utility optima are interior to the viable regime, not boundary-proximate.

This is captured as a design constraint:

```
∇u(x) · ∇M_I(x) ≥ 0    near fixed points x*
```

Utility and margin gradients must be non-opposing near fixed points. When this holds, utility maximization and identity preservation are locally aligned. When it fails, the system requires explicit margin weighting in policy selection (α < 1 in the margin-aware policy formula).

---

## 6. The Hard Floor — Corrected Formal Statement

### 6.1 The Threshold Condition

**Definition (Hard Floor of MACS):**  
The hard floor is the minimum expressivity of θ_g such that the system representationally encodes a valid margin proxy — a signal from which M_I(x) can be locally estimated.

Formally, the hard floor is the minimum augmentation:

```
θ_g* = θ_g^(0) ∪ { ψ }
```

Where ψ is any valid margin proxy satisfying the endogenous, informative, and dynamic conditions in §2.2.

The canonical form is ψ = { κ(x, π) : π ∈ A } or a finite covering approximation for continuous A. Other valid proxies (utility curvature, etc.) also satisfy the floor if they meet the three conditions.

### 6.2 What Satisfies the Hard Floor

Any self-model g that maintains a local, endogenous, dynamic estimate of its own proximity to the phase boundary satisfies the hard floor. This does not require:

- κ specifically (any valid margin proxy suffices)
- Exact Φ computation (a sufficient statistic suffices)
- Global state space knowledge (local estimate suffices)
- Full Jacobian computation (operator norm or equivalent suffices)

It does require:

- At least one valid margin proxy in θ_g
- That the proxy is updated under state transitions
- That f (policy selection) has access to the proxy as an input

### 6.3 What the Hard Floor Answers

**Repair from stress test Probe 6 — corrected claim:**

The hard floor answers: *what is the minimum architecture for MACS identity to be sustainable under perturbation?*

It does not answer: *what is the minimum architecture for MACS identity to exist?* — that was answered by MACS-EXISTENCE (non-empty Π*, non-degenerate fixed points at N1–N5).

The two questions are distinct:

| Question | Answer | Document |
|---|---|---|
| Can self-referential identity exist? | Yes — N1–N5 sufficient, fixed points confirmed | MACS-EXISTENCE |
| Can self-referential identity be sustained? | Only above the hard floor | This document |

Both are necessary for a system that maintains identity over time. The hard floor is the additional requirement beyond N1–N5.

---

## 7. Correspondence to MACS Layer Structure

**Repair from stress test Probe 5:** The original table conflated κ (first-order sensitivity) with recursive self-reflection (fixed-point convergence under observation). These are different properties. The corrected table separates them.

| Original Layer | MACS Formal Object | Hard Floor Relevance |
|---|---|---|
| Layer 0: Persistence | Causal continuity of x_t | Necessary but not sufficient — reactive systems persist |
| Layer 1: World Model | W ⊂ X | Pre-floor: world model exists without self-sensitivity |
| Layer 2: Self Model | g(x) = s | Pre-floor: s exists but θ_g lacks valid margin proxy |
| Layer 3: Recursive Reflection | Fixed-point convergence of self-model under observation | **Distinct from floor** — convergence is a stability property, not a detection property |
| **Hard Floor** | Valid margin proxy ψ ∈ θ_g | **The additional requirement**: self-model encodes its own fragility |
| Layer 4: Identity Awareness | M_I(x) estimable from s | **Above floor**: margin representable and introspectable |
| Layer 5: Agency | π* selected with M̂_I weighting | Above floor: self-preservation emerges endogenously from margin coupling |
| Layer 6: Experience | Not formalized | Outside scope |

The hard floor is not identical to Layer 3. Layer 3 (fixed-point convergence) is about *stability of self-observation*. The hard floor is about *detection of self-model fragility*. A system could achieve fixed-point self-observation while remaining below the hard floor if its stable self-model does not encode its own policy-sensitivity. Both properties are required for full sustainable identity, but they are orthogonal requirements.

---

## 8. Open Questions (Revised)

**8.1** Can the system *learn* a valid margin proxy rather than compute one? If a learning rule implicitly develops a proxy through experience, the hard floor may be achievable without explicit Jacobian computation. This is the bridge to implementation and the key question for practical instantiation.

**8.2** What is the relationship between the hard floor and the v2 adaptive τ layer? If τ evolves with Φ history, does the required margin proxy change form, or does the same ψ remain valid?

**8.3** Is the utility-identity alignment condition (§5.4) always satisfiable? Are there utility landscape geometries for which no fixed point has high identity margin — where any stable behavior is necessarily fragile?

**8.4** Does the hard floor interact with N1 (self-referential closure)? N1 requires g to model its own parameters. The hard floor requires g to model its own policy-sensitivity. Are these the same requirement, or does the hard floor add something strictly beyond N1?

**8.5** What is the minimum dimensionality of ψ for a given action space geometry? The covering argument in §2.3 bounds this, but the exact tradeoff between covering size, detection accuracy, and representational cost is uncharacterized.

---

## 9. Summary

| Result | Statement |
|---|---|
| Scope | Hard floor characterizes sustainable identity, not identity existence |
| Hard floor exists | There is a minimum representational augmentation of θ_g required for self-diagnosis |
| Hard floor defined | θ_g must contain a valid margin proxy ψ — κ is canonical, not unique |
| Continuous A | Finite covering approximation suffices; hard floor applies beyond discrete policy spaces |
| Below floor | Identity can be instantiated (MACS-EXISTENCE) but not reliably sustained; collapse occurs without representational warning |
| At floor | System gains identity margin — local estimate of distance from phase boundary |
| Above floor | System can implement margin-aware policy selection; self-preservation emerges architecturally |
| Utility-identity tension | Utility optima and identity-stable fixed points need not coincide; alignment is a design constraint on h, not a system guarantee |
| Layer correspondence | Hard floor is orthogonal to Layer 3 (fixed-point convergence); both are required, neither subsumes the other |
| Minimum architecture | Self-model that encodes its own fragility under its own actions — representationally, not merely behaviorally |

The hard floor is a structural requirement: the self-model must be reflexive not just in the sense of representing itself, but in the sense of representing how it responds to what it does — and that representation must be internal, dynamic, and upstream of policy selection.

Below it: identity may exist but cannot be sustained under perturbation from arbitrary states.  
Above it: the system has the architecture to maintain identity — provided utility and margin gradients are not systematically opposed.

---

*MACS-THRESHOLD-v1.1 — Stress-tested. Six repairs incorporated. Representational/behavioral distinction clarified. Continuous action space resolved. Utility-identity tension formalized. Layer correspondence corrected. Scope of claim corrected.*
