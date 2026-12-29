---
name: Household Document Expiry Radar Planner
description: "Tracks household document expiries: passports, licenses, insurance, warranties, with renewal lead times and a monthly check rhythm. Trigger with /household-document-expiry-radar-planner, or in plain words such as use Household Document Expiry Radar Planner for this. Help trigger: /household-document-expiry-radar-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Household Document Expiry Radar Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Admin with AI

Tracks household document expiries: passports, licenses, insurance, warranties, with renewal lead times and a monthly check rhythm.

## How to trigger this skill

**Command style**

- `/household-document-expiry-radar-planner`
- `/household-document-expiry-radar-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Household Document Expiry Radar Planner for this"
- "Tracks household document expiries: passports, licenses, insurance, warranties, with renewal lead times and a monthly check rhythm."
- "Run /household-document-expiry-radar-planner on my details"

**Help style** - hear what this skill does without running it:

- `/household-document-expiry-radar-planner help`
- "What does /household-document-expiry-radar-planner do?"
- "What does this skill do?"
- "Explain the Household Document Expiry Radar Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. document list with expiry dates
2. renewal lead times
3. who owns each document

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort documents by expiry with lead time subtracted.
2. Set alert dates at lead time plus two weeks.
3. Assign an owner and renewal link note per document.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOUSEHOLD DOCUMENT EXPIRY RADAR PLANNER RESULT
Expiry radar list: <...>
Alert dates: <...>
Owners: <...>
Monthly check: <...>
```

## Honesty rules

- Never store document numbers or scans in plain notes; dates and owners only.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Passport expires Aug 2027, license Mar 2026, car insurance Jun 2026, fridge warranty Nov 2026.

Output:

```
HOUSEHOLD DOCUMENT EXPIRY RADAR PLANNER RESULT
Expiry radar list: License is nearest, then insurance, warranty, passport.
Alert dates: Alerts set two weeks before each lead time start.
Owners: Owners named per document.
Monthly check: Monthly check on the first Sunday.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
