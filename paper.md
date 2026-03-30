# The End of Templates in the Age of AI

A working proposal for what replaces them.

---

## Templates solved the blank page problem

Templates were how we scaled. Sales deck template. Outreach email template. Landing page template. Swipe files, playbooks, starter docs. They solved a real problem: you do the same kinds of work over and over, and blank pages are expensive.

But every template quietly bakes three things together: what you know (your customer, your product, your market), how you approach the situation (structure a landing page, write a cold email), and what's specific to right now (this prospect, this campaign, this quarter). They had to. When you're the one writing, you need the scaffolding. You can't hold everything in your head and also produce the thing.

The cost was rigidity. Same deck for every prospect. Same email for every segment. You could customize, sure, but at scale you didn't. And when something changed — new competitor, updated positioning, a proof point that expired — good luck finding every template that had it baked in. Some got updated. Most didn't.

Then AI showed up, and the adaptation problem vanished. Every landing page tailored to its audience. Every email shaped to its recipient. Every deck fitted to the room. No more rigid scaffolding.

This felt like the fix. It wasn't.

---

## AI created a new problem: outputs feeding outputs

Here's what actually happened. You made a slide deck. Then you needed a landing page, so you dropped the deck into context and generated one. Then outreach emails — you used the landing page as context for those. Someone asked for a one-pager, so you fed it the emails and the deck together.

Outputs became inputs for more outputs. Fast, productive, and it works right up until something changes.

Your positioning shifts. A case study gets stale. A competitor launches something new. Now where do you update? The deck has one version of your messaging. The landing page has a slightly different version because the AI adapted it during generation. The emails drifted further. The one-pager is a derivative of derivatives.

You've got an unmanaged dependency chain. Every output is downstream of other outputs, but nothing tracks what came from where. Updating "the source" means hunting through everything you've generated, and everything generated from those, hoping you catch it all. You won't.

AI didn't fix the template problem. It made it liquid and invisible.

---

## The root cause is the same both times

We treat outputs as the unit of knowledge.

The deck holds your positioning. The landing page holds your value props. The emails hold your competitive angle. Your actual knowledge — the stuff that should be durable and reusable — is scattered across finished artifacts, tangled up with formatting and situational choices and last quarter's context.

You can't update "your competitive positioning." You can only update the deck that contains it and hope everything downstream follows. It won't.

Templates froze knowledge inside rigid artifacts. AI scattered it across fluid ones. Neither treats knowledge as something that exists on its own.

---

## The proposal: separate knowledge from outputs

Pull the knowledge out. Give it its own home. Let AI assemble outputs from it on demand.

Three inputs, kept separate:

**Foundations** — what's true about your business. Your ICP, your product (including what it can't do), your competitive landscape, your messaging. Declarative: they say what IS, never what to DO. One concept per file. Precise, dated, validated. Your organization's constitution.

**Techniques** — how you approach a type of situation. How to structure a landing page. How to write competitive outreach. How to frame a QBR. Imperative: they tell AI how to reason, what to prioritize, what to avoid. They point to foundation files, never copy from them.

**Context** — what's true right now. This prospect, this campaign, this deadline. Gathered fresh every time, never stored.

> **Foundations + Techniques + Context → Output.**
>
> You invest in foundations and techniques once. Context is gathered in the moment. After that, outputs are free.

---

## What actually changes

**You stop hunting.** Every output traces back to the foundations, technique, and context that produced it. When a foundation changes, you know what needs regenerating. Not because you remember — because the system tracks it.

**Consistency stops being a review process.** Your landing page and your outreach draw from the same foundation files. They can't contradict each other. You don't need brand police. The architecture handles it.

**Adaptation stops creating drift.** Same foundations, different technique, different context — you get a landing page for one segment and a cold email for another. Both fitted to their situation, both grounded in the same source. No copy-paste telephone.

**Wrong outputs become diagnosable.** Was the foundation stale? Was the technique's logic off? Was the context incomplete? Fix the source. Every fix improves every future output from those inputs.

---

## What this looks like on a Tuesday afternoon

You just got out of a client meeting. The prospect is an engineering director at a Series C fintech company, currently on Postman, struggling with test coverage as the team scales. They asked pointed questions about CI integration and GraphQL support. You need to send them a tailored one-pager by end of day.

Without KaC, you'd open your last one-pager, swap out the company name, try to remember which proof points land with engineering leaders at this stage, check whether the GraphQL thing is still in beta, dig through Slack for that case study someone mentioned last week, and hope the messaging still matches what's on the website.

With KaC, you pick the technique (post-meeting one-pager). It already knows which foundations it needs: product, ICP, messaging. You don't have to remember what to include. You just paste in your meeting notes as context — the prospect's name, their specific pain points, the questions they asked, the objections they raised. Everything else is already structured, current, and validated.

The output comes back with proof points selected for engineering leaders (because the ICP file specifies what this buyer trusts), GraphQL positioned accurately (because the product foundation was updated when it shipped), and the whole thing framed around their scaling pain (because the technique says to lead with the prospect's situation, not your feature list). The meeting notes shaped the specifics. The foundations kept it honest and current.

Took ten minutes. And next week, when a different rep has a different meeting with a different prospect, they pull the same foundations, same technique, different context. Consistent, tailored, current.

---

## Why "Knowledge-as-Code"

The analogy is exact. Infrastructure-as-code replaced manually configured servers with declarative files — version-controlled, reviewable, reproducible. The servers became disposable. The code was the asset.

Same move. Outputs become disposable. The knowledge layer is the asset.

---

## The implementation is simple. The thinking is hard.

A git repo. Foundation files in one folder. Technique files in another. A log that records what was generated from what. When you need an output, pull the relevant files, add context, generate.

The hard part is writing the foundations. Not the format — it's markdown. The thinking. Writing your competitive landscape means putting down, honestly, where the other guy is better. Writing your ICP means being specific enough to exclude people. Writing your messaging means deciding what you're not going to say.

This is work that always needed doing. Templates let you skip it. Outputs-as-context let you hide from it. Foundations make you do it. That's the real investment, and it's the reason this works.

---

## This is a proposal to do it on purpose

If you produce outputs regularly, across formats, for the same domain, and AI is part of how you work — you'll build this eventually. You'll either do it on purpose, or you'll stumble into it after enough pain tracing where a wrong claim came from.

I'd rather do it on purpose.

---

*Knowledge-as-Code · Working Proposal · March 2026*
