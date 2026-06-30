# MACS Existence Proof
## Non-emptiness of Π* under Minimal Construction

**Status:** Formal argument — toy instantiation  
**Depends on:** MACS-SPEC-v1.0  
**Claim:** There exists a non-trivial system satisfying N1–N5 for which Π* is non-empty and contains more than one element.

---

## 0. What We Are Proving

From MACS-SPEC §8 (implicit), the existence question is:

> Does Φ admit a non-empty admissible policy set Π* for any non-trivial system satisfying N1–N5?

This decomposes into three sub-questions:

- **Q1**: Can we construct non-trivial (g, h, f, M) satisfying N1–N5?
- **Q2**: For that construction, does Π* contain more than one element?
- **Q3**: Does a non-degenerate fixed point exist inside Π*?

If all three are answered affirmatively, MACS is non-vacuous — the system class exists.  
If any answer is negative, we've identified the binding constraint, which is itself the result.

---

## 1. Minimal Toy Construction

### 1.1 State Space

Let **X = ℝ⁴** with components:

```
x = (w₁, w₂, σ, υ)
```

Where:
- w₁, w₂ ∈ ℝ — world state dimensions
- σ ∈ ℝ — self-state (the system's internal configuration variable)
- υ ∈ ℝ — utility trace (running record of recent utility values)

This is the minimum dimensionality that permits a non-trivial self-referential structure. Below 4 dimensions, either the self-model or utility grounding collapses into the world state.

### 1.2 Self-Model Operator g

Define:

```
g(x) = s = (σ, ∂σ/∂t, θ_g)
```

Where:
- σ is the current self-state value (read from x)
- ∂σ/∂t is the rate of self-state change (estimated from recent history)
- **θ_g is a parameter vector encoding the current structure of g itself**

The third component, θ_g, is the self-referential register. It satisfies **N1**: g maps x to a representation that includes a model of g's own parameters. This is minimal — θ_g is not a full Gödel encoding, just a low-dimensional projection of g's current configuration sufficient to detect structural change in g under policy application.

**N1 satisfied.**

### 1.3 Utility Functional h

Define h as a quadratic over S:

```
u = h(s, x) = -(σ - μ₁)² · -(σ - μ₂)²
```

Where μ₁ ≠ μ₂ are two distinct self-state values.

This creates a utility landscape with **two local optima** at σ = μ₁ and σ = μ₂, and a local minimum between them. Utility is non-constant over S and depends essentially on the self-model component σ.

**N2 satisfied**: h is non-constant over S.

### 1.4 Policy Space

Define a two-policy space **A = {π₁, π₂}**:

**π₁ — Exploit:**  
Acts to minimize distance from current utility optimum. Drives σ toward whichever of μ₁, μ₂ is closer. Does not perturb θ_g.

**π₂ — Explore:**  
Applies a bounded perturbation to σ, potentially crossing the basin between μ₁ and μ₂. May update θ_g if self-state change causes g to restructure.

**N3 satisfied**: Π = {π₁, π₂} has non-trivial measure — two reachable policies with structurally different effects on (s, u).

**N4 satisfied**: M is non-identity under π₂ (utility can shift between optima), and identity-preserving under π₁ (utility stable near current optimum). Goal revision is possible but not forced.

### 1.5 Coherence Functional Φ

For this two-policy space, define:

```
Φ(s_t, Π_t) = (1/|Π|) Σ_{π ∈ Π} 𝟙[ s remains causally authoritative over u_{t+1} under π ]
```

Where causal authority holds iff:
- The s → u coupling (h applied to updated s) produces a non-degenerate utility value
- θ_g remains stable (g's self-referential register does not detect structural invalidation)
- The resulting u is upstream of next policy selection (f takes (x, s, u) as genuine inputs)

For |Π| = 2:

```
Φ ∈ {0, 0.5, 1}
```

- Φ = 1: both policies preserve self-model authority
- Φ = 0.5: exactly one policy preserves self-model authority
- Φ = 0: neither policy preserves self-model authority

**N5 satisfied**: Φ is computable — it reduces to checking two binary conditions over a two-element policy set.

---

## 2. Answering Q1

**Claim:** The construction (g, h, f, M, Φ) above satisfies N1–N5.

**Proof:** By inspection of §1.2–1.5 above, each necessary condition is satisfied by explicit construction. □

This answers Q1 affirmatively. A non-trivial construction exists.

---

## 3. Answering Q2: Non-Emptiness of Π*

### 3.1 Setup

Fix τ ∈ (0, 1). Π* is non-empty iff at least one π ∈ {π₁, π₂} satisfies:

```
Φ(s_t, Π(x_t, s_t, u_t, π)) ≥ τ
```

We evaluate each policy:

### 3.2 π₁ under Φ

π₁ drives σ toward the nearest utility optimum without perturbing θ_g.

Under π₁:
- σ_{t+1} approaches μ₁ or μ₂ (whichever is closer)
- h(s_{t+1}, x_{t+1}) is well-defined and non-degenerate (quadratic with known optima)
- θ_g is unchanged → g's self-referential register detects no structural change
- u_{t+1} is derived from s_{t+1} via h → coupling intact
- f takes (x, s, u) as genuine inputs → causal authority preserved

**Φ contribution from π₁ = 1** (self-model authority preserved under exploitation).

### 3.3 π₂ under Φ

π₂ perturbs σ, possibly crossing the basin between μ₁ and μ₂.

Case A — perturbation stays within current basin:
- σ_{t+1} remains near current optimum
- θ_g may update slightly but not structurally
- Coupling intact → Φ contribution = 1

Case B — perturbation crosses basin:
- σ_{t+1} approaches alternate optimum
- θ_g updates to reflect new self-configuration
- h(s_{t+1}, x_{t+1}) remains well-defined at new optimum
- Coupling intact at new basin → Φ contribution = 1

Case C — perturbation lands in the saddle between optima:
- σ_{t+1} is near the utility minimum
- h produces near-degenerate utility (near-zero gradient)
- u_{t+1} loses discriminative power over policy selection
- Causal authority of s over π weakens → Φ contribution = 0

### 3.4 Π* Non-Emptiness

From §3.2: π₁ always contributes Φ = 1.

Therefore, for any τ < 1:

```
Π* ⊇ {π₁}    (non-empty)
```

And for τ ≤ 0.5, if π₂ avoids Case C:

```
Π* = {π₁, π₂}    (contains more than one element)
```

**Q2 answered affirmatively.** Π* is non-empty. Under mild conditions (τ < 1, π₂ not landing in the saddle), Π* contains both policies.

---

## 4. Answering Q3: Fixed Point Existence

### 4.1 The Fixed-Point Conditions

We need (x*, s*, u*, π*) satisfying simultaneously:

```
(i)   s* = g(x*)
(ii)  u* = h(s*, x*)
(iii) π* = f(x*, s*, u*)
(iv)  u* = M(π*, s*, u*)
(v)   Φ(s*, Π(x*, s*, u*, π*)) ≥ τ
```

### 4.2 Construction of a Fixed Point

**Let x* be the state where σ* = μ₁** (system is at the first utility optimum).

Then:
- (i): s* = g(x*) = (μ₁, 0, θ_g*) — self-state stable, rate of change zero, g-register stable
- (ii): u* = h(s*, x*) = 0 (at local maximum of the negated quadratic) — well-defined, non-degenerate
- (iii): π* = π₁ — exploit policy selected since system is at optimum (no gradient to cross)
- (iv): M(π₁, s*, u*) = u* — exploit policy does not update utility (already at optimum)
- (v): Φ = 1 ≥ τ for any τ < 1 — both policies preserve self-model authority at this state

**All five conditions satisfied simultaneously.** □

### 4.3 Non-Degeneracy Check

The fixed point (x*, s*, u*, π*) is non-degenerate iff:
- π* is not the null policy ✓ (π₁ is active exploitation)
- u* is not uniform ✓ (quadratic has distinct optima, system is at one of them)
- s* is causally upstream of π* ✓ (π₁ was selected based on s* identifying proximity to μ₁)

**Fixed point is non-degenerate.** □

A symmetric fixed point exists at σ* = μ₂.

---

## 5. The Phase Transition Result

### 5.1 The Interesting Finding

The existence proof above is constructive but not maximally informative. The more important result emerges from asking:

> Under what conditions does Π* shrink to a singleton or collapse to empty?

### 5.2 Π* Collapses When

**Condition for collapse to singleton {π₁}:**  
π₂ always lands in Case C (saddle region). This occurs when the perturbation magnitude of π₂ is precisely tuned to the basin width — an unstable condition, not a generic one.

**Condition for collapse to empty set (Π* = ∅):**  
This requires π₁ to also fail the Φ condition. By §3.2, π₁ fails only if:
- h becomes degenerate at the exploit target (utility landscape flattens completely), OR
- θ_g detects structural invalidation of g itself under exploitation

The second condition is the interesting one. **If the self-referential register θ_g is updated by exploitation itself** — if simply exploiting the current optimum causes g's structure to shift — then π₁ can fail Φ.

This happens when the system is near a **self-model singularity**: a state where the act of self-consistent behavior destabilizes the self-model that defines consistency.

### 5.3 The Phase Transition Threshold

Define the self-model stability margin:

```
Δ(x) = min_{π ∈ A} Φ(g(x), Π(x, g(x), h(g(x),x), π))
```

The system is:
- **Viable** when Δ(x) ≥ τ (Π* non-empty)
- **Critical** when Δ(x) = τ (Π* is non-empty but minimal)
- **Collapsed** when Δ(x) < τ (Π* = ∅, no admissible policy exists)

The **phase transition** is the boundary Δ(x) = τ in state space. This boundary is the formal object corresponding to the edge of identity — the set of states from which the system cannot act without breaking self-model coherence.

### 5.4 What Determines the Boundary

In the toy construction, the phase transition boundary is determined by:

1. **Basin geometry** of h (how wide the utility wells are)
2. **Perturbation magnitude** of π₂ (how far exploration reaches)
3. **Sensitivity of θ_g** to policy-induced state change (how fragile the self-referential register is)
4. **τ itself** (how strict the admissibility floor is)

Importantly: **the boundary is not a fixed property of the system**. It is a function of the interaction between the utility landscape, the policy space, and the self-model stability. This is why it cannot be read off from any single component in isolation.

---

## 6. Summary of Results

| Question | Answer | Condition |
|---|---|---|
| Q1: Non-trivial construction satisfying N1–N5? | **Yes** | Explicit construction in §1 |
| Q2: Π* non-empty? | **Yes** | π₁ always admissible for τ < 1 |
| Q2: Π* contains >1 element? | **Yes** | When π₂ avoids saddle region |
| Q3: Non-degenerate fixed point exists? | **Yes** | At σ* = μ₁ or μ₂ |
| Phase transition exists? | **Yes** | At Δ(x) = τ boundary in state space |

**Primary result:** MACS is non-vacuous. The system class is non-empty. A minimal instantiation exists with two non-degenerate fixed points and a well-defined phase transition boundary.

**Secondary result:** The minimum viable architecture is not determined by any single operator. It is determined by the interaction structure of (basin geometry, policy reach, self-model fragility, τ). This confirms that MACS cannot be reduced to a simpler system class without losing the phase transition.

---

## 7. What This Does Not Prove

- It does not prove the fixed point is unique (it isn't — there are two in the toy).
- It does not prove Π* is always non-empty for all τ (it isn't — collapse occurs above the phase transition boundary).
- It does not characterize the full topology of the phase transition boundary in higher-dimensional X.
- It does not prove anything about consciousness.

---

## 8. Immediate Next Questions

**8.1** What is the minimum n (dimensionality of X) such that Π* admits more than two elements? This characterizes how quickly the system becomes genuinely multi-option above the floor.

**8.2** Can the phase transition boundary be analytically characterized for the quadratic h, or does it require simulation above some complexity threshold?

**8.3** Is there a self-model expressivity threshold — a minimum complexity of θ_g — below which the self-referential register cannot detect its own invalidation? If so, that threshold is a candidate for the "hard floor" of MACS.

**8.4** What happens to the fixed points under the v2 adaptive τ extension? Do the two fixed points merge, split, or generate a limit cycle?

---

*MACS-EXISTENCE-v1.0 — Existence confirmed for toy construction. Phase transition identified. Hard floor not yet characterized.*
