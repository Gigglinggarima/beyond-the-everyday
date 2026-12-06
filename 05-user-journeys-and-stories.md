# 05. User journeys and stories

## Requester journey

1. Enter mobile number and complete the demo OTP step.
2. Choose **I need assistance**.
3. Browse or search activities and use category filters.
4. Select an activity and provide date, time, format, search radius, locality and optional notes.
5. Submit a request in the prototype flow.
6. Review activity examples and booking-related screens.

**Live journey still required:** persist the request, identify suitable contributors, collect contributor responses, confirm with the required parties, notify users and support changes/cancellations.

## Contributor journey

1. Enter the demo account flow.
2. Choose **I want to contribute**.
3. Create a separate contributor profile.
4. Add an introduction, skills, optional experience, formats, service radius, availability and indicative hourly rate.
5. Switch between requester and contributor modes where both profiles exist.

**Live journey still required:** profile moderation, qualification/suitability checks where relevant, availability management, request notifications and payout onboarding.

## User stories

- As a requester, I want to filter activities so I can find a relevant type of support.
- As a requester, I want to state when and how I need help so the request communicates my preferences.
- As a contributor, I want to describe my skills and availability so requesters can understand what I offer.
- As a dual-role member, I want separate role profiles so my requester preferences do not overwrite my contributor profile.
- As a member, I want to see whether an item is a request or a confirmed booking so I understand its status.

## Example acceptance criteria

**Activity discovery**
- Given the catalogue is displayed, when a user enters a search term, then relevant activity cards should be shown.
- Given category filters are available, when a user selects a category, then the catalogue should reflect that selection.

**Separate role profiles**
- Given a member has both role profiles, when they switch roles, then each role should retain its own information.
- A role switch must not silently merge, overwrite or delete the other role profile.

**Booking request**
- A request captures the selected activity and the scheduling/format/location preferences shown in the form.
- The interface must not imply that submission alone means a contributor has accepted or a booking is confirmed.
