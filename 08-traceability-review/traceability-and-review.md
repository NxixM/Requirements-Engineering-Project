# Section 8 — Traceability and Final Validation Review (Scenario B)

## 8.1 Traceability Table

| Goal / Problem | Requirement ID | Model / Prototype | User Story / Verification |
| :--- | :--- | :--- | :--- |
| Students unsure which support service fits their issue | FR02 | UC01, Screen 2 (Support Services) | Service directory review against support categories |
| Students cannot see free slots without emails/calls | FR03, FR04, FR05 | UC02, AD01, CD01, Screen 3 | US01 — Concurrent slot clash test & booking walkthrough |
| Reduce missed bookings and make changes easy | FR06, FR07, FR08, NFR05 | UC02, UC03, Screens 4 & 5 | US02 — Cancel/reschedule test & immediate slot release check |
| Help staff manage schedules and block unavailable times | FR09, FR10 | UC04, UC05, CD01 | US03 — Staff schedule edit and blocked-slot test |
| Protect sensitive student support details | NFR01, NFR02 | UC02, Screen 3 privacy note | US04 — Unauthorised role and note access denial test |
| Ensure accessible, usable booking experience | NFR03, NFR04 | Screens 1–5 | Timed walkthrough (< 3 mins) & WCAG 2.2 AA check |

## 8.2 Final Requirements Review & Improvements
During the final review of the requirements catalogue, models, and prototype screens, the following issues were found and fixed:
- **Vague wording made testable:** Early ideas like "easy to use" and "accessible" were tightened into measurable targets in `NFR03` (completing a booking in under 3 minutes) and `NFR04` (WCAG 2.2 Level AA contrast and keyboard navigation).
- **Unconfirmed college rules separated from confirmed needs:** Features not specified in Scenario B—such as optional booking notes (`FR11`), reminder timing (`FR12`), and specialist triage (`FR13`)—were clearly labelled as proposed rather than treated as confirmed facts.
- **Privacy vs. reception access balanced:** Checking `FR09` against `NFR01` highlighted that reception staff need schedule visibility to manage bookings while students need confidentiality for personal support details, which was resolved by keeping optional notes restricted to the assigned advisor.
