---
name: Emergency Fund Target Reset Planner
description: "Resets an emergency fund target for the new year from real monthly essentials, current savings, and a monthly amount that fits the budget. Trigger with /emergency-fund-target-reset-planner, or in plain words such as use Emergency Fund Target Reset Planner for this. Help trigger: /emergency-fund-target-reset-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Emergency Fund Target Reset Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Resets an emergency fund target for the new year from real monthly essentials, current savings, and a monthly amount that fits the budget.

## How to trigger this skill

**Command style**

- `/emergency-fund-target-reset-planner`
- `/emergency-fund-target-reset-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Emergency Fund Target Reset Planner for this"
- "Resets an emergency fund target for the new year from real monthly essentials, current savings, and a monthly amount that fits the budget."
- "Run /emergency-fund-target-reset-planner on my details"

**Help style** - hear what this skill does without running it:

- `/emergency-fund-target-reset-planner help`
- "What does /emergency-fund-target-reset-planner do?"
- "What does this skill do?"
- "Explain the Emergency Fund Target Reset Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. monthly essential spending
2. current emergency savings
3. monthly amount possible

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute target at three and six months of essentials.
2. Measure the gap from current savings.
3. Set a monthly transfer that reaches the first target by a named month.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EMERGENCY FUND TARGET RESET PLANNER RESULT
Target amounts: <...>
Gap: <...>
Monthly transfer plan: <...>
Milestone dates: <...>
```

## Honesty rules

- Never invest emergency money in volatile assets or count credit limits as savings.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Essentials 2600 monthly, savings 3000, can save 400 monthly.

Output:

```
EMERGENCY FUND TARGET RESET PLANNER RESULT
Target amounts: Three month target 7800; six month target 15600.
Gap: Gap to first target: 4800.
Monthly transfer plan: 400 monthly reaches 7800 in 12 months.
Milestone dates: Milestone check every quarter; fund stays in savings account.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
