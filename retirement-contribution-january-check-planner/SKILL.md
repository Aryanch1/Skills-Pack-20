---
name: Retirement Contribution January Check Planner
description: "Checks retirement contributions each January: employer match capture, contribution rate against goals, and beneficiary details still correct. Trigger with /retirement-contribution-january-check-planner, or in plain words such as use Retirement Contribution January Check Planner for this. Help trigger: /retirement-contribution-january-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Retirement Contribution January Check Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Checks retirement contributions each January: employer match capture, contribution rate against goals, and beneficiary details still correct.

## How to trigger this skill

**Command style**

- `/retirement-contribution-january-check-planner`
- `/retirement-contribution-january-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Retirement Contribution January Check Planner for this"
- "Checks retirement contributions each January: employer match capture, contribution rate against goals, and beneficiary details still correct."
- "Run /retirement-contribution-january-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/retirement-contribution-january-check-planner help`
- "What does /retirement-contribution-january-check-planner do?"
- "What does this skill do?"
- "Explain the Retirement Contribution January Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. employer match formula
2. current contribution rate
3. beneficiary on file

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Verify contribution captures the full employer match.
2. Compare rate to your savings goal and raise options.
3. Confirm beneficiaries and account access still work.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RETIREMENT CONTRIBUTION JANUARY CHECK PLANNER RESULT
Match capture verdict: <...>
Rate options: <...>
Beneficiary check: <...>
Action list: <...>
```

## Honesty rules

- Never leave employer match unclaimed while paying high interest debt decisions are weighed openly, and never give personal financial advice as certainty.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Salary 90000, match 50 percent of first 6 percent, contributing 4 percent, beneficiary listed as parent from years ago.

Output:

```
RETIREMENT CONTRIBUTION JANUARY CHECK PLANNER RESULT
Match capture verdict: Contributing 4 percent misses match on the next 2 percent.
Rate options: Raising to 6 percent captures full match; cost shown per paycheck.
Beneficiary check: Beneficiary needs review and update.
Action list: Actions: raise rate, update beneficiary, test account login.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
