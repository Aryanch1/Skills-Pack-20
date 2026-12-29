---
name: Referral Request Packet Planner
description: "Builds a referral request packet that makes it easy for a contact to refer you: role link, three proof bullets, and a forwardable intro. Trigger with /referral-request-packet-planner, or in plain words such as use Referral Request Packet Planner for this. Help trigger: /referral-request-packet-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Referral Request Packet Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt January Hiring Surge

Builds a referral request packet that makes it easy for a contact to refer you: role link, three proof bullets, and a forwardable intro.

## How to trigger this skill

**Command style**

- `/referral-request-packet-planner`
- `/referral-request-packet-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Referral Request Packet Planner for this"
- "Builds a referral request packet that makes it easy for a contact to refer you: role link, three proof bullets, and a forwardable intro."
- "Run /referral-request-packet-planner on my details"

**Help style** - hear what this skill does without running it:

- `/referral-request-packet-planner help`
- "What does /referral-request-packet-planner do?"
- "What does this skill do?"
- "Explain the Referral Request Packet Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. target role and link
2. contact relationship
3. your three proof points

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write a short ask naming the exact role.
2. Add three proof bullets matched to the role.
3. Draft a forwardable intro the contact can paste unchanged.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
REFERRAL REQUEST PACKET PLANNER RESULT
The ask: <...>
Proof bullets: <...>
Forwardable intro: <...>
Thank you follow up: <...>
```

## Honesty rules

- Never ask a contact to vouch for work they have not seen.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Contact: former teammate. Role: backend engineer. Proof: API service, AWS cert, shipped app with users.

Output:

```
REFERRAL REQUEST PACKET PLANNER RESULT
The ask: Ask names the backend role and why this team fits.
Proof bullets: Bullets: API service, AWS certification, shipped app.
Forwardable intro: Intro paragraph ready to forward without editing.
Thank you follow up: Thank you note planned within one day of referral.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
