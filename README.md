# EduShare Hub

A full-stack study resource sharing platform built with React, Vite, Node.js, Express, MongoDB, and JWT authentication.

## Project overview

EduShare Hub enables students to browse, upload, bookmark, like, comment on, and rate study resources. The project includes:

- **Backend**: REST API with authentication, authorization, file upload, admin controls, and MongoDB persistence.
- **Frontend**: React + Vite client with routing, protected pages, resource browsing, profile management, and admin dashboard.

## Tech stack

- Frontend: React, Vite, React Router, Axios, React Toastify, Framer Motion
- Backend: Node.js, Express, MongoDB, Mongoose, JWT, Multer
- Dev tools: ESLint, Nodemon, Vite

## Repository structure

- `backend/` - Express API server
- `client/` - React application
- `backend/config/` - database connection
- `backend/controllers/` - request handlers
- `backend/middleware/` - auth, error handling, uploads, admin checks
- `backend/models/` - MongoDB schemas
- `backend/routes/` - API route definitions
- `client/src/` - React application source code
- `client/src/components/` - reusable UI components
- `client/src/pages/` - application pages
- `client/src/services/` - API service layer

## Features

- User registration and login
- JWT authentication and protected routes
- Resource upload with file handling
- Browse, search, filter, and view resources
- Like, bookmark, comment, rate, and report resources
- User profile and upload management
- Admin analytics, user management, and report review
- Dark mode, responsive UI, animations, and toast notifications

## Setup

### Prerequisites

- Node.js v18 or newer
- MongoDB running locally or reachable via connection string

### Backend setup

```bash
cd backend
npm install
npm run dev
```

The backend server listens on `http://localhost:5000` by default.

### Frontend setup

```bash
cd client
npm install
npm run dev
```

The frontend runs on `http://localhost:5173` by default.

## Environment variables

Create a `.env` file in `backend/` with values similar to the example below:

```bash
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/edusharehub
JWT_SECRET=your_jwt_secret
NODE_ENV=development
```

## Important commands

### Backend

- `npm run dev` - start backend with `nodemon`
- `npm start` - start backend with Node

### Frontend

- `npm run dev` - start React development server
- `npm run build` - build production assets
- `npm run preview` - preview production build
- `npm run lint` - run ESLint checks

## API base URL

The frontend expects the API at `/api`, which proxies to the backend during local development. Backend routes are mounted under:

- `/api/auth`
- `/api/resources`
- `/api/admin`
- `/api/users`

## Notes

- Uploaded files are served from `backend/uploads`
- Backend CORS policy allows `http://localhost:5173` and `http://localhost:3000`
- The client stores JWT tokens in `localStorage` and sends them on each request

## Additional documentation

- `backend/README.md` - backend-specific details
- `client/README.md` - frontend/Vite template information
