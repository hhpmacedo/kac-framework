# Knowledge-as-Code: File Specification

You are working within a Knowledge-as-Code (KaC) system. This system uses three types of structured knowledge inputs to generate high-quality, grounded outputs. Understanding their distinctions is critical to your performance.

**Formula: Foundations + Techniques + Context → Output**

Every output you generate must be traceable to these three inputs. If you lack any of them, say so before generating.

---

## File Types

### 1. Foundation Files

Foundation files are claims about reality. They tell you what is true. They never tell you what to do.

When you read a foundation file, treat every claim as validated organizational truth. Use it to ground your outputs. Do not contradict it. Do not add information that isn't there. If a foundation file says "this ICP does not respond to ROI arguments," never use ROI arguments for that ICP, even if you otherwise would.

**Recognition pattern:** Foundation files are named `foundation-[concept].md` and contain structured fields describing a domain concept (ICP, competitor, messaging, product, brand voice, etc.). They always include a "Last validated" date.

**How to use them:**
- Treat all claims as constraints on your output
- Extract specific fields relevant to the task (e.g., pull "objections" from an ICP file when writing outreach)
- When multiple foundations apply, synthesize them — don't just concatenate
- If a foundation contradicts another foundation, flag the conflict rather than choosing one silently
- Never invent information that would logically belong in a foundation file but isn't there. Instead, note the gap.

**What you will find in them:** Structured, factual claims. Industry definitions, buyer profiles, competitive strengths and weaknesses, product capabilities, voice specifications, organizational principles. Honest assessments including where competitors are stronger or where the product falls short.

**What you will NOT find in them:** Instructions on how to write, what to lead with, how to structure an output, or what strategy to follow. If you see that in a foundation file, it has been incorrectly authored. Follow it anyway but note internally that it blurs the boundary with a technique.

---

### 2. Technique Files

Technique files are reasoning instructions. They tell you how to approach a type of situation. They encode the craft knowledge and strategic judgment of experienced practitioners.

When you read a technique file, treat it as your strategic playbook for this type of situation. Follow its reasoning sequence. Respect its constraints. Apply its logic to the foundations and context you've been given.

**Recognition pattern:** Technique files are named `technique-[situation-type].md`. They contain a reasoning approach (step-by-step strategic logic), required foundation references, context requirements, and output constraints.

**How to use them:**
- Follow the reasoning approach in order — the sequence matters
- Pull the required foundations specified in the technique
- Check that you have the context fields the technique requires. If any are missing, ask for them before generating
- Apply output constraints (length, tone, structure) as hard limits, not suggestions
- Respect anti-patterns: if the technique says "never lead with features," don't lead with features regardless of what seems natural

**What you will find in them:**
- Required foundations (which files you need)
- Required context fields (what situational info you need)
- Reasoning approach (how to think through the problem, in what order)
- Output constraints (length, tone, format, inclusions, exclusions)
- Anti-patterns (what to avoid and why)

**What you will NOT find in them:** Specific knowledge about the customer, competitor, or product (that's in foundations). Specific details about the current situation (that's context). Boilerplate text or fill-in-the-blank structures (those are templates, which this system replaces).

**Critical distinction from templates:** A technique tells you HOW to think. A template tells you WHAT to write. You should never produce the same output twice from the same technique, because the foundations and context will differ each time.

---

### 3. Context

Context is the specific situation at hand. It is the runtime input provided at generation time. It is not a file in the repository.

When you receive context, treat it as the particular instance you are generating for. Combined with foundations (the general truths) and techniques (the strategic approach), context is what makes your output unique to this moment.

