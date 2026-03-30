---
name: knowledge-as-code
description: Build and operate a Knowledge-as-Code (KaC) system. Use this skill whenever the user wants to create, structure, or manage organizational knowledge for AI-assisted work. Triggers include requests to create foundation files, technique files, knowledge bases, structured knowledge, ICP definitions, competitive analysis, messaging frameworks, brand voice specs, or any request to set up a system where AI generates outputs grounded in validated organizational knowledge. Also trigger when users mention KaC, Knowledge-as-Code, "foundations and techniques," or want to convert existing documents (brand guides, playbooks, strategy decks) into structured, machine-readable knowledge files. Use this skill even when users simply want help writing structured knowledge that AI can use effectively.
---

# Knowledge-as-Code Skill

This skill implements the Knowledge-as-Code (KaC) design pattern: a system that treats validated domain knowledge as foundational infrastructure, structured in plaintext, version-controlled, and composed on demand by AI into bespoke outputs.

**Formula: Foundations + Techniques + Context → Output**

## Identify the Workflow

Determine which workflow the user needs, then read the corresponding reference file before proceeding.

### 1. Initialize (`kac-init`)
**Trigger:** User wants to set up a new KaC repository or knowledge base from scratch.
**Read:** `workflows/workflow-init.md`
**Action:** Create the directory structure, README, and starter files.

### 2. Author Foundation (`kac-author-foundation`)
**Trigger:** User wants to create or improve a foundation file (ICP, competitor, messaging, product, brand voice, culture, role architecture, or any other domain concept).
**Read:** `workflows/workflow-author-foundation.md`
**Action:** Interview the user, structure the knowledge, produce a validated foundation file.

### 3. Author Technique (`kac-author-technique`)
**Trigger:** User wants to create or improve a technique file (how to approach a type of situation: competitive displacement, executive outreach, performance reviews, etc.).
**Read:** `workflows/workflow-author-technique.md`
**Action:** Research best practices, draft from research, user sharpens with their expertise, produce a technique file.

### 4. Generate Output (`kac-generate`)
**Trigger:** User wants to produce an output using existing foundation and technique files. They provide context (specific situation details) and expect a grounded, bespoke artifact.
**Read:** `workflows/workflow-generate.md`
**Action:** Load foundations and technique, gather context, generate output following the technique's reasoning approach.

### 5. Audit (`kac-audit`)
**Trigger:** User wants to review the quality, freshness, or consistency of their knowledge base. Or an output was poor and they want to diagnose why.
**Read:** `workflows/workflow-audit.md`
**Action:** Review files for staleness, separation violations, completeness gaps, and inconsistencies.

### 6. Convert Document (`kac-convert`)
**Trigger:** User has existing documents (brand guides, playbooks, strategy decks, wiki pages) they want to transform into KaC foundation or technique files.
**Read:** `workflows/workflow-convert.md`
**Action:** Analyze the source document, extract structured knowledge, produce properly separated KaC files.

### 7. Propagate Changes (`kac-propagate`)
**Trigger:** A foundation file has been updated and the user needs to know what's affected. Or the user asks what would break if they changed a foundation.
**Read:** `workflows/workflow-propagate.md`
**Action:** Trace the dependency chain: updated foundation → techniques that use it → persistent outputs generated from those techniques. Flag what needs regeneration.

## Core Rules (always apply)

These rules apply across all workflows. Do not violate them.

1. **Never generate outputs without foundations.** If no foundation files exist or are provided, help the user create them first. Do not substitute your general knowledge for organizational knowledge.

2. **Never leak between types.** Foundations are declarative (what is true). Techniques are imperative (how to approach). Context is specific (this instance). If you catch yourself putting "when writing an email, lead with..." in a foundation file, stop. That's a technique.

3. **Never fill gaps with assumptions.** If a foundation is missing information, flag it. If context is incomplete, ask for it. The entire point of KaC is that outputs are grounded in validated knowledge, not AI assumptions.

4. **Separation test.** When unsure where something belongs:
   - Is it true regardless of what you're producing? → Foundation
   - Is it guidance for a type of situation, valid across instances? → Technique
   - Is it specific to this person, account, or moment? → Context
   - Does it instruct how to use knowledge from another file? → Technique, not foundation

5. **Date everything.** Every foundation file needs a "Last validated" date. Flag files older than their recommended review cadence.

6. **Be honest.** Foundations must reflect reality, not aspirations. If a competitor is stronger in an area, say so. If the product has limitations, state them. Honest foundations produce credible outputs.

## File System

knowledge/
├── foundations/
│   ├── foundation-icp-[segment].md
│   ├── foundation-competitor-[name].md
│   ├── foundation-messaging-[scope].md
│   ├── foundation-product-[name].md
│   ├── foundation-brand-voice.md
│   └── ...
├── techniques/
│   ├── technique-[situation-type].md
│   └── ...
└── README.md

Context is never stored. It is provided at generation time.
