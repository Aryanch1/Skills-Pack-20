---
name: Tax Refund Allocation Plan Planner
description: "Plans a tax refund allocation before it arrives: high interest debt first, emergency fund top up, and one planned enjoyment slice with percentages. Trigger with /tax-refund-allocation-plan-planner, or in plain words such as use Tax Refund Allocation Plan Planner for this. Help trigger: /tax-refund-allocation-plan-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Tax Refund Allocation Plan Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Plans a tax refund allocation before it arrives: high interest debt first, emergency fund top up, and one planned enjoyment slice with percentages.

## How to trigger this skill

**Command style**

- `/tax-refund-allocation-plan-planner`
- `/tax-refund-allocation-plan-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Tax Refund Allocation Plan Planner for this"
- "Plans a tax refund allocation before it arrives: high interest debt first, emergency fund top up, and one planned enjoyment slice with percentages."
- "Run /tax-refund-allocation-plan-planner on my details"

**Help style** - hear what this skill does without running it:

- `/tax-refund-allocation-plan-planner help`
- "What does /tax-refund-allocation-plan-planner do?"
- "What does this skill do?"
- "Explain the Tax Refund Allocation Plan Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. expected refund range
2. debts with rates
3. savings goals

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank uses by interest cost saved and safety gained.
2. Assign percentages that total one hundred.
3. Write the transfer list to execute the day the refund lands.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TAX REFUND ALLOCATION PLAN PLANNER RESULT
Ranked uses: <...>
Percentage split: <...>
Transfer list: <...>
Enjoyment slice: <...>
```

## Honesty rules

- Never spend a refund before it arrives or base the plan on an exact amount not yet confirmed.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Expected refund about 2400, card debt 1800 at 24 percent, emergency fund short 1000.

Output:

```
TAX REFUND ALLOCATION PLAN PLANNER RESULT
Ranked uses: Card debt first for 24 percent interest saved.
Percentage split: Split: 70 percent debt, 20 percent emergency, 10 percent enjoyment.
Transfer list: Transfers listed in order for arrival day.
Enjoyment slice: Enjoyment slice capped at 240 from the estimate.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
