
# DashRide — Ride Booking Platform

Lightweight full-stack ride-hailing demo built with React (Vite) and Node/Express + MongoDB. Implements user/captain authentication, realtime ride requests via Socket.IO, and map-based fare calculations.

**This README**: quick setup, minimal file layout, and run commands.

**Security note**: never commit real secrets. Replace placeholder values in `Backend/.env` and `frontend/.env` with your own keys.

---

**Quick Links**
- **Frontend**: [frontend](frontend)
- **Backend**: [Backend](Backend)

---

**Short Project Layout**

```
DashRide-main/
├─ Backend/           # Express API, Socket.IO, Mongoose models
│  ├─ controllers/
│  ├─ services/
│  ├─ models/
│  ├─ routes/
│  ├─ app.js
│  └─ server.js
├─ frontend/          # Vite + React SPA
│  ├─ src/
│  ├─ public/
│  └─ vite.config.js
├─ .gitignore
└─ README.md
```

---

**Prerequisites**
- Node.js v16+ and npm
- MongoDB (Atlas or local)

---

**Backend — env template**
Create `Backend/.env` (do NOT commit this file):

```env
# MongoDB connection string (replace with your credentials/URI)
DB_CONNECT=your_mongodb_connection_string

# JWT secret for signing tokens
JWT_SECRET=your_jwt_secret



# Server port (optional)
PORT=4000
```


---

**Frontend — env template**
Create `frontend/.env`:

```env
VITE_BASE_URL=http://localhost:4000
```

---

**Install & Run**

Start backend:
```bash
cd Backend
npm install
node server.js
```

Start frontend (dev):
```bash
cd frontend
npm install
npm run dev
```

Build frontend for production:
```bash
cd frontend
npm run build
```

Access the app:
- Frontend: http://localhost:5173
- Backend API: http://localhost:4000

---


---
