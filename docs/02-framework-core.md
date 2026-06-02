# 2. Framework Core

## 2.1 Overview

The AITC model combines two mechanisms:

1. **Swiss Cheese Layers** — a stack of independent ethical checks, each examining the case from a different angle
2. **PIOSEE Re-evaluation** — a structured method for going back to the drawing board when a layer catches a problem

Together they form a closed feedback loop: assess, detect, re-evaluate, re-assess.

## 2.2 The Swiss Cheese Metaphor

James Reason's Swiss Cheese Model (1990) describes human system defenses as a series of slices of randomly-holed Swiss cheese arranged vertically and parallel to each other. The holes represent individual weaknesses in individual parts of the system, and they continually vary in size and position. The system produces failures when holes in all slices momentarily align — permitting what Reason called "a trajectory of accident opportunity."

Reason identified four levels at which failures occur: Organisational influences, Unsafe supervision, Preconditions for unsafe acts, and the Unsafe acts themselves. AITC maps these four levels onto ethical equivalents, forming the basis for layer ordering in the framework (see `docs/03-ethical-layers.md`).

> Source: SKYbrary. *James Reason HF Model.* https://skybrary.aero/articles/james-reason-hf-model

```
Hazard -->  [Layer 1]  [Layer 2]  [Layer 3]  [Layer N]  --> Harm
                 O          O          O           O
                  \          \          \           \
              (holes may     (holes may    (holes may    (holes aligned
               not align)    not align)    not align)    = breaks through)
```

In AITC, the "hazard" is an ethically problematic decision, and the "holes" are blind spots in each layer's ethical check. The goal is that at least one layer catches the problem before the decision is approved.

## 2.3 The Ethical Cheese Layers

Each layer in AITC is a structured question or check. A layer can have one of two outcomes:

| Outcome | Meaning |
|---------|---------|
| **PASS** | The layer finds no ethical issue. The case moves to the next layer. |
| **FLAG** | The layer detects a problematic signal. The case is sent to PIOSEE for re-evaluation. |

Layers are ordered from structural/contextual checks (is the environment safe for good decisions?) to substantive ethical checks (is the decision itself ethical?). See `docs/03-ethical-layers.md` for the full layer definitions.

## 2.4 The PIOSEE Re-evaluation Loop

When any layer flags an issue, PIOSEE is activated. PIOSEE does not terminate the process — it resets it. After PIOSEE produces a revised approach, the case re-enters the layer stack from the beginning.

```
[Case] -> [Layer 1] -> [Layer 2] -> ... -> [Layer N] -> APPROVED
              |              |
           [FLAG]         [FLAG]
              |              |
              +----> [PIOSEE: Problem -> Interests -> Options
                              -> Selection -> Execution -> Evaluation]
                              |
                              v
                       [Revised Case] -> [Layer 1] -> ...
```

This creates a deliberate feedback loop. A flag is not a dead end — it is an invitation to think more carefully.

## 2.5 Termination Conditions

| Condition | Outcome |
|-----------|---------|
| All layers PASS | Decision is approved |
| A layer FLAGS after N re-evaluations (configurable) | Decision is escalated or rejected |
| PIOSEE concludes no ethical path exists | Decision is rejected |

## 2.6 Key Design Principles

**Principle 1 — Independence of layers.** Each layer must be evaluated on its own merits, without knowing the outcomes of other layers. This prevents confirmation bias from cascading.

**Principle 2 — Flagging is not failure.** A FLAG means the process is working as designed. It is not a judgment against the case — it is a signal that more thinking is needed.

**Principle 3 — Context before content.** Contextual layers (organizational pressure, supervision, accountability) come before substantive ethical layers. A decision made under coercion or without oversight cannot be fairly evaluated on its ethical merits.

**Principle 4 — Traceable decisions.** Every layer outcome — PASS or FLAG, and why — must be documented. This creates an audit trail that supports accountability and learning.
