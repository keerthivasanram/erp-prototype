# Spark ERP · Campus portal prototype

**[Project report · Spark ERP · College administration](PROJECT_REPORT.md)**

Spark ERP lets students, staff and administrators explore the same college processes from different roles. It covers admissions, attendance, exams, results, fees and campus services in a React interface.

## Run locally

With Node.js and npm installed, run these commands from the repository root.

```sh
npm ci
npm run dev
```

Open [localhost:2020](http://localhost:2020). For a specific starting view, choose one of the scripts below instead of running the default server.

| Command | Role | Port |
| --- | --- | --- |
| `npm run student` | Student | 2020 |
| `npm run staff` | Staff | 2021 |
| `npm run admin` | Administrator | 2022 |
| `npm run superadmin` | Super administrator | 2023 |

## Walk through an admission

1. Open the administrator view and navigate to Admissions → Applications.
2. Use the new application form with fictional student details. Return to the list and open the application.
3. Explore verification, merit lists, seat allocation and fee collection. These screens show the decisions that follow application intake.

## How state works

[App.jsx](src/App.jsx) defines the routes. [The shared Zustand store](src/store/erpStore.js) persists users, requests, notifications and audit entries in browser local storage. [Domain stores](src/store/) separate admissions, exams, fees and results.

Different ports have separate browser storage. To compare roles against the same local data, keep the same port and change the `?role=` query parameter. Role selection is a demo feature. Use sample records only.

## Build and preview

Run `npm run build` to produce the Vite bundle, then `npm run preview` to serve it locally. Stop any development server using port 2020 first.
