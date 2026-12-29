# TimeTrackerv3

A time-tracking API built with Node.js, TypeScript and Express. Sequelize maps users, projects, project assignments and time entries to MySQL.

## Follow a request

[The server](config/server.ts) mounts three routers. Each router delegates to a controller, which works with the [Sequelize models](models/).

| Resource | Example request | Routes |
| --- | --- | --- |
| Users | `GET /users/api` | [Users](routes/user.ts) |
| Projects | `GET /projects/api/` | [Projects](routes/project.ts) |
| Time entries | `GET /times/api/:id/` | [Time](routes/time.ts) |

## Local development

Use a dedicated local MySQL database. The server calls `sequelize.sync()` on startup, so avoid pointing it at an existing production database.

1. Install dependencies with `npm ci`.
2. Set `DB_NAME`, `DB_USER` and `DB_PASS` in your environment. Check [the database configuration](config/config.js) for connection settings.
3. Run `npm run dev`. The default port is `8000`; set `PORT` to change it.
4. Try `curl http://localhost:8000/projects/api/`.

## Tests

`npm test` runs Jest. See the [user route tests](test/routes/user.spec.ts) for the cases covered. Use a disposable test database.
