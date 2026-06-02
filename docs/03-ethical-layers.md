# 3. Ethical Cheese Layers

## 3.1 Layer Design Philosophy

Layers in AITC are not abstract ethical theories — they are **practical questions** that a reviewer can answer with Yes or No. Each question targets a specific risk condition that, if left unchecked, creates an ethical blind spot.

The layer ordering is inspired by James Reason's four-level failure model (1990), which identifies how accidents propagate from the top of an organization down to the point of action:

| Reason's Level | Ethical Equivalent in AITC |
|---------------|---------------------------|
| Organisational influences | Organizational culture, pressure, incentives |
| Unsafe supervision | Oversight and accountability |
| Preconditions for unsafe acts | Conditions that enable unethical decisions (e.g., information gaps, time pressure) |
| Unsafe acts | The decision or action itself |

This ordering means context layers (organizational and supervisory) come before content layers (the decision itself). A decision made under coercion or without oversight cannot be fairly evaluated on its ethical merits until those structural problems are resolved first.

> Source: SKYbrary. *James Reason HF Model.* https://skybrary.aero/articles/james-reason-hf-model

## 3.2 Layer Structure

Every layer follows the same structure:

```
Layer [N] — [Name]
-------------------------------------------------
Question    : [The check, phrased as a Yes/No question]
PASS if     : [Condition for the layer to pass]
FLAG if     : [Condition that triggers re-evaluation]
Why it matters: [Short rationale]
```

A FLAG sends the case to PIOSEE. See `docs/04-piosee-methodology.md`.

---

## 3.3 Layer Definitions

> Note: The layers below are a starting framework. They are meant as a collaborative starting point — each layer should be validated against the target domain and adjusted as needed.

---

### Layer 1 — Organizational Pressure

```
Question     : Is there pressure from above (management, client, deadline) that could
               compromise the integrity of this decision?
PASS if      : No unusual pressure exists, OR pressure is acknowledged and counterbalanced
               by independent review.
FLAG if      : Decision-makers report feeling pushed toward a specific outcome, timelines
               are unrealistic, or escalation risks retaliation.
Why it matters: Decisions made under coercion are rarely free. This layer checks whether
               the decision environment is psychologically safe for honest assessment.
```

---

### Layer 2 — Supervision & Oversight

```
Question     : Is there adequate supervision or oversight of this decision?
PASS if      : A qualified second party reviews or approves the decision independently.
FLAG if      : The decision is made by a single person with no review, or the reviewer
               is subordinate to the decision-maker.
Why it matters: Unchecked authority is one of the most reliable predictors of ethical
               failure. Oversight is a structural safeguard, not a bureaucratic hurdle.
```

---

### Layer 3 — [To be defined]

```
Question     : [Your layer question here]
PASS if      : [Define pass condition]
FLAG if      : [Define flag condition]
Why it matters: [Rationale]
```

---

### Layer 4 — [To be defined]

```
Question     : [Your layer question here]
PASS if      : [Define pass condition]
FLAG if      : [Define flag condition]
Why it matters: [Rationale]
```

---

### Layer 5 — [To be defined]

```
Question     : [Your layer question here]
PASS if      : [Define pass condition]
FLAG if      : [Define flag condition]
Why it matters: [Rationale]
```

---

### Layer 6 — [To be defined]

```
Question     : [Your layer question here]
PASS if      : [Define pass condition]
FLAG if      : [Define flag condition]
Why it matters: [Rationale]
```

---

## 3.4 Suggested Layer Ideas (for discussion)

The following are potential layer directions — not yet formalized. Use these as input for defining Layers 3 through N:

| # | Candidate Question | Category |
|---|-------------------|----------|
| A | Are all affected stakeholders represented or consulted? | Context |
| B | Is the decision reversible if problems emerge later? | Context |
| C | Is the intended outcome transparent to those affected? | Content |
| D | Does this decision treat comparable cases consistently? | Content |
| E | Could this decision cause disproportionate harm to a vulnerable group? | Content |
| F | Is the data or information this decision is based on reliable and unbiased? | Content |
| G | Is there a clear person accountable if this decision causes harm? | Context |

## 3.5 How Many Layers?

There is no fixed number. Aviation models typically use 4–6 layers. For ethical assessment, 5–8 layers is a practical range — enough to cover the main risk categories without creating review fatigue.

The right number depends on:
- The stakes of the decision
- The domain (AI, healthcare, finance, policy, etc.)
- The maturity of the organization's ethical culture
