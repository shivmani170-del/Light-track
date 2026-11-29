# LightTrack – Smart Streetlight Fault Reporting & Management System

**LightTrack** is a full-stack Smart City web application built with **Python Flask**, **SQLite**, **Bootstrap 5**, **Leaflet.js (OpenStreetMap)**, and **Chart.js**. Citizens can report faulty, flickering, or damaged streetlights with photo evidence and GPS coordinates, and municipal administrators can dispatch maintenance staff, track resolution timelines, analyze fault hotspots, and export reports.

---

## Features

- **Citizen Portal**
  - Hero dashboard with live citywide streetlight statistics (`Total Reports`, `Resolved`, `Pending`), recent issues feed, and interactive Leaflet fault map.
  - **Report a Streetlight Fault**: Full validation, drag-and-drop image upload (PNG/JPG/JPEG/WEBP up to 5 MB), automatic browser Geolocation API detection, manual interactive Leaflet map pin adjustment, unique Complaint ID receipt (`LT-2026-XXXX`).
  - **Complaint Tracking System**: Search by Complaint ID to view visual timeline progress (`Submitted` -> `Under Review` -> `Assigned` -> `In Progress` -> `Resolved` / `Rejected`), photo evidence, GPS map, assigned technician details, and audit history.
- **Admin Dashboard**
  - Protected via Flask session authentication & hashed passwords.
  - Configured primary administrator: **Shivmani Santosh** (`SS` avatar) in [`config.py`](config.py).
  - Colorful statistics cards, complaint filtering/search, photo lightbox & GPS mini-map inspection, status/staff assignment updates, deletion with confirmation dialog, and CSV export.
  - Interactive citywide fault map with status-colored pins and area hotspot ranking.
  - Analytics charts (Complaints Over Time, Resolved vs Pending, Area-wise Distribution, Top Fault Categories).
  - Maintenance Staff Management & live in-app notification center.
  - Responsive layout with Light/Dark mode toggle.

---

## Project Structure

```text
c:\project\
├── app.py                   # Flask routes, REST APIs, validation & CSV export
├── config.py                # Central configuration (ADMIN_NAME, upload limits, paths)
├── db.py                    # SQLite connection & parameterized query helpers
├── init_db.py               # Database schema creation & sample data seeding
├── requirements.txt         # Python dependencies
├── lighttrack.db            # SQLite database (auto-created by init_db.py / app.py)
├── static/
│   ├── css/style.css        # Custom LightTrack design system & dark mode
│   ├── js/
│   │   ├── main.js          # Theme toggle, toasts, confirmation dialog, notifications
│   │   ├── citizen.js       # Citizen map, Geolocation API, map picker & upload preview
│   │   ├── track.js         # Complaint tracking map & search redirect
│   │   └── admin.js         # Admin SPA tabs, Chart.js, Leaflet fault map & CRUD
│   └── uploads/complaints/  # Uploaded streetlight photos & seeded samples
└── templates/
    ├── base.html
    ├── index.html
    ├── report.html
    ├── track.html
    ├── admin_login.html
    └── admin_dashboard.html
```

---

## Local Installation & Setup

1. **Create and activate a virtual environment (optional but recommended)**

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

2. **Install Python dependencies**

   ```powershell
   pip install -r requirements.txt
   ```

3. **Initialize the SQLite database (with realistic sample data)**

   ```powershell
   python init_db.py
   ```

4. **Run the Flask application**

   ```powershell
   python app.py
   ```

5. **Open in your browser**
   - Citizen Portal: `http://127.0.0.1:5000`
   - Report a Fault: `http://127.0.0.1:5000/report`
   - Track Complaint: `http://127.0.0.1:5000/track`
   - Admin Login: `http://127.0.0.1:5000/admin/login`

---

## Default Administrator Credentials

- **Administrator Name**: `Shivmani Santosh` (initials: `SS`)
- **Username**: `shivmani.santosh` (or email `admin@lighttrack.gov`)
- **Password**: `Admin@123`

> **Configuration Note:** To change the default administrator identity, update `ADMIN_NAME` in [`config.py`](config.py) (or set the `LIGHTTRACK_ADMIN_NAME` environment variable before initializing a fresh database). Existing database records are preserved across restarts.
