# Spark ERP

A college administration prototype with 14 modules and separate views for students, staff, administrators and super administrators.

## The problem

Colleges often use separate tools for admissions, fees, exams and campus services. This prototype shows them in one interface.

## Features

It has 14 modules: admissions, attendance, exams, results, fees, payroll, library, hostel, transport, placement, documents, assets, support tickets and analytics. Students, staff, administrators and super administrators each get a different view.

## Tech stack

| Layer | Technology |
|---|---|
| Interface | React 18, Vite, Tailwind CSS, Framer Motion |
| Routing and charts | React Router 6, Recharts |
| State | Zustand, saved in browser storage |
| Deployment | Vercel configuration |

## How it works

Each module has its own pages and routes. Shared stores hold the data, so a new admission changes the dashboard counts immediately. Dashboard totals are calculated from the records instead of being stored separately.

## Run locally

You need Node.js.

```sh
npm ci
npm run dev
```

Open `http://localhost:2020`. To start in a particular role:

| Command | Role | Port |
|---|---|---|
| `npm run student` | Student | 2020 |
| `npm run staff` | Staff | 2021 |
| `npm run admin` | Administrator | 2022 |
| `npm run superadmin` | Super administrator | 2023 |

Each port keeps its own data. To compare roles on the same data, stay on one port and change `?role=` in the address. `npm run build` creates the production version.

## Try it

1. Open the administrator view and go to Admissions, then Applications.
2. Add an application with made-up details.
3. Check that the dashboard count changes, then reload the page to see that the data is still there.

## Folder structure

| Path | Contents |
|---|---|
| `src/App.jsx` | Routes |
| `src/store/` | Shared data, saved in the browser |
| `src/data/` | Sample data |
| `src/pages/` | Dashboards and role pages |
| `src/admissions/, src/fees/, src/exams/ and others` | One folder per module |

## Current limits

It is a front-end prototype with sample data. There is no server, database or real login. The next step would be an API that enforces the roles.

## More information

- [PROJECT_REPORT.md](PROJECT_REPORT.md)
