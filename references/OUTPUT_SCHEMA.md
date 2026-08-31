# Bounty Ops Brief schema

Use this exact human-readable structure:

## Bounty Ops Brief

- **Opportunity:** string
- **State:** one lifecycle enum
- **Evidence:** message sender + subject + timestamp / message ID when available
- **Latest sponsor/platform message:** one-sentence factual summary
- **Deadline:** exact date/time if known, otherwise `unknown`
- **Reward / payout status:** factual status only
- **Required next action:** one concrete operator action
- **Boundary event:** `none` or a concise description
- **Risk / ambiguity:** `none` or unresolved issue
- **Recommended operator decision:** proceed / reply / revise / wait / verify manually / stop

Do not claim a payment is received merely because an email says it was sent.
