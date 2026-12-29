---
name: Kids Screen Time Agreement Planner
description: "Drafts a family screen time agreement with the kids input: school day and weekend limits, device free zones, and consequences everyone agreed. Trigger with /kids-screen-time-agreement-planner, or in plain words such as use Kids Screen Time Agreement Planner for this. Help trigger: /kids-screen-time-agreement-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Kids Screen Time Agreement Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Drafts a family screen time agreement with the kids input: school day and weekend limits, device free zones, and consequences everyone agreed.

## How to trigger this skill

**Command style**

- `/kids-screen-time-agreement-planner`
- `/kids-screen-time-agreement-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Kids Screen Time Agreement Planner for this"
- "Drafts a family screen time agreement with the kids input: school day and weekend limits, device free zones, and consequences everyone agreed."
- "Run /kids-screen-time-agreement-planner on my details"

**Help style** - hear what this skill does without running it:

- `/kids-screen-time-agreement-planner help`
- "What does /kids-screen-time-agreement-planner do?"
- "What does this skill do?"
- "Explain the Kids Screen Time Agreement Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. kids ages
2. school schedule
3. current screen habits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set separate school day and weekend limits by age.
2. Choose device free zones and times together.
3. Agree consequences and a review date in writing.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
KIDS SCREEN TIME AGREEMENT PLANNER RESULT
Limits by day type: <...>
Device free zones: <...>
Consequences: <...>
Review date: <...>
```

## Honesty rules

- Never write rules adults will not follow themselves in shared spaces.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Kids 9 and 13, school 8 to 3, current use about 4 hours daily, family dinners together.

Output:

```
KIDS SCREEN TIME AGREEMENT PLANNER RESULT
Limits by day type: School days 1 hour after homework; weekends 2 hours, older child plus 30 minutes.
Device free zones: Dinner table and bedrooms at night are device free, adults included.
Consequences: Overuse borrows from next day limit; review in one month.
Review date: Agreement signed by all four and posted on fridge.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
