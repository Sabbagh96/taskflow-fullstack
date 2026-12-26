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

## Problems I solved

**Four endpoints could hang forever.** In `backend/src/controllers/todo.Controller.js` the `catch` blocks of `getTodos`, `getTodoByID`, `updateTodo` and `deleteTodo` only called `console.log(error)` and never sent a response, so any database error left the request open until the browser timed out. Every handler now passes the error to one central handler that answers with a JSON `500`.

**The logger never logged the API.** `app.use('/api', todosRoutes)` was registered before the logging middleware, and Express runs middleware in order, so every `/api` request was finished before the logger was reached. The logger now sits above the routes.

**The server could start on a random port.** `const port = process.env.PORT` had no fallback, so a missing `.env` made Express pick an arbitrary port while the frontend kept calling 5000. It now falls back to 5000 and refuses to start without `MONGODB_URI`, with a message that says what to do.

**Errors had no shape.** Added a `404` handler for unknown routes and a single error-handling middleware, so a failure returns JSON instead of an HTML stack page. `DELETE` now answers `204` with an empty body instead of a `204` that carried a JSON body.

## Status

The interface is deployed at https://taskflow-stack.vercel.app, but it cannot load or save tasks yet: the API needs a host (Render/Railway) and the frontend needs `VITE_API_URL` pointing at it.
