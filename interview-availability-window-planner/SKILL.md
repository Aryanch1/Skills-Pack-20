---
name: Interview Availability Window Planner
description: "Plans interview availability windows during a busy January: protected focus blocks, time zone clarity, and buffer rules between interviews. Trigger with /interview-availability-window-planner, or in plain words such as use Interview Availability Window Planner for this. Help trigger: /interview-availability-window-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Interview Availability Window Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt January Hiring Surge

Plans interview availability windows during a busy January: protected focus blocks, time zone clarity, and buffer rules between interviews.

## How to trigger this skill

**Command style**

- `/interview-availability-window-planner`
- `/interview-availability-window-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Interview Availability Window Planner for this"
- "Plans interview availability windows during a busy January: protected focus blocks, time zone clarity, and buffer rules between interviews."
- "Run /interview-availability-window-planner on my details"

**Help style** - hear what this skill does without running it:

- `/interview-availability-window-planner help`
- "What does /interview-availability-window-planner do?"
- "What does this skill do?"
- "Explain the Interview Availability Window Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current commitments
2. interviewer time zones
3. prep time needed per interview

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Block protected prep and rest time first.
2. Offer windows with explicit time zones and dates.
3. Add buffers so back to back interviews never collide.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INTERVIEW AVAILABILITY WINDOW PLANNER RESULT
Offered windows: <...>
Prep blocks: <...>
Buffer rule: <...>
Confirmation wording: <...>
```

## Honesty rules

- Never offer a window you cannot keep, and never leave the time zone unstated.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Free Tue to Thu mornings Eastern, busy Fri. Interviewer in Pacific. Need 1 hour prep each.

Output:

```
INTERVIEW AVAILABILITY WINDOW PLANNER RESULT
Offered windows: Windows offered Tue to Thu 9 to 12 Eastern, shown also in Pacific.
Prep blocks: One prep hour blocked before each possible slot.
Buffer rule: Thirty minute buffer between any two interviews.
Confirmation wording: Confirmation repeats date, time, and both time zones.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
