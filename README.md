# MoveNMuse

Move N Muse is a full-stack web platform for discovering, booking and managing dance and music classes. It covers course and session scheduling, room hire, bookings and online payments, built for small studios. Developed as a UTS team project (2025).

**My contribution (Jiayu Dai):** I owned the **Course and Instructor** features end to end: the Express APIs, the Mongoose models, the React pages and the API tests.

## My Features

- **22 RESTful endpoints** across courses, course sessions, course bookings and instructors
- **Course management:** list, filter and view courses, plus create, update and delete
- **Course sessions:** schedule sessions, book a seat and cancel a seat, with seat counts kept in sync
- **Course booking:** book a course, list a user's bookings and cancel a booking
- **Instructor management:** add, edit, view and disable instructors
- **Access control:** course updates require a valid JWT and the `staff` role
- **Staff pages in React:** course list and detail, course, session and instructor forms, and staff management pages
- **API tests:** Jest and Supertest against an in-memory MongoDB (`mongodb-memory-server`)
- **CI:** helped set up the Azure Pipelines builds and reworked the dev and main pipeline configs

## Tech Stack

| Area | Tools |
|---|---|
| Frontend | React (Vite), Redux Toolkit, React Router, Tailwind CSS |
| Backend | Node.js 22, Express, MongoDB with Mongoose, JWT |
| Testing | Jest, Supertest, mongodb-memory-server, Vitest |
| DevOps | Azure Pipelines (CI/CD), Azure App Service |

## My Module

| File | Role |
|---|---|
| `server/src/routes/course*.routes.js`, `instructor.routes.js` | Course, session, booking and instructor routes |
| `server/src/controllers/course*.controller.js`, `instructor.controller.js` | Request handling and business logic |
| `server/src/models/course*.model.js`, `instructor.model.js` | Mongoose models linking courses, sessions and instructors |
| `server/tests/courses.test.js` | API tests for the course endpoints |
| `client/src/pages/Course*.jsx`, `SessionForm.jsx`, `InstructorForm.jsx`, `Staff*Page.jsx` | Course and staff pages |
| `client/src/services/courseService.js` | Frontend calls to the course APIs |

## Getting Started

### Prerequisites

- [Node.js 22](https://nodejs.org/)
- [MongoDB 7+](https://www.mongodb.com/try/download/community), local or MongoDB Atlas

### Configure

Create `server/.env`:

```bash
MONGO_DB_URL="your MongoDB connection string"
PORT=5001
CORS_ORIGIN1=http://localhost:5173
JWT_SECRET=<a random secret>
```

### Run locally

```bash
# Terminal 1: backend
cd server
npm install
npm run dev

# Terminal 2: frontend
cd client
npm install
npm run dev
```

### Run tests

```bash
cd server && npm test
```

## Team

| Member | Features |
|---|---|
| Marina Kato | Users, login and logout, account, booking history and details |
| **Jiayu Dai** | Course viewing and management, course booking, instructor management |
| Xinyi Cai | Room viewing and management, room slots |
| Shirley Yi | Cart, payment, payment details and methods |

The original repository is [marinankato/MoveNMuse](https://github.com/marinankato/MoveNMuse).
