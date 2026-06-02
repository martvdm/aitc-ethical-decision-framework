# ETC — Ethical Trajectory Control

> A layered ethical assessment model inspired by aviation safety, combining the **Swiss Cheese Model** with the **PIOSEE** ethical decision-making method.

---

## Why "Ethical Trajectory Control"?

The name is a direct reference to **ATC (Air Traffic Control)**.

In aviation, ATC keeps aircraft on a safe course. It does not fly the plane. It monitors, guides, and intervenes when a trajectory is going wrong. Controllers work in layers: tower, approach, en-route. Each layer has a different scope, but they all share one goal: make sure the flight stays on a safe path.

ETC applies that same logic to ethical decisions. Instead of aircraft, we track decisions. Instead of altitude and separation, we track ethical risk. And just like ATC, ETC does not replace the decision-maker. It provides a structured control environment around them.

**Why trajectory and not traffic?** A trajectory has direction. It can drift off course gradually, in small steps that each seem acceptable. That is exactly how ethical failures tend to happen. ATC does not just manage volume, it corrects trajectories. ETC does the same.

ETC is not limited to AI. It applies to any decision where the ethical stakes are high enough to warrant structured review.

---

## What is ETC?

ETC is a structured framework for evaluating whether a decision, action, or system meets ethical standards. It works through a set of **defensive layers**, where each layer independently checks for ethical problems. When a layer detects an issue, the case goes back to the PIOSEE process for re-evaluation.

The core insight borrowed from aviation: no single layer is perfect, but the combination of layers greatly reduces the chance that an unethical decision slips through.

---

## The Two Pillars

| Pillar | Origin | Role in ETC |
|--------|--------|--------------|
| Swiss Cheese Model | Aviation safety (James Reason, 1990) | Provides the layered defense structure |
| PIOSEE | Aviation decision-making methodology | Provides the structured re-evaluation process |

---

## How It Works (in short)

```
[Case / Decision] --> [Layer 1] --> [Layer 2] --> ... --> [Layer N] --> APPROVED
                           |              |
                       [Issue?]      [Issue?]
                           |              |
                           +----> PIOSEE Re-evaluation --> [Back to Layer 1]
```

Each ethical layer examines the case from a different angle. If a layer catches a problematic signal, the process resets via PIOSEE. It is not a decision tree. It is a deliberate loop.

---

## Document Structure

| File | Description |
|------|-------------|
| `docs/01-introduction.md` | Background, motivation, and positioning |
| `docs/02-framework-core.md` | Full model description and integration logic |
| `docs/03-ethical-layers.md` | Definition of all 14 ethical cheese layers |
| `docs/04-piosee-methodology.md` | The PIOSEE steps used during re-evaluation |
| `docs/05-case-application.md` | Step-by-step guide for applying the model to a case |
| `visuals/` | Diagrams: Swiss Cheese stack and PIOSEE flow |

---

## Author & Sources

**Author:** Mart van der Molen

**Conceptual sources:**

| Source | Used for |
|--------|----------|
| James Reason (1990), *Swiss Cheese Model of Accident Causation* via [SKYbrary](https://skybrary.aero/articles/james-reason-hf-model) | Layer structure and ordering logic |
| Mithun A. Sridharan (2024), *PIOSEE*, Think Insights via [thinkinsights.net/leadership/piosee](https://thinkinsights.net/leadership/piosee) | PIOSEE re-evaluation steps |
| Mentour Pilot (Petter Hornfeldt), YouTube / Podcast | Inspiration: aviation accident analysis and the value of layered human judgment |

---

## Status

> v0.2 | June 2026

This is a personal project, still in active development. The 14 layers are a first pass and will likely be refined as the framework is tested against real cases. Some things are still being figured out, particularly around how to handle edge cases where multiple layers flag the same issue.

Contributions and feedback are welcome via GitHub Issues.

---

## Intended Use

- Assessing ethical risks in AI systems or automated decision-making
- Structured ethical review in organizations
- Academic research into applied ethics frameworks
- Policy and standards documentation (NIST-compatible structure)
- Personal ethical decision-making in high-stakes situations

---

## Known Gaps

A few things that still need work:

- No formal guidance yet on how many PIOSEE loops before a decision is automatically escalated
- The layers were designed to be domain-agnostic but have not been tested outside of AI/tech contexts yet
- The interaction effects between layers (e.g., fixing Layer 2 may change what Layer 9 finds) are acknowledged but not yet formally modeled
- Case studies are still missing from the repo
