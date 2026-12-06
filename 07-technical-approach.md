# 07. Technical approach

## Current prototype implementation

- A single standalone HTML file (`index.html`).
- Styling and JavaScript are embedded in the HTML; no external stylesheet or script file is linked in the document.
- The prototype can be opened directly in a modern browser; no build step is required.
- Browser `localStorage` is used for demo role-profile persistence associated with the entered mobile number.
- The OTP is a fixed demo value (`123456`); no SMS or authentication provider is connected.

## Production architecture — proposal only

A live service would require independently designed and secured components for:
- Identity, authentication and account/session management.
- Requester and contributor profiles and consent controls.
- Activity catalogue, search and availability.
- Request intake, matching, acceptance and booking lifecycle.
- Messaging/notifications and support case management.
- Payments, refunds, reconciliation and contributor payouts.
- Identity and task-specific checks, audit logs and incident handling.

No production backend, database, API, payment provider or third-party verification integration is implemented in this repository. Technology choices should be made after requirements, scale, security, compliance and operational needs are validated.
