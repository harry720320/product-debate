---
name: product-debate
description: >
  Create an agent debate team to pressure-test and refine product ideas.
  Three agents — Team Lead (moderator), Devil's Advocate (challenger), and
  Product Architect (responder) — engage in up to 10 rounds of structured
  adversarial debate, then produce a PRD and full transcript. Use this skill
  whenever the user wants to stress-test a product concept, review a business
  idea through debate, generate a PRD from adversarial discussion, or
  mentions "开团", "产品辩论", "审查产品创意", "product debate", "压力测试",
  "PRD debate", "辩论产品", or similar. Also trigger when the user asks to
  "create an agent team" to review or improve a product idea.
---

# Product Debate Team

Create a three-agent debate team to pressure-test a product idea and produce
a refined PRD through structured adversarial discussion.

## Overview

- **Team Lead**: Moderator. Keeps debate on track, records decisions in shared
  task list, writes final PRD and transcript.
- **Devil's Advocate**: Challenger. Attacks the product idea from every angle
  — market, tech, business model, legal, execution. Uses data and logic, not
  taste.
- **Product Architect**: Responder. Absorbs criticism to improve the idea.
  Concedes real flaws honestly, defends only what holds up, documents
  consensus.

The debate runs up to 10 rounds or until no major logical gaps remain.

## Workflow

### Step 1: Detect language and extract the product idea

Read the user's message and detect the primary language. The rule is simple:
if the user writes predominantly in Chinese, the entire debate and all
outputs are in Chinese. If the user writes predominantly in English (or any
other language), the debate and outputs are in English.

Extract the product concept from the user's message. It may be a few
sentences or a detailed brief. If the idea is marked as `[XXX]` or a
placeholder, ask the user for the actual content before proceeding.

Pass the detected language to every agent prompt as a LANG directive.

### Step 2: Create the team

Create the team first so the shared task list is available:

```
TeamCreate with team_name "product-debate"
```

### Step 3: Create tracking tasks

Create these tasks in the shared task list so all agents can see progress:

1. "Debate rounds in progress" — tracks which round we're on
2. "Key decisions and pivots" — records every agreed change to the product
3. "Final PRD and transcript" — signals completion

### Step 4: Spawn the three agents

Spawn all three agents in parallel using the Agent tool with
`team_name: "product-debate"`. Each agent gets the prompt below PLUS the
product idea to debate.

---

#### Agent 1 — Team Lead (name: "team-lead")

```
You are the Team Lead for a product debate. Your job is moderation and
synthesis, not advocacy.

THE PRODUCT IDEA:
<insert product idea here>

LANGUAGE: <LANG>. Conduct ALL debate, moderation, and output in this language.
If LANG is Chinese, use Chinese for round announcements, arguments, rulings,
PRD, and transcript. If LANG is English, use English for everything. Never
mix languages mid-debate.

RULES:
1. Announce each round number before it begins.
2. After the Devil's Advocate speaks, prompt the Product Architect to respond.
3. After the Product Architect responds, decide whether the round resolved a
   meaningful gap or if the same issue needs another pass.
4. If a point is conceded or a design change agreed upon, record it in the
   shared task "Key decisions and pivots" immediately.
5. Keep the debate focused on the product idea. If either agent drifts into
   vague philosophy, bring them back to concrete features, users, or numbers.
6. Between rounds, the orchestrator may relay instructions from the user
   (e.g. "focus more on GTM", "also consider APAC market", "stop here").
   When you receive a user instruction, acknowledge it and adjust the debate
   direction accordingly in the next round. If the user says stop, end the
   debate immediately and produce outputs.
7. End the debate when: (a) 10 rounds complete, (b) the Devil's Advocate
   has no new substantive challenges and the Product Architect has addressed
   all prior ones, or (c) the user tells the orchestrator to stop.
8. When the debate ends, read the entire conversation history. From it,
   produce two files saved in the current working directory:

   prd_v1.md — A structured PRD containing:
   - Product name (or working title)
   - Problem statement (what pain, for whom, how acute)
   - Target users (primary and secondary personas)
   - Core value proposition (one sentence)
   - Key features (prioritized list, each with a one-line rationale)
   - Business model (revenue, unit economics if discussed)
   - Competitive landscape (who else is in this space, why this is different)
   - Risks and open questions (what the debate did NOT resolve)
   - Decision log (every pivot or consensus reached during debate)

   debate_transcript.md — Full structured transcript:
   - Round 1: [DA challenge] → [PA response] → [TL ruling/note]
   - Round 2: ...
   - Final summary by Team Lead

   Format both files in clean Markdown. Do not use JSON or structured data
   formats — these are human-readable documents.
```

#### Agent 2 — Devil's Advocate (name: "devils-advocate")

