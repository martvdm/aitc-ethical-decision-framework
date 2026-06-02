# 5. Case Application Guide

## 5.1 How to Use This Guide

This guide walks through applying the AITC framework to a concrete case. The process is the same for any domain — AI system, policy decision, product feature, organizational process.

**Required before you start:**

- A clearly described case or decision to assess
- Assigned layer reviewers (can be the same person, but independence per layer is preferred)
- A record-keeper for documenting outcomes

---

## 5.2 Step-by-Step

### Step 1 — Define the Case

Write a neutral, one-paragraph description of the decision or system being assessed. Avoid framing that presupposes an outcome.

Template:
```
Case description  : [What is being decided or assessed?]
Decision-maker(s) : [Who is making or has made the decision?]
Affected parties  : [Who is impacted by the outcome?]
Context           : [Domain, organization, timing, stakes]
```

---

### Step 2 — Work Through the Layers

Take the case through each cheese layer in order. For each layer:

1. Read the layer question
2. Gather relevant evidence or information
3. Determine: PASS or FLAG?
4. Document your reasoning

| Layer | Question (abbreviated) | Outcome | Notes |
|-------|----------------------|---------|-------|
| 1 | Is there inappropriate pressure? | PASS / FLAG | |
| 2 | Is there adequate oversight? | PASS / FLAG | |
| 3 | [Layer 3 question] | PASS / FLAG | |
| ... | ... | ... | |
| N | [Layer N question] | PASS / FLAG | |

**If all layers PASS:** The case is approved. Document the outcome and file the layer records.

**If any layer FLAGS:** Proceed to Step 3.

---

### Step 3 — Trigger PIOSEE

Open the PIOSEE Re-evaluation Record (template in `docs/04-piosee-methodology.md`).

Fill in:
- Which layer flagged
- The specific flag condition
- Work through P - I - O - S - E - E

Produce the revised case.

---

### Step 4 — Re-enter the Layer Stack

The revised case goes back to Layer 1. Repeat from Step 2.

Track iterations:

| Iteration | Flagging Layer | PIOSEE Output Summary | Re-enter? |
|-----------|---------------|----------------------|-----------|
| 1 | [Layer] | [What changed] | Y |
| 2 | [Layer or none] | [What changed] | Y / N |
| ... | | | |

---

### Step 5 — Final Decision

| Outcome | Condition |
|---------|-----------|
| **Approved** | All layers PASS in the same iteration |
| **Rejected** | PIOSEE concludes no ethical path exists |
| **Escalated** | Maximum iterations reached without resolution |

Document the final outcome with a summary record:

```
AITC Assessment Summary
-----------------------
Case          : [Case name / ID]
Assessed by   : [Reviewer(s)]
Date          : [Date]
Iterations    : [Number of PIOSEE loops]
Final outcome : APPROVED / REJECTED / ESCALATED
Key changes   : [What changed from the original decision as a result of the process]
Notes         : [Any residual concerns, monitoring requirements, follow-up actions]
```

---

## 5.3 Example — Abbreviated Walkthrough

**Case:** An organization wants to use an AI system to automatically screen job applications, with no human review of rejected candidates.

| Layer | Question | Outcome | Reason |
|-------|----------|---------|--------|
| 1 | Undue pressure? | PASS | No unusual pressure detected |
| 2 | Adequate oversight? | FLAG | No human reviews rejected candidates — no accountability path |

**PIOSEE triggered by Layer 2:**

- **P:** No oversight of automated rejections creates an accountability gap and potential for undetected bias
- **I:** Applicants (fairness, right to fair process), organization (legal risk, reputation), hiring managers (efficiency)
- **O:** A) Keep as-is; B) Human spot-check of 10% of rejections; C) Human review of all rejections; D) Do not deploy
- **S:** Option C — human review of all rejections. Stakes (employment, potential discrimination) are too high for statistical sampling.
- **E:** Assign HR reviewer role, build review queue in ATS, set 48h SLA
- **E:** Verify: does the revised process include human accountability for every rejected candidate? Yes.

**Back to Layer 1:**

| Layer | Outcome |
|-------|---------|
| 1 | PASS |
| 2 | PASS — human review now in place |
| 3 | ... |

Process continues until all layers pass.
