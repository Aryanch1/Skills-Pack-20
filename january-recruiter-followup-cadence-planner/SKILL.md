---
name: January Recruiter Followup Cadence Planner
description: "Plans a January recruiter follow up cadence: who to nudge, when, with what new value, without spamming during the hiring surge. Trigger with /january-recruiter-followup-cadence-planner, or in plain words such as use January Recruiter Followup Cadence Planner for this. Help trigger: /january-recruiter-followup-cadence-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# January Recruiter Followup Cadence Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt January Hiring Surge

Plans a January recruiter follow up cadence: who to nudge, when, with what new value, without spamming during the hiring surge.

## How to trigger this skill

**Command style**

- `/january-recruiter-followup-cadence-planner`
- `/january-recruiter-followup-cadence-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use January Recruiter Followup Cadence Planner for this"
- "Plans a January recruiter follow up cadence: who to nudge, when, with what new value, without spamming during the hiring surge."
- "Run /january-recruiter-followup-cadence-planner on my details"

**Help style** - hear what this skill does without running it:

- `/january-recruiter-followup-cadence-planner help`
- "What does /january-recruiter-followup-cadence-planner do?"
- "What does this skill do?"
- "Explain the January Recruiter Followup Cadence Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recruiter list with last contact
2. role and stage per recruiter
3. new proof points

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort recruiters by stage warmth and days since contact.
2. Assign one follow up per recruiter with a new value line each.
3. Set stop rules after two unanswered nudges.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
JANUARY RECRUITER FOLLOWUP CADENCE PLANNER RESULT
Follow up order: <...>
Message value lines: <...>
Timing: <...>
Stop rules: <...>
```

## Honesty rules

- Never invent a competing offer or deadline to pressure a recruiter.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three recruiters: Ana replied Dec 20 about backend role, Ben silent since Dec 10, Cara sent assessment Dec 28. New proof: shipped app Jan 2.

Output:

```
JANUARY RECRUITER FOLLOWUP CADENCE PLANNER RESULT
Follow up order: Cara first on assessment status, Ana second, Ben last.
Message value lines: Each message adds the Jan 2 shipped app as new proof.
Timing: Space nudges 4 business days apart in January.
Stop rules: Stop after two unanswered nudges; move to monthly check in.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
