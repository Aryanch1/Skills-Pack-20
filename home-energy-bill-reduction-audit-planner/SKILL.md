---
name: Home Energy Bill Reduction Audit Planner
description: "Audits a home energy bill for reduction chances: usage patterns, standby loads, thermostat schedule, and rate plan fit, with savings shown as estimates. Trigger with /home-energy-bill-reduction-audit-planner, or in plain words such as use Home Energy Bill Reduction Audit Planner for this. Help trigger: /home-energy-bill-reduction-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Home Energy Bill Reduction Audit Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Audits a home energy bill for reduction chances: usage patterns, standby loads, thermostat schedule, and rate plan fit, with savings shown as estimates.

## How to trigger this skill

**Command style**

- `/home-energy-bill-reduction-audit-planner`
- `/home-energy-bill-reduction-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Energy Bill Reduction Audit Planner for this"
- "Audits a home energy bill for reduction chances: usage patterns, standby loads, thermostat schedule, and rate plan fit, with savings shown as estimates."
- "Run /home-energy-bill-reduction-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-energy-bill-reduction-audit-planner help`
- "What does /home-energy-bill-reduction-audit-planner do?"
- "What does this skill do?"
- "Explain the Home Energy Bill Reduction Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recent bills with usage
2. home size and heating type
3. major appliances

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compare usage across months and spot spikes.
2. List standby and always on loads worth switching.
3. Check thermostat schedule and rate plan against usage hours.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME ENERGY BILL REDUCTION AUDIT PLANNER RESULT
Usage pattern: <...>
Standby loads: <...>
Thermostat plan: <...>
Estimated savings: <...>
```

## Honesty rules

- Never promise exact savings; label every number an estimate with its basis.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Bills: Dec 900 kWh, Nov 650, Oct 500. Electric heat, old second fridge in garage, thermostat 72 all day.

Output:

```
HOME ENERGY BILL REDUCTION AUDIT PLANNER RESULT
Usage pattern: Winter heating drives the December spike.
Standby loads: Garage fridge flagged as always on load to test unplugging.
Thermostat plan: Thermostat setback at night and work hours proposed.
Estimated savings: Estimated saving 8 to 12 percent, basis shown, not promised.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
