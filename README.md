# Orbit

Orbit is a student productivity and academic planning platform that helps students decide what to do next, recover overdue work, protect study time, and stay focused.

## Highlights

- Overview dashboard with today’s priorities and weekly workload
- Academic Planner for homework, quizzes, tests, projects, and study sessions
- Catch Up recovery workflow for overdue work, points at risk, late policies, and recovery plans
- Calendar with deadline and weekly hourly schedule views
- Focus Mode with flexible focus and break timers
- Syllabus to Plan PDF/text extraction for classes, grading weights, assignments, and deadlines
- Priority Adjuster for class-specific grading weights
- Class management with editing and bulk deletion
- Guided first-account tour with a clean demo workspace
- Account registration, login, logout, and profile settings

## Tech stack

- Frontend: HTML, CSS, and vanilla JavaScript
- Backend: Node.js, Express, and Mongoose
- Database: MongoDB or MongoDB Atlas
- Authentication: bcrypt password hashing and JWT access tokens
- Deployment: Render, Railway, or another Node.js host

## Requirements

- Node.js 18 or newer
- npm
- MongoDB locally or a MongoDB Atlas connection string

## Run locally

From the project folder:

~~~powershell
cd "C:\Users\willi\Documents\Codex\2026-10-10\sql-do-not-begin-by-asking"
npm install
Copy-Item .env.example .env
~~~

Update .env:

~~~env
PORT=4173
MONGODB_URI=mongodb://127.0.0.1:27017/orbit
JWT_SECRET=replace-with-a-long-random-secret
CLIENT_ORIGIN=http://localhost:4173
~~~

Start the full application:

~~~powershell
npm run dev
~~~

Open http://localhost:4173.

For a normal production-style start:

~~~powershell
npm start
~~~

The Express process serves both the frontend and API. A static server such as python -m http.server 4173 only serves the browser UI and does not start the MongoDB backend.

## MongoDB Atlas setup

1. Create an Atlas cluster and database user.
2. Add the deployment host’s outbound IP range to Atlas Network Access.
3. Copy the Atlas connection string into MONGODB_URI.
4. URL-encode special characters in the database password.
5. Set JWT_SECRET to a separate long random value.
6. Restart the Node server.

Check the backend at http://localhost:4173/api/health. The response reports whether the API is running and whether MongoDB is connected.

## API routes

Authentication and profile:

- POST /api/auth/register
- POST /api/auth/login
- GET /api/me
- PATCH /api/me

Classes and assignments:

- GET/POST /api/courses
- PATCH/DELETE /api/courses/:id
- GET/POST /api/assignments
- PATCH/DELETE /api/assignments/:id

Productivity:

- POST /api/syllabus/extract
- GET /api/recommendations/next
- GET /api/analytics
- POST /api/focus-sessions
- DELETE /api/workspace/data

Authenticated routes expect:

~~~http
Authorization: Bearer <orbit_token>
~~~

## Data isolation

Organization-owned MongoDB records include an organizationId. Authenticated API queries scope courses, assignments, and focus sessions to the organization in the user’s JWT and verify membership before access.

The current models include organizations, users, memberships and roles, courses, assignments with subtasks, and focus sessions. The structure is ready to expand with notifications, calendar events, billing plans, usage limits, invitations, and organization settings.

## Demo flow

1. Create an account with your own name, username/email, password, and workspace.
2. Complete onboarding.
3. Add classes manually or paste a class list.
4. Add grading weights in Priority Adjuster.
5. Add tasks in Academic Planner.
6. Review Today’s Priorities and This Week’s Workload.
7. Use Catch Up to add overdue work and build a recovery plan.
8. Open Calendar to schedule deadlines and protected time.
9. Start Focus Mode and choose the task you are working on.
10. Upload or paste a syllabus in Syllabus to Plan and review extracted work before importing it.

## NPM scripts

~~~powershell
npm run dev   # Start with Node watch mode
npm start     # Start the server normally
~~~

## Deploying to Render

Create a Render Web Service connected to this repository.

- Build command: npm install
- Start command: npm start
- Environment: Node

Add these Render environment variables:

~~~env
MONGODB_URI=<your MongoDB Atlas connection string>
JWT_SECRET=<long random secret>
CLIENT_ORIGIN=<your deployed app URL>
PORT=10000
~~~

Render provides the production port through PORT. Do not hardcode a different production port.

## Current limitations

- JWTs are currently stored in localStorage; move them to HTTP-only cookies before production.
- Syllabus PDF extraction is a local text extractor and is structured for a future AI extraction layer.
- Google Calendar import and browser website blocking require additional provider integrations.
- Billing, invitations, subscription enforcement, and advanced organization administration are product surfaces but are not fully connected to external providers.

## Project structure

~~~text
app.js          Frontend state, views, interactions, and API client behavior
styles.css      Shared Orbit design system and responsive layout styles
server.js       Express server, MongoDB models, authentication, and API routes
index.html      Frontend entry point
.env.example    Environment variable template
~~~

## License

This project is private unless a license is added by the project owner.
