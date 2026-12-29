---
name: Cafe Daily Prep Agent Brief Planner
description: "Creates the morning prep brief a cafe agent prepares: expected covers, prep quantities, low stock warnings, and staffing notes. Trigger with /cafe-daily-prep-agent-brief-planner, or in plain words such as use Cafe Daily Prep Agent Brief Planner for this. Help trigger: /cafe-daily-prep-agent-brief-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Cafe Daily Prep Agent Brief Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Creates the morning prep brief a cafe agent prepares: expected covers, prep quantities, low stock warnings, and staffing notes.

## How to trigger this skill

**Command style**

- `/cafe-daily-prep-agent-brief-planner`
- `/cafe-daily-prep-agent-brief-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Cafe Daily Prep Agent Brief Planner for this"
- "Creates the morning prep brief a cafe agent prepares: expected covers, prep quantities, low stock warnings, and staffing notes."
- "Run /cafe-daily-prep-agent-brief-planner on my details"

**Help style** - hear what this skill does without running it:

- `/cafe-daily-prep-agent-brief-planner help`
- "What does /cafe-daily-prep-agent-brief-planner do?"
- "What does this skill do?"
- "Explain the Cafe Daily Prep Agent Brief Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. yesterday sales by item
2. today bookings and weather note
3. stock on hand

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Estimate today demand from yesterday, bookings, and weather.
2. Convert demand into prep quantities with waste limits.
3. List low stock items and the order or substitute decision needed.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CAFE DAILY PREP AGENT BRIEF PLANNER RESULT
Demand estimate: <...>
Prep quantities: <...>
Low stock warnings: <...>
Staffing notes: <...>
```

## Honesty rules

- Never present a demand guess as certainty; show the basis and keep prep within waste limits.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Yesterday: 90 coffees, 40 pastries. Today: rain, 2 group bookings. Milk low, croissants 12 left.

Output:

```
CAFE DAILY PREP AGENT BRIEF PLANNER RESULT
Demand estimate: Demand estimate: 75 coffees, 45 pastries given rain and groups.
Prep quantities: Prep: pastry batch up, coffee beans standard.
Low stock warnings: Milk flagged low; order today or cap oat drinks.
Staffing notes: Staffing: second barista for the two group arrival windows.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
