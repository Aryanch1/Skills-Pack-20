---
name: January Cash Flow Gap Planner
description: "Maps January cash flow gaps after holiday spending: bill due dates against paydays, minimum balances, and which payments can safely move. Trigger with /january-cash-flow-gap-planner, or in plain words such as use January Cash Flow Gap Planner for this. Help trigger: /january-cash-flow-gap-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# January Cash Flow Gap Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Maps January cash flow gaps after holiday spending: bill due dates against paydays, minimum balances, and which payments can safely move.

## How to trigger this skill

**Command style**

- `/january-cash-flow-gap-planner`
- `/january-cash-flow-gap-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use January Cash Flow Gap Planner for this"
- "Maps January cash flow gaps after holiday spending: bill due dates against paydays, minimum balances, and which payments can safely move."
- "Run /january-cash-flow-gap-planner on my details"

**Help style** - hear what this skill does without running it:

- `/january-cash-flow-gap-planner help`
- "What does /january-cash-flow-gap-planner do?"
- "What does this skill do?"
- "Explain the January Cash Flow Gap Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. paydays and amounts
2. bills with due dates
3. current balance

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Plot income and bills on one January timeline.
2. Find the lowest balance point and its date.
3. List payments that can move and calls needed to move them.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
JANUARY CASH FLOW GAP PLANNER RESULT
Cash flow timeline: <...>
Lowest point: <...>
Movable payments: <...>
Action list: <...>
```

## Honesty rules

- Never recommend skipping rent, utilities, or minimum payments to smooth cash flow.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Balance 900, payday Jan 15 amount 2200, rent 1400 Jan 1, card minimum 85 Jan 10, utilities 160 Jan 20.

Output:

```
JANUARY CASH FLOW GAP PLANNER RESULT
Cash flow timeline: Timeline shows rent first, card minimum, payday, utilities.
Lowest point: Lowest point after rent and card: negative unless balance covers, flagged.
Movable payments: Utilities date may move; rent and card minimum stay.
Action list: Action: call utility provider before Jan 10 about due date.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
