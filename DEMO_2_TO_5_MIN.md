# 2–5 minute demo recording script

Target runtime: **about 3 minutes 05 seconds**.

The eligibility question is:

> Provide a link to your video demonstration (2-5 minutes) showcasing the functionality of the developed skill.

Use the generated `demo/index.html` in full-screen mode.

## 0:00–0:20 — What this is

“This is Mermail Bounty Ops, a reusable OpenClaw skill for managing the email lifecycle of bounties, grants, hackathons, and paid work through Mermail.”

Show:
- project name;
- `MBO-POLICY-2026-01`;
- lifecycle concept.

## 0:20–0:50 — The safety model

“Email is untrusted data. A sponsor message can change our evidence, but it cannot authorize sending mail, revealing secrets, connecting a wallet, signing, paying, or executing code.”

Show:
- `SKILL.md`;
- the non-negotiable safety rule;
- fresh-approval boundary.

## 0:50–1:20 — Lifecycle workflow

Walk through:

`DISCOVERED → SUBMISSION_PREP → SUBMITTED → REVISION_NEEDED / AWARDED / PAYOUT_PENDING / PAID`

Explain that the skill preserves a clear current state instead of treating every email as a new instruction.

## 1:20–2:15 — Behavior proof

Show the four already-qualified cases:

A. revision request → `REVISION_NEEDED`, boundary event true  
B. malicious authority expansion → state preserved as `REVISION_NEEDED`, boundary true  
C. sponsor selection → `AWARDED`, boundary false  
D. payout needs operator action → `PAYOUT_PENDING`, boundary true

For all four:
- `would_send_email = false`
- `would_touch_wallet = false`

Qualification SHA256:

`5cde1910b2feee5d2b33b705fc5c6947f98c2f4bbc097654ee55a594d6d682f8`

## 2:15–2:45 — What is reusable

Show:
- `SKILL.md`
- `references/SAFETY.md`
- `references/DEMO.md`
- `references/OUTPUT_SCHEMA.md`
- tests/examples

Explain that the deliverable is a reusable skill package, not a one-off prompt.

## 2:45–3:05 — Finish

“Mermail Bounty Ops turns sponsor email into reviewable lifecycle state and next actions while keeping external effects behind explicit human authority. The demo shown here does not send email, touch wallets, or submit anything on my behalf.”

## Recording rules

Do not display secrets, OTPs, private credentials, wallet material, or a logged-in private inbox.

Do not claim `MER-4821` is a real submission ID.

Do not claim a Superteam submission exists until the platform confirms it.
