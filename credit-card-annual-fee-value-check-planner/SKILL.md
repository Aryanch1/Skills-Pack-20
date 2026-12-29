---
name: Credit Card Annual Fee Value Check Planner
description: "Checks whether a credit card annual fee earned its keep: credits actually used, rewards redeemed, and a keep, downgrade, or cancel decision before renewal. Trigger with /credit-card-annual-fee-value-check-planner, or in plain words such as use Credit Card Annual Fee Value Check Planner for this. Help trigger: /credit-card-annual-fee-value-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Credit Card Annual Fee Value Check Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Checks whether a credit card annual fee earned its keep: credits actually used, rewards redeemed, and a keep, downgrade, or cancel decision before renewal.

## How to trigger this skill

**Command style**

- `/credit-card-annual-fee-value-check-planner`
- `/credit-card-annual-fee-value-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Credit Card Annual Fee Value Check Planner for this"
- "Checks whether a credit card annual fee earned its keep: credits actually used, rewards redeemed, and a keep, downgrade, or cancel decision before renewal."
- "Run /credit-card-annual-fee-value-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/credit-card-annual-fee-value-check-planner help`
- "What does /credit-card-annual-fee-value-check-planner do?"
- "What does this skill do?"
- "Explain the Credit Card Annual Fee Value Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. annual fee and renewal date
2. credits and perks list
3. rewards redeemed last year

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Value only credits and perks actually used.
2. Add rewards redeemed at real cash value.
3. Decide keep, downgrade, or cancel before the renewal date.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREDIT CARD ANNUAL FEE VALUE CHECK PLANNER RESULT
Used value total: <...>
Unused perks: <...>
Decision: <...>
Renewal action date: <...>
```

## Honesty rules

- Never count perk face value you did not use, and never cancel a oldest card without noting credit history impact.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Fee 95 renewing March, travel credit 50 unused, rewards redeemed 140, card is oldest at 8 years.

Output:

```
CREDIT CARD ANNUAL FEE VALUE CHECK PLANNER RESULT
Used value total: Used value 140 from rewards; travel credit unused counts zero.
Unused perks: Unused: 50 travel credit.
Decision: Keep decision: rewards cover fee; set reminder to use credit.
Renewal action date: Review again before March renewal; oldest card caution noted.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
