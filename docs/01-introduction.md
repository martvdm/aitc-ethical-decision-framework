# 1. Introduction

**Author:** Mart van der Molen
**Version:** 0.1 (June 2026)

---

## 1.1 Name and Origin

ETC stands for **Ethical Trajectory Control**. The name is a direct reference to ATC — Air Traffic Control — the system aviation uses to keep aircraft on a safe course.

The parallel is intentional:

| ATC | ETC |
|-----|-----|
| Monitors aircraft trajectories | Monitors decision trajectories |
| Multiple control layers (tower, approach, en-route) | Multiple ethical layers (context, content) |
| Does not fly the plane | Does not make the decision |
| Intervenes when trajectory is unsafe | Flags and re-evaluates when trajectory is unethical |
| Human judgment is legally required | Human judgment is ethically required |

**Why trajectory and not traffic?** A trajectory has direction — it can drift off course gradually, in small steps that each seem acceptable. That is exactly how ethical failures happen. ATC does not just manage volume; it corrects trajectories. ETC does the same.

The framework is not limited to AI. It applies to any domain where the stakes of a wrong decision justify structured ethical review.

---

## 1.2 Background

Ethical decision-making in complex systems is rarely simple. A decision that looks acceptable through one lens may reveal serious problems through another. Traditional approaches such as consulting a checklist or applying a single ethical theory are fragile because they create a single point of failure.

Aviation learned this lesson the hard way. The Swiss Cheese Model (James Reason, 1990) emerged from analyzing major accidents: each crash was caused not by one failure, but by a sequence of smaller failures that aligned like holes in stacked slices of cheese. The solution was layered defenses. No single layer stops everything, but together they catch nearly all failures.

A key observation from aviation accident analysis is that ethical and organizational failures are deeply human. Aviation is one of the few sectors where AI-assisted decision support is embraced but human ethical judgment remains irreplaceable and legally required. Pilots, air traffic controllers, and accident investigators rely on structured methods precisely because no algorithm can fully substitute for contextual moral reasoning under uncertainty.

The PIOSEE methodology used in this framework originates from structured decision-making practices in aviation safety and human factors. The author was introduced to this framework through *Mentour Pilot*, a YouTube channel and podcast by pilot Petter Hornfeldt, which provides in-depth breakdowns of aviation accidents and the organizational and human factors behind them. These case studies illustrate, repeatedly, that accidents are rarely caused by technical failure alone but by layers of overlooked human and systemic factors.

ETC borrows this insight and applies it to ethics.

## 1.3 The Problem with Single-Layer Ethics

Most ethical review processes rely on one of the following approaches:

| Approach | Weakness |
|----------|----------|
| Single ethical theory (e.g., utilitarianism only) | Blind to rights violations or fairness concerns |
| Compliance checklist | Passes legally gray areas that are still harmful |
| Expert opinion (single reviewer) | Subject to bias, groupthink |
| After-the-fact review | Too late to prevent harm |

When the review is a single layer, a single blind spot is enough for an unethical decision to pass.

## 1.4 The Solution: Layered Ethical Defense

ETC stacks multiple ethical lenses as independent defensive layers. Each layer is designed to catch a different class of ethical problems:

- If a legal compliance layer misses something, a stakeholder impact layer might still catch it.
- If both miss it, a transparency layer or values alignment layer may catch it.

When any layer raises a flag, the case does not simply fail — it triggers a structured re-evaluation using the **PIOSEE** method. PIOSEE provides a principled process for going back to the drawing board: understanding what went wrong, exploring alternatives, and selecting a revised approach.

## 1.5 Positioning

ETC is designed to be:

- **Domain-agnostic** — applicable to AI systems, policy decisions, product features, or organizational processes
- **Iterative** — re-evaluation is built-in, not bolted on after failure
- **Standards-compatible** — structured to align with NIST and ISO documentation conventions
- **Practical** — usable by non-philosophers; layers have clear, actionable trigger conditions

## 1.6 Relationship to Existing Frameworks

| Framework | Relationship to ETC |
|-----------|----------------------|
| NIST AI RMF | ETC can operate as an ethical sub-process within the Govern and Measure functions |
| ISO/IEC 42001 (AI Management) | ETC supports the ethical risk identification requirements |
| IEEE Ethically Aligned Design | ETC operationalizes several of its principles into testable layers |
| EU AI Act | ETC layers map onto fundamental rights impact assessment requirements |
