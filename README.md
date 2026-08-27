# Prototype Validation

Record structured prototype validation with the client or industry partner.

## Session details

| Item | Details |
| --- | --- |
| Date and duration | TBD |
| Participants | TBD |
| Prototype version/link | video link TBD|
| Facilitator/note-taker | TBD |
| Recording or evidence link | TBD |
| Consent/access notes | TBD |

## Validation objectives

These objectives were set from the Sprint 1 stories and the clickable prototype in [`src/`](../../../src/README.md). They are what we will walk the industry partner through. **Observed outcomes stay empty until that session.** This prototype has no backend and no live University / Outlook sync; it is for workflow and UI validation only.

- Confirm that an external applicant can register with name, company, and email, wait for admin approval, set a password, and then use the same platform as internal users (S1-US03, S1-US04, S1-US05).
- Confirm that an approved user can see every room’s free/busy state on one calendar and complete a booking in a few clicks (select slot → title → Book), including attendees and a simple weekly repeat if shown (S1-US01, S1-US02, S1-US11).
- Confirm privacy: the booker sees their own title (yellow); another company’s booking appears only as **Busy** (blue), with details hidden (S1-US08).
- Confirm admin control: approve/reject registrations, see owner/company on any booking, delete a leftover reservation, and add or edit rooms (name and room email) without a code change (S1-US04, S1-US07, S1-US09).
- Confirm in-prototype clash handling: overlapping times on the same room are rejected. State clearly that live University calendar sync (S1-US10 beyond the local store) is **not** implemented in this prototype.
- Capture partner feedback on what to keep, change, or defer (confirmation email via Outlook draft / `.ics`, usage report, room-panel schematic) for later sprints.

## Validated scenarios

Four walkthrough scenarios for the 3–5 minute video and the partner session. **Expected outcome** is what the current prototype is designed to show. **Observed outcome** is filled after the partner uses or watches the flow.

Demo accounts: user `alex@acme.com` / `user123`; other company `sam@brighttech.com` / `user123`; admin `admin@mbkoala.edu` / `admin123`. Reset demo data before the session.

| Scenario | Related persona / story | User steps | Expected outcome | Observed outcome |
| --- | --- | --- | --- | --- |
| 1. External user gets access | Applicant and MEC admin. S1-US03, S1-US04, S1-US05 | Sign out. Register with company, name, and a real inbox. Sign in as admin → Registrations → Approve (mail draft may open). Sign out. Sign in as the new user and create a password. | Account stays pending until admin acts. After approval the user can set a password and reach the calendar. Rejected users cannot book. | Pending partner walkthrough |
| 2. See rooms and book in a few clicks | Approved MEC user (Alex). S1-US01, S1-US02, S1-US10 (local), S1-US11, S1-US12 | Sign in as Alex. Open the multi-room day grid (e.g. 16 Aug 2026, Room 101). Click an empty slot → title, optional attendees, optional weekly repeat → Book. Use **Add to calendar** for the `.ics` if shown. | All rooms and busy/free times are visible without opening one calendar per room. Booking saves title, room, date, and time. Clash on the same room is blocked. `.ics` / Outlook draft is a prototype stand-in for a real confirmation email. | Pending partner walkthrough |
| 3. Privacy on other companies’ meetings | Approved MEC user (Alex vs Sam). S1-US06, S1-US08 | As Alex, find Sam’s slot on Room 101 (blue **Busy**). Open it. Open Alex’s own yellow booking (e.g. *Client workshop*). | Others’ meetings show as occupied only (no title/company). Own bookings show full details. User can cancel (and, in the product, edit) their own booking, not someone else’s. | Pending partner walkthrough |
| 4. Admin frees a room and maintains the room list | MEC admin. S1-US07, S1-US09, S1-US13 (optional) | Sign in as admin. Open Bookings: owner, company, email, and title are visible. Delete an unused reservation. Open Rooms: add or edit name / calendar email. Optionally open Usage. Optionally open Room screens and set preview to 10:00 on Room 101 (schematic only). | Admin sees full details and can delete any booking so the slot is free again. Room list is data, not hard-coded. Usage is nice-to-have. Room screens illustrate calendar/panel consistency; they are not live University panels. | Pending partner walkthrough |

