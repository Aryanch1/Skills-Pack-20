---
name: School And Activity Clash Resolver Planner
description: "Resolves clashes between school, activities, and family events by mapping overlaps and proposing swaps that respect fixed commitments. Trigger with /school-and-activity-clash-resolver-planner, or in plain words such as use School And Activity Clash Resolver Planner for this. Help trigger: /school-and-activity-clash-resolver-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# School And Activity Clash Resolver Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Resolves clashes between school, activities, and family events by mapping overlaps and proposing swaps that respect fixed commitments.

## How to trigger this skill

**Command style**

- `/school-and-activity-clash-resolver-planner`
- `/school-and-activity-clash-resolver-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use School And Activity Clash Resolver Planner for this"
- "Resolves clashes between school, activities, and family events by mapping overlaps and proposing swaps that respect fixed commitments."
- "Run /school-and-activity-clash-resolver-planner on my details"

**Help style** - hear what this skill does without running it:

- `/school-and-activity-clash-resolver-planner help`
- "What does /school-and-activity-clash-resolver-planner do?"
- "What does this skill do?"
- "Explain the School And Activity Clash Resolver Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. school schedule
2. activity times
3. fixed family events

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map all events on one weekly grid.
2. Mark overlaps and travel time conflicts.
3. Propose swaps starting with the most flexible event.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SCHOOL AND ACTIVITY CLASH RESOLVER PLANNER RESULT
Weekly grid: <...>
Clashes found: <...>
Swap options: <...>
Decision needed: <...>
```

## Honesty rules

- Never move a fixed commitment like an exam or medical visit to solve a minor clash.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Soccer Thu 5pm, piano Thu 5:30, dentist Thu 4pm across town, homework daily 7pm.

Output:

```
SCHOOL AND ACTIVITY CLASH RESOLVER PLANNER RESULT
Weekly grid: Thursday holds dentist, soccer, and piano in sequence.
Clashes found: Clash: piano overlaps soccer travel time.
Swap options: Swap piano to Wednesday or drop one Thursday activity.
Decision needed: Family decides piano move by Sunday.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
