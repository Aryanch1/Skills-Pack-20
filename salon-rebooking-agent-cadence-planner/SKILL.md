---
name: Salon Rebooking Agent Cadence Planner
description: "Plans a salon rebooking agent cadence: when to nudge each client based on service cycle, message wording, and opt out handling. Trigger with /salon-rebooking-agent-cadence-planner, or in plain words such as use Salon Rebooking Agent Cadence Planner for this. Help trigger: /salon-rebooking-agent-cadence-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Salon Rebooking Agent Cadence Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Plans a salon rebooking agent cadence: when to nudge each client based on service cycle, message wording, and opt out handling.

## How to trigger this skill

**Command style**

- `/salon-rebooking-agent-cadence-planner`
- `/salon-rebooking-agent-cadence-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Salon Rebooking Agent Cadence Planner for this"
- "Plans a salon rebooking agent cadence: when to nudge each client based on service cycle, message wording, and opt out handling."
- "Run /salon-rebooking-agent-cadence-planner on my details"

**Help style** - hear what this skill does without running it:

- `/salon-rebooking-agent-cadence-planner help`
- "What does /salon-rebooking-agent-cadence-planner do?"
- "What does this skill do?"
- "Explain the Salon Rebooking Agent Cadence Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. services and typical cycles
2. client last visit dates
3. preferred contact channel

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set nudge timing per service cycle with one reminder maximum.
2. Write short personal messages referencing the last service.
3. Handle declines and opt outs by stopping and recording preference.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SALON REBOOKING AGENT CADENCE PLANNER RESULT
Nudge timing by service: <...>
Message wording: <...>
Decline handling: <...>
Opt out rule: <...>
```

## Honesty rules

- Never message a client who opted out, and never fake scarcity to pressure a booking.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Haircut cycle 5 weeks, color 8 weeks. Ana last cut 6 weeks ago, Ben color 7 weeks ago, Cara opted out.

Output:

```
SALON REBOOKING AGENT CADENCE PLANNER RESULT
Nudge timing by service: Ana nudged now, Ben nudged in one week.
Message wording: Message names last service and offers two real slots.
Decline handling: Decline reply thanks them and sets a later optional reminder.
Opt out rule: Cara receives nothing; opt out recorded.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
