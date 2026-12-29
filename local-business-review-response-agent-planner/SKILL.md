---
name: Local Business Review Response Agent Planner
description: "Plans review responses for a local business agent: tone rules per star rating, facts to reference, and when the owner must reply personally. Trigger with /local-business-review-response-agent-planner, or in plain words such as use Local Business Review Response Agent Planner for this. Help trigger: /local-business-review-response-agent-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Local Business Review Response Agent Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Plans review responses for a local business agent: tone rules per star rating, facts to reference, and when the owner must reply personally.

## How to trigger this skill

**Command style**

- `/local-business-review-response-agent-planner`
- `/local-business-review-response-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Local Business Review Response Agent Planner for this"
- "Plans review responses for a local business agent: tone rules per star rating, facts to reference, and when the owner must reply personally."
- "Run /local-business-review-response-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/local-business-review-response-agent-planner help`
- "What does /local-business-review-response-agent-planner do?"
- "What does this skill do?"
- "Explain the Local Business Review Response Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recent reviews with ratings
2. business voice notes
3. known issue facts

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group reviews by rating and theme.
2. Draft response patterns that reference one real detail each.
3. Flag reviews needing owner reply: safety, billing, discrimination claims.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LOCAL BUSINESS REVIEW RESPONSE AGENT PLANNER RESULT
Response patterns by rating: <...>
Personal detail rule: <...>
Owner only flags: <...>
Weekly review digest: <...>
```

## Honesty rules

- Never invent a fix, refund, or visit that did not happen, and never argue with a reviewer in public.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Cafe reviews: three five star praising oat latte, two three star slow at lunch, one one star cold soup.

Output:

```
LOCAL BUSINESS REVIEW RESPONSE AGENT PLANNER RESULT
Response patterns by rating: Five star pattern thanks and names the drink; three star pattern owns lunch wait.
Personal detail rule: Each reply references one detail from that review.
Owner only flags: Cold soup one star flagged for owner reply with kitchen check.
Weekly review digest: Digest: lunch speed is the repeating theme this week.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
