---
name: Deductible Expense Evidence Sorter Planner
description: "Sorts possible deductible expenses into evidence folders by category with receipts matched, ready for a tax professional to judge. Trigger with /deductible-expense-evidence-sorter-planner, or in plain words such as use Deductible Expense Evidence Sorter Planner for this. Help trigger: /deductible-expense-evidence-sorter-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Deductible Expense Evidence Sorter Planner

Author: Aryanmouli Cherupalli

Theme: Money and Tax Season Prep January

Sorts possible deductible expenses into evidence folders by category with receipts matched, ready for a tax professional to judge.

## How to trigger this skill

**Command style**

- `/deductible-expense-evidence-sorter-planner`
- `/deductible-expense-evidence-sorter-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Deductible Expense Evidence Sorter Planner for this"
- "Sorts possible deductible expenses into evidence folders by category with receipts matched, ready for a tax professional to judge."
- "Run /deductible-expense-evidence-sorter-planner on my details"

**Help style** - hear what this skill does without running it:

- `/deductible-expense-evidence-sorter-planner help`
- "What does /deductible-expense-evidence-sorter-planner do?"
- "What does this skill do?"
- "Explain the Deductible Expense Evidence Sorter Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. expense list with amounts
2. receipts available
3. work or business context

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group expenses by category: home office, tools, travel, education.
2. Match each expense to a receipt or mark evidence missing.
3. Flag mixed personal and work items for professional review.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DEDUCTIBLE EXPENSE EVIDENCE SORTER PLANNER RESULT
Category folders: <...>
Receipt match status: <...>
Mixed use flags: <...>
Professional review list: <...>
```

## Honesty rules

- Never declare an expense deductible yourself; sorting evidence is preparation, not tax advice.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Expenses: laptop 1200 with receipt, internet 600 no receipts saved, course 300 with receipt, phone mixed use.

Output:

```
DEDUCTIBLE EXPENSE EVIDENCE SORTER PLANNER RESULT
Category folders: Folders: tools, home office, education, phone.
Receipt match status: Laptop and course matched; internet evidence missing.
Mixed use flags: Phone flagged mixed use for professional review.
Professional review list: Review list ready to hand to a tax professional.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
