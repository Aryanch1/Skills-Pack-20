---
name: Small Business Agent Escalation Handoff Planner
description: "Designs escalation handoffs from a business agent to a human: trigger conditions, context packet, and response time promises. Trigger with /small-business-agent-escalation-handoff-planner, or in plain words such as use Small Business Agent Escalation Handoff Planner for this. Help trigger: /small-business-agent-escalation-handoff-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Small Business Agent Escalation Handoff Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Designs escalation handoffs from a business agent to a human: trigger conditions, context packet, and response time promises.

## How to trigger this skill

**Command style**

- `/small-business-agent-escalation-handoff-planner`
- `/small-business-agent-escalation-handoff-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Small Business Agent Escalation Handoff Planner for this"
- "Designs escalation handoffs from a business agent to a human: trigger conditions, context packet, and response time promises."
- "Run /small-business-agent-escalation-handoff-planner on my details"

**Help style** - hear what this skill does without running it:

- `/small-business-agent-escalation-handoff-planner help`
- "What does /small-business-agent-escalation-handoff-planner do?"
- "What does this skill do?"
- "Explain the Small Business Agent Escalation Handoff Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent duties
2. escalation triggers
3. owner response windows

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define triggers: anger, money disputes, safety, repeated failure.
2. Specify the context packet: summary, history, what was promised.
3. Set honest response time wording per trigger type.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMALL BUSINESS AGENT ESCALATION HANDOFF PLANNER RESULT
Escalation triggers: <...>
Context packet: <...>
Response promises: <...>
Handoff log: <...>
```

## Honesty rules

- Never let the agent keep negotiating after an escalation trigger fires.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Shop agent handles orders and questions. Owner replies 9 to 6 weekdays. Triggers: refund disputes, angry tone, safety.

Output:

```
SMALL BUSINESS AGENT ESCALATION HANDOFF PLANNER RESULT
Escalation triggers: Refund disputes, anger, and safety escalate immediately.
Context packet: Packet: customer, order, summary, promises made, suggested reply.
Response promises: Promise: owner reply within 2 working hours, 9 to 6 weekdays.
Handoff log: Log records trigger, time, and owner outcome.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
