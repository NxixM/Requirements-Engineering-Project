# Section 7 — Agile Requirements (Scenario B)

## US01 — Book an Open Support Appointment (FR03, FR04, FR05, FR06)
**As a** student, **I want to** view available time slots for a support service and book an open slot, **so that** I can get support without back-and-forth emails.

**Acceptance criteria:**
- **Given** I am logged in and have chosen a support service and date with open slots, **when** I select a slot, choose in-person or online, and confirm, **then** the booking is saved, the slot becomes unavailable, and confirmation details are shown.
- **Given** another student takes the last open slot just before I confirm, **when** I submit my booking, **then** the system blocks the clash and asks me to choose another slot.

## US02 — Reschedule or Cancel an Appointment (FR07, FR08, NFR05)
**As a** student, **I want to** view my appointments and cancel or reschedule one, **so that** I can adjust my plans and free up slots for other students.

**Acceptance criteria:**
- **Given** I have an upcoming appointment on my list, **when** I cancel it, **then** the booking status changes to cancelled and the time slot becomes available again for booking.

## US03 — Manage Advisor Availability and Bookings (FR09, FR10, NFR02)
**As a** support advisor or authorised staff member, **I want to** block out unavailable times and manage student bookings when needed, **so that** schedules stay accurate and students are not double-booked.

**Acceptance criteria:**
- **Given** I am logged in with an authorised staff account, **when** I block a time range or update a booking, **then** students cannot book over the blocked time and the schedule reflects the change.

## US04 — Protect Sensitive Booking Information (FR11, NFR01, NFR02)
**As a** student, **I want** my booking history and any optional note I enter to stay private to me and authorised support staff, **so that** personal support details are kept confidential.

**Acceptance criteria:**
- **Given** a student has submitted an optional booking note, **when** a non-assigned user or unauthorised account tries to view it, **then** access is denied.
