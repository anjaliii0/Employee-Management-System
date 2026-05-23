# Employee Management System (EMS)

A minimal Employee Management System with backend (Node/Express) and frontend (React + Vite).

## Features

- User authentication (login/register)
- Task management
- Real-time chat/messages

## Tech Stack

- Backend: Node.js, Express, MongoDB (Mongoose)
- Frontend: React, Vite, Axios

## Quick Start

Backend

```bash
cd backend
npm install
# start server (if package.json defines a start script)
npm start
# or run directly
node server.js
```

Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the frontend in your browser (Vite usually serves at http://localhost:5173).

## Environment

- Create a `.env` in `backend/` with the necessary variables (e.g. `MONGO_URI`, `JWT_SECRET`).
