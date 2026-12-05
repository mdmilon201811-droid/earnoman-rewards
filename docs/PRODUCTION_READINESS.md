# Production Readiness Plan — EarnWorld Rewards

Status: DEMO ONLY — not production-ready. Current points and task completion are stored in browser localStorage and have no cash value. The fixed referral code and demo tasks are not a real rewards ledger.

## Production scope
- Server-side accounts, verified email, secure authentication, MFA/passkeys, recovery, and session revocation.
- Server-authoritative points ledger with immutable entries, unique transaction IDs, idempotency, balance reconciliation, and fraud monitoring.
- Task eligibility and completion validated on the server; prevent replay, duplicate claims, device manipulation, referral self-dealing, and bot abuse.
- Referral attribution with clear terms, anti-fraud checks, and transparent qualification rules.
- Admin console with least-privilege roles and audited adjustments; no direct balance editing without a reason and approval.

## Rewards, cash and compliance
- Do not advertise points as money or promise cash conversion until a funded, legally reviewed rewards program exists.
- Keep withdrawals, gift cards, cash-out and payouts disabled until business/legal review, provider approval, identity/tax requirements, geographic eligibility, sanctions/AML screening where applicable, fraud controls, and sufficient reserve funding are complete.
- AI/support staff cannot create, reverse, or pay rewards without a recorded approval and ledger event.
- Publish earning rules, expiry, limits, eligibility, prohibited behavior, dispute process, privacy notice, and support contact.

## Customer service
- AI can explain published task rules and read a user's authenticated ledger/status.
- Escalate missing points, suspected fraud, account takeover, identity/payment issues, appeals, and privacy/legal requests to a human.
- Every adjustment or appeal must be traceable to a ticket and immutable ledger event.

## Release gates
- Remove localStorage as source of truth; implement backend and transactional database.
- Automated tests for task replay, concurrency, referrals, ledger integrity, authorization, and reconciliation.
- Security/privacy review, monitoring, backup/restore drill, rate limits, abuse detection, support workflow, and legal review.
- Staged rollout with points clearly labelled as non-cash until any future redemption program is approved.
