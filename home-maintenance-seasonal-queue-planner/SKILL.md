---
name: Home Maintenance Seasonal Queue Planner
description: "Queues seasonal home maintenance by urgency and season: filters, gutters, detectors, and appliance checks with cost notes. Trigger with /home-maintenance-seasonal-queue-planner, or in plain words such as use Home Maintenance Seasonal Queue Planner for this. Help trigger: /home-maintenance-seasonal-queue-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Home Maintenance Seasonal Queue Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Queues seasonal home maintenance by urgency and season: filters, gutters, detectors, and appliance checks with cost notes.

## How to trigger this skill

**Command style**

- `/home-maintenance-seasonal-queue-planner`
- `/home-maintenance-seasonal-queue-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Maintenance Seasonal Queue Planner for this"
- "Queues seasonal home maintenance by urgency and season: filters, gutters, detectors, and appliance checks with cost notes."
- "Run /home-maintenance-seasonal-queue-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-maintenance-seasonal-queue-planner help`
- "What does /home-maintenance-seasonal-queue-planner do?"
- "What does this skill do?"
- "Explain the Home Maintenance Seasonal Queue Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. home type and age
2. last done dates
3. budget for the season

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List seasonal tasks with last done dates.
2. Rank by safety first, then damage prevention, then comfort.
3. Split into do yourself and hire out with cost ranges from user notes.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME MAINTENANCE SEASONAL QUEUE PLANNER RESULT
Ranked queue: <...>
Safety first items: <...>
Do yourself list: <...>
Hire out list: <...>
```

## Honesty rules

- Never skip safety items like detector batteries to save money, and never invent contractor prices.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Last done: HVAC filter 4 months ago, gutters last spring, detector batteries unknown, water heater flush never.

Output:

```
HOME MAINTENANCE SEASONAL QUEUE PLANNER RESULT
Ranked queue: Queue: detectors, filter, gutters, water heater flush.
Safety first items: Detector batteries first as safety item.
Do yourself list: Filter and batteries do yourself this weekend.
Hire out list: Gutters and heater flush hire out; get quotes before budgeting.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
