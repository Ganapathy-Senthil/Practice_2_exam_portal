# Practice_2_exam_portal
this is exam mangement portal that handles rubrics and have different logins for examiner admin and students, primary user, and their respective options

# Examination Management Portal (EMP)

An enterprise-grade, role-based Examination Management Portal web application built with **Flask**, **Jinja2**, **HTML5**, **Bootstrap 5**, and **SQLite**.

The portal replaces manual emails and spreadsheets with a unified system for **Administrators**, **Examiners**, and **Students** to manage examination lifecycles, slot creations, real-time booking, rubric-based evaluation, and scorecard generation.

---

##  Key Features by Role

### 1.  Admin (Superuser)
- **Pre-existing Superuser**: Programmatically initialized at application startup; cannot be registered through public forms.
- **System Dashboard**: High-level metrics (total courses, examinations, examiners, students, slots, bookings, evaluations) and visual progress bars.
- **Course Management**: Full CRUD operations (Course Code, Name, Description, Status).
- **Examination Management**: Create, edit, and configure exams with types (*Viva, Practical, Project Demo, Assessment*), durations, maximum marks, and assigned examiners.
- **Timeline Configuration & Controls**: Configure slot creation start/end dates and student booking start/end dates. Manual override toggles to force open/close slot creation or booking.
- **Evaluation Rubrics**: Define multi-criteria grading rubrics per examination with maximum marks, percentage weightage, and guidelines.
- **Examiner Approval**: Review new examiner registration requests; approve or deactivate examiner accounts with 1-click.
- **Slot Oversight & Examiner Reassignment**: View all examination slots and change the assigned examiner in exceptional situations.
- **Booking Oversight & Rescheduling**: View all bookings and reschedule a student's booking to another available slot of the same examination.
- **Global Search**: Search across students, examiners, examinations, and bookings by Name or ID.

### 2.  Examiner (Faculty)
- **Registration & Approval**: Self-registration with approval gate (login blocked until Admin approves).
- **Examiner Dashboard**: Displays assigned examinations, created slots, number of students booked, and pending evaluations.
- **Slot Creation**: Create slots (*Date, Start Time, End Time, Capacity*) **only during the slot creation window**.
- **Slot Editing & Deletion**: Update or remove slots before bookings occur.
- **Booked Students Roster**: View students booked into their slots.
- **Rubric-Based Evaluation**: Grade each candidate across examination rubrics, award itemized marks, provide constructive feedback, and publish results.
- **Access Control**: Examiners can evaluate **only** students booked into their own slots.

### 3.  Student (Candidate)
- **Registration & Instant Access**: Self-registration with immediate active account.
- **Student Dashboard**: Quick overview of available examinations, upcoming bookings, and published results.
- **Browse & Filter Examinations**: Search and filter by course code, name, or examination type (*Viva, Practical, Project Demo, Assessment*).
- **Real-Time Slot Booking**: View open slots with live seat availability counters.
- **Overbooking & Duplicate Protection**: Prevents overbooking beyond capacity; automatically marks slots `Full`; prevents duplicate bookings for the same exam.
- **Cancellation**: Cancel bookings before the booking deadline / slot start time (seat is automatically freed).
- **Booking History & Timelines**: Full audit trail of past, upcoming, and cancelled bookings.
- **Published Results & Scorecards**: View itemized rubric marks, examiner remarks, percentage classification, and download/print official scorecards.
- **Profile Management**: Update name, department, contact number, and change password.

### 4.  RESTful API Endpoints (JSON)
- `GET /api/v1/stats`: Portal metric counters
- `GET /api/v1/examinations`: List examinations (supports `?course_id=` and `?status=`)
- `GET /api/v1/examinations/<id>`: Full exam details with rubrics and slots
- `GET /api/v1/examiners`: Approved examiners
- `GET /api/v1/students`: Registered students
- `GET /api/v1/slots`: Slots with capacity and booked counts
- `GET /api/v1/bookings`: Bookings with status and evaluation results
- Interactive documentation available at `/api/docs`.

---
## Pre-Configured Demo Accounts

Use these pre-existing credentials to demonstrate and test all roles:

| Role | Email | Password | Access & Capabilities |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@exam.com` | `Admin@123` | Full superuser access, course/exam management, examiner approval, rescheduling |
| **Examiner (Approved)** | `dr.sharma@exam.com` | `Examiner@123` | Assigned exams, slot creation, candidate rubric evaluations |
| **Examiner (Approved)** | `prof.anita@exam.com` | `Examiner@123` | Secondary faculty examiner |
| **Examiner (Pending)** | `dr.rajesh@exam.com` | `Examiner@123` | Demonstrates pending approval state (blocked until Admin approves) |
| **Student** | `arun@exam.com` | `Student@123` | Active booking in CS201, completed evaluation & scorecard in CS405 |
| **Student** | `priya@exam.com` | `Student@123` | Active booking in CS201 |
| **Student** | `rahul@exam.com` | `Student@123` | Candidate for booking demonstrations |

---

##  Technology Stack & Compliance

- **Backend**: Flask 3.1.3, Python 3.13, Flask-SQLAlchemy, Flask-Login, Werkzeug
- **Frontend**: Jinja2 Templating, HTML5, Bootstrap 5.3.3, Bootstrap Icons 1.11.3
- **Database**: SQLite 3 (via SQLAlchemy ORM; programmatic table creation only)
- **Constraint Compliance**:
  - **No JS for Core Logic**: All validations, actions, slot creation, booking, rescheduling, and evaluations execute purely server-side.
  - **No external DBs**: Exclusively uses SQLite (`instance/examination.db`).
  - **Programmatic Initialization**: Database tables and superuser are created via code (`app.py` / `seed_db.py`).

---

##  Installation & Local Run Instructions

### 1. Activate Virtual Environment
On Windows (PowerShell):
```powershell
.\venv\Scripts\Activate.ps1
```

### 2. Install Requirements (if needed)
```powershell
pip install -r requirements.txt
```

### 3. Initialize & Seed Database (Optional / Recommended)
To populate demo courses, examinations, slots, bookings, and sample evaluations:
```powershell
python seed_db.py
```

### 4. Run the Application
```powershell
python app.py
```
Open your browser and navigate to:
```
http://127.0.0.1:5000/
```

### 5. Run Automated Tests
```powershell
python -m unittest test_app.py
```
All 18 unit and integration tests will run and assert all functional criteria.
