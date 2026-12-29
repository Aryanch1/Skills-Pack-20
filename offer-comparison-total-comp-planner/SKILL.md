---
name: Offer Comparison Total Comp Planner
description: "Compares job offers on total compensation: base, bonus reality, equity risk, benefits, and growth, with arithmetic shown. Trigger with /offer-comparison-total-comp-planner, or in plain words such as use Offer Comparison Total Comp Planner for this. Help trigger: /offer-comparison-total-comp-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Offer Comparison Total Comp Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt January Hiring Surge

Compares job offers on total compensation: base, bonus reality, equity risk, benefits, and growth, with arithmetic shown.

## How to trigger this skill

**Command style**

- `/offer-comparison-total-comp-planner`
- `/offer-comparison-total-comp-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Offer Comparison Total Comp Planner for this"
- "Compares job offers on total compensation: base, bonus reality, equity risk, benefits, and growth, with arithmetic shown."
- "Run /offer-comparison-total-comp-planner on my details"

**Help style** - hear what this skill does without running it:

- `/offer-comparison-total-comp-planner help`
- "What does /offer-comparison-total-comp-planner do?"
- "What does this skill do?"
- "Explain the Offer Comparison Total Comp Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. offer details per company
2. benefit costs
3. your priorities

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Normalize each offer to yearly cash with bonus at realistic payout.
2. Value equity separately as risk money, not cash.
3. Score growth, manager, and location against your priorities.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
OFFER COMPARISON TOTAL COMP PLANNER RESULT
Yearly cash per offer: <...>
Equity risk note: <...>
Priority scores: <...>
Decision summary: <...>
```

## Honesty rules

- Never count unvested equity as salary, and show every assumption in the math.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Offer A: 110k base, 10 percent bonus paid at 80 percent historically. Offer B: 100k base, 20k equity yearly paper value, remote.

Output:

```
OFFER COMPARISON TOTAL COMP PLANNER RESULT
Yearly cash per offer: A cash: 110k plus 8.8k realistic bonus equals 118.8k. B cash: 100k.
Equity risk note: B equity treated as risk money, excluded from cash.
Priority scores: B wins remote; A wins cash by 18.8k.
Decision summary: Decision hinges on remote value versus 18.8k yearly.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
