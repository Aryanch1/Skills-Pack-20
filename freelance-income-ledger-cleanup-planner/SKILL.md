---
name: Freelance Income Ledger Cleanup Planner
description: "Cleans a freelance income ledger for tax season: duplicate entries, missing invoices, platform fees separated, and totals that reconcile to bank deposits. Trigger with /freelance-income-ledger-cleanup-planner, or in plain words such as use Freelance Income Ledger Cleanup Planner for this. Help trigger: /freelance-income-ledger-cleanup-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Freelance Income Ledger Cleanup Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Cleans a freelance income ledger for tax season: duplicate entries, missing invoices, platform fees separated, and totals that reconcile to bank deposits.

## How to trigger this skill

**Command style**

- `/freelance-income-ledger-cleanup-planner`
- `/freelance-income-ledger-cleanup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Freelance Income Ledger Cleanup Planner for this"
- "Cleans a freelance income ledger for tax season: duplicate entries, missing invoices, platform fees separated, and totals that reconcile to bank deposits."
- "Run /freelance-income-ledger-cleanup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/freelance-income-ledger-cleanup-planner help`
- "What does /freelance-income-ledger-cleanup-planner do?"
- "What does this skill do?"
- "Explain the Freelance Income Ledger Cleanup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. ledger entries
2. bank deposit totals
3. platform fee records

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Remove duplicates and fill missing invoice references.
2. Separate gross income, platform fees, and refunds.
3. Reconcile ledger total to bank deposits and explain differences.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FREELANCE INCOME LEDGER CLEANUP PLANNER RESULT
Cleaned ledger summary: <...>
Fees separated: <...>
Reconciliation: <...>
Unexplained differences: <...>
```

## Honesty rules

- Never adjust totals to match by inventing entries; differences stay listed until explained.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Ledger total 18400, bank deposits 17950, platform fees 380, one duplicate entry 70.

Output:

```
FREELANCE INCOME LEDGER CLEANUP PLANNER RESULT
Cleaned ledger summary: Duplicate 70 removed; ledger corrected to 18330 gross.
Fees separated: Fees 380 separated from gross income.
Reconciliation: Net 17950 reconciles exactly to bank deposits.
Unexplained differences: No unexplained differences remain.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
