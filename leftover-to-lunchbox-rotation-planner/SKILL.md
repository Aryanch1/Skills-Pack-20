---
name: Leftover To Lunchbox Rotation Planner
description: "Turns dinner leftovers into a lunchbox rotation that respects food safety windows, variety, and what each person will actually eat. Trigger with /leftover-to-lunchbox-rotation-planner, or in plain words such as use Leftover To Lunchbox Rotation Planner for this. Help trigger: /leftover-to-lunchbox-rotation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Leftover To Lunchbox Rotation Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Turns dinner leftovers into a lunchbox rotation that respects food safety windows, variety, and what each person will actually eat.

## How to trigger this skill

**Command style**

- `/leftover-to-lunchbox-rotation-planner`
- `/leftover-to-lunchbox-rotation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Leftover To Lunchbox Rotation Planner for this"
- "Turns dinner leftovers into a lunchbox rotation that respects food safety windows, variety, and what each person will actually eat."
- "Run /leftover-to-lunchbox-rotation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/leftover-to-lunchbox-rotation-planner help`
- "What does /leftover-to-lunchbox-rotation-planner do?"
- "What does this skill do?"
- "Explain the Leftover To Lunchbox Rotation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. dinners cooked this week
2. who eats what
3. fridge storage dates

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Match leftovers to lunch days inside safe storage windows.
2. Rotate proteins so nobody repeats three days running.
3. List small add ons to buy: fruit, bread, yogurt.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LEFTOVER TO LUNCHBOX ROTATION PLANNER RESULT
Lunch rotation: <...>
Safety windows: <...>
Variety check: <...>
Shopping add ons: <...>
```

## Honesty rules

- Never schedule leftovers past safe storage time, and label freeze or toss decisions plainly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Mon roast chicken, Tue pasta, Wed curry. Two kids, one adult. Chicken cooked Monday evening.

Output:

```
LEFTOVER TO LUNCHBOX ROTATION PLANNER RESULT
Lunch rotation: Chicken lunch Tuesday, pasta Wednesday, curry Thursday.
Safety windows: Chicken used within one day; curry frozen if held past Thursday.
Variety check: Proteins rotate chicken, pasta, curry with no repeats.
Shopping add ons: Buy fruit, bread rolls, and yogurt cups.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
