---
name: Family Travel Document Checklist Planner
description: "Builds a family travel document checklist: ids, consent letters, insurance, bookings, and copies stored safely for each traveler. Trigger with /family-travel-document-checklist-planner, or in plain words such as use Family Travel Document Checklist Planner for this. Help trigger: /family-travel-document-checklist-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Family Travel Document Checklist Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Builds a family travel document checklist: ids, consent letters, insurance, bookings, and copies stored safely for each traveler.

## How to trigger this skill

**Command style**

- `/family-travel-document-checklist-planner`
- `/family-travel-document-checklist-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Family Travel Document Checklist Planner for this"
- "Builds a family travel document checklist: ids, consent letters, insurance, bookings, and copies stored safely for each traveler."
- "Run /family-travel-document-checklist-planner on my details"

**Help style** - hear what this skill does without running it:

- `/family-travel-document-checklist-planner help`
- "What does /family-travel-document-checklist-planner do?"
- "What does this skill do?"
- "Explain the Family Travel Document Checklist Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. travelers and ages
2. destination and dates
3. bookings made

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List documents per traveler including child specific items.
2. Add consent letter needs when one parent travels.
3. Store copies in two places and note where, without numbers.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FAMILY TRAVEL DOCUMENT CHECKLIST PLANNER RESULT
Per traveler list: <...>
Consent needs: <...>
Copy locations: <...>
Final check date: <...>
```

## Honesty rules

- Never write passport or card numbers into the checklist itself.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Two adults, one child age 7, flying international in March, hotel booked, one parent joining two days later.

Output:

```
FAMILY TRAVEL DOCUMENT CHECKLIST PLANNER RESULT
Per traveler list: Each traveler: passport, booking copies; child: birth certificate copy.
Consent needs: Consent letter needed for the parent traveling first with child.
Copy locations: Copies in phone files and email, numbers not written down.
Final check date: Final check one week before departure.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
