---
name: App Onboarding Drop Off Fix Planner
description: "Finds where new users drop off in onboarding and plans fixes: fewer steps, value before signup, and progress cues that reduce abandonment. Trigger with /app-onboarding-drop-off-fix-planner, or in plain words such as use App Onboarding Drop Off Fix Planner for this. Help trigger: /app-onboarding-drop-off-fix-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# App Onboarding Drop Off Fix Planner

Author: Aryanmouli Cherupalli

Theme: Indie App Launch and Growth 2027

Finds where new users drop off in onboarding and plans fixes: fewer steps, value before signup, and progress cues that reduce abandonment.

## How to trigger this skill

**Command style**

- `/app-onboarding-drop-off-fix-planner`
- `/app-onboarding-drop-off-fix-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use App Onboarding Drop Off Fix Planner for this"
- "Finds where new users drop off in onboarding and plans fixes: fewer steps, value before signup, and progress cues that reduce abandonment."
- "Run /app-onboarding-drop-off-fix-planner on my details"

**Help style** - hear what this skill does without running it:

- `/app-onboarding-drop-off-fix-planner help`
- "What does /app-onboarding-drop-off-fix-planner do?"
- "What does this skill do?"
- "Explain the App Onboarding Drop Off Fix Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. onboarding steps
2. drop off numbers per step
3. signup timing

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank steps by drop off size.
2. Move value moment before signup where possible.
3. Cut or defer every step not needed for first success.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
APP ONBOARDING DROP OFF FIX PLANNER RESULT
Drop off ranking: <...>
Value first redesign: <...>
Steps cut: <...>
Measure plan: <...>
```

## Honesty rules

- Never hide pricing or permissions inside onboarding to lift completion numbers.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Steps: welcome, signup, profile, tutorial, first task. Drop off: signup 45 percent, tutorial 30 percent.

Output:

```
APP ONBOARDING DROP OFF FIX PLANNER RESULT
Drop off ranking: Signup is the biggest leak, tutorial second.
Value first redesign: Let users do first task as guest, signup after value shown.
Steps cut: Profile step deferred until after first task.
Measure plan: Measure completion weekly against current baseline.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
