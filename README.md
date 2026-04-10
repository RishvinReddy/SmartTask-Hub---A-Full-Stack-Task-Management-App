# 🚀 SmartTask Hub

A full-stack task management application built with the **MERN Stack** (MongoDB, Express.js, React, Node.js).

## ✨ Features

- 🔐 User Authentication (JWT — Register & Login)
- ✅ Full CRUD Task Management (Create, Read, Update, Delete)
- 🏷️ Task Priority Levels (Low / Medium / High)
- 📊 Task Status Tracking (Pending / In Progress / Completed)
- 📅 Due Date Support
- 🔍 Filter & Search Tasks
- 🌙 Premium Dark UI with Glassmorphism
- 📱 Fully Responsive (Mobile + Desktop)

## 🛠️ Tech Stack

| Layer      | Technology                        |
|------------|-----------------------------------|
| Frontend   | React.js (Vite), React Router, Axios |
| Styling    | Vanilla CSS (Glassmorphism)       |
| Backend    | Node.js, Express.js               |
| Database   | MongoDB + Mongoose                |
| Auth       | JWT + bcryptjs                    |
| Deployment | Vercel (Frontend) + Render (Backend) + MongoDB Atlas |

## 📁 Project Structure

```
SmartTask Hub/
 ├── server/               ← Node.js + Express backend
 │   ├── models/           ← Mongoose schemas (User, Task)
 │   ├── routes/           ← API routes (auth, tasks)
 │   ├── middleware/       ← JWT auth middleware
 │   ├── .env              ← Environment variables
 │   └── server.js         ← Entry point
 │
 └── client/               ← React frontend (Vite)
     ├── src/
     │   ├── pages/        ← Login, Register, Dashboard
     │   ├── components/   ← Navbar, TaskCard, Modal, etc.
     │   ├── context/      ← AuthContext
     │   └── api/          ← Axios config
     └── index.html
```

## 🚀 Getting Started (Local Development)

### Prerequisites
- Node.js v18+ and npm
- MongoDB Atlas account (free)

### Backend Setup
```bash
cd server
npm install
# Edit .env with your MongoDB URI and JWT secret
npm run dev
```

### Frontend Setup
```bash
cd client
npm install
# Edit .env with your backend API URL
npm run dev
```

## 🌐 Deployment

- **Frontend** → [Vercel](https://vercel.com)
- **Backend** → [Render](https://render.com)
- **Database** → [MongoDB Atlas](https://atlas.mongodb.com)

## 📄 License

MIT License — feel free to use and modify.
