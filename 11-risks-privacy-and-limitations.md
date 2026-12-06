# 11. Risks, privacy and limitations

## Current prototype limitations

- Front-end demonstration only; no production backend or database.
- Fixed demo OTP `123456`; no SMS, real authentication, account recovery or secure sessions.
- `localStorage` is used for demo role-profile persistence and is not suitable as production security or persistence.
- Contributors, bookings, payments, refunds, rewards and support records are sample/demo states.
- Matching and live location services are not connected.
- The “Identity verified · Demo” label is not actual identity verification.
- Rewards points are illustrative and do not represent cash or contributor earnings.
- The urgent safety message directs users to local emergency services; no in-app response team exists.

## Key product risks and proposed mitigations

| Risk | Why it matters | Proposed response |
|---|---|---|
| Two-sided marketplace cold start | Demand and supply must be available together | Launch in one locality and recruit supply for a narrow set of needs |
| Broad service scope | Categories have different qualification and safeguarding needs | Define category-specific eligibility, prohibited activities and checks |
| Personal safety | In-person interactions introduce safeguarding risks | Design verification, consent, reporting, check-ins and incident response |
| Quality and suitability | Identity alone does not prove skill or task fit | Use task-specific checks, clear profiles and transparent match rationale |
| Location privacy | Exact location/contact data can expose members | Use locality/radius for discovery and reveal precise details only when appropriate |
| Payments and refunds | Transactions create fraud, dispute and settlement obligations | Select an authorised provider and define payout/refund/reconciliation policies |
| Rewards abuse/economics | Points can be gamed or create liability | Define eligibility, redemption, expiry, fraud and accounting controls before launch |
| Legal/worker classification | Marketplace responsibilities vary by activity and operating model | Obtain legal review of terms, consumer obligations, insurance and regulated activities |

## Public repository checklist

Before making the repository public, check that it contains no passwords, API keys, private contact details, real customer data or confidential internal material. Keep demo data clearly labelled. Review policy links and claims before presenting the prototype as a live service.
