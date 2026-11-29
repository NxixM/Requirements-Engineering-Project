# Week 1 — Initial Discovery

## 1. Facts
1. The college is considering a system for **Student Support Appointments** (Scenario B) to manage student support bookings.
2. Students need to book appointments with college support services (such as academic advising, learning/disability support, or wellbeing services).
3. Currently, bookings are managed through fragmented or manual methods (such as emails, spreadsheets, phone calls, or walk-in arrangements).
4. Manual scheduling leads to administrative overhead, uncertainty over available time slots, and potential double-bookings or missed appointments.
5. Students are not always clear on which support service to contact or how to manage/cancel an existing booking.

## 2. Assumptions
1. **Institutional Accounts:** All students and support staff have active college login credentials that can be used to authenticate into the system.
2. **Structured Appointment Slots:** Support appointments take place in defined time blocks (e.g., 20, 30, or 60 minutes) during standard college operating hours.
3. **Service Categories:** Student support is divided into distinct services or teams (e.g., Academic Support, Counselling/Wellbeing, Disability Support, Financial/Career Advice).
4. **Delivery Modes:** Appointments may take place either in person on campus or online (e.g., via video call), depending on the service and student preference.

## 3. Unknowns
1. **Booking & Triage Rules:** Can students book directly into any advisor's open slot, or do certain services (such as counselling) require an initial triage or staff approval first?
2. **Confidentiality & Visibility:** Who is permitted to see appointment details (e.g., should reception/admin staff see only time slots while the reason for the visit remains restricted to the assigned advisor)?
3. **Cancellation & No-Show Policies:** How much notice is required to cancel or reschedule an appointment, and what happens if a student repeatedly misses scheduled sessions?
4. **Urgent / Crisis Cases:** How are urgent or drop-in student support requests handled compared to standard advance bookings?

## 4. Stakeholders
| Stakeholder | What might they need or care about? | Justification |
| :--- | :--- | :--- |
| **Students** | Clear visibility of available support slots, an easy way to book/reschedule/cancel, clear location or meeting links, and privacy regarding sensitive support needs. | They are the primary end users seeking timely help for academic, personal, or accessibility issues. |
| **Support Advisors / Counsellors / Tutors** | Accurate personal calendars, buffer time between sessions, protection against double-booking, and confidentiality of sensitive student notes. | They deliver the support sessions and rely on predictable schedules and privacy boundaries. |
| **Support Reception / Administrative Staff** | A clear overview of daily schedules, reduced manual email/spreadsheet coordination, and simple tools to assist students with walk-in or rescheduled bookings. | Admin staff currently absorb the manual workload of coordinating appointments and answering booking queries. |
| **College IT & Data Protection Officer (DPO)** | Compliance with GDPR/data privacy rules, secure role-based access control, and compatibility with existing college login systems. | Student support data can involve sensitive personal information requiring strict access controls. |
| **Student Services Management** | High-level anonymous statistics (e.g., appointment volume, wait times, no-show rates) to allocate staff resources effectively. | Managers need operational oversight without exposing private individual student details. |

**Possible Stakeholder Conflict:**  
Students may want flexible, last-minute cancellations and detailed self-booking across all services, whereas support advisors and reception staff may want strict cancellation notice periods and triage controls to prevent late no-shows and ensure urgent cases are prioritised.

## 5. Goals
1. The system should help the college to **allow students to view real-time availability and book appropriate support appointments easily** without confusion over who to contact.
2. The system should help the college to **prevent double-bookings and reduce manual scheduling administration** for support and reception staff.
3. The system should help the college to **manage cancellations, reminders, and appointment privacy reliably** so slots are used efficiently and student confidentiality is protected.

## 6. Scope
**In Scope (likely part of the problem):**
* Viewing available appointment slots by support service type and date/time.
* Booking, viewing, rescheduling, and cancelling student support appointments.
* Automated booking confirmations and appointment details (date, time, location/link, service contact).
* Role-based access so students see their own bookings while staff manage their schedules.

**Out of Scope / Not Yet Established:**
* Storing detailed clinical, counselling, or medical case notes inside the booking tool (likely handled by separate specialist case-management records).
* Emergency crisis response workflows (beyond displaying emergency contact instructions).
* Automated two-way syncing with external personal calendars (not yet confirmed whether staff use Outlook/Google calendar integration).

## 7. Candidate Requirements
*Note: Labelled as candidate requirements pending stakeholder investigation and validation.*

**Functional Requirements:**
* **FR01:** The system shall allow an authenticated student to view available appointment slots filtered by support service type and date.
* **FR02:** The system shall allow an authenticated student to book an available support appointment slot and receive confirmation details.
* **FR03:** The system shall prevent more than one student from booking the same advisor's time slot simultaneously.
* **FR04:** The system shall allow a student or authorised staff member to cancel or reschedule an existing appointment, freeing the slot for other students.

**Non-Functional Requirements:**
* **NFR01 (Privacy & Confidentiality):** The system shall ensure that a student's appointment history and optional booking reason are visible only to the student and authorised support staff assigned to that service.
* **NFR02 (Usability & Accessibility):** The system shall provide a clear, accessible booking interface compliant with WCAG 2.2 AA guidelines so students with diverse accessibility needs can book support independently.

## 8. Requirement Surgery
* **R1: "The system should be easy to use."**
  * **Why it is weak:** "Easy to use" is subjective and untestable. It does not specify which user group is being measured (a stressed student seeking support vs. an administrator) or what defines acceptable ease of use.
  * **Improved version:** *"An authenticated student shall be able to locate the relevant support service and book an available appointment slot in under 3 minutes without requiring staff assistance."*

* **R2: "The system should be secure."**
  * **Why it is weak:** "Secure" is vague and fails to identify what sensitive information is at risk (student support appointments can reveal sensitive personal or wellbeing needs) or how access is verified.
  * **Improved version:** *"The system shall authenticate all users via college login credentials and enforce role-based access control so students can view only their own appointments and unauthorised staff cannot access confidential appointment details."*

## 9. Reflection
Adapting the initial discovery to **Scenario B (Student Support Appointments)** highlighted how crucial privacy, triage, and confidentiality rules are compared to a general booking system. Because student support covers sensitive areas like wellbeing and disability services, recording unknowns—such as who can view booking reasons and whether some services require staff triage before confirming—prevents making unsafe assumptions before speaking with stakeholders or refining the requirements catalogue.