## Observations and feedback

| ID | Observation/feedback | Evidence/timestamp | Interpretation | Priority |
| --- | --- | --- | --- | --- |
| VAL-01 | TBD | TBD | TBD | High/Medium/Low |

## Outcome

Summarise what was validated, what failed or remains uncertain, and what changed as a result.

TBD

## Follow-up actions

| Feedback ID | Action/change | Owner | Due date | Target sprint | Status |
| --- | --- | --- | --- | --- | --- |
| VAL-01 | TBD | TBD | YYYY-MM-DD | TBD | To do |

## Validation checklist

- [ ] Scenarios trace to personas, Motivational Model goals, and user stories.
- [ ] Both successful and problematic outcomes are recorded.
- [ ] Client feedback is represented accurately.
- [ ] Decisions and backlog changes are traceable.
- [ ] Evidence is accessible to the required reviewers.


# Prototype Validation

Record structured prototype validation with the client or industry partner.

## Session details

| Item | Details |
| --- | --- |
| Date and duration | 2026-08-27. Pre-recorded clickable-prototype video, then live Q&A (transcript from ~22:44; discussion continues past ~31:26). |
| Participants | Leandro Pimenta (industry partner, Melbourne Connect); Xiaolan Wang; Yunze Jiang; other MB-Koala members for the demo. Jiajun Huang (other student team) answered a comparison question. |
| Prototype version/link | Clickable frontend in [`src/`](../../../src/README.md). No backend, no live University / Outlook sync. |
| Facilitator/note-taker | Xiaolan Wang (walkthrough + questions). Notes from meeting transcript. |
| Recording or evidence link | Prototype video script (external access, privacy, clash, admin, notifications) + client meeting transcript below. |
| Consent/access notes | Course client session. Prototype uses MailToDrafts / local device email only; not production mail. |

## Validation objectives

These objectives were set from the Sprint 1 stories and the clickable prototype in [`src/`](../../../src/README.md). This prototype has no backend and no live University / Outlook sync; it is for workflow and UI validation only.

- Confirm that an external applicant can register with name, company, and email, wait for admin approval, set a password, and then use the same platform as internal users (S1-US03, S1-US04, S1-US05).
- Confirm that an approved user can see every room’s free/busy state on one calendar and complete a booking in a few clicks (S1-US01, S1-US02, S1-US11).
- Confirm privacy: other people’s meetings appear only as **Busy**; title, company, and purpose stay hidden (S1-US08).
- Confirm admin control: approve/reject registrations, see owner/company/title, delete a reservation, add/edit rooms (including room calendar email), and view usage (S1-US04, S1-US07, S1-US09, S1-US13).
- Confirm in-prototype clash handling: overlapping times on the same room are rejected (S1-US10 local). Live University calendar sync is **not** in this prototype.
- Capture partner feedback on confirmation email vs calendar invite, integration, and room panels.

## Validated scenarios

Demo accounts: user `alex@acme.com` / `user123`; other company `sam@brighttech.com` / `user123`; admin `admin@mbkoala.edu` / `admin123`.

| Scenario | Related persona / story | User steps | Expected outcome | Observed outcome |
| --- | --- | --- | --- | --- |
| 1. External user gets access | Applicant and MEC admin. S1-US03, S1-US04, S1-US05 | Self-register (name, company, email). Admin tab is hidden from regular users. Admin approves or rejects. Pending until approved; then set password and use the same booking UI. | Account stays pending until admin acts. After approval the user books like everyone else. | **Accepted.** Client did not request changes to register/approve. Video showed pending vs approved and admin-only tab. |
| 2. See rooms and book; clash blocked | External + Alex. S1-US01, S1-US02, S1-US10 (local) | Multi-room grid: taken slots visible. Book an occupied slot → red conflict. Book a free slot → reservation saved. | Few-click booking; clash by room + overlapping time. | **Accepted** for UI. Client praised the demo. Product gap: attendees need a **calendar invite**, not only a confirmation email (see VAL-01). |
| 3. Privacy on other meetings | External and Alex. S1-US08 | Regular users see others as busy only. Admin Bookings shows owner, company, title. | Details hidden from peers; admin sees full details. | **Accepted.** No privacy objection. |
| 4. Admin rooms, delete, usage, notify | MEC admin. S1-US07, S1-US09, S1-US12, S1-US13 | Registrations, Bookings (delete), Rooms (incl. room email), Usage. Prototype notify via MailToDrafts / local email. | Admin can free rooms and maintain the room list. Email is a stand-in. | **Accepted** for admin UI. Notifications: email stand-in OK for now; **ICS/calendar** required next (VAL-01). Panels not validated as a live deliverable (VAL-04). |

