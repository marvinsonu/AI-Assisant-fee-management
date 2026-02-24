# College Fees Management System (Admin Only, No Database)

A complete responsive full-stack web application for managing college student fees with in-memory storage.

## Tech Stack
- Frontend: HTML, CSS, JavaScript (Vanilla)
- Backend: Node.js + Express
- Auth: JWT token-based login (no DB)
- Storage: In-memory arrays/objects (dummy data)
- Reports: JSON summary + CSV (Excel-compatible) + PDF

## Default Admin Login
- Username: `admin`
- Password: `admin123`

You can override using environment variables:
- `ADMIN_USER`
- `ADMIN_PASS`
- `JWT_SECRET`
- `PORT`

## Folder Structure
```text
AI assisant fee management/
├─ backend/
│  ├─ data/
│  │  └─ store.js
│  ├─ middleware/
│  │  └─ auth.js
│  ├─ routes/
│  │  ├─ auth.js
│  │  ├─ fees.js
│  │  ├─ reminders.js
│  │  ├─ reports.js
│  │  └─ students.js
│  ├─ package.json
│  └─ server.js
├─ frontend/
│  └─ public/
│     ├─ css/
│     │  └─ styles.css
│     ├─ js/
│     │  ├─ api.js
│     │  ├─ auth.js
│     │  └─ dashboard.js
│     ├─ dashboard.html
│     └─ index.html
└─ README.md
```

## Features Implemented
1. Secure admin login with JWT (no database)
2. Responsive dashboard (desktop + mobile)
3. Student CRUD (add, edit, delete)
4. Student types: Day Scholar and Hostel
5. Automatic fee amount by student type
6. Monthly fee tracking with paid/pending status
7. Reminder queue with simulated send action
8. Search and filter students
9. Report generation (summary)
10. Export report as CSV (Excel-compatible) and PDF
11. Sidebar navigation, validation, and loading overlays

## REST API Endpoints
Base URL: `http://localhost:5000/api`

### Auth
- `POST /auth/login`

### Dashboard
- `GET /dashboard/stats?month=MM&year=YYYY`

### Students
- `GET /students?month=MM&year=YYYY&search=&type=&status=`
- `POST /students`
- `PUT /students/:id`
- `DELETE /students/:id`

### Fees
- `GET /fees?month=MM&year=YYYY`
- `POST /fees/status`

### Reminders
- `GET /reminders/pending?month=MM&year=YYYY`
- `POST /reminders/send`

### Reports
- `GET /reports/summary?month=MM&year=YYYY`
- `GET /reports/export/excel?month=MM&year=YYYY`
- `GET /reports/export/pdf?month=MM&year=YYYY`

All non-auth endpoints require `Authorization: Bearer <token>`.

## How to Run in VS Code (Step-by-Step)
1. Open project folder in VS Code.
2. Open terminal in VS Code.
3. Go to backend folder:
   ```bash
   cd backend
   ```
4. Install dependencies:
   ```bash
   npm install
   ```
5. Start server:
   ```bash
   npm start
   ```
6. Open browser:
   ```text
   http://localhost:5000
   ```
7. Login with default admin credentials.

## Module Explanation
- `backend/server.js`:
  - App bootstrap, middleware setup, route mounting, static frontend hosting.
- `backend/data/store.js`:
  - In-memory data, fee structure logic, monthly fee tracking, report/reminder helpers.
- `backend/middleware/auth.js`:
  - JWT token verification middleware.
- `backend/routes/*.js`:
  - REST API modules for auth, students, fees, reminders, reports.
- `frontend/public/index.html` + `js/auth.js`:
  - Admin login UI and authentication handling.
- `frontend/public/dashboard.html` + `js/dashboard.js`:
  - Main admin dashboard UI, CRUD operations, fee updates, reminder and report actions.
- `frontend/public/js/api.js`:
  - Reusable API request wrapper with auth header handling.
- `frontend/public/css/styles.css`:
  - Responsive design, modern layout, forms, tables, modals, animations.

## Notes
- Data is stored in memory only; restarting server resets records.
- No MySQL, MongoDB, or any external database is used.
- CSV export opens in Excel and spreadsheet apps.
