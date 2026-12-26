# TaskFlow — full-stack task manager

A React dashboard on top of a Node/Express/MongoDB API. Create, edit, complete, filter and delete tasks; every change goes through the real API, there is no mock data.


## Structure

```
backend/    Express 5 + Mongoose 9 API (port 5000)
frontend/   React 19 + Vite dashboard (port 5173)
```

## Run it locally

**1. Backend**

```bash
cd backend
npm install
cp .env.example .env      # set PORT and MONGODB_URI
npm run dev               # http://localhost:5000
```

**2. Frontend**

```bash
cd frontend
npm install
cp .env.example .env      # VITE_API_URL=http://localhost:5000/api
npm run dev               # http://127.0.0.1:5173
```

MongoDB must be running locally (`mongod`) or `MONGODB_URI` must point to an Atlas cluster.

## API

| Method | Route | Body | Result |
| --- | --- | --- | --- |
| GET | `/api/todos` | — | all tasks, newest first |
| GET | `/api/todos/:id` | — | one task, `404` if missing |
| POST | `/api/todos` | `{ "title": "…" }` | `201` + the created task |
| PUT | `/api/todos/:id` | `{ "title"?, "completed"? }` | the updated task |
| DELETE | `/api/todos/:id` | — | `204` |

Validation is done with `express-validator`; invalid input returns `400` with the list of errors.

## Status

Runs locally end to end. Not deployed — the API needs a host (Render/Railway) and the frontend needs `VITE_API_URL` pointing at it.
