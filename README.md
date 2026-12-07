<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Task Manager: a card moves across a board from Pending to In Progress to Completed.">
  </picture>
</p>

A team task manager built with the MERN stack. Admins create tasks and assign them to members, members tick off a checklist, and the task's progress and status follow the checklist. Both roles get a dashboard, and admins can export reports to Excel.

![React](https://img.shields.io/badge/React-19-0B3B2E?logo=react&logoColor=FDE047)
![Vite](https://img.shields.io/badge/Vite-6-0B3B2E?logo=vite&logoColor=FDE047)
![Tailwind](https://img.shields.io/badge/Tailwind-4-0B3B2E?logo=tailwindcss&logoColor=60A5FA)
![Express](https://img.shields.io/badge/Express-4-0B3B2E?logo=express&logoColor=60A5FA)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-0B3B2E?logo=mongodb&logoColor=60A5FA)

<p align="center"><img src="docs/shot-dashboard.jpg" width="100%" alt="Admin dashboard with task distribution donut, priority bar chart and recent tasks"/></p>

## What it does

- **Roles.** A new account is a member. Sign up with the admin invite token (`ADMIN_INVITE_TOKEN` on the server) to become an admin.
- **Tasks.** Title, description, priority (Low, Medium, High), status (Pending, In Progress, Completed), due date, attachment links, assignees and a to-do checklist.
- **Checklist drives progress.** Ticking items recomputes `progress` as a percentage, and a task whose items are all checked is marked completed.
- **Dashboards.** Admins see totals, a status donut, a priority bar chart and recent tasks. Members see the same for their own tasks.
- **Reports.** Admins download an Excel file of tasks, or a per-user task report (built with ExcelJS).
- **Profile photos** are uploaded with Multer to `backend/uploads`.

<table>
  <tr>
    <td align="center"><img src="docs/shot-tasks.jpg" width="420" alt="Task board with status tabs, progress bars and assignee avatars"/><br/><b>Manage tasks</b></td>
    <td align="center"><img src="docs/shot-team.jpg" width="420" alt="Team members with pending, in-progress and completed counts"/><br/><b>Team members</b></td>
  </tr>
</table>

<sub>Screenshots use fictional data from a mocked API.</sub>

## Architecture

```mermaid
flowchart LR
    U["Admin or member"] --> FE["React + Vite<br/>Tailwind, Axios, Recharts"]
    FE -->|"REST + JWT"| BE["Express API :5000"]
    BE --> MW["protect and adminOnly<br/>middleware"]
    MW --> CT["Controllers<br/>auth · users · tasks · reports"]
    CT --- DB[("MongoDB<br/>User, Task")]
    CT --> UP["Multer<br/>profile photos"]
    CT --> XL["ExcelJS<br/>reports"]
```

## API

All routes are under `/api`. "Admin" means the `adminOnly` middleware.

| Method | Path | Who |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | anyone |
| GET, PUT | `/auth/profile` | signed in |
| POST | `/auth/upload-image` | anyone (used during sign-up) |
| GET | `/users` | admin |
| GET | `/users/{id}` | signed in |
| GET | `/tasks` | signed in (admin sees all, a member sees assigned tasks) |
| POST | `/tasks` | admin |
| GET, PUT | `/tasks/{id}` | signed in |
| DELETE | `/tasks/{id}` | admin |
| PUT | `/tasks/{id}/status`, `/tasks/{id}/todo` | signed in |
| GET | `/tasks/dashboard-data`, `/tasks/user-dashboard-data` | signed in |
| GET | `/reports/export/tasks`, `/reports/export/users` | admin |

## Run it locally

You need Node.js and a MongoDB database.

```bash
# backend
cd backend
# create backend/.env with: PORT, MONGO_URI, JWT_SECRET, ADMIN_INVITE_TOKEN, CLIENT_URL
npm install
npm run dev          # nodemon on PORT, default 5000

# frontend
cd frontend/Task-Manager
npm install
npm run dev
```

## Things to know

- **The frontend calls a hosted backend.** `src/utils/axiosInstance.js` has the base URL `https://task-manager-backend-2dy0.onrender.com` hard-coded and ignores `BASE_URL` in `apiPaths.js` (`http://localhost:8000`). Change it to point at your own server.
- **`PrivateRoute` does not check anything.** It always renders its children, so the admin and user pages open without a login or role check. The `/user/*` routes also list `admin` as the allowed role. The API itself is protected by the `protect` and `adminOnly` middleware.
- **`backend/.env` and seven uploaded images in `backend/uploads` are committed.** Rotate the secrets in that file and remove the images from the repository.

## Project structure

```
backend/
├── controllers/   auth, user, task, report
├── models/        User, Task
├── routes/        auth, users, tasks, reports
├── middlewares/   protect and adminOnly, uploads
└── server.js
frontend/Task-Manager/src/   pages (Admin, User, Auth), components, context, routes, utils
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
