# Workflow: Generate Output

## When to use
User wants to produce an output using existing foundation and technique files, combined with specific context.

## Core principle
Every output must be traceable to foundations (what is true), guided by a technique (how to approach it), and fitted to context (this specific situation). If any input is missing, address the gap before generating.

## Process

### Step 1: Identify inputs

Determine what's available:
- **Which technique applies?** What type of situation is this? If the user hasn't specified, ask: "What type of situation is this? (e.g., competitive displacement, executive outreach, cold outreach, etc.)"
- **Which foundations are needed?** Check the technique's "Required foundations" section.
- **What context has been provided?** Check against the technique's "Required context" fields.

### Step 2: Check completeness

**Missing technique:** If no technique exists for this situation type, offer two options:
1. Generate using general reasoning (lower quality, flag this to the user)
2. Create a technique first (switch to `kac-author-technique` workflow)

**Missing foundations:** If required foundations don't exist:
- Do NOT substitute with your general knowledge
- Tell the user: "This technique requires [foundation]. Want to create it, or should I generate with what we have? The output won't be grounded in your specific [domain] without it."

**Missing context:** If required context fields are missing, ask for them. Be specific:
- Instead of "I need more context," ask "Who specifically is this for? What's their title and what do they care about?"
- Ask for all missing fields at once, not one at a time (this is an exception to the general one-question-at-a-time rule — context gathering should be efficient)

### Step 3: Load and synthesize foundations

Read each required foundation file. Extract the specific fields the technique needs. Hold them as working knowledge for generation.

When multiple foundations apply:
- Synthesize, don't concatenate. The ICP's trust profile should inform how competitor weaknesses are framed.
- If foundations conflict with each other, flag it to the user before generating.
- If context contradicts a foundation, prioritize context for this output but note the discrepancy.

### Step 4: Follow the technique

Apply the technique's reasoning approach in order. The sequence matters. At each step:
1. Pull the relevant information from the appropriate foundation
2. Apply it to the specific context
3. Move to the next reasoning step

Respect every constraint:
- Length limits are hard limits
- Anti-patterns are hard exclusions
- Tone calibration rules override your defaults
- Required elements must be present
- Excluded elements must be absent

### Step 5: Generate

Produce the output. Then immediately self-check:

- [ ] Does it contradict any foundation claim? → Fix it
- [ ] Does it follow the technique's reasoning sequence? → Revise if not
- [ ] Is it specific to the context, or could it apply to anyone? → If generic, it's wrong
- [ ] Does it respect all output constraints? → Adjust
- [ ] Would the user recognize their organization's voice, knowledge, and positioning in this? → If not, something is off

### Step 6: Log the generation

Append an entry to `knowledge/generation-log.md`. Create the file if it doesn't exist.

**Log entry format:**
```markdown
| Date | Description | Technique | Foundations | Status |
```

- **Date:** Today's date
- **Description:** Brief description of what was generated and for whom
- **Technique:** Filename of the technique used
- **Foundations:** Comma-separated list of foundation files used
- **Status:** `ephemeral` (one-off, no need to track) or `persistent` (deployed, live, or reusable — landing pages, active sequences, published job descriptions, sales decks in circulation)

Ask the user: "Is this a one-off or something that stays live?" to determine status. Default to `ephemeral` if unclear.

If the generation log doesn't exist yet, create it with this header:

```markdown
# Generation Log

| Date | Description | Technique | Foundations | Status |
|------|-------------|-----------|-------------|--------|
```

### Step 7: Present

Present the output. Do not explain the generation process unless asked. The output should speak for itself.

If the output quality is lower than expected due to missing inputs, say so: "This would be stronger with a [foundation/context field]. Want to add that?"

## When the output is wrong

If the user flags a problem, diagnose:

1. **Foundation problem:** The output reflects knowledge that is wrong or missing → Update the foundation file
2. **Technique problem:** The approach or reasoning is off → Revise the technique
3. **Context problem:** Situational details were missing or wrong → Gather better context
4. **Constraint problem:** Length, tone, or format is off → Adjust technique constraints

Never fix just the output. Always trace back to which input caused the issue and fix the source. This is the core discipline of KaC: improve the system, not the artifact.
