---
name: Elder Parent Checkin Cadence Planner
description: "Plans a caring check in cadence for an elder parent: call rhythm, visit rotation among siblings, and gentle health and home prompts. Trigger with /elder-parent-checkin-cadence-planner, or in plain words such as use Elder Parent Checkin Cadence Planner for this. Help trigger: /elder-parent-checkin-cadence-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Elder Parent Checkin Cadence Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Plans a caring check in cadence for an elder parent: call rhythm, visit rotation among siblings, and gentle health and home prompts.

## How to trigger this skill

**Command style**

- `/elder-parent-checkin-cadence-planner`
- `/elder-parent-checkin-cadence-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Elder Parent Checkin Cadence Planner for this"
- "Plans a caring check in cadence for an elder parent: call rhythm, visit rotation among siblings, and gentle health and home prompts."
- "Run /elder-parent-checkin-cadence-planner on my details"

**Help style** - hear what this skill does without running it:

- `/elder-parent-checkin-cadence-planner help`
- "What does /elder-parent-checkin-cadence-planner do?"
- "What does this skill do?"
- "Explain the Elder Parent Checkin Cadence Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. parent living situation
2. siblings and distance
3. parent preferences

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set a call rhythm the parent welcomes, not tolerates.
2. Rotate visits and errands among siblings fairly.
3. Add gentle prompts: medicines, meals, home safety, mood.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ELDER PARENT CHECKIN CADENCE PLANNER RESULT
Call rhythm: <...>
Visit rotation: <...>
Prompt list: <...>
Escalation signs: <...>
```

## Honesty rules

- Never turn check ins into surveillance; the parent sets the rhythm and topics.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Mother lives alone 30 minutes away, two siblings nearby, prefers morning calls, dislikes fuss.

Output:

```
ELDER PARENT CHECKIN CADENCE PLANNER RESULT
Call rhythm: Morning calls three times weekly, as she prefers.
Visit rotation: Siblings alternate weekend visits and grocery runs.
Prompt list: Prompts: medicines taken, meals, heating, sleep, mood.
Escalation signs: Escalate if two calls missed or confusion noticed.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
