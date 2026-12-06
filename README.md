# Attendance Management System

A complete Python (Flask) + SQLite web app where you can:

- Store student data in a **database** (SQLite — `attendance.db`)
- Add students **manually**
- **Bulk import** students by uploading an **Excel file**
- Take daily attendance (**Present / Absent / Late**)
- View and **export attendance reports** to Excel, filtered by class and date range
- **Admin login** + admin can add **teachers** who log in to take attendance

---

## 1) Install

You need Python 3.9+ installed. From the project folder, open a terminal and run:

```bash
cd attendance_management_system
pip install -r requirements.txt
```

(Optional — if you want to use a virtual environment)
```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## 2) Run

```bash
python app.py
```

The terminal will show two links:
- `http://127.0.0.1:5000` — for the computer running the app
- `http://<your-LAN-IP>:5000` — for **other devices (phone/laptop) on the same Wi-Fi/network**. Open that link on them and log in; many people can be logged in at the same time.

If other devices can't connect, allow Python / port 5000 through the firewall (Windows: "Allow an app through Windows Defender Firewall").

On first run, an `attendance.db` SQLite file is created automatically — all data (students, attendance) is stored there permanently.

---

## 3) Login

- **Admin** (one account, no registration): default username **admin**, password **admin123**. Change them near the top of `app.py` (`ADMIN_USERNAME`, `ADMIN_PASSWORD`) or with environment variables of the same names. Admin can use every page.
- **Teachers**: the admin opens the **Teachers** tab and adds just a **name and password** (min 6 characters). The teacher logs in with that name (case doesn't matter) and the password. The admin can also change a teacher's password or delete a teacher there. Teachers log in on the same login page and can **take attendance** and **view / download reports** (nothing else).
- 5 wrong attempts = 5 minute lockout. Sessions last 8 hours. Use **Log out** in the top bar.
- The app listens on all network interfaces (`0.0.0.0`) with debug off, so other devices on your network can log in. To restrict it to this computer only: `HOST=127.0.0.1 python app.py`. **Change the admin password** (`ADMIN_PASSWORD` env var) before sharing it on a network.

## 4) Usage

### Adding students
- **"Students" tab → "+ New Student"** — add students one at a time
- **"Excel Import" tab** — upload an Excel file (.xlsx/.xls) to add many students at once
  - The file must include these columns: **Name, Roll, Dept, Session** (optional: Phone)
  - Click "Download Sample Excel" to see the expected format

### Taking attendance
- **"Take Attendance" tab** — select a Dept, Session and date, mark each student Present/Absent/Late, then save
- Revisiting the same date reloads the existing entries so you can review or update them

### Reports
- **"Reports" tab** — select a Dept, Session and a date range (From–To) to see each student's Present/Absent/Late counts and attendance rate (%)
- Click **"Download Excel"** to export the report as an `.xlsx` file

---

## Project structure

```
attendance_management_system/
├── app.py                 # Flask application (all routes/logic)
├── requirements.txt        # Python dependencies
├── attendance.db           # SQLite database (auto-created on first run)
├── templates/               # HTML pages
│   ├── base.html
│   ├── index.html           # Dashboard
│   ├── students.html        # Student list
│   ├── add_student.html
│   ├── edit_student.html
│   ├── upload.html          # Excel import
│   ├── attendance.html      # Take attendance
│   └── reports.html         # Reports
├── static/
│   ├── css/style.css
│   └── js/script.js
└── uploads/                 # Uploaded Excel files are temporarily stored here
```

## Database schema

**students**: id, name, roll (unique), dept, session, phone, created_at
**attendance**: id, student_id (FK), date, status (Present/Absent/Late), dept, session, created_at — one entry per student per date (unique constraint).

## Notes

- This is a **local, single-computer** app — data is stored in a SQLite file. To use it across a network with multiple users, you would need to host it on a server and (optionally) migrate to PostgreSQL/MySQL.
- Change `app.secret_key` in `app.py` before using this in production.
