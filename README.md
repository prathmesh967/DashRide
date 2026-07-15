# 🚖 DashRide – Smart Ride Booking Platform

DashRide is a **MERN-based real-time ride booking platform** that connects riders with nearby captains (drivers) using live location tracking and WebSockets. The platform features **real-time ride allocation**, **hybrid fare bidding**, **live GPS tracking**, and **safety-focused features** such as an SOS alert system and women-only ride option.

---

## 📌 Features

### 🚗 Real-Time Ride Booking
- Book rides by selecting pickup and destination locations.
- Real-time captain allocation using Socket.IO.
- Instant ride request notifications.

### 💰 Hybrid Fare Bidding
- Nearby captains place fare bids.
- Riders compare bids and choose their preferred captain.
- Dynamic pricing based on driver availability.

### 📍 Live Location Tracking
- Track captain's live location throughout the ride.
- Continuous location updates using WebSockets.
- Real-time route monitoring.

### 🚨 Emergency SOS
- One-click emergency button.
- Sends one of four predefined emergency messages.
- Shares the rider's current location for immediate assistance.

### 👩 Women-Only Ride
- Option to request women-only rides.
- Enhances safety and comfort for female passengers.

### 🔐 Secure Authentication
- JWT-based authentication.
- Password hashing using bcrypt.
- Role-based access for Riders and Captains.

### 📜 Ride History
- View completed rides.
- Track ride status and trip details.

---

# 🏗️ Tech Stack

## Frontend
- React.js
- Tailwind CSS

## Backend
- Node.js
- Express.js
- Socket.IO

## Database
- MongoDB
- Mongoose

## Authentication
- JWT
- bcrypt

## Other Technologies
- MongoDB Geospatial Indexing (2dsphere)
- REST APIs
- Geolocation API

---



# 🔧 Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/dashride.git
```

---

## Install Frontend

```bash
cd client
npm install
npm run dev
```

---

## Install Backend

```bash
cd server
npm install
npm start
```

---



This project is developed for educational and learning purposes.
