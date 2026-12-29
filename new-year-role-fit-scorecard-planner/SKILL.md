---
name: New Year Role Fit Scorecard Planner
description: "Scores January job postings against your real skills, must haves, and deal breakers so application energy goes to roles you can actually win. Trigger with /new-year-role-fit-scorecard-planner, or in plain words such as use New Year Role Fit Scorecard Planner for this. Help trigger: /new-year-role-fit-scorecard-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# New Year Role Fit Scorecard Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt January Hiring Surge

Scores January job postings against your real skills, must haves, and deal breakers so application energy goes to roles you can actually win.

## How to trigger this skill

**Command style**

- `/new-year-role-fit-scorecard-planner`
- `/new-year-role-fit-scorecard-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use New Year Role Fit Scorecard Planner for this"
- "Scores January job postings against your real skills, must haves, and deal breakers so application energy goes to roles you can actually win."
- "Run /new-year-role-fit-scorecard-planner on my details"

**Help style** - hear what this skill does without running it:

- `/new-year-role-fit-scorecard-planner help`
- "What does /new-year-role-fit-scorecard-planner do?"
- "What does this skill do?"
- "Explain the New Year Role Fit Scorecard Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. your skills with years
2. must haves and deal breakers
3. target role list

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score each posting on skill match, level fit, and deal breakers.
2. Separate stretch roles from strong fit roles with reasons.
3. Rank the week application order by fit and posting freshness.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
NEW YEAR ROLE FIT SCORECARD PLANNER RESULT
Fit scores: <...>
Strong fit list: <...>
Stretch list: <...>
Application order: <...>
```

## Honesty rules

- Never inflate your years or skills to raise a score; gaps stay visible with a study note.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Skills: Java 3 years, React 3, AWS basics. Must have: remote. Deal breaker: clearance required. Roles: backend Java remote, frontend onsite, platform clearance.

Output:

```
NEW YEAR ROLE FIT SCORECARD PLANNER RESULT
Fit scores: Backend Java remote scores highest; platform role excluded by clearance.
Strong fit list: Strong fit: backend Java remote.
Stretch list: Stretch: frontend onsite, conflicts with remote must have.
Application order: Apply backend first while posting is fresh.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
