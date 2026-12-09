# Production Readiness — EarnWorld Rewards

Status: HOSTED DEMO MODULE — not a cash-rewards or production payout service.

EarnWorld Rewards is served by Central AI Command Center at:
- App: https://central-ai-command-center.onrender.com/apps/rewards/
- Shared account: https://central-ai-command-center.onrender.com/account/

## Implemented in the hosted beta
- Uses the Central AI shared account and PostgreSQL-backed application.
- Demo task ledger and per-account task claims.
- Reward points are test/demo points only; they have no cash value and cannot be transferred or withdrawn.
- No cash reward, gift-card, payout or payment processor is enabled.

## Still required before a public rewards programme
- Publish precise eligibility, task evidence, points expiry, limits, prohibited conduct, appeals and privacy/support terms.
- Complete anti-bot, replay, duplicate-claim, referral-abuse and concurrency testing.
- Complete independent security, privacy, tax and jurisdiction-specific legal review.
- Select and obtain approval for any future funded rewards/payment provider; implement signed webhooks, idempotency, reconciliation and an auditable ledger.
- Establish sufficient funding/reserves and human support for disputes and fraud cases.
- Test monitoring, backup/restore and account recovery.

## Safety and release gates
- Never describe demo points as money or promise cash conversion.
- Keep withdrawals, gift cards and payouts disabled until legal, provider, identity/tax and fraud-control requirements are satisfied.
- AI/support tools must not create or reverse financial rewards without a recorded human approval and immutable ledger event.
- Launch only as a clearly labelled staged beta after the applicable release gates are signed off.
