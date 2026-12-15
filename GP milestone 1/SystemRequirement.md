## 2.0 System Requirements

### 2.1 Stakeholder Identification & Requirement Gathering
Before designing the Academic Advisory & Consultation System, our team gathered feedback directly from people involved in the daily consultation process on campus. Relying purely on our own assumptions would risk overlooking real scheduling habits, so we focused on three main stakeholder groups:
* **Undergraduate Students (Primary Users):** Students who regularly need academic advising, course registration help, or guidance from their lecturers.
* **Academic Lecturers (Secondary Users):** Faculty members who balance teaching hours, research, meetings, and student consultation slots throughout the week.
* **System Administrator:** Team leader responsible for maintaining user accounts, managing database health, and handling access permissions.

To understand what these users actually deal with, we used two requirements-gathering methods:
* **Short interviews:** We spoke with several lecturers from the Faculty of Computer Science and Mathematics to ask how they currently handle student appointments. Most shared that managing ad-hoc walk-ins alongside scattered messages on WhatsApp and email often leads to double-booked times or missed appointments.
* **Student Questionnaire:** We shared a quick survey with fellow UMT students to learn about their experiences booking consultations. A recurring frustration was walking all the way to the lecturer’s office only to find they were in a meeting or out of the office.

### 2.2 Functional Requirements
Functional requirements describe specific actions the system must perform. These requirements are grouped into four main modules:

* **Module 1: User Authentication & Profile Management**
  * **FR1.1:** Users (students, lecturers, and administrators) must be able to register and log in using their official university email and password.
  * **FR1.2:** Upon logging in, the system will recognize the user’s role and direct them to their matching workspace (Students Dashboard, Lecturer Dashboard, or Admin Panel).
  * **FR1.3:** Users must be able to view and update their basic profile details and reset forgotten passwords securely.

* **Module 2: Lecturer Schedule & Availability Management**
  * **FR2.1:** Lecturers must be able to set up, edit, and update their weekly consultation hours alongside their regular class schedule.
  * **FR2.2:** Lecturers must be able to customize consultation durations and block off specific dates or times when they are unavailable.
  * **FR2.3:** Whenever a slot is booked, cancelled, or blocked, the system must immediately update its status on the timetable ("Available", "Booked", or "Unavailable").

* **Module 3: Real-Time Slot Checking & Consultation Booking**
  * **FR3.1:** Students must be able to search for a lecturer by name, department, or course code to view their consultation schedule.
  * **FR3.2:** When clicking on an open slot, students must be able to fill in a brief reason for the consultation and confirm their booking in one step.
  * **FR3.3:** Once a student confirms a booking, the system must immediately lock that slot so another student cannot accidentally book the same time.

* **Module 4: Appointment Tracking & Notifications**
  * **FR4.1:** Both students and lecturers must have access to an appointment history page showing upcoming, completed, and cancelled consultations.
  * **FR4.2:** Students and lecturers must be able to cancel or reschedule an upcoming consultation, which automatically reopens that slot on the lecturer’s schedule.
  * **FR4.3:** The system must display clear on-screen alerts and status updates whenever a booking is confirmed, changed, or cancelled.

### 2.3 Non-Functional Requirements
| ID | Category | Description |
| :--- | :--- | :--- |
| **NFR1** | Performance | Lecturer schedules and booking confirmation should load within 2 seconds under normal campus Wi-Fi or mobile data connections. |
| **NFR2** | Usability | The layout should be clean and straightforward on both laptops and mobile browsers, allowing quick navigation. |
| **NFR3** | Reliability & Availability | The platform should stay accessible at least 99.99% of the time during active academic weeks. |
| **NFR4** | Security & Privacy | User passwords must be encrypted in the database, and inactive login sessions should time out automatically. |
| **NFR5** | Data Accuracy | If two students click the exact same time slot at the same second, the database must process only the first request. |
| **NFR6** | Maintainability | The source code should be neatly organized into separate modules and tracked on GitHub. |

### 2.4 Quality & Completeness of Requirements
* **Clear Traceability:** Every functional requirement connects directly to actors and actions shown in the Use Case Diagram and UI wireframes.
* **Verifiable Outcomes:** Each requirement describes a concrete action that can be tested later.
* **Clear Role Boundaries:** Student actions and lecturer controls are kept separate to avoid confusion.
