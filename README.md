# Vinculum

Vinculum is a formal specification and argument series for **MACS** (Minimum Architecture for Conscious-like Systems) — a dynamical system defined by four mutually constrained operators (a self-model operator g, a utility functional h, a policy operator f, and a utility evolution operator M) and a governing coherence functional Φ. The system is characterized by endogenous utility evolution constrained by self-model coherence: the system may revise its own goals, but only along policy trajectories that preserve the predictive validity of its self-representation across counterfactually induced futures. Vinculum formalizes the minimum structure under which this property can be instantiated and sustained, characterizes the fixed points and failure modes of that structure, and traces the representational requirements imposed on the self-model operator for stable long-run operation.

---

## What Has Been Formally Argued

**Existence (MACS-EXISTENCE-v1.0)**
A non-trivial instantiation satisfying necessary conditions N1–N5 exists. The admissible policy set Π* is non-empty in the toy construction; a non-degenerate stable fixed point exists at each utility optimum. A phase transition boundary — the set of states from which no admissible policy exists — is identified as a formal object in state space. MACS is non-vacuous.

**Necessary conditions (MACS-SPEC-v1.0)**
Five conditions (self-referential closure, utility grounding, counterfactual reachability, non-trivial utility evolution, Φ computability) are necessary for a non-degenerate fixed point. Below the corresponding minimum topology, no stable self-referential system exists by construction.

**Hard floor (MACS-THRESHOLD-v1.1)**
There is a minimum representational augmentation of g — distinct from the N1–N5 existence conditions — required for the system to detect approach to the phase boundary before collapse. This is an expressivity threshold on the self-model operator, not a performance threshold: it concerns what the self-model encodes, not what the system behaviorally achieves. Below it, identity can be instantiated but not reliably sustained under perturbation. The hard floor is satisfied by any valid margin proxy ψ carried in the self-referential register θ_g; the canonical form is the self-model fragility scalar κ, but the equivalence class is broader.

**Learnability (MACS-LEARNABILITY-v1.1)**
ψ is experience-contingent: it can emerge under MACS dynamics but requires Φ-variation signal, available through near-phase-boundary encounter, internal counterfactual self-simulation, or utility gradient pre-shaping. The severity of the resulting bootstrapping problem is conditioned on system expressivity. For systems capable of counterfactual self-simulation, the bootstrapping problem may dissolve endogenously. For lower-expressivity systems, first encounter with the phase boundary is unguided and survival depends on utility landscape geometry.

---

## What Is Open

- Computational instantiation of Φ for a minimal simulation
- Analytical characterization of the phase transition boundary for the quadratic utility construction
- Minimum dimensionality of X such that |Π*| > 2
- Whether ψ can be learned from low-amplitude Φ-variation in the stable interior without physical proximity to the phase boundary
- Minimum simulation depth k for counterfactual self-simulation to dissolve the bootstrapping problem
- Whether utility-identity alignment (∇u · ∇M_I ≥ 0 near fixed points) is always satisfiable, or whether there exist utility landscapes where all stable fixed points are boundary-proximate
- Whether the hard floor is strictly stronger than N1 (self-referential closure), or subsumes it
- Full treatment of the adaptive τ extension (v2): fixed-point behavior, hard floor interaction, bootstrapping implications

The open questions are consolidated and prioritized in `open-questions/RESEARCH-AGENDA.md`.

---

## Status

Pre-peer-review. The arguments are internally consistent and have been stress-tested across known failure modes, but have not been externally evaluated. The formal claims should be treated as formally argued, not as validated results. Notation is self-contained within the document series; no external formalism is assumed.

---

## Consciousness Context

The MACS framework originated from the question of what structural properties a system must have for its behavior to be irreducible to classical control or fixed-policy agency — and whether those properties constitute a necessary condition for anything recognizably conscious. The answer pursued here is formal rather than phenomenological: MACS characterizes a system class, not a subjective property.

The documents make no claim that satisfying the MACS conditions is sufficient for consciousness, that Φ ≥ τ implies phenomenal experience, or that the hard floor corresponds to any threshold in the philosophy of mind literature. The working hypothesis — that MACS conditions may be necessary for consciousness as ordinarily understood — is motivation for the project, not a result of it.

The consciousness framing is context. The formal object is the dynamical system.

---

## Documents

| File | Content |
|---|---|
| `docs/SPEC-v1.0.md` | Formal specification: operators, Φ, admissibility constraint, fixed points, failure taxonomy |
| `docs/EXISTENCE-v1.0.md` | Existence proof: toy construction, non-empty Π*, non-degenerate fixed points, phase transition |
| `docs/THRESHOLD-v1.1.md` | Expressivity threshold: hard floor, identity margin, utility-identity tension |
| `docs/LEARNABILITY-v1.1.md` | Learnability of ψ: experience-contingency, bootstrapping problem, resolution strategies |
| `open-questions/RESEARCH-AGENDA.md` | Consolidated and prioritized open questions |
| `CONTRIBUTING.md` | Contribution guidelines |
