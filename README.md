# Siva Software Solutions — Management Portal

A role-based software company management portal with **Admin**, **Employee**, and **Client** roles.

## Tech Stack

- **Frontend:** React (Vite), React Router
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Mongoose)
- **Auth:** JWT (Bearer token), bcrypt for passwords

## Features

- **Authentication:** Email/password login, role-based access. First admin can be seeded; admin creates all other users.
- **Admin:** Dashboard stats, create/remove employees, create client companies, create services, approve/reject client service requests (approval creates a project), assign/unassign employees to projects, manage projects, messaging with employees and clients, edit profile.
- **Employee:** View assigned projects, update project status (cannot unassign themselves), message admin and clients, edit profile.
- **Client:** View projects, request new service, message admin and assigned employees, edit profile.
- **Messaging:** Simple messaging between Admin↔Employee, Admin↔Client, Client↔Employee (not real-time).
- **Service request flow:** Client requests service → Admin approves → Project is created.

## Project Structure

```
personal/
├── backend/          # Express API (MVC)
│   ├── config/       # DB connection
│   ├── controllers/  # Request handlers (auth, user, company, service, serviceRequest, project, message, dashboard)
│   ├── middleware/   # auth, requireRole
│   ├── models/       # Mongoose models
│   ├── routes/       # Route definitions → controllers
│   ├── server.js
│   └── seed.js
├── frontend/         # React app
│   └── src/
│       ├── context/
│       ├── pages/
│       ├── api.js
│       └── config.js
└── README.md
```

## Setup Instructions

### Prerequisites

- Node.js (v18+)
- MongoDB (local or Atlas connection string)

### 1. Clone and install

```bash
git clone <your-repo-url>
cd personal
```

### 2. Backend

```bash
cd backend
npm install
cp .env.example .env
# Edit .env: set MONGODB_URI and optionally JWT_SECRET, PORT
npm run seed    # Creates first admin + demo employee & client
npm run dev     # Or: npm start
```

Backend runs at `http://localhost:5000`.

### 3. Frontend

```bash
cd frontend
npm install
cp .env.example .env
# Edit .env: set VITE_API_URL=http://localhost:5000/api (if backend is not on 5000)
npm run dev
```

Frontend runs at `http://localhost:5173` (or the port Vite shows).

### 4. Database setup

- **Local MongoDB:** Install MongoDB and run it; use `MONGODB_URI=mongodb://localhost:27017/company-portal` in `.env`.
- **MongoDB Atlas:** Create a cluster, get connection string, and set `MONGODB_URI` in backend `.env`.

No migrations needed — Mongoose creates collections on first use. Run `npm run seed` in `backend` to create the initial admin and demo users.

## Test Login Credentials

After running `npm run seed` in the backend:

| Role     | Email                | Password    |
|----------|----------------------|-------------|
| Admin    | admin@siva.com       | admin123    |
| Employee | employee@siva.com    | employee123 |
| Client   | client@siva.com      | client123   |

## Screenshots

*(Add screenshots of Login, Admin Dashboard, Projects, and one of Employee/Client views before submission.)*

- Login page  
- Admin dashboard  
- Admin – Projects / Service requests  
- Employee – My Projects  
- Client – Request Service  

## Deployment

**Step-by-step guide:** see **[DEPLOYMENT.md](./DEPLOYMENT.md)** for full instructions.

- **Database:** MongoDB Atlas (free tier).
- **Backend:** Render (free) — set root directory to `backend`, add `MONGODB_URI` and `JWT_SECRET`. After deploy, run `npm run seed` to create admin/user accounts.
- **Frontend:** Vercel (free) — set root directory to `frontend`, add `VITE_API_URL` = `https://your-render-app.onrender.com/api`.
- The live frontend URL is your submission link; ensure the backend URL in `VITE_API_URL` has no trailing slash.

## API Overview

- `POST /api/auth/login` — Login (email, password)
- `GET /api/auth/me` — Current user (Bearer token)
- `GET/POST/PUT/DELETE /api/users` — Users (admin); `GET /api/users/messageable` — Users current user can message
- `GET/POST/PUT/DELETE /api/companies` — Client companies (admin)
- `GET/POST/PUT/DELETE /api/services` — Services (admin create; all read)
- `GET/POST /api/service-requests` — Service requests; `PATCH /:id/approve`, `/:id/reject` (admin)
- `GET/POST/PUT/DELETE /api/projects` — Projects; `PATCH /:id/assign` (admin)
- `GET /api/messages/conversations`, `GET /api/messages/with/:userId`, `POST /api/messages`
- `GET /api/dashboard/stats` — Admin dashboard stats

## License

MIT (or as required by your assignment).
