# Section 3 — Requirements Modelling (Scenario B)

## 3.1 Use Case Diagram (UC-D01)
Shows the system boundary, main actors (Student, Support Advisor, Reception/Admin), and core use cases (FR01–FR13).

## 3.2 Use Case Narrative (UC02 — Book Support Appointment)

| Field | Details |
| :--- | :--- |
| Use case / ID | UC02 — Book Support Appointment |
| Primary actor / goal | Student — wants to pick a support service and book an open appointment slot. |
| Preconditions / trigger | Student is logged in with valid college credentials (FR01) and selects "Book Support Appointment". |
| Main successful flow | 1. System shows available support services with short descriptions (FR02).<br>2. Student selects a support service, preferred date, and mode (in-person or online).<br>3. System shows free time slots for that service and date (FR03).<br>4. Student selects an open slot and optionally adds a short note (FR11).<br>5. Student confirms the booking; system locks the slot to prevent double-booking (FR05) and saves the appointment.<br>6. System shows confirmation details including service, advisor, date, time, and room or online link (FR06). |
| Alternative / exception flows | 3a. No slots free: System tells the student no slots are free for that date and suggests the next open date.<br>5a. Slot taken at the same time: If another user books that slot first, the system blocks the duplicate booking (FR05) and asks the student to pick another slot.<br>5b. Triage service (open decision — FR13): If the chosen service requires triage, the booking is saved as "Pending Review" instead of immediately confirmed. |
| Outcome / postconditions | Appointment appears in the student's upcoming bookings (FR07), the slot is marked unavailable (NFR05), and confirmation details are shown. |
| Related requirements | FR01, FR02, FR03, FR04, FR05, FR06, FR11, FR13, NFR01, NFR05 |

## 3.3 Activity Diagram (AD01)
Shows the booking workflow: Log In → Choose Service & Date → Check if Slots Free → Pick Slot & Mode → Optional Note → Confirm → Check Slot Still Free → Save Booking & Show Confirmation.

## 3.4 Conceptual UML Class Diagram (CD01)

| Association / feature | Requirement evidence | Open question / assumption |
| :--- | :--- | :--- |
| Student (1) to Appointment (0..*) | FR04, FR07 — A student can make zero or more appointments over time. | Assumes individual bookings per student (A01). |
| Appointment (0..1) to TimeSlot (1) | FR05 — Only one active appointment can take a given TimeSlot. | Cancelled bookings release the TimeSlot again (FR08). |
| SupportAdvisor (1) to TimeSlot (0..*) | FR03, FR10 — Each advisor has a schedule of open or blocked slots. | Assumes one advisor per slot; multi-staff panels unconfirmed. |
| SupportService (1) to Appointment (0..*) | FR02, FR04 — Each appointment belongs to a support service category. | Whether one advisor covers multiple services needs confirmation. |

## 3.5 Model Consistency Check
Checking UC-D01, AD01, and CD01 against Section 2 confirms that the core booking, cancellation, and staff schedule requirements (FR01–FR10) are covered across the models. Drawing CD01 also pointed out an open question: the scenario does not clarify whether a student picks a specific advisor directly or simply picks a support service and gets assigned an available advisor.
