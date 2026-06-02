# 2. Framework Core

## 2.1 Overview

The ETC model combines two mechanisms:

1. **Swiss Cheese Layers**: a stack of independent ethical checks, each examining the case from a different angle
2. **PIOSEE Re-evaluation**: a structured method for going back to the drawing board when a layer catches a problem

Together they form a closed feedback loop: assess, detect, re-evaluate, re-assess.

## 2.2 The Swiss Cheese Metaphor

James Reason's Swiss Cheese Model (1990) describes human system defenses as a series of slices of randomly-holed Swiss cheese arranged vertically and parallel to each other. The holes represent individual weaknesses in individual parts of the system, and they continually vary in size and position. The system produces failures when holes in all slices momentarily align: permitting what Reason called "a trajectory of accident opportunity."

Reason identified four levels at which failures occur: Organisational influences, Unsafe supervision, Preconditions for unsafe acts, and the Unsafe acts themselves. ETC maps these four levels onto ethical equivalents, forming the basis for layer ordering in the framework (see `docs/03-ethical-layers.md`).

> Source: SKYbrary. *James Reason HF Model.* https://skybrary.aero/articles/james-reason-hf-model

```
Hazard -->  [Layer 1]  [Layer 2]  [Layer 3]  [Layer N]  --> Harm
                 O          O          O           O
                  \          \          \           \
              (holes may     (holes may    (holes may    (holes aligned
               not align)    not align)    not align)    = breaks through)
```

In ETC, the "hazard" is an ethically problematic decision, and the "holes" are blind spots in each layer's ethical check. The goal is that at least one layer catches the problem before the decision is approved.

## 2.3 The Ethical Cheese Layers

Each layer in ETC is a structured question or check. A layer can have one of two outcomes:

| Outcome | Meaning |
|---------|---------|
| **PASS** | The layer finds no ethical issue. The case moves to the next layer. |
| **FLAG** | The layer detects a problematic signal. The case is sent to PIOSEE for re-evaluation. |

Layers are ordered from structural/contextual checks (is the environment safe for good decisions?) to substantive ethical checks (is the decision itself ethical?). See `docs/03-ethical-layers.md` for the full layer definitions.

## 2.4 The PIOSEE Re-evaluation Loop

When any layer flags an issue, PIOSEE is activated. PIOSEE does not terminate the process: it resets it. After PIOSEE produces a revised approach, the case re-enters the layer stack from the beginning.

```
[Case] -> [Layer 1] -> [Layer 2] -> ... -> [Layer N] -> APPROVED
              |              |
           [FLAG]         [FLAG]
              |              |
              +----> [PIOSEE: Problem -> Information -> Options
                              -> Select -> Execute -> Evaluate]
                              |
                              v
                       [Revised Case] -> [Layer 1] -> ...
```

This creates a deliberate feedback loop. A flag is not a dead end: it is an invitation to think more carefully.

## 2.5 Termination Conditions

| Condition | Outcome |
|-----------|---------|
| All layers PASS | Decision is approved |
| A layer FLAGS after N re-evaluations (configurable) | Decision is escalated or rejected |
| PIOSEE concludes no ethical path exists | Decision is rejected |

## 2.6 Why Not a Decision Tree?

A natural question when first encountering ETC is: why does a FLAG send you all the way back to the start, instead of branching to the next logical step in a pre-mapped decision tree?

The answer is that a decision tree and a full re-evaluation solve fundamentally different problems.

A decision tree works well when the problem space is known in advance. You map out the possible scenarios, define the branches, and follow the logic. It is fast, consistent, and easy to audit. For a fixed, finite set of situations: tax filing, medical triage protocols, legal eligibility checks: decision trees are exactly the right tool.

Ethics is not that kind of problem.

Ethical situations are contextual, dynamic, and frequently novel. No tree can anticipate every combination of pressure, stakeholder interest, information gap, and value conflict that a real case brings. The moment a layer flags an issue, it means something about the case was not fully understood: and that changes the ground under every subsequent layer. A branch in a tree assumes the problem is still the same problem; a FLAG in ETC means it probably is not.

There is also a deeper issue: layers in ETC interact. Fixing the accountability gap found in Layer 2 may change what the bias layer finds in Layer 9. Addressing a privacy concern in Layer 10 may reopen questions about proportionality in Layer 14. A decision tree cannot model these interactions because it was designed when the problem was thought to be simpler than it turned out to be. Restarting from Layer 1 with a revised case allows the full stack to see the new picture.

This is why PIOSEE is not a shortcut: it is a structured way of going back to the drawing board. The P step forces you to name exactly what went wrong. The I step requires you to gather information you did not have before. The O step demands that you consider alternatives you may have dismissed too quickly. Only then does the revised case earn the right to re-enter the layer stack.

In aviation terms: when a crew encounters an unexpected failure, they do not consult a flowchart and follow the branch. They assess the situation from scratch, consider all available options, and select the safest path forward. The situation is always new. The discipline is always the same.

ETC applies the same logic to ethics. A decision tree optimizes for the scenarios you anticipated. ETC prepares you for the ones you did not.

## 2.7 Key Design Principles

**Principle 1 — Independence of layers.** Each layer must be evaluated on its own merits, without knowing the outcomes of other layers. This prevents confirmation bias from cascading.

**Principle 2 — Flagging is not failure.** A FLAG means the process is working as designed. It is not a judgment against the case. It is a signal that more thinking is needed.

**Principle 3 — Context before content.** Contextual layers (organizational pressure, supervision, accountability) come before substantive ethical layers. A decision made under coercion or without oversight cannot be fairly evaluated on its ethical merits.

**Principle 4 — Traceable decisions.** Every layer outcome (PASS or FLAG, and why) must be documented. This creates an audit trail that supports accountability and learning.
