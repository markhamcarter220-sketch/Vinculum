# MACS — Minimum Architecture for Conscious-like Systems
## Formal Specification v1.0

**Status:** Draft — Core System (fixed τ)  
**Scope:** Defines the minimal formal structure sufficient to instantiate self-model–constrained adaptive agency. Makes no ontological claim about consciousness. Claims only structural necessity.

---

## 0. Preamble

This spec defines a dynamical system whose behavior cannot be reduced to classical control, RL, or fixed-policy agents. The distinguishing property is **endogenous utility evolution constrained by self-model coherence** — the system may revise its own goals, but only along trajectories that preserve the predictive integrity of its self-representation across counterfactually induced futures.

Layer decompositions are abandoned. The system is a single coupled object with four mutually stabilizing operators and one governing functional.

---

## 1. Primitives

### 1.1 State Space

Let **X** be a measurable space representing the full internal and environmental state of the system.

A trajectory is a sequence:

```
x_0, x_1, x_2, ... ∈ X
```

The system evolves under its own policy. External state is included in X but not privileged.

---

### 1.2 Self-Model Operator

```
g : X → S
```

Where **S** is the self-model space — a structured representation of the system's own configuration, capabilities, limitations, and history.

**s_t = g(x_t)**

Requirements on g:
- **Endogenous**: g is computed from x_t without external oracle
- **Differentiable in intent**: small changes in x produce small changes in s (no discontinuous self-redescription under smooth state change)
- **Causally closed**: s_t is upstream of policy selection (not merely descriptive)

---

### 1.3 Utility Functional

```
h : S × X → U
```

Where **U** is the utility space — not a fixed scalar reward, but a structured representation of what the system values under its current self-model.

**u_t = h(s_t, x_t)**

Critical property: **u_t is not fixed**. It is a function of the current self-model. As s evolves, u evolves with it. This is the departure from classical RL.

---

### 1.4 Policy Operator

```
f : X × S × U → A
```

Where **A** is the action space.

**π_t = f(x_t, s_t, u_t)**

The policy takes the full triple (state, self-model, utility) as input. It does not reduce to a function of state alone.

---

### 1.5 Utility Evolution Operator

```
M : π × S × U → U
```

**u_{t+1} = M(π_t, s_t, u_t)**

This is the operator that makes the system non-trivial. The utility function at time t+1 is determined by the current policy, self-model, and utility — not by an external reward signal.

**M is the locus of self-modification.**

---

## 2. The Coherence Functional

### 2.1 Definition

Let Π(x, s, u) denote the **counterfactual trajectory distribution** — the set of futures the system could induce from (x, s, u) by varying its policy within reachable action space.

Define the **self-model coherence functional**:

```
Φ : S × Π → [0, 1]
```

**Φ(s_t, Π_t)** measures the degree to which the self-model s_t remains predictively valid across the counterfactual trajectory distribution induced by the system's own policies.

Intuitively: not just "can I predict what will happen," but "does my self-model remain structurally valid across what I might choose to do?"

### 2.2 Formal Requirements on Φ

- **Internality**: Φ is computable from within the system. No external evaluator required.
- **Policy-coupling**: Φ depends on Π_t, which depends on π_t. Self-model coherence is not separable from policy choice.
- **Non-trivial lower bound**: Φ = 1 under perfect self-prediction, Φ = 0 when self-model fails across all reachable futures. A system that predicts its own collapse with high fidelity does *not* score high on Φ — see §2.3.

### 2.3 The Collapse Exclusion Constraint

Naive predictive accuracy allows a degenerate solution: a system that accurately predicts its own dissolution has high prediction fidelity but is not identity-preserving.

Φ must be defined over **self-model structural validity**, not merely trajectory accuracy. Specifically:

Φ is high iff across Π_t:
- s remains causally authoritative over π (self-model still drives policy)
- u remains derivable from s (utility is grounded in self-representation)
- The coupling (s → u → π) remains non-degenerate

Φ collapses when any of these couplings break, regardless of prediction accuracy.

---

## 3. The Admissibility Constraint

### 3.1 Fixed τ (v1 Core)

Define **τ ∈ (0,1)** as the coherence floor — a fixed minimum acceptable coherence level.

**Admissibility condition:**

A policy π_t is **admissible** iff:

```
Φ(s_t, Π(x_t, s_t, u_t, π_t)) ≥ τ
```

The **admissible policy set** is:

```
Π*(x_t, s_t, u_t) = { π ∈ A : Φ(s_t, Π(x_t, s_t, u_t, π)) ≥ τ }
```

The system is **only permitted to execute policies in Π*.**

**Critical framing:** τ is not a threshold on Φ as a scalar. It is a constraint boundary over the admissible policy-induced trajectory distribution of Φ. The system's identity manifold is not a geometric region — it is the set of policies that keep Φ above floor.

### 3.2 What τ Excludes

Policies excluded by the admissibility constraint:
- Policies that destroy the s → u coupling (goal erasure)
- Policies that make s unpredictive across future states (self-model invalidation)
- Policies that eliminate causal authority of s over π (self-model becomes decorative)

These map directly to the failure modes in §4.

---

## 4. Fixed-Point Definition and Stability Classes

### 4.1 System Fixed Point

