---
name: Rejection Pattern Review Planner
description: "Reviews a run of rejections for patterns by role type, stage, and requirement gaps, then turns the pattern into one targeted improvement. Trigger with /rejection-pattern-review-planner, or in plain words such as use Rejection Pattern Review Planner for this. Help trigger: /rejection-pattern-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Rejection Pattern Review Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt January Hiring Surge

Reviews a run of rejections for patterns by role type, stage, and requirement gaps, then turns the pattern into one targeted improvement.

## How to trigger this skill

**Command style**

- `/rejection-pattern-review-planner`
- `/rejection-pattern-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Rejection Pattern Review Planner for this"
- "Reviews a run of rejections for patterns by role type, stage, and requirement gaps, then turns the pattern into one targeted improvement."
- "Run /rejection-pattern-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/rejection-pattern-review-planner help`
- "What does /rejection-pattern-review-planner do?"
- "What does this skill do?"
- "Explain the Rejection Pattern Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. rejection list with stages
2. role types applied to
3. feedback received

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group rejections by stage and role type.
2. Separate fixable gaps from market noise.
3. Choose one improvement with a two week practice plan.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
REJECTION PATTERN REVIEW PLANNER RESULT
Pattern groups: <...>
Fixable gaps: <...>
Market noise: <...>
Improvement plan: <...>
```

## Honesty rules

- Never treat a form rejection as feedback about your worth or invent reasons not given.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Eight rejections: five no reply on senior roles, two screen fails on system design, one final round loss.

Output:

```
REJECTION PATTERN REVIEW PLANNER RESULT
Pattern groups: Pattern: senior role applications stall; system design screens fail.
Fixable gaps: Fixable: system design practice and role level targeting.
Market noise: Final round loss with no feedback counted as noise.
Improvement plan: Two week plan: three design drills weekly, mid level roles only.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
