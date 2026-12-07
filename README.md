# GymEdge — Gym Management System

A full-stack web application for running a gym. It has three separate portals, for **members**, **trainers** and **administrators**, and covers memberships and payments, QR-code attendance, workout and diet plans, trainer schedules and salaries, plus a rule-based assistant called **FitBot**.

Built with **PHP, MySQL, HTML, CSS and JavaScript**, and runs locally on XAMPP.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![XAMPP](https://img.shields.io/badge/XAMPP-FB7A24?style=flat-square&logo=xampp&logoColor=white)

> Screenshots: add images of the member dashboard, admin dashboard and QR attendance screen to `docs/` and link them here.

## Features by role

### Members
- Register with a profile photo, log in and edit their profile.
- Browse membership plans, pay (simulated card / UPI checkout that records a transaction ID) and view renewal history.
- **Daily QR code for attendance.** A new QR is generated each day and shown at gym entry.
- Workout tracker, personal schedule, assigned diet chart, gym notices and tutorial videos.
- **FitBot**: a chat assistant that answers questions about the member's own membership, payments, attendance, diet chart, trainer schedule and notices by matching keywords and querying the database.

### Trainers
- Separate registration and login.
- **Scan member QR codes** with the device camera (`html5-qrcode`) to mark attendance.
- Manage training schedules, assign diet charts, view their own attendance and salary.

### Administrators
- Dashboard with a separate admin login.
- Manage members, membership plans, trainers and trainer specialities.
- Member and trainer attendance reports.
- Trainer salary records and salary payments.
- Workouts, workout types, tutorial videos (embedded links) and gym notices.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP (procedural, `mysqli` with prepared statements) |
| Database | MySQL / MariaDB (database name `gymedge`) |
| Frontend | HTML, CSS, vanilla JavaScript |
| QR codes | Generated with the qrserver.com API, scanned with `html5-qrcode` |
| Local server | XAMPP (Apache + MySQL) |

## Database overview

Main tables used by the application:

| Area | Tables |
|---|---|
| Accounts | `users` (members), `trainers`, `admins` |
| Memberships | `membership_plans`, `memberships`, `membership_payments` |
| Attendance | `attendance`, `trainer_attendance` |
| Training | `workouts`, `workout_types`, `exercises`, `trainer_schedule`, `specialities`, `videos` |
| Nutrition | `diet_charts`, `user_diet_custom` |
| Staff | `trainer_salary` |
| Communication | `notices`, `contact_messages`, `fitbot_chat` |

## Getting started

**Prerequisites:** [XAMPP](https://www.apachefriends.org/) (PHP 7.4 or later, MySQL/MariaDB).

1. Clone the project into XAMPP's web root:
   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/sachinpanchal1170-bhip/gym-management-system.git
   ```
2. Start **Apache** and **MySQL** from the XAMPP Control Panel.
3. Open phpMyAdmin (`http://localhost/phpmyadmin`), create a database named **`gymedge`**, and import `database/gymedge.sql`.
   > ⚠️ The SQL schema is not in the repository yet. See [Project status](#project-status).
4. Check the connection settings in `db.php` and `connection.php`. The defaults are XAMPP's `root` user with no password on `localhost`.
5. Visit `http://localhost/gym-management-system/`.

| Portal | URL |
|---|---|
| Member | `/login.php` |
| Trainer | `/trainer_login.php` |
| Admin | `/admin_login.php` |

## Project structure

```
gym-management-system/
├── assets/            # css, js, images
├── phpqrcode/         # bundled QR library (not used by the current QR flow)
├── uploads/           # member profile photos (runtime)
├── qrcodes/           # generated QR images (runtime)
├── db.php, connection.php
├── admin*.php, manage_*.php       # admin portal
├── trainer*.php, t_*.php          # trainer portal
├── login.php, register.php, profile.php, attendance.php, ...  # member portal
└── fitbot.php, fitbot_ui.php      # FitBot assistant
```

## Project status

> ⚠️ **Not production-ready.** This is an academic / learning project built and tested only on a local XAMPP setup. It has known security gaps in authentication, access control and input validation that are still being fixed. **Do not deploy it publicly or use it with real member data.**

- **Database schema:** not yet in the repository (see step 3 above).
- **Payments are simulated.** No payment gateway is integrated, and no real card or UPI data is processed.

## Roadmap

- Add the SQL schema with demo seed data.
- Security hardening: credential handling, role-based access checks on every page, CSRF protection and upload validation.
- One shared database connection file (merge `db.php` and `connection.php`).
- Real payment gateway integration (for example Razorpay test mode).

## Author

**Sachin Panchal**, Frontend Developer · [GitHub](https://github.com/sachinpanchal1170-bhip) · [LinkedIn](https://www.linkedin.com/in/sachin-panchal-a371802a8/)
