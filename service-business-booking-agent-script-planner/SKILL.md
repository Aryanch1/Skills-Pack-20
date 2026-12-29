---
name: Service Business Booking Agent Script Planner
description: "Writes the booking conversation script for a service business agent: service choice, time windows, deposit rules, and confirmation wording. Trigger with /service-business-booking-agent-script-planner, or in plain words such as use Service Business Booking Agent Script Planner for this. Help trigger: /service-business-booking-agent-script-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Service Business Booking Agent Script Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Writes the booking conversation script for a service business agent: service choice, time windows, deposit rules, and confirmation wording.

## How to trigger this skill

**Command style**

- `/service-business-booking-agent-script-planner`
- `/service-business-booking-agent-script-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Service Business Booking Agent Script Planner for this"
- "Writes the booking conversation script for a service business agent: service choice, time windows, deposit rules, and confirmation wording."
- "Run /service-business-booking-agent-script-planner on my details"

**Help style** - hear what this skill does without running it:

- `/service-business-booking-agent-script-planner help`
- "What does /service-business-booking-agent-script-planner do?"
- "What does this skill do?"
- "Explain the Service Business Booking Agent Script Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. services and durations
2. working hours and buffers
3. deposit and cancellation policy

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map the booking flow step by step with one question per step.
2. Write confirmation and reminder wording with policy included.
3. Add reschedule and cancellation branches with exact replies.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SERVICE BUSINESS BOOKING AGENT SCRIPT PLANNER RESULT
Booking flow: <...>
Confirmation wording: <...>
Reschedule branch: <...>
Cancellation branch: <...>
```

## Honesty rules

- Never confirm a booking outside real availability or hide deposit and cancellation terms.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Dog grooming: bath 60 minutes, full groom 120 minutes, open 9 to 5, 20 dollar deposit, free cancel 24 hours ahead.

Output:

```
SERVICE BUSINESS BOOKING AGENT SCRIPT PLANNER RESULT
Booking flow: Flow: service, dog size, day, time window, deposit, confirm.
Confirmation wording: Confirmation repeats service, time, deposit paid, and cancel rule.
Reschedule branch: Reschedule offered once free with 24 hours notice.
Cancellation branch: Late cancel reply states deposit kept and offers rebooking.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
