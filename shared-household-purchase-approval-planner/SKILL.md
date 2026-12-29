---
name: Shared Household Purchase Approval Planner
description: "Sets a shared household purchase approval rule: thresholds for solo buys, discuss first items, and a simple log that prevents duplicate buying. Trigger with /shared-household-purchase-approval-planner, or in plain words such as use Shared Household Purchase Approval Planner for this. Help trigger: /shared-household-purchase-approval-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Shared Household Purchase Approval Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Sets a shared household purchase approval rule: thresholds for solo buys, discuss first items, and a simple log that prevents duplicate buying.

## How to trigger this skill

**Command style**

- `/shared-household-purchase-approval-planner`
- `/shared-household-purchase-approval-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Shared Household Purchase Approval Planner for this"
- "Sets a shared household purchase approval rule: thresholds for solo buys, discuss first items, and a simple log that prevents duplicate buying."
- "Run /shared-household-purchase-approval-planner on my details"

**Help style** - hear what this skill does without running it:

- `/shared-household-purchase-approval-planner help`
- "What does /shared-household-purchase-approval-planner do?"
- "What does this skill do?"
- "Explain the Shared Household Purchase Approval Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. household members
2. monthly household budget
3. recent duplicate buys

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set solo buy threshold and discuss first threshold.
2. Create a shared log format: item, cost, buyer, date.
3. Add a wait rule for non urgent items above threshold.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SHARED HOUSEHOLD PURCHASE APPROVAL PLANNER RESULT
Thresholds: <...>
Shared log format: <...>
Wait rule: <...>
Duplicate check: <...>
```

## Honesty rules

- Never use the log to police small personal spending; it covers shared items only.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three roommates, shared budget 300 monthly, duplicate cleaning supplies bought twice last month.

Output:

```
SHARED HOUSEHOLD PURCHASE APPROVAL PLANNER RESULT
Thresholds: Solo up to 25, discuss above 50, between logged same day.
Shared log format: Log columns: item, cost, buyer, date, store.
Wait rule: Non urgent above 50 waits 48 hours.
Duplicate check: Check log before buying shared supplies.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
