# Client Feedback

Maintain a consolidated view of client and industry-partner feedback across all four sprints.

Industry partner: **Leandro Pimenta** (Melbourne Connect). Team: **MB-Koala**.

## Feedback register

| ID | Date | Sprint | Source/session | Feedback | Priority | Decision | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FB-001 | 2026-08-27 | Sprint 1 | Prototype video + client meeting | Overall: both teams’ prototypes are strong and professional; Koala workflow/UI is on the right track. | Low | Accept | Team | Closed |
| FB-002 | 2026-08-27 | Sprint 1 | Prototype video + client meeting | After a booking is confirmed, **attendees must receive a calendar invite** (not only a plain email) so the meeting appears in their email calendar without opening the web app. Client cited Google Calendar + ICS as the current behaviour. | High | Accept | Team (S1-US12) | Open |
| FB-003 | 2026-08-27 | Sprint 1 | Prototype video + client meeting | Confirmation **email** itself is useful; calendar attachment (ICS / accept-to-calendar) is the missing piece and is important. | High | Accept | Team | Open |
| FB-004 | 2026-08-27 | Sprint 1 | Prototype video + client meeting | Prefer live University calendar integration if IT allows. Leandro will talk to University IT and Eduardo. If Uni integration cannot land this semester, he is happy to integrate the app with **Power Automate** instead. | High | Accept (dual track) | Leandro + Team | Open |
| FB-005 | 2026-08-27 | Sprint 1 | Prototype video + client meeting | Tenants only see Google Calendar, not Power Automate. The team needs **flow access** and a **test flow** so development does not touch the live flow. Leandro said access was sent. | High | Accept | Leandro / Xiaolan | Open |
| FB-006 | 2026-08-27 | Sprint 1 | Prototype video + client meeting | Door / in-room screens stay on the function list (one of the client’s top three), but Uni IT may block them this semester. Treat as stretch; do not promise delivery. | Medium | Defer (keep listed) | Team | Open |

## Feedback themes

### Theme 1 — Calendar invite, not only email

- **Summary:** Booking confirmation must put the event into attendees’ own calendars (ICS / calendar invite), matching today’s Google Calendar behaviour.
- **Evidence:** Leandro, ~22:49–26:14; Xiaolan agreed to add it to the function list.
- **Impact on scope/requirements:** Raise S1-US12 from “email confirmation” to **email + calendar invite**. Prototype `mailto` / local draft is not enough for the product.
- **Action taken:** Logged as Must/Should for later sprints; email confirmation remains in place as the current prototype stand-in.

### Theme 2 — Integration fallback (Uni calendar vs Power Automate)

- **Summary:** Ideal path is University calendar. Mentor said room-email-only sync cannot resolve live clashes. Fallback: trigger the existing Power Automate path from the web app.
- **Evidence:** Xiaolan ~27:39–29:28; Leandro ~30:20–31:26.
- **Impact on scope/requirements:** Keep dual track (S1-D13): mock/email-list now; Automate or Uni API if access arrives. Need a **test** Automate flow.
- **Action taken:** Access request acknowledged; wait for test flow and IT advice before committing the integration design.

### Theme 3 — Room panels / door screens

- **Summary:** Still wanted, but likely Uni IT / hardware. Keep in the list; delivery is uncertain (NIVIC / panel path).
- **Evidence:** Xiaolan ~29:56–30:20; aligned with S1-D11 / S1-D16.
- **Impact on scope/requirements:** Stretch; not a Sprint 1 commit.
- **Action taken:** No prototype change this session.

## Actions taken

| Feedback ID | Artifact changed | Change made | Evidence/link | Completed date |
| --- | --- | --- | --- | --- |
| FB-001 | [Prototype Validation](Prototype_Validation.md) | Recorded positive validation of the four demo scenarios. | This file + Prototype Validation | 2026-08-27 |
| FB-002 / FB-003 | Function list / S1-US12 | Calendar invite (ICS) added as an explicit client Must; email-only is insufficient. | Meeting 23:17–26:14 | Pending story update |
| FB-004 / FB-005 | Integration plan | Dual track restated: Uni IT (Leandro + Eduardo) **or** Power Automate test flow. | Meeting 27:35–31:26 | In progress |
| FB-006 | Scope | Panels remain listed, not committed. | Meeting ~30:00 | 2026-08-27 |

## Deferred or rejected feedback

| Feedback ID | Decision | Rationale | Revisit condition |
| --- | --- | --- | --- |
| FB-006 | Deferred | Mentor: Uni IT / hardware; remaining weeks are not enough to guarantee panels. | IT access or a feasible NIVIC path before semester end. |
| FB-004 (Uni live sync) | Deferred as primary path | No Uni calendar API / mailbox rights in the prototype; clash with live Outlook cannot be guaranteed. | Leandro + Eduardo get IT guidance; otherwise use Power Automate fallback. |

## Related documents

- [Prototype Validation](Prototype_Validation.md)
- [Functional Requirements](../Requirements/Functional_Requirements.md)
- [Project Scope and Constraints](../Project_Scope_Constraints.md)
