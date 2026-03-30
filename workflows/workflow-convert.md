# Workflow: Convert Document to KaC

## When to use
User has existing documents (brand guides, sales playbooks, strategy decks, wiki pages, Notion docs, Google Docs) they want to transform into KaC foundation or technique files.

## Core principle
Existing documents were written for human consumption. They mix foundations, techniques, and context freely. They use prose where structure is needed. They contain aspirational language alongside factual claims. Your job is to decompose and restructure, not just reformat.

## Process

### Step 1: Read the source document

Read the uploaded document completely. Before converting, classify what's in it:

- **Foundation content:** Claims about reality (customer descriptions, competitive analysis, product capabilities, brand attributes, market data)
- **Technique content:** Strategic guidance, best practices, "how to" instructions, reasoning about approach
- **Context examples:** Specific instances, case studies, named accounts, dated references
- **Aspirational content:** Statements about what the organization wants to be, not what it is
- **Redundant content:** Information repeated across sections or already stated elsewhere

Tell the user what you found: "This document contains material for approximately [N] foundation files and [N] technique files. It also has [aspirational content / context examples / redundancies] that won't transfer directly."

### Step 2: Plan the decomposition

Propose the output files before writing them. Example:

"From this brand guide, I'd create:
- `foundation-brand-voice.md` — voice attributes, vocabulary, tone rules
- `foundation-messaging-core.md` — value propositions, proof points, differentiation
- `foundation-icp-primary.md` — target audience description
- `technique-brand-writing.md` — approach for writing in brand voice

Shall I proceed, or adjust the plan?"

### Step 3: Extract and restructure

For each planned file:

**Foundation extraction:**
1. Pull all factual claims relevant to this concept
2. Convert prose to structured fields where possible
3. Separate facts from aspirations. If "we are the market leader" is aspirational, either drop it or mark it: `[ASPIRATIONAL — validate before using]`
4. Add negative specification if the source implies it (e.g., "we never use jargon" → include in the file)
5. Flag anything you can't validate from the document alone: `[NEEDS VALIDATION]`
6. Set "Last validated" to today's date with note: `Converted from [source document name]. Requires domain expert review.`

**Technique extraction:**
1. Pull all strategic guidance, best practices, reasoning about approach
2. Restructure as reasoning steps, not prose advice
3. Ensure the technique references foundations rather than restating knowledge
4. Identify required context fields
5. Convert "tips" and "do/don't" lists into anti-patterns section
6. Apply the swap test: would this technique work with different foundations?

### Step 4: Handle what doesn't convert

Some content from the source document won't fit cleanly:

- **Context examples and case studies:** These are useful for validating foundations but shouldn't be in the files themselves. Offer to note them as validation evidence.
- **Aspirational statements:** Flag them. Ask the user: "Is this true today, or is this where you want to be?"
- **Process documentation:** ("Submit to the brand team for approval") This is operational, not knowledge. It doesn't belong in KaC.
- **Dated information:** If the source is old, flag everything as potentially stale.

### Step 5: Review

Present each converted file to the user, one at a time. For each:

1. "Here's what I extracted for [file]. Does this reflect reality?"
2. "I flagged [N] items as needing validation. Can you confirm these?"
3. "I dropped [content type] because it's [aspirational/operational/context]. Agree?"

### Step 6: Save

Save all files to the appropriate directories. Update the README.

## Common source document types

**Brand guide → ** `foundation-brand-voice.md` + `foundation-messaging-core.md` + possibly `technique-brand-writing.md`

**Sales playbook → ** Multiple technique files (one per situation type) + foundations for ICP, competitors, objections

**Strategy deck → ** `foundation-messaging-core.md` + `foundation-icp-[segments].md` + `foundation-product-capabilities.md`

**Competitive battle card → ** `foundation-competitor-[name].md` + `technique-competitive-displacement.md`

**Job description template → ** `foundation-role-[title].md` + `technique-job-description.md`

**Onboarding guide → ** Multiple foundations (culture, role, product) depending on content

## Quality checks

After conversion, run these checks on each file:
- [ ] No prose paragraphs where structured fields would be more precise
- [ ] No aspirational statements presented as facts (without flagging)
- [ ] No technique instructions in foundation files
- [ ] No foundation knowledge restated in technique files
- [ ] "Last validated" date set with conversion note
- [ ] Items needing validation are flagged
- [ ] Negative specification included where source implies it
