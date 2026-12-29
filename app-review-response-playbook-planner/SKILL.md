---
name: App Review Response Playbook Planner
description: "Builds an app review response playbook: reply patterns by rating, bug report capture, and update notes that close the loop with reviewers. Trigger with /app-review-response-playbook-planner, or in plain words such as use App Review Response Playbook Planner for this. Help trigger: /app-review-response-playbook-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# App Review Response Playbook Planner

Author: Aryanmouli Cherupalli

Theme: Indie App Launch and Growth 2027

Builds an app review response playbook: reply patterns by rating, bug report capture, and update notes that close the loop with reviewers.

## How to trigger this skill

**Command style**

- `/app-review-response-playbook-planner`
- `/app-review-response-playbook-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use App Review Response Playbook Planner for this"
- "Builds an app review response playbook: reply patterns by rating, bug report capture, and update notes that close the loop with reviewers."
- "Run /app-review-response-playbook-planner on my details"

**Help style** - hear what this skill does without running it:

- `/app-review-response-playbook-planner help`
- "What does /app-review-response-playbook-planner do?"
- "What does this skill do?"
- "Explain the App Review Response Playbook Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recent reviews
2. known bugs and fixes
3. support contact

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group reviews: praise, bug, feature ask, pricing complaint.
2. Draft replies that name the issue and next step.
3. Plan update notes referencing fixed review complaints.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
APP REVIEW RESPONSE PLAYBOOK PLANNER RESULT
Reply patterns: <...>
Bug capture flow: <...>
Update note plan: <...>
Weekly review habit: <...>
```

## Honesty rules

- Never offer rewards for changing a review or argue with a reviewer.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Reviews: praise for speed, two crash reports on Android 14, pricing complaints about annual only.

Output:

```
APP REVIEW RESPONSE PLAYBOOK PLANNER RESULT
Reply patterns: Patterns drafted for praise, crash, and pricing reviews.
Bug capture flow: Crash replies ask device model and route to support email.
Update note plan: Next update notes will name the Android 14 crash fix.
Weekly review habit: Reviews checked every Monday and Thursday.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
