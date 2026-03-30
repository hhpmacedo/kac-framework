# Workflow: Audit Knowledge Base

## When to use
- User wants to review their knowledge base quality
- An output was poor and needs diagnosis
- Periodic health check on the knowledge base
- Before a major campaign or initiative that will draw heavily from the knowledge base

## Process

### Step 1: Scope the audit

Ask: "Do you want a full audit of the knowledge base, or are we diagnosing a specific problem?"

**Full audit:** Review all files for staleness, quality, and separation.
**Diagnosis:** Start from the bad output and trace back to the root cause.

### Step 2: Full audit checks

Read each file in `foundations/` and `techniques/`. For each file, check:

#### Staleness
- Read the "Last validated" date
- Compare against recommended cadence:
  - Competitive intelligence: stale after 1 month
  - ICP and messaging: stale after 3 months
  - Product capabilities: stale if a significant release has occurred since validation
  - Brand voice, culture: stale after 6 months
  - Techniques: review if foundational inputs have changed
- Flag stale files with urgency level

#### Separation violations
- Foundation files containing instructions ("when writing...", "lead with...", "use this to...") → technique leaked into foundation
- Foundation files containing specific situational details → context leaked into foundation
- Technique files containing factual claims that should be in a foundation → technique contains knowledge it should reference
- Technique files containing specific names, dates, or accounts → context leaked into technique

#### Completeness
- Are there foundation files that techniques reference but that don't exist?
- Are there obvious gaps? (e.g., competitive analysis for only 1 of 3 major competitors)
- Do foundation files have unvalidated claims marked?
- Are negative specifications present? (what's NOT true, what to avoid)

#### Consistency
- Do foundation files contradict each other? (e.g., ICP says one thing, messaging says another)
- Do technique reasoning steps reference foundation fields that don't exist in those files?
- Is terminology consistent across files? (same concepts called by the same names)

#### Quality
- Are claims specific enough? ("mid-market companies" vs "B2B SaaS, Series B-C, 50-500 employees")
- Are structured fields used for core claims, or is everything buried in prose?
- Are honest assessments present? (competitor strengths, product limitations)
- Do techniques explain WHY, not just WHAT?

### Step 3: Diagnosis audit (for bad outputs)

When tracing a specific problem:

1. Get the bad output and what was wrong with it
2. Identify which technique was used (or should have been)
3. Identify which foundations were loaded
4. Identify what context was provided
5. Trace the specific failure:
   - Was the wrong claim in a foundation? → Foundation needs updating
   - Was a claim missing from the foundation? → Foundation is incomplete
   - Did the technique lead to a bad approach? → Technique needs revision
   - Was context insufficient? → Need better context gathering
   - Was a foundation stale? → Need to revalidate
   - Was there a separation violation? → Fix the file structure

### Step 4: Report

Present findings organized by urgency:

**Critical** (fix before next output generation):
- Stale competitive intelligence being used in active outreach
- Foundation contradictions that would produce inconsistent outputs
- Missing foundations that techniques depend on

**Important** (fix this week):
- Separation violations
- Incomplete foundations missing key fields
- Techniques without anti-patterns

**Maintenance** (schedule for review):
- Approaching staleness dates
- Quality improvements (more specificity, better negative specification)
- Missing foundation types that would expand capabilities

Offer to fix issues immediately (switch to appropriate authoring workflow).
