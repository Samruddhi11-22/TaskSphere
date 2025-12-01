# TaskSphere 

A full-stack MERN task manager built with MongoDB, Express, React, and Node.js. Users can sign up, log in, create and manage tasks, and schedule email reminders using Agenda + Nodemailer.

## Features

* **Authentication**: signup, login, JWT sessions
* **Task CRUD**: add, edit, delete, view
* **Reminders**: schedule email notifications at a selected date/time
* **Agenda job queue** with persistence in MongoDB
* **Email notifications** using Nodemailer
* **Responsive UI** with theme toggle (light/dark)

## Tech Stack

* **Backend**: Node.js, Express, Mongoose, Agenda, Nodemailer, JWT
* **Frontend**: React 18, Redux + Thunk, React Router, Tailwind CSS
* **Database**: MongoDB

## Prerequisites

* Node.js 18+ installed
* MongoDB (Local or Atlas)
* Gmail SMTP App Password
* Git (optional)

## Repository Structure

```
backend/
  app.js
  controllers/
  models/
  routes/
  utils/
frontend/
  public/
  src/
  package.json
package.json
```

## Environment Variables (Backend)

Create a `.env` file inside the `backend` folder:

```
PORT=5000
MONGO_URI=mongodb://localhost:27017/tasksphere
JWT_SECRET=replace_with_strong_secret

# SMTP (Gmail Example)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password

CLIENT_URL=http://localhost:3000
```

## Frontend Proxy

`frontend/package.json` contains:

```
"proxy": "http://127.0.0.1:5000"
```

This allows the frontend to call backend `/api` endpoints during development.

## Installation & Setup

### Backend

```
cd backend
npm install
npm run dev
```

Backend runs at: **[http://localhost:5000](http://localhost:5000)**

### Frontend

```
cd frontend
npm install
npm start
```

Frontend runs at: **[http://localhost:3000](http://localhost:3000)**

## Backend API Endpoints

* POST `/api/auth/signup`
* POST `/api/auth/login`
* GET `/api/tasks`
* GET `/api/tasks/:taskId`
* POST `/api/tasks`
* PUT `/api/tasks/:taskId`
* DELETE `/api/tasks/:taskId`
* GET `/api/profile`

## Frontend Pages

* `/` — Home / Dashboard
* `/signup` — User Signup
* `/login` — User Login
* `/tasks/add` — Add new task
* `/tasks/:taskId` — Edit task

## Useful Scripts

### Root

* `npm run dev` — runs backend & frontend
* `npm run dev-server` — backend only
* `npm run dev-client` — frontend only
* `npm run install-all` — installs all dependencies

### Backend

* `npm run dev` — nodemon server
* `npm start` — production server

### Frontend

* `npm start` — React dev server
* `npm run build` — production build

## Troubleshooting

### Ports in use

Backend: kill old Node process:

```
taskkill /F /IM node.exe /T
```

Frontend: CRA automatically switches port.

### SMTP Issues

* Use correct Gmail App Password
* Ensure SMTP settings match your provider

### Blank Screen

* Hard refresh (Ctrl+Shift+R)
* Make sure backend is running

## Contact

**Name:** Samrudhi S K
**Project:** TaskSphere
