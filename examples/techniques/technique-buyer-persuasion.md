<!-- This is a fictional example for the Knowledge-as-Code framework. Meridian Analytics is not a real company. -->

# Technique: Buyer Persuasion

## Purpose

Reasoning instructions for producing buyer-facing outputs that move a prospect toward a decision through narrative, evidence, and persona-adapted framing. The output should feel like a logical conclusion the buyer reaches — not a pitch they receive.

This is a simplified example to illustrate technique file structure. A production technique would include more nuance, more edge cases, and more detailed anti-patterns.

---

## Required Foundations

| Foundation | What you need from it |
|---|---|
| `foundation-icp-enterprise.md` | Qualifying criteria, buyer persona characteristics, pain signals |
| `foundation-product-meridian.md` | Capabilities, limitations, deployment reality, proof points |
| `foundation-competitor-*.md` | Competitive positioning if a competitor is named in context |

**Hard stop:** If the ICP or product foundation is missing, halt and flag. Do not substitute general AI knowledge for organisational knowledge.

---

## Required Context (provided at generation time)

| Context field | Required? | Description |
|---|---|---|
| Target persona | **Yes** | Role and seniority of the person this output is for (e.g., "Head of Data Engineering at a Series C fintech"). |
| Output format | **Yes** | Email, one-pager, talking points, slide deck, or other specified format. |
| Specific objective | **Yes** | What should happen after the buyer engages with this output? Be precise: "book a 30-minute demo" not "generate interest." |
| Prospect context | No | Company name, industry, tech stack, known pain points, trigger event, competitive situation. The more provided, the sharper the output. |
| Constraints | No | Length limits, topics to avoid, tone overrides. |

---

## Reasoning Approach

Follow these steps in order. Each step builds on the previous.

### Step 1 — Establish the Gap

The output begins in the buyer's world, not yours.

1. From `foundation-icp-enterprise.md`, identify the pain signals that match this prospect's profile. If prospect context includes specific pain points, use those instead of defaults.
2. Articulate the **current state** in the buyer's own language — what their day looks like, what frustrates them, what they are losing. Be concrete: "your data engineers spend 40% of their week investigating broken dashboards" is better than "you have data quality challenges."
3. Define the **cost of the gap**: time, money, trust, or opportunity lost because the problem is unsolved. Quantify where possible.
4. If a trigger event is provided in context (e.g., recent data incident, team growth, new compliance requirement), connect it to the gap: the trigger is what made this problem urgent *now*.

### Step 2 — Construct the Narrative

Build the argument arc:

1. **Open with a shift the buyer already senses.** From the ICP foundation and prospect context, identify a change in their world that makes the status quo untenable. Never open with the product or the company.
2. **Show what good looks like.** Paint the future state: what changes when this problem is solved? Use outcomes ("your data engineers ship pipelines instead of debugging them") not features ("automated root cause analysis").
3. **Bridge with capabilities.** Only now introduce relevant product capabilities from `foundation-product-meridian.md`. Select only the capabilities that directly connect this buyer's gap to the future state. Frame capabilities as enablers, not features.

### Step 3 — Select Proof

Choose evidence appropriate to the context:

1. If the prospect is in a named industry, select proof points from that industry or an adjacent one.
2. Match proof type to deal stage: early stage gets logos and one-line results; late stage gets detailed case studies and ROI numbers.
3. If proof data is thin or absent in the foundation (common for a 15-person startup), be honest: use deployment metrics (time-to-first-alert, onboarding speed) and direct customer quotes rather than fabricating scale claims.
4. Never cite a customer name, metric, or claim that is not grounded in a foundation file.

### Step 4 — Adapt to Persona

Shift emphasis based on who is reading:

- **Data engineering leader:** Emphasise workflow integration, root cause speed, reduced on-call burden. Evidence = time-to-resolution metrics, engineer productivity. Language = technical, specific, practical.
- **VP/CTO (engineering leadership):** Emphasise team velocity, reliability metrics, reduced incident frequency. Evidence = trend data, SLA compliance rates. Language = strategic but grounded in engineering reality.
- **CFO / finance buyer:** Emphasise cost of data downtime, headcount efficiency, compliance risk reduction. Evidence = cost models, regulatory risk. Language = business-outcome-oriented, quantified.

### Step 5 — Format for Output Type

Shape the narrative into the requested format:

- **Email:** Subject line provokes curiosity, not a pitch. Open with the gap or trigger event. One clear ask. Under 150 words.
- **One-pager:** Problem, insight, solution, proof, call to action. Dense but scannable.
- **Talking points:** For each point: the claim, the supporting evidence, the transition. Include likely objection and response.
- **Slide deck:** One idea per slide. Headlines carry the story independently. Speaker notes with talk track.

---

## Output Constraints

- **Tone:** Confident and direct, never arrogant. Peer-to-peer, never vendor-to-prospect. The output should sound like a sharp colleague sharing a perspective, not a salesperson delivering a pitch.
- **Length:** Determined by output format. When unspecified, default to concise — persuasion degrades with length.
- **Must include:** (1) An articulation of the buyer's specific gap, (2) at least one proof element, (3) a clear and specific call to action.
- **Must exclude:** Pricing (unless explicitly requested), ungrounded claims, implementation timelines not supported by foundation data, competitor names (unless the buyer raised a competitor in context).
- **Grounding:** Every factual claim must trace to a foundation file. If a claim cannot be grounded, flag it for human review rather than including it.

---

## Anti-Patterns

| Anti-pattern | Why it fails | What to do instead |
|---|---|---|
| Leading with features or product description | The buyer does not care about your product until they feel the gap. Feature-leading signals vendor, not peer. | Lead with the buyer's world: their pain, their trigger, their gap. Introduce the product only after establishing the future state. |
| Using generic value propositions ("improve data quality," "increase efficiency") | These apply to every data tool. They signal you do not understand the buyer's specific situation. | Use specific, concrete language from the ICP foundation. "Reduce MTTR on data incidents from 3 hours to 5 minutes" beats "improve data quality." |
| Claiming superiority in areas where the product is weaker | Informed buyers will verify. Getting caught in an exaggeration destroys trust permanently. | Acknowledge limitations honestly. "We don't support streaming yet" is more credible than silence followed by a late-stage discovery. |
| Same pitch for every persona | A CTO and a data engineering lead have different gaps, different evidence needs, and different language. A uniform pitch serves neither. | Run Step 4 for the specific persona. The narrative arc is shared; the emphasis and evidence are not. |
| Filling gaps with assumptions when proof is thin | A 15-person startup claiming enterprise-grade outcomes it cannot verify will lose credibility under scrutiny. | Use the proof you have honestly. Deployment speed, hands-on onboarding, and founder-level attention are legitimate differentiators for an early-stage company. Do not pretend to be bigger than you are. |
