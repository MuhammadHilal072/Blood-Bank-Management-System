# Blood Bank Management System

A front-end demo for donor registration, blood inventory, and blood requests, plus a separate relational database schema for a blood bank.

**Live demo:** https://muhammadhilal072.github.io/Blood-Bank-Management-System/

## Overview

This project has two independent parts:

1. **Web demo** (`index.html`, `style.css`, `script.js`) — a single-page app built with plain HTML, CSS, and JavaScript. All data is stored in the browser with `localStorage`. There is no server and no database behind the demo.
2. **Database design** (`blood_bank_schema.sql`) — a MySQL schema with 16 tables that models the people, staff, blood units, and operations of a blood bank, with fictional sample data.

The two parts are not connected. The SQL schema is a database-design exercise; the web demo does not read from or write to it.

## Features

### Web demo

- **Donor registration** — register a donor with full name, age, gender, blood group, phone, and last donation date. Donors under 16 are rejected. Registered donors appear in a table and can be deleted individually or cleared all at once.
- **Blood inventory** — track units for all 8 blood groups (A+, A-, B+, B-, O+, O-, AB+, AB-). Add units through the form, or remove one unit at a time with the "Use 1" button.
- **Blood requests** — record a request with patient name, blood group, units requested, and contact. If enough units are in stock, the request is marked **Fulfilled** and the units are deducted from inventory; otherwise it is marked **Pending**. Requests are listed in a history table, newest first.
- **Persistence** — donors, inventory, and requests are saved in `localStorage`, so they survive a page refresh in the same browser.
- **Responsive layout** — the hero and navigation adapt to smaller screens through CSS media queries.

### Database design

The schema creates a `BloodBankDB` database with 16 tables:

| Area | Tables |
| --- | --- |
| People | `PERSON`, `DONOR`, `DONOR_PHONE`, `PATIENT` |
| Staff | `STAFF`, `DOCTOR`, `TECHNICIAN`, `RECEPTIONIST` |
| Blood | `BLOOD_TYPE`, `BLOOD_COMPATIBILITY`, `BLOOD_UNIT`, `STORAGE_UNIT` |
| Operations | `DONATION`, `BLOOD_REQUEST`, `TRANSFUSION`, `HOSPITAL` |

It also includes sample `INSERT` statements for every table. All sample data is fictional.

## Tech Stack

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure and forms (`index.html`) |
| CSS3 | Styling and responsive layout (`style.css`) |
| JavaScript (vanilla) | Demo logic and `localStorage` persistence (`script.js`) |
| SVG | Hero illustration (`hero.svg`) |
| SQL (MySQL) | Relational schema and sample data (`blood_bank_schema.sql`) |
| GitHub Pages | Hosting for the live demo |

## Project Structure

```text
Blood-Bank-Management-System/
├── index.html              # Single-page demo: donor, inventory, and request sections
├── style.css               # Styles and responsive layout
├── script.js               # Demo logic using localStorage
├── hero.svg                # Hero illustration
├── blood_bank_schema.sql   # MySQL schema (16 tables) with sample data
├── .gitignore
└── README.md
```

## Prerequisites

- **Web demo:** any modern web browser. No installation or build step is needed.
- **Database schema (optional):** MySQL Server or MySQL Workbench, if you want to run the SQL file.

## Getting Started / How to Run

### Web demo

Open the live demo: https://muhammadhilal072.github.io/Blood-Bank-Management-System/

Or run it locally:

```bash
git clone https://github.com/MuhammadHilal072/Blood-Bank-Management-System.git
cd Blood-Bank-Management-System
```

Then open `index.html` in your browser. No server or install step is required.

To reset the demo data, run `resetDemo()` in the browser console and confirm.

### Database schema

Run `blood_bank_schema.sql` in MySQL or MySQL Workbench. The script creates the `BloodBankDB` database, creates all 16 tables, and inserts the sample data:

```bash
mysql -u root -p < blood_bank_schema.sql
```

## Notes & Limitations

- The web demo is a **front-end demo only**. Data is stored in your own browser via `localStorage`; it is never sent anywhere, is not shared between browsers or devices, and is lost if browser storage is cleared. Please do not enter real personal information.
- The web demo and the SQL schema are **separate and not connected**. There is no backend, API, or database integration in this repository.
- There is no authentication, no donor search, and no blood-compatibility checking in the web demo. Compatibility is modeled only in the SQL schema (`BLOOD_COMPATIBILITY`).
- The sample data in `blood_bank_schema.sql` is fictional and meant for learning and testing the schema.

## Future Improvements

- Connect the front end to the database with a Node.js and Express backend and a MySQL database.
- Add donor search by blood group and check compatibility before fulfilling a request.
- Add form validation for phone numbers and donation eligibility (for example, time since last donation).

## Author

**Muhammad Hilal**

- GitHub: https://github.com/MuhammadHilal072
- LinkedIn: https://www.linkedin.com/in/muhammad-hilal-376197359/
