---
name: Job Posting Freshness Check Planner
description: "Checks whether a job posting is genuinely fresh and actively hiring or a stale repost, using date clues, repost history, and team signals. Trigger with /job-posting-freshness-check-planner, or in plain words such as use Job Posting Freshness Check Planner for this. Help trigger: /job-posting-freshness-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Job Posting Freshness Check Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt January Hiring Surge

Checks whether a job posting is genuinely fresh and actively hiring or a stale repost, using date clues, repost history, and team signals.

## How to trigger this skill

**Command style**

- `/job-posting-freshness-check-planner`
- `/job-posting-freshness-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Job Posting Freshness Check Planner for this"
- "Checks whether a job posting is genuinely fresh and actively hiring or a stale repost, using date clues, repost history, and team signals."
- "Run /job-posting-freshness-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/job-posting-freshness-check-planner help`
- "What does /job-posting-freshness-check-planner do?"
- "What does this skill do?"
- "Explain the Job Posting Freshness Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. posting text and date shown
2. company careers page note
3. repost sightings

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Collect freshness clues: date, wording changes, duplicate postings.
2. Classify as fresh, reposted, or evergreen pipeline.
3. Decide apply now, apply with lower priority, or skip.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
JOB POSTING FRESHNESS CHECK PLANNER RESULT
Freshness clues: <...>
Classification: <...>
Apply decision: <...>
Watch note: <...>
```

## Honesty rules

- Never treat a repost date as proof of active hiring without supporting clues.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Posting dated Jan 5, same text seen in November, company careers page lists it as ongoing, team size unchanged.

Output:

```
JOB POSTING FRESHNESS CHECK PLANNER RESULT
Freshness clues: Clues: January date but November identical text and ongoing label.
Classification: Classified evergreen pipeline, not fresh hiring.
Apply decision: Apply with lower priority after fresh roles.
Watch note: Watch for a hiring manager post or team growth signal.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
