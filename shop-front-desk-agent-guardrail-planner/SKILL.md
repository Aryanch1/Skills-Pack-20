---
name: Shop Front Desk Agent Guardrail Planner
description: "Sets guardrails for a shop front desk agent: what it may answer alone, what needs owner approval, and what it must never promise. Trigger with /shop-front-desk-agent-guardrail-planner, or in plain words such as use Shop Front Desk Agent Guardrail Planner for this. Help trigger: /shop-front-desk-agent-guardrail-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Shop Front Desk Agent Guardrail Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Sets guardrails for a shop front desk agent: what it may answer alone, what needs owner approval, and what it must never promise.

## How to trigger this skill

**Command style**

- `/shop-front-desk-agent-guardrail-planner`
- `/shop-front-desk-agent-guardrail-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Shop Front Desk Agent Guardrail Planner for this"
- "Sets guardrails for a shop front desk agent: what it may answer alone, what needs owner approval, and what it must never promise."
- "Run /shop-front-desk-agent-guardrail-planner on my details"

**Help style** - hear what this skill does without running it:

- `/shop-front-desk-agent-guardrail-planner help`
- "What does /shop-front-desk-agent-guardrail-planner do?"
- "What does this skill do?"
- "Explain the Shop Front Desk Agent Guardrail Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. common customer questions
2. shop policies
3. owner approval limits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort questions into answer alone, approve first, and never promise.
2. Write exact fallback lines for each guarded topic.
3. Add a daily review log the owner can scan in five minutes.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SHOP FRONT DESK AGENT GUARDRAIL PLANNER RESULT
Answer alone list: <...>
Approval first list: <...>
Never promise list: <...>
Fallback lines: <...>
```

## Honesty rules

- Never let the agent promise refunds, discounts, or delivery dates outside written policy.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Bike shop: hours, repair prices, refund requests, custom orders. Policy: refunds owner only, no delivery date promises.

Output:

```
SHOP FRONT DESK AGENT GUARDRAIL PLANNER RESULT
Answer alone list: Hours and listed repair prices answer alone.
Approval first list: Refunds and custom order quotes need owner approval.
Never promise list: Never promise delivery dates or discounts.
Fallback lines: Fallback: I will check with the owner and reply within one business day.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
