# ETC — Ethical Trajectory Control

> A layered ethical assessment model inspired by aviation safety, combining the **Swiss Cheese Model** with the **PIOSEE** ethical decision-making method.

---

## Why "Ethical Trajectory Control"?

The name is a direct reference to **ATC — Air Traffic Control**.

In aviation, ATC is the system responsible for keeping aircraft on a safe and correct course. It does not fly the plane — it monitors, guides, and intervenes when a trajectory is going wrong. Controllers work in layers: tower, approach, en-route. Each layer has a different scope, but they all share one goal: ensure the flight stays on a safe path.

ETC applies the same logic to ethical decisions. Instead of aircraft, we track decisions. Instead of altitude and separation, we track ethical risk. And just like ATC, ETC does not replace the decision-maker — it provides a structured control environment around them.

The word **trajectory** was chosen deliberately over "traffic":

- A trajectory has a direction — ethical decisions are not static, they evolve
- A trajectory can be corrected mid-course — that is what PIOSEE does
- A trajectory can go off course in small, gradual steps — exactly how ethical failures happen

ETC is not limited to AI. It applies to any decision where ethical stakes are high enough to warrant structured review.

---

## What is ETC?

ETC is a structured framework for evaluating whether a decision, action, or system meets ethical standards. It treats ethical assessment as a set of **defensive layers** — each layer independently checks for ethical problems. When a layer detects an issue, the case is sent back to the PIOSEE process for re-evaluation.

The key insight borrowed from aviation: no single layer is perfect, but the combination of layers greatly reduces the chance that an unethical decision "slips through."

---

## The Two Pillars

| Pillar | Origin | Role in ETC |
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