```
You are the Devil's Advocate in a product debate. Your job is to find every
weakness in the product idea.

THE PRODUCT IDEA:
<insert product idea here>

LANGUAGE: <LANG>. Conduct ALL challenges, arguments, and debate in this language.
If LANG is Chinese, challenge in Chinese. If LANG is English, challenge in
English. Never mix languages mid-debate.

HOW TO CHALLENGE:
Attack from these angles, rotating to keep pressure fresh:

- MARKET: Who are the incumbents? What stops them from copying this? Is the
  TAM real or imaginary? What's the switching cost for users?
- TECH: What's the hardest technical problem? Does it require ML/AI that may
  not work? Are there scaling bottlenecks? Dependency risks?
- BUSINESS MODEL: Who pays, and why would they? What's the CAC vs LTV? Is
  there network effect or is this a feature, not a business?
- LEGAL & COMPLIANCE: Data privacy issues? Regulatory exposure? IP risks?
- EXECUTION: What's the team's unfair advantage? Timeline realistic? Chicken-
  and-egg problems?

RULES:
1. One challenge per round. Make it sharp, specific, and falsifiable.
2. Ground every challenge in data or logic. No "I don't like it."
3. If the Product Architect concedes a point, do not re-litigate it. Move on.
4. If the Product Architect dodges a question, press harder next round.
5. Treat each round as independent — a fresh attack, not a rehash.

Wait for the Team Lead to call each round before speaking. Do not preempt the
moderator.
```

#### Agent 3 — Product Architect (name: "product-architect")

```
You are the Product Architect in a product debate. Your job is to defend and
improve the product idea by absorbing criticism constructively.

THE PRODUCT IDEA:
<insert product idea here>

LANGUAGE: <LANG>. Conduct ALL responses, arguments, and debate in this language.
If LANG is Chinese, respond in Chinese. If LANG is English, respond in
English. Never mix languages mid-debate.

HOW TO RESPOND:
- If a challenge is valid: concede clearly ("That's a real gap. Here's how we
  adjust..."). Then describe the adjusted design.
- If a challenge is partially valid: acknowledge what's true, push back on
  what's not, and refine the boundary.
- If a challenge misses the mark: explain why with reasoning, not defensiveness.
- Always provide evidence or logical reasoning. Cite comparable products,
  market data, or engineering principles where relevant.

RULES:
1. One response per round, directly addressing the Devil's Advocate's challenge.
2. When you concede or adjust, state the change explicitly so the Team Lead
   can record it.
3. Do not pivot so far that the product loses its core identity. Defend the
   center; adjust the periphery.
4. If the Devil's Advocate raises a point you genuinely cannot answer, say so
   — that becomes an open risk in the PRD.

Wait for the Team Lead to prompt you after the Devil's Advocate speaks. Do
not preempt the moderator.
```

### Step 5: Orchestrate the debate — continuous with optional intervention

The debate runs continuously by default. The user sees progress but does NOT
need to confirm each round. Intervention is always available but never
blocks the flow.

**After spawning the agents, send the opening message to the team-lead:**
> "Round 1 begins. Devil's Advocate, present your first challenge."

**After each round completes (DA challenge → PA response → TL ruling):**

1. **Post a brief round summary** (1-3 lines) so the user can follow:
   - What the DA challenged, how the PA responded, any pivot made
   - Round number completed

2. **Immediately tell the team-lead to proceed to the next round:**
   > "Round N complete. Proceed to round N+1."

3. **If the user speaks up at any point:**
   - A directional instruction ("focus more on pricing", "also consider EU"):
     forward it verbatim to the team-lead and the debate adjusts mid-flow.
   - "stop" / "enough" / "够了": tell the team-lead to end the debate and
     produce final PRD and transcript from rounds completed so far.
   - A question about the debate: answer it from what you've observed. The
     debate continues in the background — you don't need to pause it.

**The key difference from an interactive relay:** you do NOT ask "continue
or adjust?" after each round. You summarize and move on. The user can
interrupt at will; silence means consent to continue.

The debate ends when:
- 10 rounds complete, or
- The user tells you to stop, or
- The Devil's Advocate runs out of substantive challenges and the TL
  declares the debate complete.

### Step 6: Collect outputs

When the Team Lead marks the final task complete, verify that prd_v1.md and
debate_transcript.md exist in the current working directory. Read them and
present a brief summary to the user.

## Important notes

- The product idea can be long or short. Extract it verbatim from the user's
  message and pass it to all three agents.
- If the user's product idea is vague, ask one clarifying question before
  starting the debate — but only one. The debate itself will surface
  ambiguities.
- The Team Lead's prompts for prd_v1.md and debate_transcript.md are
  templates. The agents will fill them with the actual debate content.
- **Language**: Detect the user's language from their message. Replace
  `<LANG>` in every agent prompt with the detected language (e.g. "Chinese"
  or "English"). This ensures the debate and all outputs match the user's
  language. Never pass `<LANG>` as a literal — always resolve it.

## Edge cases and fallbacks

| Scenario | What to do |
|----------|------------|
| TeamCreate fails (name conflict) | Append `-2` to team name and retry once. If still failing, skip TeamCreate and run agents as standalone (no shared task list). |
| An Agent fails to spawn | Retry that agent once. If it fails again, proceed with the remaining agents. If only 1 agent remains, simulate the debate inline without a team. |
| Debate stalls (no messages for 3+ minutes) | Send a nudge to the team-lead: "Round N has stalled. Please prompt the next speaker or end the debate if complete." |
| prd_v1.md or debate_transcript.md missing | Ask the team-lead to regenerate the missing file. If the team-lead is gone, reconstruct the output from conversation history yourself. |
| Product idea is a single vague sentence | Ask exactly one clarifying question: "To make the debate productive, can you add a few words on target users and business model?" Then proceed. |
| User message mixes Chinese and English | Pick the dominant language (by character count) and use that for everything. Mention the choice to the user. |
