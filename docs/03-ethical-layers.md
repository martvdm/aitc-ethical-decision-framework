# 3. Ethical Cheese Layers

## 3.1 Layer Design Philosophy

Layers in ETC are not abstract ethical theories — they are **practical questions** that a reviewer can answer with Yes or No. Each question targets a specific risk condition that, if left unchecked, creates an ethical blind spot.

The layer ordering follows James Reason's four-level failure model (1990), which identifies how accidents propagate from the top of an organization down to the point of action:

| Reason's Level | Ethical Equivalent in ETC | Layers |
|---------------|---------------------------|--------|
| Organisational influences | Organizational culture, pressure, accountability | 1-4 |
| Unsafe supervision | Oversight, communication, situational awareness | 5-7 |
| Preconditions for unsafe acts | Information quality, bias, privacy | 8-10 |
| Unsafe acts | The decision itself: reversibility, fairness, transparency, proportionality | 11-14 |

Context layers come before content layers. A decision made under coercion, without oversight, or on incomplete information cannot be fairly assessed on its ethical merits until those structural conditions are resolved first.

> Source: SKYbrary. *James Reason HF Model.* https://skybrary.aero/articles/james-reason-hf-model

---

## 3.2 Layer Structure

Every layer follows the same structure:

```
Layer [N] — [Name]
-------------------------------------------------
Question      : [The check, phrased as a Yes/No question]
PASS if       : [Condition for the layer to pass]
FLAG if       : [Condition that triggers re-evaluation]
Reason's level: [Which of the four levels this belongs to]
Why it matters: [Short rationale]
```

A FLAG sends the case to PIOSEE. See `docs/04-piosee-methodology.md`.

---

## 3.3 Layer Definitions

---

### Layer 1 — Organizational and External Pressure

```
Question      : Is there pressure from above (management, deadline, budget) or from
               outside (client, public, media, market) that could compromise the
               integrity of this decision?
PASS if       : No unusual pressure exists, OR pressure is acknowledged and
               counterbalanced by independent review.
FLAG if       : Decision-makers report feeling pushed toward a specific outcome;
               timelines are unrealistic; external parties have a stake in the
               outcome and are applying direct or indirect influence; escalation
               risks retaliation.
Reason's level: Organisational influences
Why it matters: Decisions made under internal or external coercion are rarely free.
               This layer surfaces pressure from any direction before the substantive
               review begins.
```

---

### Layer 2 — Accountability

```
Question      : Is there a clearly named person responsible if this decision causes harm?
PASS if       : A specific individual or role is identified as accountable for the
               outcome — not a team, committee, or system.
FLAG if       : Responsibility is diffuse, shared without clarity, or delegated to an
               automated system with no human owner.
Reason's level: Organisational influences
Why it matters: Without a named owner, harm goes unaddressed and learning from failure
               is impossible. Accountability is the organizational backbone of ethical
               decision-making.
               Source: IEEE CertifAIEd accountability criteria.
```

---

### Layer 3 — Psychological Safety

```
Question      : Is it safe for anyone involved to raise concerns about this decision
               without fear of retaliation or being ignored?
PASS if       : There is a clear, accessible channel for raising objections; past
               concerns have been taken seriously; no one faces negative consequences
               for speaking up.
FLAG if       : There are signs that objections are suppressed, dismissed, or penalized;
               junior team members are excluded from review; the culture treats
               dissent as disloyalty.
Reason's level: Organisational influences
Why it matters: Ethical failures are frequently visible to someone lower in the
               hierarchy before they escalate. If raising the alarm is unsafe,
               the alarm never sounds.
               Source: CRM psychological safety principles.
```

---

### Layer 4 — Time Pressure and Stress

