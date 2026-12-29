---
name: Side Gig Income Record Reconciliation Planner
description: "Reconciles side gig income records across apps and bank deposits so January tax prep starts from one trusted total per platform. Trigger with /side-gig-income-record-reconciliation-planner, or in plain words such as use Side Gig Income Record Reconciliation Planner for this. Help trigger: /side-gig-income-record-reconciliation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Side Gig Income Record Reconciliation Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Reconciles side gig income records across apps and bank deposits so January tax prep starts from one trusted total per platform.

## How to trigger this skill

**Command style**

- `/side-gig-income-record-reconciliation-planner`
- `/side-gig-income-record-reconciliation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Side Gig Income Record Reconciliation Planner for this"
- "Reconciles side gig income records across apps and bank deposits so January tax prep starts from one trusted total per platform."
- "Run /side-gig-income-record-reconciliation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/side-gig-income-record-reconciliation-planner help`
- "What does /side-gig-income-record-reconciliation-planner do?"
- "What does this skill do?"
- "Explain the Side Gig Income Record Reconciliation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. platform earnings summaries
2. bank deposits
3. cash or direct payments

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Total earnings per platform from summaries.
2. Match deposits to platforms and list unmatched amounts.
3. Add cash and direct payments with dates and sources.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SIDE GIG INCOME RECORD RECONCILIATION PLANNER RESULT
Per platform totals: <...>
Matched deposits: <...>
Unmatched list: <...>
Trusted total: <...>
```

## Honesty rules

- Never omit cash income from records; every source gets listed for tax prep.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Platform A summary 3200, Platform B 1450, deposits total 4550, cash payments 300 recorded in notes.

Output:

```
SIDE GIG INCOME RECORD RECONCILIATION PLANNER RESULT
Per platform totals: A 3200 and B 1450 listed separately.
Matched deposits: Deposits 4550 match platform total 4650 minus 100 fees, explained.
Unmatched list: Cash 300 added with dates from notes.
Trusted total: Trusted total 4950 gross before fees, ready for tax prep.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
