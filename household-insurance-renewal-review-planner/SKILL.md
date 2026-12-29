---
name: Household Insurance Renewal Review Planner
description: "Reviews household insurance renewals: coverage changes, premium jumps, deductible fit, and questions to ask before auto renewing. Trigger with /household-insurance-renewal-review-planner, or in plain words such as use Household Insurance Renewal Review Planner for this. Help trigger: /household-insurance-renewal-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Household Insurance Renewal Review Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Reviews household insurance renewals: coverage changes, premium jumps, deductible fit, and questions to ask before auto renewing.

## How to trigger this skill

**Command style**

- `/household-insurance-renewal-review-planner`
- `/household-insurance-renewal-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Household Insurance Renewal Review Planner for this"
- "Reviews household insurance renewals: coverage changes, premium jumps, deductible fit, and questions to ask before auto renewing."
- "Run /household-insurance-renewal-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/household-insurance-renewal-review-planner help`
- "What does /household-insurance-renewal-review-planner do?"
- "What does this skill do?"
- "Explain the Household Insurance Renewal Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. policies and renewal dates
2. premium changes
3. major life or home changes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compare premium and coverage against last year per policy.
2. Check deductible against emergency fund reality.
3. List questions for the insurer before renewal dates.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOUSEHOLD INSURANCE RENEWAL REVIEW PLANNER RESULT
Policy comparison: <...>
Deductible fit: <...>
Insurer questions: <...>
Renewal calendar: <...>
```

## Honesty rules

- Never drop required coverage to cut premium without understanding the risk and lender rules.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Home insurance up 18 percent renewing April, auto flat renewing June, deductible 1000, emergency fund 3000.

Output:

```
HOUSEHOLD INSURANCE RENEWAL REVIEW PLANNER RESULT
Policy comparison: Home premium jump flagged for shopping quotes.
Deductible fit: Deductible 1000 fits inside 3000 emergency fund.
Insurer questions: Questions: roof age discount, bundle pricing, coverage changes.
Renewal calendar: Calendar: home quotes in March, auto review in May.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