```
Question      : Is this decision being made under conditions of time pressure, fatigue,
               or stress that could impair ethical judgment?
PASS if       : Adequate time exists for reflection and review; decision-makers are not
               operating under crisis conditions without support.
FLAG if       : The decision must be made immediately with no review window; key
               people are fatigued or under significant stress; urgency is being used
               to bypass normal review.
Reason's level: Organisational influences
Why it matters: Time pressure and stress are among the most reliable predictors of
               ethical shortcuts. Aviation CRM training explicitly targets this risk
               because haste collapses the decision-making process.
               Source: CRM human factors — fatigue and stress.
```

---

### Layer 5 — Supervision and Extra Pair of Eyes

```
Question      : Has someone independent taken a step back and reviewed this decision
               with fresh eyes?
PASS if       : A qualified second party — not subordinate to the decision-maker —
               has reviewed the decision independently and without pressure to agree.
FLAG if       : The decision is made by a single person with no independent review;
               the reviewer is subordinate to or influenced by the decision-maker;
               review is a formality with no real authority to push back.
Reason's level: Unsafe supervision
Why it matters: Distance and independence are what make supervision valuable. A review
               that rubber-stamps decisions is not a layer — it is a hole in one.
               Taking a step back creates the space for a genuinely different
               perspective to surface problems that proximity conceals.
```

---

### Layer 6 — Communication and Consultation

```
Question      : Have all parties who are affected by or relevant to this decision been
               informed and consulted?
PASS if       : Affected parties are identified; relevant perspectives have been sought
               before the decision is finalized; no major stakeholder is surprised
               by the outcome.
FLAG if       : Key affected parties were not consulted; information was withheld from
               people who needed it; the decision was made in isolation without
               seeking input.
Reason's level: Unsafe supervision
Why it matters: Decisions made without consulting those affected miss information that
               would change the outcome. CRM identifies communication failure as a
               direct contributor to accidents and ethical failures alike.
               Source: CRM communication principles — SKYbrary.
```

---

### Layer 7 — Situational Awareness

```
Question      : Does the decision-maker have a complete and accurate picture of the
               situation?
PASS if       : All relevant facts, context, and constraints are known and have been
               considered; no known information gaps exist that could materially
               affect the decision.
FLAG if       : The decision-maker is working with incomplete, outdated, or
               contradictory information; relevant context has not been factored in;
               assumptions are being treated as facts.
Reason's level: Unsafe supervision
Why it matters: In aviation, loss of situational awareness is a direct precursor to
               accidents. In ethics, decisions made without a full picture are not
               just uninformed — they are unfair to those affected by them.
               Source: CRM situational awareness — SKYbrary.
```

---

### Layer 8 — Facts and Information Quality

```
Question      : Is the information this decision is based on complete, verified, and
               free from significant gaps?
PASS if       : Key facts have been checked against reliable sources; assumptions
               are labeled as such; the information base is sufficient to make a
               well-founded decision.
FLAG if       : The decision rests on unverified claims, secondhand information, or
               data of uncertain quality; critical facts are missing or contested.
Reason's level: Preconditions for unsafe acts
Why it matters: An ethically well-intentioned decision based on bad information can
               still cause serious harm. Quality of information is a precondition
               for quality of ethics.
               Source: Markkula Center for Applied Ethics — "Get the Facts" step.
```

---

### Layer 9 — Bias

```
Question      : Could this decision create, reinforce, or amplify bias against any
               individual or group?
PASS if       : The decision has been examined for differential impact; no group is
               disproportionately disadvantaged without justification.
FLAG if       : The decision or the data it relies on contains known or plausible bias;
               a protected or vulnerable group bears a disproportionate share of the
               negative outcomes; bias testing has not been performed.
Reason's level: Preconditions for unsafe acts
Why it matters: Bias in decisions is often invisible to those who benefit from the
               status quo. This layer requires an active check, not the absence of
               obvious discrimination.
               Source: NIST AI RMF MAP 5.1; IEEE CertifAIEd algorithmic bias criteria.
```

---

### Layer 10 — Privacy

