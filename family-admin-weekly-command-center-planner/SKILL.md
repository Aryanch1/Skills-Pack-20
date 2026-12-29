---
name: Family Admin Weekly Command Center Planner
description: "Builds a weekly family command center: appointments, bills due, school items, and one owner per task so nothing lives in one person head. Trigger with /family-admin-weekly-command-center-planner, or in plain words such as use Family Admin Weekly Command Center Planner for this. Help trigger: /family-admin-weekly-command-center-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Family Admin Weekly Command Center Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Builds a weekly family command center: appointments, bills due, school items, and one owner per task so nothing lives in one person head.

## How to trigger this skill

**Command style**

- `/family-admin-weekly-command-center-planner`
- `/family-admin-weekly-command-center-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Family Admin Weekly Command Center Planner for this"
- "Builds a weekly family command center: appointments, bills due, school items, and one owner per task so nothing lives in one person head."
- "Run /family-admin-weekly-command-center-planner on my details"

**Help style** - hear what this skill does without running it:

- `/family-admin-weekly-command-center-planner help`
- "What does /family-admin-weekly-command-center-planner do?"
- "What does this skill do?"
- "Explain the Family Admin Weekly Command Center Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. week appointments
2. bills and deadlines
3. household members

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Collect every dated item for the week in one list.
2. Assign one owner and one backup per item.
3. Flag clashes and items with no owner.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FAMILY ADMIN WEEKLY COMMAND CENTER PLANNER RESULT
Week at a glance: <...>
Owners and backups: <...>
Clashes: <...>
Unowned items: <...>
```

## Honesty rules

- Never assign a task to someone without noting it where they will actually see it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Week: dentist Tue, electric bill Thu, school form Fri, grocery run Sat. Members: Sam, Priya.

Output:

```
FAMILY ADMIN WEEKLY COMMAND CENTER PLANNER RESULT
Week at a glance: Four dated items listed in day order.
Owners and backups: Sam owns dentist and groceries; Priya owns bill and form.
Clashes: No clashes found this week.
Unowned items: No unowned items; backups named for bill and form.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
