# Task Manager 📋

<p align="center"><img src="docs/banner.svg" width="100%" alt="Task Manager banner"/></p>

> A **MERN-stack** team task manager with role-based access, checklist-driven status, dashboards and Excel report export.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)

## ✨ Features

- 📊 **Dashboards**: admin and per-user views with pie and bar charts (Recharts)
- ✅ **Task management**: priority (Low / Medium / High), due dates, status (Pending / In Progress / Completed)
- 🔁 **Automatic status**: ticking checklist items updates the task status
- 👥 **Team collaboration**: assign a task to several users, track completion
- 📎 **Attachments**: attach links to tasks
- 📥 **Reports**: export tasks and per-user reports to Excel
- 🔐 **Role-based access**: admin-only create, delete, user list and exports
- 📱 **Responsive UI** with a sidebar navigation

## 📸 Screenshots

<p align="center"><img src="docs/shot-dashboard.jpg" width="100%" alt="Admin dashboard with task distribution donut, priority bar chart and recent tasks"/></p>

<table>
  <tr>
    <td align="center"><img src="docs/shot-tasks.jpg" width="420" alt="Task board with status tabs, progress bars and assignee avatars"/><br/><b>📋 Manage tasks</b><br/><sub>Status tabs, checklist progress, assignees</sub></td>
    <td align="center"><img src="docs/shot-team.jpg" width="420" alt="Team members with pending, in-progress and completed counts"/><br/><b>👥 Team members</b><br/><sub>Per-member workload at a glance</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="docs/shot-login.jpg" width="640" alt="Login screen"/><br/><b>🔐 Login</b></td>
  </tr>
</table>

<sub>Captured from the production build with fictional data (the API was mocked, no database needed).</sub>

## 🏗️ Architecture

```mermaid
flowchart LR
    U["👤 Admin / Member"] --> FE["React + Vite<br/>Tailwind · Axios · Recharts"]
    FE -->|REST + JWT| BE["Express API"]
    subgraph BE_["Backend"]
        BE --> MW["protect / adminOnly<br/>middleware"]
        MW --> CT["Controllers<br/>auth · users · tasks · reports"]
    end
    CT --- DB[("MongoDB<br/>User · Task")]
    CT --> UP["Multer uploads<br/>profile photos"]
    CT --> XL["ExcelJS<br/>report export"]
```

## 🔌 API

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Public |
| GET / PUT | `/api/auth/profile` | Authenticated |
| GET | `/api/users`, `/api/users/:id` | Admin / Authenticated |
| GET / POST | `/api/tasks` | Authenticated / Admin |
| GET / PUT / DELETE | `/api/tasks/:id` | Authenticated / Admin for delete |
| PUT | `/api/tasks/:id/status`, `/api/tasks/:id/todo` | Authenticated |
| GET | `/api/tasks/dashboard-data`, `/user-dashboard-data` | Authenticated |
| GET | `/api/reports/export/tasks`, `/export/users` | Admin |

## 🚀 Getting Started

```bash
# backend
cd backend
# create backend/.env with: PORT, MONGO_URI, JWT_SECRET, ADMIN_INVITE_TOKEN, CLIENT_URL
npm install && npm run dev

# frontend
cd frontend/Task-Manager
npm install && npm run dev
```

## 📁 Structure

```
backend/   controllers · models · routes · middlewares · config
frontend/  Task-Manager/src  (components, pages, layouts)
```

---

<p align="center">Built by <a href="https://github.com/Nayeemshaik29"><b>Shaik Nayeem Basha</b></a> · <a href="https://nayeem-shaik.vercel.app">Portfolio</a></p>
