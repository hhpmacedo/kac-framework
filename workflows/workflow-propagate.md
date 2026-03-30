# Workflow: Propagate Foundation Changes

## When to use
A foundation file has been updated and the user needs to know what's affected downstream.

## Process

### Step 1: Identify what changed

Compare the updated foundation to its previous version (via git diff if available, or by asking the user what changed).

Note the specific changes: which fields were added, modified, or removed.

### Step 2: Find dependent techniques

Search technique files in `techniques/` for any that list the changed foundation in their "Required foundations" section.

Report: "These techniques reference the updated foundation: [list]"

### Step 3: Find affected persistent outputs

Search the generation log (`knowledge/generation-log.md`) for entries that:
1. Used any of the dependent techniques identified in Step 2
2. Are marked with status `persistent` or `live`

Report: "[N] persistent outputs were generated using techniques that depend on this foundation."

List them with dates, technique used, and a brief description.

### Step 4: Assess impact

For each affected persistent output, assess whether the foundation change is relevant:

- **Relevant:** The changed fields are ones the technique actually uses. Flag for regeneration.
- **Not relevant:** The changed fields aren't used by this technique-output combination. Note as unaffected.

Example: If `foundation-competitor-acme.md` updated pricing but the affected output was generated using a technique that doesn't reference pricing, it's not relevant.

### Step 5: Regenerate or flag

For each output flagged as relevant, offer:
1. **Regenerate now** — if the original context is logged and still valid, regenerate the output using the updated foundation. Present old vs new for user review.
2. **Flag for manual review** — if the context has changed or isn't fully logged, flag it as needing attention.

Update the generation log: add a note to the affected entry that the foundation has changed since generation.

### Step 6: Report summary

```
Foundation updated: foundation-competitor-acme.md
Changes: [brief summary]

Dependent techniques: 3
  - technique-competitive-displacement.md
  - technique-cold-outreach-executive.md
  - technique-objection-handling.md

Affected persistent outputs: 2 of 7
  - [date] Cold outreach sequence to Fintech segment — NEEDS REGENERATION
  - [date] Competitive comparison landing page — NEEDS REGENERATION

Unaffected persistent outputs: 5
  - [reasons: pricing field not used, different competitor, etc.]
```
