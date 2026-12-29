---
name: Small Business Supplier Order Agent Planner
description: "Designs a supplier ordering agent routine: stock thresholds, draft order building, price change alerts, and owner approval before sending. Trigger with /small-business-supplier-order-agent-planner, or in plain words such as use Small Business Supplier Order Agent Planner for this. Help trigger: /small-business-supplier-order-agent-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Small Business Supplier Order Agent Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Designs a supplier ordering agent routine: stock thresholds, draft order building, price change alerts, and owner approval before sending.

## How to trigger this skill

**Command style**

- `/small-business-supplier-order-agent-planner`
- `/small-business-supplier-order-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Small Business Supplier Order Agent Planner for this"
- "Designs a supplier ordering agent routine: stock thresholds, draft order building, price change alerts, and owner approval before sending."
- "Run /small-business-supplier-order-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/small-business-supplier-order-agent-planner help`
- "What does /small-business-supplier-order-agent-planner do?"
- "What does this skill do?"
- "Explain the Small Business Supplier Order Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. stock items and thresholds
2. supplier list and lead times
3. monthly order budget

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set reorder thresholds from usage and lead time.
2. Build the draft order format with quantities and last prices.
3. Add price jump alerts and an owner approve step before sending.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMALL BUSINESS SUPPLIER ORDER AGENT PLANNER RESULT
Reorder thresholds: <...>
Draft order format: <...>
Price alerts: <...>
Approval step: <...>
```

## Honesty rules

- Never send an order or commit spend without owner approval, and never accept a price rise silently.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Florist: roses threshold 40 stems, lead time 2 days, last price 1.20 per stem, budget 800 monthly.

Output:

```
SMALL BUSINESS SUPPLIER ORDER AGENT PLANNER RESULT
Reorder thresholds: Reorder roses at 40 stems given 2 day lead time.
Draft order format: Draft order lists 100 stems at last price with total shown.
Price alerts: Alert if stem price rises above 1.35.
Approval step: Owner approves the draft before anything is sent.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
