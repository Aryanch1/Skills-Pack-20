---
name: Indie App Retention Cohort Review Planner
description: "Reviews retention by signup cohort to find which users stay, what they did first, and which onboarding change to test next. Trigger with /indie-app-retention-cohort-review-planner, or in plain words such as use Indie App Retention Cohort Review Planner for this. Help trigger: /indie-app-retention-cohort-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Indie App Retention Cohort Review Planner

Author: Aryanmouli Cherupalli

Theme: Indie App Launch and Growth 2027

Reviews retention by signup cohort to find which users stay, what they did first, and which onboarding change to test next.

## How to trigger this skill

**Command style**

- `/indie-app-retention-cohort-review-planner`
- `/indie-app-retention-cohort-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Indie App Retention Cohort Review Planner for this"
- "Reviews retention by signup cohort to find which users stay, what they did first, and which onboarding change to test next."
- "Run /indie-app-retention-cohort-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/indie-app-retention-cohort-review-planner help`
- "What does /indie-app-retention-cohort-review-planner do?"
- "What does this skill do?"
- "Explain the Indie App Retention Cohort Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. cohort sizes and retention
2. first actions of retained users
3. recent changes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compare week one and week four retention per cohort.
2. Contrast first actions of retained versus churned users.
3. Pick one onboarding test from the contrast.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INDIE APP RETENTION COHORT REVIEW PLANNER RESULT
Cohort table: <...>
Retained user pattern: <...>
Churn pattern: <...>
Next test: <...>
```

## Honesty rules

- Never average cohorts together to hide a worsening trend.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Jan cohort 200 users, week four retention 18 percent. Feb cohort 260, retention 12 percent after onboarding change.

Output:

```
INDIE APP RETENTION COHORT REVIEW PLANNER RESULT
Cohort table: February cohort retains worse than January at week four.
Retained user pattern: Retained users created a first item on day one.
Churn pattern: Churned users mostly never finished profile setup.
Next test: Test guest first task flow on next cohort.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
