# Contributing

Vinculum is a pre-peer-review project. The documents represent a formally argued position, not a validated one. Contributions are welcome but should engage with the formal structure.

---

## What This Project Is

The MACS document series develops a formal dynamical system and argues a sequence of structural results about it: existence of non-degenerate fixed points, a phase transition boundary, a minimum expressivity threshold on the self-model operator, and conditions under which that threshold can be crossed through learning. The project makes no ontological claims about consciousness and does not aim to resolve the hard problem.

Contributions that engage with this structure are in scope. Contributions that treat the project as primarily a theory of consciousness, or that propose additions without engaging with the existing formalism, are not.

---

## Engaging with the Formal Structure

Before proposing changes or extensions, read the full document series in order:

1. `docs/SPEC-v1.0.md` — operators, coherence functional, admissibility constraint
2. `docs/EXISTENCE-v1.0.md` — existence proof and phase transition
3. `docs/THRESHOLD-v1.1.md` — expressivity threshold and hard floor
4. `docs/LEARNABILITY-v1.1.md` — learnability of the margin proxy

The open questions in `open-questions/RESEARCH-AGENDA.md` indicate where the formal theory is incomplete. Contributions that make progress on those questions — theoretical arguments, counterexamples, computational results, or precise restatements of open problems — are the most useful form of engagement.

---

## Standards for Formal Contributions

**Proofs and arguments** should be self-contained or explicitly reference the MACS primitives (g, h, f, M, Φ, τ, Π*, M_I, ψ) as defined in SPEC-v1.0. Do not assume terminology from external frameworks maps cleanly onto MACS objects without explicit correspondence.

**Counterexamples** are welcome, including those that falsify existing claims. A falsified claim that identifies the binding constraint is a result. State clearly which claim is being challenged, what the counterexample is, and what it implies for the surrounding argument.

**Extensions** should be proposed against the existing fixed-point structure. Identify which operators are being modified, whether the modification preserves the admissibility constraint, and how the stability classes and phase transition are affected.

**Computational results** should specify the instantiation of Φ used, the representation of g, and any approximations made. Results obtained under approximated Φ are valid but should be reported with explicit acknowledgment of the approximation.

---

## What to Avoid

- Contributions that add philosophical framing without touching the formal content
- Extensions that bypass the admissibility constraint without justification
- Claims about consciousness that are not grounded in the formal object
- Proposals that require resolving the open questions as prerequisites but do not address those questions

---

## Process

Open an issue before submitting substantial changes. Describe the claim you are making or the question you are addressing, and where it fits in the document series. This keeps the formal argument coherent as a sequence and avoids duplicate effort on open questions currently under investigation.

Small corrections (notation, typographical errors, broken references) can go directly to a pull request.