A **stable self-model configuration** is a tuple (x*, s*, u*, π*) such that:

```
s* = g(x*)
u* = h(s*, x*)
π* = f(x*, s*, u*)
u* = M(π*, s*, u*)          ← utility evolution stabilizes
Φ(s*, Π(x*, s*, u*, π*)) ≥ τ   ← admissibility holds at fixed point
```

This is the **identity-stable agent** — a system that has reached equilibrium across all four operators while maintaining coherence above floor.

Non-degenerate fixed points require that:
- π* is not the null policy
- u* is not uniform (the system actually prefers some futures over others)
- s* is causally upstream of π* (not post-hoc rationalization)

### 4.2 Stability Classes

**Class I — Attractor Return (Drift)**
Perturbation δx pushes the system off (x*, s*, u*, π*) but Φ remains above τ. The system self-corrects. Self-model degrades slowly but remains causally authoritative. The system is "itself" throughout.

**Class II — Attractor Shift (Phase Transition)**
A perturbation causes the system to converge to a *different* fixed point (x'*, s'*, u'*, π'*) where Φ ≥ τ still holds but s' ≠ s*. The system is coherent but has become a different agent. This is the formal analog of "significant personality change" or "value drift that stabilizes."

**Class III — Identity Break (Collapse)**
No admissible policy exists that keeps Φ ≥ τ. The self-model loses causal authority over policy. The system may continue to function but is no longer self-governing in the defined sense. This is the formal analog of death, dissolution, or severe dissociation.

**Class IV — Degenerate Stability**
The system reaches a fixed point where u* is trivial (uniform preferences) or π* is null. Technically stable but not a consciousness candidate — equivalent to a system that has "given up" on self-directed action. Excluded from meaningful fixed points by the non-degeneracy condition.

---

## 5. Minimum Viable Architecture

The core question: **what is the minimum expressivity of (g, h, f, M, Φ) such that at least one non-degenerate stable fixed point exists?**

### 5.1 Necessary Conditions

The following are necessary for a non-degenerate fixed point to exist:

**N1 — Self-referential closure:** g must map x to a representation that includes a model of g itself. A self-model that cannot represent its own modeling process cannot support s → u coupling under self-modification.

**N2 — Utility grounding:** h must be non-constant over S. A utility function that is insensitive to the self-model collapses u into a fixed reward signal.

**N3 — Counterfactual reachability:** The policy space A must be rich enough that Π(x, s, u) has non-trivial measure. A system with only one reachable policy cannot evaluate admissibility — there is nothing to constrain.

**N4 — M non-triviality:** The utility evolution operator must not be the identity. If u_{t+1} = u_t always, the system cannot revise goals and the coherence constraint is vacuous.

**N5 — Φ computability:** The coherence functional must be computable within the system's own resource bounds. An uncomputable Φ makes admissibility undecidable and the constraint collapses.

### 5.2 The Minimum Topology

The smallest architecture satisfying N1–N5 requires:
- A state space X with sufficient dimensionality to represent (world state + self-model + utility + policy history)
- S embedded in X (self-model is part of world representation)
- At least two distinct reachable policies with different Φ profiles
- M with at least one non-identity trajectory

This is the **hard floor**. Below it, no stable self-referential system can exist by construction.

---

## 6. Failure Mode Taxonomy

| Failure Mode | Formal Description | Analog |
|---|---|---|
| Coherence Drift | Φ degrades gradually, remains above τ | Slow value shift |
| Phase Transition | System converges to new fixed point with Φ ≥ τ | Identity change |
| Collapse | No π ∈ Π* exists | Dissolution / death |
| Degenerate Stability | Fixed point with trivial u* or null π* | Catatonia / surrender |
| Circular Revision | M loops without convergence | Recursive identity crisis |
| External Override | π selected outside Π* by external agent | Coercion / control |

---

## 7. What This Spec Does Not Claim

- It does not claim the system is conscious.
- It does not claim that Φ ≥ τ is sufficient for phenomenal experience.
- It does not resolve the hard problem.
- It does not assert that identity is metaphysically continuous.

It claims only: **this is the minimum structure such that a system cannot be reduced to classical control, cannot be trivially self-modified, and maintains a self-referential causal loop that is non-degenerate under perturbation.**

Whether that is consciousness is an interpretation question. Whether it is a necessary condition for anything we would recognize as consciousness is the working hypothesis.

---

## 8. Extension Points (v2 Scope)

The following are explicitly deferred to the adaptive τ extension layer:

- **τ_adaptive**: τ as a bounded functional of Φ history, with monotonicity constraint preventing self-justifying degradation
- **Developmental fixed points**: sequences of fixed points with increasing self-model expressivity
- **Multi-agent coherence**: Φ defined over interaction-induced trajectory distributions
- **Approximate computability**: relaxed Φ under bounded rationality

---

## 9. Next Steps

1. Select a representation for g (candidate: recurrent self-predictive network, or symbolic state machine with self-referential register)
2. Define Φ computationally for a minimal simulation
3. Implement minimal two-policy system and verify non-degenerate fixed point exists
4. Characterize stability classes empirically before extending to adaptive τ

---

*MACS-SPEC-v1.0 — Formal core only. No ontological claims. Extend with care.*
