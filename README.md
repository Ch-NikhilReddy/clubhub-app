# ClubHub

A club management platform for organizing events, forming teams, and tracking member activity. Members can register for events, vote on proposals, and request to join teams. Admins approve events and teams, and see analytics.

The full project lives in [`Clubb/`](./Clubb). See [Clubb/README.md](./Clubb/README.md) for the detailed feature and API notes, and [Clubb/DEPLOYMENT.md](./Clubb/DEPLOYMENT.md) for hosting.

## Features

- **Authentication:** registration and login with JWT, and role-based access for admins and members
- **Events:** create, vote on, approve, and register for events, with photo uploads after an event is completed
- **Teams:** create teams, request to join, and approve or reject join requests
- **Analytics:** admin-only statistics
- **Profiles:** profile details and avatar uploads stored on Cloudinary

## Tech Stack

- **Backend:** Node.js, Express 5, MongoDB with Mongoose, JWT, bcrypt, Multer, and Cloudinary
- **Frontend:** React (in `Clubb/club_frontend`)

## Project Structure

```
Clubb/
  Club_backend/   Express API: routes, models, middleware, and config
  club_frontend/  React client
```

## Getting Started

### Backend

```bash
cd Clubb/Club_backend
npm install
```

Create a `.env` file in `Clubb/Club_backend` (a template is in `.env.example`):

| Variable | Description |
| --- | --- |
| `MONGO_URL` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign login tokens |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `CORS_ORIGIN` | Frontend origin allowed by CORS (defaults to `http://localhost:3000`) |
| `PORT` | Server port (defaults to `4000`) |

Start the server:

```bash
npm run dev      # development, restarts on changes
npm start        # production
```

A health check is available at `GET /health`.

### Frontend

```bash
cd Clubb/club_frontend
npm install
npm run dev
```

## API Overview

| Base path | Purpose |
| --- | --- |
| `/api/users` | Register, log in, view and update your profile |
| `/api/events` | List, create, vote on, approve, register for, and complete events |
| `/api/teams` | Create teams, request to join, and approve or reject requests |
| `/api/analytics` | Admin statistics |

Routes that change data require a JWT. Admin-only routes also check the user's role.
