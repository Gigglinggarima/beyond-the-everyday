# 08. Data and API considerations

This is a conceptual outline for future design, not an implemented schema or API specification.

## Candidate domain entities

- **Account:** shared login/contact identity and account status.
- **RequesterProfile:** preferences and information relevant to requesting assistance.
- **ContributorProfile:** public introduction, skills, experience, service formats, service area, availability and indicative rates.
- **Activity:** category, description, eligibility/scope, format and pricing guidance.
- **BookingRequest:** requester, activity, schedule, format, locality/radius, notes and request state.
- **Match/Invitation:** candidate contributor, match rationale and response state.
- **Booking:** accepted parties, agreed details, lifecycle state and audit history.
- **Payment/Refund/Payout:** provider references, amounts, currency, status and reconciliation data.
- **Review:** feedback tied to an eligible completed activity.
- **RewardLedgerEntry:** auditable points event, eligibility and reversal state.
- **SupportCase/Incident:** issue category, severity, status, ownership and escalation history.

## Design considerations

- Keep requester and contributor profiles logically separate while linking them to one account.
- Treat booking requests, accepted matches and confirmed bookings as distinct states.
- Use explicit consent and access controls for personal/contact/location data.
- Avoid storing payment credentials; use an appropriate payment provider and tokenisation.
- Make financial and reward records auditable and reversible where policy requires.
- Define retention, deletion, export and incident-response policies before launch.

No live API endpoints or database schema are included in the current prototype.