## Observations and feedback

| ID | Observation/feedback | Evidence/timestamp | Interpretation | Priority |
| --- | --- | --- | --- | --- |
| VAL-01 | After confirm, attendees should get a booking confirmation **and** have it added to their calendar (ICS / accept invite), as Google Calendar does today. Plain email is not enough. | Leandro ~22:49–26:14 | Treat calendar invite as a core booking outcome (S1-US12). Prototype mailto/drafts is demo-only. | High |
| VAL-02 | Current Google Calendar + attendees already keeps the meeting in people’s calendars; they should not have to check both the web app and email calendar. | Leandro ~26:02–26:14 | Product success = calendar-of-record for attendees, not only an in-app grid. | High |
| VAL-03 | Uni Outlook integration is still the hope; Leandro will talk to IT and Eduardo. If it cannot happen, integrate with Power Automate. Tenants never see Automate—only Google Calendar. Team needs a **test** flow, not production. | ~27:35–31:26 | Dual track stands. Blocker is access, not UI. | High |
| VAL-04 | Outside panel / inside screen stay on the function list; mentor says Uni IT; delivery uncertain. | Xiaolan ~29:56–30:20 | Stretch. Do not treat as validated for semester delivery. | Medium |
| VAL-05 | “Amazing work… both teams are doing great… very similar… very positive and professional.” | Leandro ~22:49, ~26:14, ~31:26 | Workflow and UI direction validated. No request to redo the four demo flows. | Low |

## Outcome

**Validated:** External self-register + admin approve; shared multi-room calendar; busy-only privacy; local clash block; admin registrations, bookings, rooms, and usage. Client is happy with the clickable prototype as a layout and workflow demo.

**Not validated / gap:** Attendee **calendar invite** (ICS). Live University sync and door/in-room panels. Prototype mail is local drafts only.

**Changed as a result:** Add calendar invite to the function list (Xiaolan, ~24:17). Keep dual-track integration (Uni IT **or** Power Automate test flow). Panels remain listed, not committed. Detail: [Client Feedback](Client_Feedback.md).

## Follow-up actions

| Feedback ID | Action/change | Owner | Due date | Target sprint | Status |
| --- | --- | --- | --- | --- | --- |
| VAL-01 / FB-002 | Specify and implement booking confirmation **with ICS / calendar invite** for organiser and attendees. | Team | End of September (course function freeze) | Sprint 2–3 | To do |
| VAL-03 / FB-005 | Confirm Power Automate access and a **test** flow; do not change the live flow. | Leandro / Xiaolan | ASAP | Sprint 2 | To do |
| VAL-03 / FB-004 | Leandro + Eduardo: Uni IT path for calendar integration; share how-to when available. | Leandro | Before function freeze if possible | Sprint 2–3 | To do |
| VAL-04 / FB-006 | Keep room panels on the backlog; do not block MVP on them. | Team | — | Stretch | Deferred |

## Validation checklist

- [x] Scenarios trace to personas, Motivational Model goals, and user stories.
- [x] Both successful and problematic outcomes are recorded.
- [x] Client feedback is represented accurately.
- [x] Decisions and backlog changes are traceable.
- [ ] Evidence is accessible to the required reviewers. *(Video/transcript to be stored with course artefacts if not already.)*