```
Question      : Does this decision respect the privacy of those affected?
PASS if       : Personal data is handled in accordance with applicable law and
               reasonable expectations; privacy intrusions are proportionate and
               necessary; individuals retain meaningful control over their own
               information.
FLAG if       : The decision involves collecting, using, or sharing personal data
               beyond what is necessary; individuals are not aware of how their
               data is used; privacy is treated as a compliance checkbox rather than
               a genuine protection.
Reason's level: Preconditions for unsafe acts
Why it matters: Privacy is a precondition for autonomy and dignity. A decision that
               erodes privacy — even incidentally — undermines the trust that makes
               ethical relationships possible.
               Source: IEEE CertifAIEd privacy criteria.
```

---

### Layer 11 — Reversibility

```
Question      : Can this decision be reversed or corrected if it turns out to be wrong?
PASS if       : A realistic path exists to undo or substantially mitigate the decision
               if problems emerge; monitoring is in place to detect when reversal
               is needed.
FLAG if       : The decision is irreversible or practically impossible to correct once
               made; no monitoring or review mechanism exists after implementation.
Reason's level: Unsafe acts
Why it matters: Irreversible decisions demand a higher standard of ethical scrutiny
               before they are made. The ability to course-correct is itself an
               ethical safeguard.
               Source: General ethics frameworks — precautionary principle.
```

---

### Layer 12 — Consistency

```
Question      : Does this decision treat comparable cases consistently?
PASS if       : Similar situations have been decided in the same way, or differences
               in treatment are justified by morally relevant distinctions.
FLAG if       : This decision would be treated differently from a comparable case
               without a principled reason; the same rule is applied differently
               depending on who is involved.
Reason's level: Unsafe acts
Why it matters: Inconsistency is one of the clearest markers of unfairness. Equal
               treatment of comparable cases is a minimum condition for ethical
               decision-making.
               Source: Markkula Center for Applied Ethics — fairness lens.
```

---

### Layer 13 — Transparency

```
Question      : Would you be comfortable if this decision and its full reasoning were
               made public?
PASS if       : The decision and its rationale could withstand public scrutiny;
               nothing in the reasoning would need to be concealed or reframed to
               avoid embarrassment or criticism.
FLAG if       : The reasoning relies on information that would be problematic if
               disclosed; the decision would look significantly different under
               public examination; key motivations are not reflected in the
               stated rationale.
Reason's level: Unsafe acts
Why it matters: The transparency test is one of the oldest practical ethics checks.
               If a decision cannot survive the light of day, that is evidence
               it should not be made in the dark.
               Source: Common ethics checklist practice; Markkula Center.
```

---

### Layer 14 — Proportionality

```
Question      : Is the impact of this decision proportional to its intended benefit?
PASS if       : The harm or intrusion caused by the decision is the minimum necessary
               to achieve the legitimate goal; less impactful alternatives have
               been considered and rejected with reasons.
FLAG if       : The negative impact on affected parties is disproportionate to the
               benefit; a less harmful alternative exists that has not been
               seriously considered.
Reason's level: Unsafe acts
Why it matters: Even justified decisions can be unethical if they impose unnecessary
               harm. Proportionality is the bridge between intention and outcome.
               Source: IEEE proportionality principle; EU AI Act fundamental rights
               impact assessment.
```

---

## 3.4 Layer Summary

| Layer | Name | Reason's Level |
|-------|------|---------------|
| 1 | Organizational and External Pressure | Organisational influences |
| 2 | Accountability | Organisational influences |
| 3 | Psychological Safety | Organisational influences |
| 4 | Time Pressure and Stress | Organisational influences |
| 5 | Supervision and Extra Pair of Eyes | Unsafe supervision |
| 6 | Communication and Consultation | Unsafe supervision |
| 7 | Situational Awareness | Unsafe supervision |
| 8 | Facts and Information Quality | Preconditions |
| 9 | Bias | Preconditions |
| 10 | Privacy | Preconditions |
| 11 | Reversibility | Unsafe acts |
| 12 | Consistency | Unsafe acts |
| 13 | Transparency | Unsafe acts |
| 14 | Proportionality | Unsafe acts |
