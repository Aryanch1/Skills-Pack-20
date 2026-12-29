---
name: Launch Day Support Readiness Planner
description: "Prepares launch day support: known issues list, canned replies that stay human, escalation path, and status update wording. Trigger with /launch-day-support-readiness-planner, or in plain words such as use Launch Day Support Readiness Planner for this. Help trigger: /launch-day-support-readiness-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Launch Day Support Readiness Planner

Author: Aryanmouli Cherupalli

Theme: Indie App Launch and Growth 2027

Prepares launch day support: known issues list, canned replies that stay human, escalation path, and status update wording.

## How to trigger this skill

**Command style**

- `/launch-day-support-readiness-planner`
- `/launch-day-support-readiness-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Launch Day Support Readiness Planner for this"
- "Prepares launch day support: known issues list, canned replies that stay human, escalation path, and status update wording."
- "Run /launch-day-support-readiness-planner on my details"

**Help style** - hear what this skill does without running it:

- `/launch-day-support-readiness-planner help`
- "What does /launch-day-support-readiness-planner do?"
- "What does this skill do?"
- "Explain the Launch Day Support Readiness Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. known issues
2. support channels
3. who is on duty

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write known issues with workarounds in plain words.
2. Draft replies for top expected questions, personal not robotic.
3. Set escalation and status update triggers.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LAUNCH DAY SUPPORT READINESS PLANNER RESULT
Known issues list: <...>
Reply drafts: <...>
Escalation path: <...>
Status update rule: <...>
```

## Honesty rules

- Never deny a real outage or bug users are reporting; confirm and update on a schedule.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Known: login slow on old phones, export missing on free plan. Support by email, solo founder on duty.

Output:

```
LAUNCH DAY SUPPORT READINESS PLANNER RESULT
Known issues list: Issues listed with workaround for slow login.
Reply drafts: Drafts cover login, export, and refund questions.
Escalation path: Crashes escalate to immediate fix and status note.
Status update rule: Status updates every two hours during any outage.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
