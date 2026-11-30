# Section 5 — Quality / Non-Functional Requirements (Scenario B)

These quality criteria expand on the non-functional requirements already listed in Section 2.

| NFR ID | Why Relevant? | Measurable / Verifiable Quality Criterion |
| :--- | :--- | :--- |
| NFR01 (Privacy) | Support appointments (like wellbeing or disability support) involve personal student issues. | 100% of test attempts by unauthorised student or non-assigned staff accounts to view another student's notes or booking history must be blocked. |
| NFR02 (Security) | Prevents unauthorised edits to advisor schedules or account misuse. | Users must log in with college credentials; role checks must block 100% of staff-only actions when tested from a student account. |
| NFR03 (Usability) | Students looking for support may be stressed and need a clear, quick booking flow. | At least 90% of test users in a timed walkthrough must pick a service and finish a booking in under 3 minutes without staff help. |
| NFR04 (Accessibility) | Support services need to work for students with visual, motor, or learning differences. | Core booking screens must pass WCAG 2.2 Level AA contrast checks (>= 4.5:1 text contrast) and support full keyboard navigation. |
| NFR05 (Reliability) | Double-bookings were one of the main issues with manual spreadsheets and emails. | Once a slot is booked or cancelled, availability must update within 2 seconds across active sessions with zero double-bookings. |
