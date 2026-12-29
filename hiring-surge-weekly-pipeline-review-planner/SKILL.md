---
name: Hiring Surge Weekly Pipeline Review Planner
description: "Runs a weekly pipeline review during the January surge: applications by stage, conversion leaks, and one fix for the coming week. Trigger with /hiring-surge-weekly-pipeline-review-planner, or in plain words such as use Hiring Surge Weekly Pipeline Review Planner for this. Help trigger: /hiring-surge-weekly-pipeline-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Hiring Surge Weekly Pipeline Review Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt January Hiring Surge

Runs a weekly pipeline review during the January surge: applications by stage, conversion leaks, and one fix for the coming week.

## How to trigger this skill

**Command style**

- `/hiring-surge-weekly-pipeline-review-planner`
- `/hiring-surge-weekly-pipeline-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Hiring Surge Weekly Pipeline Review Planner for this"
- "Runs a weekly pipeline review during the January surge: applications by stage, conversion leaks, and one fix for the coming week."
- "Run /hiring-surge-weekly-pipeline-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/hiring-surge-weekly-pipeline-review-planner help`
- "What does /hiring-surge-weekly-pipeline-review-planner do?"
- "What does this skill do?"
- "Explain the Hiring Surge Weekly Pipeline Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. applications by stage
2. replies and interviews count
3. time spent per channel

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Count movement between stages this week.
2. Find the biggest leak: no reply, screen fail, or interview stall.
3. Pick one fix and set next week targets per stage.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HIRING SURGE WEEKLY PIPELINE REVIEW PLANNER RESULT
Stage counts: <...>
Biggest leak: <...>
One fix: <...>
Next week targets: <...>
```

## Honesty rules

- Never count a submitted application as progress without stage movement.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Week: 30 applications, 4 replies, 2 screens, 0 interviews. Most applications went to senior titled roles.

Output:

```
HIRING SURGE WEEKLY PIPELINE REVIEW PLANNER RESULT
Stage counts: 30 applied, 4 replies, 2 screens, 0 interviews.
Biggest leak: Leak: reply rate, driven by senior titled roles.
One fix: Fix: target mid level postings only next week.
Next week targets: Targets: 20 applications, 6 replies, 3 screens.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
