# AITC Ethical Decision-Making Framework
### Adaptive Integrity Through Composite Ethics

> A layered ethical assessment model inspired by aviation safety, combining the **Swiss Cheese Model** with the **PIOSEE** ethical decision-making method.

---

## What is AITC?

AITC is a structured framework for evaluating whether a decision, action, or system meets ethical standards. It treats ethical assessment as a set of **defensive layers** — each layer independently checks for ethical problems. When a layer detects an issue, the case is sent back to the PIOSEE process for re-evaluation.

The key insight borrowed from aviation: no single layer is perfect, but the combination of layers greatly reduces the chance that an unethical decision "slips through."

---

## The Two Pillars

| Pillar | Origin | Role in AITC |
|--------|--------|--------------|
| Swiss Cheese Model | Aviation safety (James Reason, 1990) | Provides the layered defense structure |
| PIOSEE | Ethical decision-making methodology | Provides the structured re-evaluation process |

---

## How It Works (in short)

```
[Case / Decision] --> [Layer 1] --> [Layer 2] --> ... --> [Layer N] --> APPROVED
                           |              |
                       [Issue?]      [Issue?]
                           |              |
                           +----> PIOSEE Re-evaluation --> [Back to Layer 1]
```

Each ethical layer examines the case from a different angle. If a layer "catches" a problematic signal (a hole aligns), the process resets via PIOSEE.

---

## Document Structure

| File | Description |
|------|-------------|
| `docs/01-introduction.md` | Background, motivation, and positioning |
| `docs/02-framework-core.md` | Full model description and integration logic |
| `docs/03-ethical-layers.md` | Definition of each ethical cheese layer |
| `docs/04-piosee-methodology.md` | The PIOSEE steps used during re-evaluation |
| `docs/05-case-application.md` | Step-by-step guide for applying the model to a case |
| `visuals/` | Diagrams: Swiss Cheese stack, PIOSEE flow, integrated model |

---

## Author & Sources

**Author:** Mart van der Molen

**Conceptual sources:**

| Source | Used for |
|--------|----------|
| James Reason (1990), *Swiss Cheese Model of Accident Causation* — via [SKYbrary](https://skybrary.aero/articles/james-reason-hf-model) | Layer structure and ordering logic |
| Mithun A. Sridharan (2024), *PIOSEE*, Think Insights — [thinkinsights.net/leadership/piosee](https://thinkinsights.net/leadership/piosee) | PIOSEE re-evaluation steps |
| Mentour Pilot (Petter Hornfeldt) — YouTube / Podcast | Inspiration: aviation accident analysis showing the value of layered human judgment |

---

## Status

> First draft — v0.1 | June 2026

This framework is in active development. It is designed to be domain-agnostic but has initial focus on AI ethics and technology governance.

---

## Intended Use

- Assessing ethical risks in AI systems or automated decision-making
- Structured ethical review in organizations
- Academic research into applied ethics frameworks
- Policy and standards documentation (NIST-compatible structure)
