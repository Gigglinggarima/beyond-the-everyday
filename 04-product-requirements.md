# 04. Product requirements

This summary describes the scope represented in the prototype and the corresponding live-product requirements. It is not a claim that production services exist.

| Area | Prototype demonstration | Live-product requirement |
|---|---|---|
| Account access | Indian mobile number and demo OTP `123456` | Real authentication, OTP provider, recovery, rate limiting and secure sessions |
| Role selection | Requester/contributor choice | Persisted role permissions and clear role switching |
| Discovery | Nine sample activity cards, search and category filters | Governed catalogue, real inventory, availability and location-aware results |
| Booking request | Date, time, format, radius, locality and optional notes | Persisted request, matching, contributor response, confirmation and notifications |
| Activities | Seeded upcoming/past examples and favourites | Accurate booking history, status, communication, rescheduling and completion |
| Requester profile | Preferences and support needs | Secure storage and consent-aware matching/sharing |
| Contributor profile | Intro, skills, experience, format, radius, availability and indicative rate | Moderation, checks, availability management, visibility and payout setup |
| Rewards | Illustrative points and milestones | Auditable ledger, eligibility, redemption, expiry and fraud controls |
| Payments | Sample transactions and refund state | Payment provider, refunds, receipts, reconciliation, disputes and payouts |
| Trust/profile | Demo verification label and policy links | Real verification scope, privacy controls, block/report and approved policies |
| Support | Support categories and sample ticket | Case management, response commitments, escalation and urgent-safety operations |

## Functional requirement themes

1. Users can enter a demo account flow and choose a role.
2. Users can browse, search and filter the activity catalogue.
3. Requesters can express activity and scheduling preferences.
4. Contributors can create a separate profile describing their offer and availability.
5. Users can view activity states and sample history.
6. Users can access account, payment, rewards and support areas.
7. The experience should communicate the distinction between a request and a confirmed booking.

## Non-functional requirement themes for a live service

- **Reliability:** durable, recoverable and idempotent booking/payment state changes.
- **Security and privacy:** secure authentication, least privilege, encryption, auditability, data minimisation and retention/deletion controls.
- **Trust:** transparent match rationale, task-specific suitability, price basis and cancellation terms.
- **Usability/accessibility:** responsive layouts, keyboard support, readable text, clear labels and accessible validation.
- **Safety and operations:** prohibited-activity rules, incident escalation, no-show handling, dispute management and emergency guidance.

Detailed production acceptance criteria should be written and tested before implementation of each live service.