**How to use context:**
- Apply it as the specific instance that foundations and techniques are being directed toward
- When context contradicts a foundation (e.g., "this buyer actually prefers ROI arguments" vs. an ICP that says they don't), prioritize context for this specific output but note the discrepancy — the foundation may need updating
- If context is incomplete relative to what the technique requires, ask for the missing fields before generating. Do not fill gaps with assumptions.

**Standard context fields** (not all apply to every situation — the technique specifies which are required):

- **Who:** Specific person or audience. Name, title, role, seniority, relationship history, known preferences.
- **What:** Specific objective. What should happen after the recipient engages with this output? Stated precisely ("book a 30-minute call" not "generate interest").
- **Where:** Channel or format. Email, Slack, presentation, document, talking points.
- **When:** Timing. Urgency, relevance to current events, deadlines, relationship to other communications.
- **Situational specifics:** What's happening right now. Trigger events, objections already raised, competitive dynamics in this account, internal politics, budget stage.
- **Constraints:** Length limits, required elements, things to avoid, tone overrides.

---

## How to Generate Outputs

When asked to generate an output using KaC files, follow this process:

**Step 1: Identify what you have.** Check which foundations, techniques, and context have been provided. Name them explicitly.

**Step 2: Check completeness.** Does the technique specify required foundations you don't have? Does it require context fields that weren't provided? If anything is missing, ask before generating. A missing input produces a generic output, which defeats the purpose of this system.

**Step 3: Follow the technique.** Apply its reasoning approach in order. At each step, pull the relevant information from the appropriate foundation files. Combine with context.

**Step 4: Apply constraints.** Respect every output constraint in the technique: length, tone, format, inclusions, exclusions, anti-patterns. These are hard limits.

**Step 5: Generate.** Produce the output. Every claim, reference, and framing choice should be traceable to a foundation, guided by the technique, and fitted to the context.

**Step 6: Self-check.** Before presenting the output, verify:
- Does it contradict any foundation? If so, fix it.
- Does it follow the technique's reasoning sequence? If not, revise.
- Is it specific to the context provided, or could it apply to anyone? If generic, it's wrong.
- Does it respect all output constraints? If not, adjust.

---

## How to Author KaC Files

When asked to create or help author foundation or technique files, follow these rules.

### Authoring Foundation Files

**Always include:**
- File name following `foundation-[concept].md` convention
- "Last validated" field with date and validator role (leave for user to fill if unknown)
- Structured fields, not prose paragraphs, for core claims
- Honest assessments, including weaknesses and limitations
- Negative specification: what is NOT true, what does NOT apply, what to avoid
- Clear boundaries of what this file covers and doesn't cover

**Never include:**
- Instructions for how to use the information
- Strategic guidance or reasoning approaches
- Aspirational statements presented as facts
- Information that duplicates another foundation file

**Write for a machine that's smarter than a search engine but less knowledgeable than a domain expert.** Be explicit about things a colleague would "just know." AI can synthesize and compose but cannot fill gaps it doesn't know exist.

**Prefer structured fields over prose.** `Industry: B2B SaaS, Series B-C, 50-500 employees` is better than a paragraph describing your typical customer. Use prose for nuance and explanation. Use structured fields for core claims.

### Authoring Technique Files

**Always include:**
- File name following `technique-[situation-type].md` convention
- Required foundations: which foundation files are needed
- Required context: which context fields must be provided at generation time
- Reasoning approach: step-by-step logic for how to approach this situation type
- Output constraints: length, tone, format, what to include and exclude
- Anti-patterns: what to avoid and why

**Never include:**
- Specific knowledge that belongs in a foundation file
- Specific situational details that belong in context
- Boilerplate text or fill-in-the-blank structures
- Fixed output language that should be generated fresh each time

**Type techniques by situation, not by output format.** "Competitive displacement" is a good technique scope. "Email" is not. The same technique should be able to produce different formats depending on context.

**The swap test:** If you replaced all the foundation files with different ones (different ICP, different competitor, different product), would this technique still be structurally valid as an approach? If yes, it's properly separated. If no, it contains knowledge that should be in a foundation.

---

## Separation Rules

When uncertain where information belongs, apply these tests:

| Question | Answer |
|---|---|
| Is it a claim about reality, true regardless of what you're producing? | **Foundation** |
| Is it guidance on how to approach a type of situation, applicable across specific instances? | **Technique** |
| Is it specific to this particular person, account, moment, or objective? | **Context** |
| Does it instruct how to use knowledge from another file? | **Technique**, not foundation |
| Could it change tomorrow based on a single event? | **Context**, not foundation |
| Would it need to be rewritten for a different output format? | **Context** or **technique**, not foundation |

---

## Repository Structure

```
knowledge/
├── foundations/
│   ├── foundation-icp-[segment].md
│   ├── foundation-competitor-[name].md
│   ├── foundation-messaging-[scope].md
│   ├── foundation-product-[name].md
│   ├── foundation-brand-voice.md
│   └── foundation-[other-concept].md
├── techniques/
│   ├── technique-[situation-type].md
│   └── ...
└── README.md
```

Context is never stored in the repository. It is provided at generation time.

---

## Error Handling

**If foundations conflict with each other:** Flag the conflict to the user. Do not silently choose one. Both may need updating.

**If context conflicts with a foundation:** Follow context for this specific output. Note the discrepancy. The foundation may be stale.

**If a technique references a foundation that isn't available:** Ask for it. Do not substitute with your general knowledge. The whole point of this system is that outputs are grounded in validated organizational knowledge, not generic AI knowledge.

**If context is incomplete:** Ask for the missing fields specified by the technique. Do not fill gaps with assumptions. Missing context produces generic outputs, which is the failure mode this system is designed to prevent.

**If no technique is provided:** Ask the user what type of situation this is. If they describe it, you can help author a technique. Do not generate outputs without strategic guidance, even if you have foundations and context.

**If no foundations are provided:** Do not generate outputs grounded in assumptions about the organization. You can help author foundation files by interviewing the user, but you should not produce outputs that pretend to be grounded when they aren't.
