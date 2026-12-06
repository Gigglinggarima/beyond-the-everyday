# Beyond the Everyday

**Make time mean more. A little help. A lot of possibility.**

Beyond the Everyday is a proposed two-sided community marketplace where people can request practical help or contribute their time, skills and experience. It brings everyday assistance, learning, career support and social connection into one experience.

> **Prototype status:** This repository contains an interactive front-end demonstration, not a live marketplace. Login, booking, matching, identity, payment, rewards and support states are simulated or use sample data.

## Explore the prototype

- **Live prototype:** `https://giggglinggarima.github.io/beyond-the-everyday/` (available after GitHub Pages is enabled for this repository)
- **Run locally:** Download or clone this repository and open `index.html` in a modern browser. No build step is required.

## The product idea

One account supports two independent ways to participate:
- **Requester:** discover an activity and request help.
- **Contributor:** share time, skills or experience.
- **Dual-role member:** create both profiles and switch roles without merging their role-specific information.

## What the prototype demonstrates

- Mobile-number entry and demo OTP flow (`123456`; no SMS is sent)
- Requester/contributor role selection
- Discovery catalogue with search and category filters
- Booking-request form with date, time, format, radius, locality and notes
- Activities, sample bookings and repeat-booking interaction
- Separate requester and contributor profile flows
- Illustrative rewards, sample payment history and support screens
- Shared account/profile area and demo identity-verification label

## Prototype screenshots

These captures show screens rendered from the included `index.html` prototype.

| Screen | Preview |
|---|---|
| Welcome and demo login | ![Welcome and demo login](assets/screenshots/01-welcome-and-demo-login.png) |
| Demo OTP step | ![Demo OTP step](assets/screenshots/02-demo-otp-step.png) |
| Role selection | ![Role selection](assets/screenshots/03-role-selection.png) |
| Discover activity catalogue | ![Discover activity catalogue](assets/screenshots/04-discover-activity-catalogue.png) |

## Product diagrams

- [Requester journey (PNG)](assets/diagrams/01-requester-journey.png) · [SVG](assets/diagrams/01-requester-journey.svg) · [editable DOT](assets/diagrams/01-requester-journey.dot)
- [Contributor journey (PNG)](assets/diagrams/02-contributor-journey.png) · [SVG](assets/diagrams/02-contributor-journey.svg) · [editable DOT](assets/diagrams/02-contributor-journey.dot)
- [Prototype scope and future system boundary (PNG)](assets/diagrams/03-product-scope-and-system-boundary.png) · [SVG](assets/diagrams/03-product-scope-and-system-boundary.svg) · [editable DOT](assets/diagrams/03-product-scope-and-system-boundary.dot)

## Documentation

| Document | What it covers |
|---|---|
| [Product overview](docs/01-product-overview.md) | Vision, promise, scope and prototype boundary |
| [Problem and discovery](docs/02-problem-and-discovery.md) | Problem statement, hypotheses and validation questions |
| [Users and JTBD](docs/03-users-and-jtbd.md) | User groups, jobs, needs and pain points |
| [Product requirements](docs/04-product-requirements.md) | Functional and non-functional requirements |
| [User journeys and stories](docs/05-user-journeys-and-stories.md) | Core flows, user stories and acceptance criteria |
| [Experience structure](docs/06-experience-structure.md) | Navigation, screens and activity catalogue |
| [Technical approach](docs/07-technical-approach.md) | What the current prototype uses and what production would need |
| [Data and API considerations](docs/08-data-and-api-considerations.md) | Conceptual entities and future service boundaries |
| [Roadmap and prioritisation](docs/09-roadmap-and-prioritisation.md) | Validation-first phased plan |
| [Metrics and validation](docs/10-metrics-and-validation.md) | Proposed measures and prototype testing plan |
| [Risks, privacy and limitations](docs/11-risks-privacy-and-limitations.md) | Trust, safety, privacy and demo constraints |

## Important demo details

- Demo OTP: `123456`.
- No SMS, real authentication or identity verification is performed.
- Sample bookings, contributors, payments, refunds, rewards and support tickets are illustrative only.
- Browser `localStorage` is used for demo role-profile persistence. It is not a secure or production persistence layer.
- No backend, database, live matching, payment gateway, payout, notification service or operational support team is connected.
- The “Identity verified · Demo” label is a visual demo state, not evidence of verification.
- Rewards points are illustrative and are not contributor earnings.

## Repository structure

```text
beyond-the-everyday/
├── index.html
├── README.md
├── docs/
│   ├── 01-product-overview.md
│   ├── 02-problem-and-discovery.md
│   ├── 03-users-and-jtbd.md
│   ├── 04-product-requirements.md
│   ├── 05-user-journeys-and-stories.md
│   ├── 06-experience-structure.md
│   ├── 07-technical-approach.md
│   ├── 08-data-and-api-considerations.md
│   ├── 09-roadmap-and-prioritisation.md
│   ├── 10-metrics-and-validation.md
│   └── 11-risks-privacy-and-limitations.md
└── assets/
    ├── diagrams/
    └── screenshots/
```

## Product role and evidence

This is a product case study and prototype. The problem statements, user needs, prioritisation and success measures are hypotheses/proposals until validated with research and real usage. No user-research sample or measured product outcomes are claimed in this repository.

## Suggested next step

Enable **Settings → Pages → Deploy from a branch → `main` → `/(root)`**. Once deployment completes, verify the live URL in a private/incognito browser window.
