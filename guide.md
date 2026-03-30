# How to Use Knowledge-as-Code

A practical guide. Assumes you have a KaC repository set up (see [Quick start](README.md#quick-start) if not).

---

## 1. How to create a foundation

A foundation is a declarative file that captures what is true about one concept in your domain — your ICP, a competitor, your product, your messaging, your brand voice. It says what IS. It never says what to DO.

### Pick the concept

Each foundation covers one concept. Don't combine your ICP and your messaging into one file. Common foundation types:

| Foundation | What it captures |
|---|---|
| `foundation-icp-[segment].md` | Who you sell to, what they care about, how to recognize them |
| `foundation-competitor-[name].md` | What they do well, where they fall short, when they win |
| `foundation-product-[name].md` | What it does, how it works, what it doesn't do |
| `foundation-messaging-[scope].md` | Core value prop, proof points, language choices |
| `foundation-brand-voice.md` | How you sound, formality range, personality traits |

### Write it by interviewing yourself

The hard part isn't the format — it's the thinking. You're forcing yourself to write down what you actually know, honestly, in a way a machine can use.

Start with the questions that matter for your concept type. For an ICP:

- Who is the ideal customer company? Industry, size, stage, tech stack.
- Who is the buyer? Title, function, what they care about.
- What situation are they in before they find you?
- What triggers them to start looking?
- What signals tell you this is NOT the right prospect?

For a competitor:

- What do they genuinely do well?
- Where do they fall short for your specific ICP?
- In what situations are they actually the better choice?
- What causes their customers to look at alternatives?

For a product:

- What does it do, and for whom?
- What are its limitations? What does it NOT do?
- What's the deployment reality? (Not the marketing version — the real one.)

### Structure it

Use structured fields for factual claims, prose only for nuance. Include negative specification — what's NOT true is as important as what is.

```markdown
# Foundation: [Type] — [Specific Concept]

## Last validated
[Date] by [Your name/role]

## [Section relevant to concept]

- **Field:** Value
- **Field:** Value

## What This Is NOT

- [Explicit exclusions]

## Known Gaps

- [Things you haven't validated yet — mark them honestly]
```

### Check it

Before saving, verify:

- Every claim is something you'd stand behind in a meeting. No aspirational statements dressed as facts.
- Nothing tells the AI what to do — that belongs in a technique.
- Nothing is specific to one situation — that's context.
- Weaknesses and limitations are included. If a competitor is better at something, say so.
- The "Last validated" date is set.

Save to `knowledge/foundations/foundation-[concept].md`.

See [examples/foundations/](examples/foundations/) for complete examples.

---

## 2. How to create a technique

A technique encodes how an experienced practitioner approaches a type of situation. It tells AI how to think — not what to write. The same technique, given different foundations and context, should produce different outputs every time.

### Define the scope

A technique is scoped by situation type, not output format. "Competitive displacement" is a good scope. "Email" is not — you'd write emails in many different situations, each needing different reasoning.

Ask yourself:

- What type of situation does this technique cover?
- What outputs will it generate? (emails, one-pagers, decks, talking points)
- Which foundation files does it need?

### Research first, then encode your expertise

Start with what's known. Look for established methodologies, practitioner content, and data-backed findings relevant to your situation type. Then layer your own experience on top — the things research can't surface.

### Write the technique

A technique has five parts:

**1. Required foundations** — Which foundation files the AI must load. If one is missing, the technique should halt, not improvise.

```markdown
## Required Foundations

| Foundation | What you need from it |
|---|---|
| `foundation-icp-[segment].md` | Buyer persona, pain signals, trust profile |
| `foundation-product-[name].md` | Capabilities, limitations, proof points |
```

**2. Required context** — What must be provided at generation time. These are the fields that make each output unique.

```markdown
## Required Context

| Field | Required? | Description |
|---|---|---|
| Target persona | Yes | Who this output is for — role, seniority, what they care about |
| Output format | Yes | Email, one-pager, talking points, slide deck |
| Specific objective | Yes | What should happen after they engage with this output |
| Prospect situation | No | Trigger events, objections raised, competitive dynamics |
```

**3. Reasoning approach** — Step-by-step instructions for how to think through the problem. This is the core of the technique. Order matters — each step builds on the previous one.

```markdown
## Reasoning Approach

### Step 1: Establish the gap
Describe the buyer's current state in their language (from ICP foundation).
Identify the cost of staying where they are.
Connect to the trigger event (from context).

### Step 2: Construct the narrative
Open with a shift the buyer can already feel.
Show the future state — what changes if the gap is closed.
Bridge with capabilities (from product foundation) as enablers, not features.

### Step 3: Select proof
Choose evidence that matches the buyer's trust profile (from ICP).
Match proof type to deal stage (from context).
...
```

Include WHY at each step — not just what to do, but why it works. This helps the AI make judgment calls.

**4. Output constraints** — Hard limits on tone, length, format, what to include and exclude.

**5. Anti-patterns** — What to avoid and why it fails. Be specific.

```markdown
## Anti-Patterns

| Pattern | Why it fails |
|---|---|
| Leading with features | Buyer hasn't felt the gap yet — features are meaningless without it |
| Same pitch for every persona | A data engineer and a CFO need different evidence and language |
| Claiming superiority where you're weaker | Destroys credibility when the buyer checks |
```

### Apply the swap test

If you replaced all the foundation files with a completely different organization's knowledge (different ICP, different product, different competitors), would the reasoning approach still be structurally valid? If yes, the technique is properly separated. If no, it contains knowledge that belongs in a foundation.

Save to `knowledge/techniques/technique-[situation-type].md`.

See [examples/techniques/](examples/techniques/) for a complete example.

---

## 3. How to generate an output

Generation is where foundations, techniques, and context combine into a specific artifact. This is the payoff — if the foundations are honest and the technique is sound, outputs come fast and grounded.

### Gather your inputs

You need three things:

1. **A technique** — which approach applies to this situation?
2. **The foundations it requires** — check the technique's "Required foundations" section.
3. **Context** — the specific details for this instance.

### Provide context

Context is everything specific to this moment. Check the technique's "Required context" section and provide each field. Be specific:

- **Who:** "Maria Chen, VP Engineering at a Series C fintech, 200-person team, currently on Datadog for infrastructure monitoring but no data observability."
- **What:** "Book a 30-minute discovery call." (Not "generate interest.")
- **Situational specifics:** "They just migrated from Redshift to Snowflake. She mentioned data quality issues in her conference talk last month. Currently evaluating Monte Carlo."

Don't be vague. "A technical buyer at a mid-market company" gives the AI nothing to work with. The whole point of context is specificity — it's what makes this output different from every other output the technique could produce.

### Generate

Give the AI the technique, foundations, and context. A prompt looks like this:

> "Generate a post-meeting follow-up email.
>
> **Technique:** technique-buyer-persuasion
> **Foundations:** foundation-icp-enterprise, foundation-product-meridian, foundation-competitor-datadog
>
> **Context:**
> - **Who:** Maria Chen, VP Engineering, Series C fintech (FinReach), 200-person engineering team
> - **Objective:** Book a 30-minute technical deep-dive with her data engineering lead
> - **Situation:** Met at DataEngConf. She's evaluating Monte Carlo but frustrated with the setup complexity. Asked about dbt integration and real-time alerting. Mentioned her team wastes ~10 hours/week on data quality triage. Budget approved for Q2."

The AI follows the technique's reasoning approach step by step, grounds every claim in the foundations, and fits the output to your context.

### Check the output

A good output should be:

- **Specific to the context.** If you could swap the prospect's name and it still reads the same, it's too generic.
- **Grounded in foundations.** Every claim, proof point, and positioning choice should trace back to a foundation file. Nothing made up.
- **Faithful to the technique.** The reasoning approach was followed in order. Constraints were respected. Anti-patterns were avoided.

### When the output is wrong

Don't just fix the output. Trace back to what caused the problem:

| Symptom | Likely cause | Fix |
|---|---|---|
| Claims that aren't true | Foundation is stale or incomplete | Update the foundation |
| Wrong tone or structure | Technique reasoning is off | Revise the technique |
| Generic, could-be-anyone feel | Context was too thin | Provide more specific context |
| Missed a key point | Foundation doesn't cover it | Add to the foundation |

Fix the source. Every fix improves every future output that uses those inputs.

### Log it

After generating, log the output in `knowledge/generation-log.md`:

| Date | Description | Technique | Foundations | Status |
|------|-------------|-----------|-------------|--------|
| 2026-03-30 | Post-meeting email for Maria Chen, FinReach | technique-buyer-persuasion | icp-enterprise, product-meridian, competitor-datadog | ephemeral |

Mark outputs as **persistent** if they stay live (landing pages, published decks, active email sequences) — these need regeneration when foundations change. Mark as **ephemeral** if they're one-off.

---

## The cycle

Foundations get richer with every customer conversation, competitive insight, and product release. Techniques get sharper with every output that lands or misses. Context is gathered fresh every time.

The more you invest in the knowledge layer, the faster and better every output gets. That's the whole point — outputs are disposable. The knowledge is the asset.
