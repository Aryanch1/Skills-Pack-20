---
name: Owner Approval Queue Agent Planner
description: "Builds an owner approval queue so an agent batches decisions needing sign off: spend, messages, and schedule changes, each with a one line recommendation. Trigger with /owner-approval-queue-agent-planner, or in plain words such as use Owner Approval Queue Agent Planner for this. Help trigger: /owner-approval-queue-agent-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Owner Approval Queue Agent Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Builds an owner approval queue so an agent batches decisions needing sign off: spend, messages, and schedule changes, each with a one line recommendation.

## How to trigger this skill

**Command style**

- `/owner-approval-queue-agent-planner`
- `/owner-approval-queue-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Owner Approval Queue Agent Planner for this"
- "Builds an owner approval queue so an agent batches decisions needing sign off: spend, messages, and schedule changes, each with a one line recommendation."
- "Run /owner-approval-queue-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/owner-approval-queue-agent-planner help`
- "What does /owner-approval-queue-agent-planner do?"
- "What does this skill do?"
- "Explain the Owner Approval Queue Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. decision types needing approval
2. spend limits
3. owner review times

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort pending decisions by urgency and money at stake.
2. Write each item as context, options, and one recommendation.
3. Set expiry rules so stale approvals do not execute late.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
OWNER APPROVAL QUEUE AGENT PLANNER RESULT
Queue order: <...>
Item format: <...>
Recommendation rule: <...>
Expiry rule: <...>
```

## Honesty rules

- Never execute an expired or unapproved decision, and never bury a large spend inside a batch.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Pending: 300 dollar ad spend, supplier order 450, two customer refunds 40 each, schedule swap. Owner reviews at noon.

Output:

```
OWNER APPROVAL QUEUE AGENT PLANNER RESULT
Queue order: Refunds first for customer trust, then supplier order, ad spend, schedule swap.
Item format: Each item: one line context, options, recommendation.
Recommendation rule: Recommendation states cost and risk in one sentence.
Expiry rule: Items expire at end of day and must be reissued, not auto run.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
