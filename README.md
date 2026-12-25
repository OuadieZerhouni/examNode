# Task list (Node.js + Express)

A small task manager written for a Node.js exam in March 2023: add tasks, delete them, and move them up or down. The front end is plain JavaScript, and tasks live in the user's session, so no database is needed.

**Practised here:** REST routes with Express, sessions, `fetch`, building the page with the DOM API.

## Run it

```bash
npm install
node app.js
```

Then open http://localhost:3000.

## API

| Method | Route | Action |
|---|---|---|
| `GET` | `/tasks` | List the tasks |
| `POST` | `/tasks` | Add a task: `{ "text": "..." }` |
| `PUT` | `/tasks/:index` | Move a task: `{ "ordre": 0 }` |
| `DELETE` | `/tasks/:index` | Delete a task |

The same exercise in Java: [Exam-JEE](https://github.com/OuadieZerhouni/Exam-JEE).

> Exam work, kept as it was written and not maintained. On Linux, rename `Models` to `models` first, because file names there are case-sensitive.
