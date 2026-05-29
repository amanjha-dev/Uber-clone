# Uber Clone

A full-stack ride-hailing clone with React/Vite frontend and Express/MongoDB backend. The project includes user and captain authentication, ride requests, real-time socket support, and interactive ride tracking.

## Project Structure

- `Backend/` - Express API server with routes, controllers, models, authentication, and socket support.
- `frontend/` - React + Vite client application with pages for users and captains.

## Features

- User signup/login and captain signup/login
- Ride creation, acceptance, and status tracking
- Real-time updates via Socket.io
- Map and location-based ride flow
- Protected routes for authenticated users and captains

## Requirements

- Node.js 18+ recommended
- npm
- MongoDB instance

## Backend Setup

1. Open a terminal in `Backend/`
2. Install dependencies:

```bash
cd Backend
npm install
```

3. Create a `.env` file in `Backend/` with values like:

```env
DB_CONNECT=mongodb://localhost:27017/your-db-name
JWT_SECRET=your_jwt_secret
PORT=3000
```

4. Start the backend server:

```bash
npm start
```

The backend listens on `PORT` or `3000` by default.

## Frontend Setup

1. Open a terminal in `frontend/`
2. Install dependencies:

```bash
cd frontend
npm install
```

3. Start the frontend dev server:

```bash
npm run dev
```

4. Open the local Vite URL shown in the terminal (usually `http://localhost:5173`).

## How to Use

- Register or login as a user to request rides.
- Register or login as a captain to accept and manage rides.
- The app uses socket communication for live ride updates.

## Notes

- The backend uses `process.env.DB_CONNECT` for MongoDB and `process.env.JWT_SECRET` for JWT signing.
- Adjust ports and endpoints as needed in the frontend if your backend runs on a custom host.

## Folder Overview

### Backend

- `app.js` - Express app setup
- `server.js` - HTTP server with socket initialization
- `socket.js` - Socket.io setup
- `controllers/` - Request handlers
- `routes/` - API routes
- `models/` - Mongoose models
- `middlewares/` - Auth middleware
- `db/db.js` - MongoDB connection

### Frontend

- `src/App.jsx` - Main application and routing
- `src/pages/` - User and captain pages
- `src/components/` - UI components for ride flow
- `src/context/` - Context providers for auth and sockets

## License

This project is provided as-is.
