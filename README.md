# 🏥 Medical Scheduling & Appointment Management System

A web-based **Medical Scheduling & Appointment Management System** developed using **Flask** that simplifies hospital scheduling and appointment management. The system enables administrators to manage doctors, departments, schedules, and appointments while allowing doctors to submit leave requests and patients to book appointments. It also automatically regenerates schedules when leave is approved to avoid scheduling conflicts.

---

## 📌 Table of Contents

- Features
- Technologies Used
- Project Structure
- Installation
- Usage
- Workflow
- Database Modules
- Screenshots
- Future Enhancements
- Author
- License

---

# ✨ Features

## 👨‍💼 Admin Module

- Secure Login
- Dashboard
- Manage Doctors
- Manage Departments
- Manage Doctor Availability
- Generate Doctor Schedules
- View Doctor Schedules
- Approve/Reject Leave Requests
- Monitor Appointments
- View Reports

---

## 👨‍⚕️ Doctor Module

- Secure Login
- View Assigned Schedule
- Apply for Leave
- Track Leave Status
- View Upcoming Appointments
- Manage Availability

---

## 👨‍👩‍👧 Patient Module

- Book Appointments
- Search Doctors by Department
- View Available Time Slots
- Select Appointment Date
- View Appointment Status

---

# 📅 Leave Management

The leave management module ensures smooth hospital operations by automatically handling doctor leave requests.

### When leave is approved:

- The doctor's schedule is updated.
- No schedule is generated during leave dates.
- Existing appointments are checked for conflicts.
- Conflicting appointments are identified.
- Appointments can be cancelled or rescheduled.
- Updated schedules are generated automatically.

---

# 📆 Schedule Generation

The scheduling engine automatically:

- Generates doctor schedules
- Supports Morning, Evening and Night shifts
- Prevents overlapping schedules
- Considers doctor availability
- Excludes approved leave dates
- Creates optimized daily schedules

---

# 💻 Technologies Used

## Backend

- Python
- Flask
- SQLAlchemy

## Frontend

- HTML5
- CSS3
- Bootstrap
- JavaScript

## Database

- SQLite / MySQL

---

# 📁 Project Structure

```
Medical-Scheduling-System/
│
├── app.py
├── config.py
├── requirements.txt
│
├── models/
│   ├── doctor.py
│   ├── patient.py
│   ├── appointment.py
│   ├── leave.py
│   ├── schedule.py
│   └── department.py
│
├── routes/
│   ├── admin.py
│   ├── doctor.py
│   ├── patient.py
│   └── schedule.py
│
├── templates/
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── screenshots/
│
├── database/
│
├── requirements.txt
│
└── README.md
```

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/medical-scheduling-system.git
```

```bash
cd medical-scheduling-system
```

---

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
```

Activate the environment:

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
```

```bash
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Configure the Database

Update your database configuration in `config.py` or `.env` (if applicable).

---

## 5. Run the Application

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

# 🚀 Usage

### Admin

- Login
- Add Departments
- Register Doctors
- Configure Availability
- Generate Doctor Schedules
- Approve Leave Requests
- Monitor Appointments

### Doctor

- Login
- View Schedule
- Apply for Leave
- View Leave Status

### Patient

- Browse Departments
- Select Doctor
- Choose Available Time Slot
- Book Appointment

---

# 🔄 System Workflow

1. Admin logs into the system.
2. Departments are created.
3. Doctors are added.
4. Doctor availability is configured.
5. Doctor schedules are generated automatically.
6. Patients book appointments.
7. Doctors submit leave requests.
8. Admin approves leave.
9. System regenerates schedules.
10. Appointment conflicts are detected and handled.
11. Updated schedules are displayed.

---

# 🗄️ Database Modules

- Doctor
- Patient
- Department
- Appointment
- Leave
- Schedule
- Availability

---

# 📷 Screenshots

## 🔐 Login Page

The login page provides secure authentication for Admin, Doctor, and Patient users.

![Login Page](screenshots/login.png)

---

## 📊 Admin Dashboard

The Admin Dashboard provides an overview of doctors, patients, appointments, and pending leave requests.

![Admin Dashboard](screenshots/admin_dashboard.png)

---

## 👨‍⚕️ Doctor Dashboard

The Doctor Dashboard allows doctors to view their schedules, appointments, and leave requests.

![Doctor Dashboard](screenshots/doctor_dashboard.png)

---

## 👤 Patient Dashboard

Patients can book appointments, view their appointments, and access hospital services.

![Patient Dashboard](screenshots/patient_dashboard.png)

---

## 🩺 Manage Doctors

The administrator can add, update, or remove doctor records and manage their details.

![Manage Doctors](screenshots/manage_doctors.png)

---

## 🏥 Manage Departments

Departments can be created and managed to organize doctors based on their specialties.

![Manage Departments](screenshots/manage_departments.png)

---

## 📅 Doctor Availability

Administrators configure doctor availability and assign working shifts.

![Doctor Availability](screenshots/doctor_availability.png)

---

## 🗓️ Generate Doctor Schedule

Schedules are generated automatically based on doctor availability and shift preferences.

![Generate Schedule](screenshots/generate_schedule.png)

---

## 📋 Doctor Schedule

Displays the generated schedules assigned to each doctor.

![Doctor Schedule](screenshots/doctor_schedule.png)

---

## 📆 Book Appointment

Patients can select a department, choose a doctor, and book an available appointment slot.

![Book Appointment](screenshots/book_appointment.png)

---

## 📄 Appointment List

Displays all scheduled appointments with their status and assigned doctors.

![Appointment List](screenshots/appointment_list.png)

---

## 📝 Leave Request

Doctors can submit leave requests by specifying leave dates and the reason.

![Leave Request](screenshots/leave_request.png)

---

## ✅ Leave Approval

Administrators review, approve, or reject leave requests submitted by doctors.

![Leave Approval](screenshots/leave_approval.png)

---

## 🔄 Schedule Regeneration

After leave approval, the system regenerates schedules and updates affected appointments automatically.

![Schedule Regeneration](screenshots/schedule_regeneration.png)

---

## 📈 Reports & Analytics

Provides reports and visual analytics for appointments, schedules, and hospital operations.

![Reports](screenshots/reports.png)

# 🔮 Future Enhancements

- Email Notifications
- SMS Notifications
- AI-Based Schedule Optimization
- Calendar Integration
- Role-Based Access Control
- Patient Reminder System
- Mobile Application
- Analytics Dashboard
- Multi-Hospital Support

---

# 👨‍💻 Author

**Vejandla Charan Tej**

B.Tech – Computer Science Engineering

---

# 📄 License

This project is developed for educational and academic purposes. Feel free to modify and use it for learning and research.
