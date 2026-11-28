# bsu-library-server

Backend of an electronic library catalogue for Belarusian State University (BSU): books, categories, reviews, cover images, user accounts with JWT auth, and an admin CRUD API.

> Frontend: [bsu-library-client](https://github.com/s1mp0l/bsu-library-client) (React). Russian description: [docs/README.ru.md](docs/README.ru.md).

## Features

- Books catalogue: list, top-rated, filter by category, per-book details, images and reviews (`/api/books`, `/api/categories`, `/api/book/:id`, `/api/image/:id`, `/api/reviews/:id`)
- Registration / login with bcrypt-hashed passwords and JWT (`/api/user/*`); `ADMIN` role required for creating books, details and categories
- Auto-generated admin CRUD endpoints under `/admin/*` (users, books, details, categories, history, images, reviews) for a react-admin panel
- Static book covers served from `static/`

## Tech stack

Node.js · Express 4 · Sequelize 6 · PostgreSQL · JWT · bcrypt · express-crud-router · express-fileupload

## Status

Working prototype (a university/study project); no hosted demo.

## Run locally

1. Have a PostgreSQL database ready.
2. Copy `.env.example` to `.env` and fill in the values.
3. Install and start (tables are created on start via `sequelize.sync()`):

```bash
npm install
npx nodemon index.js     # or: npm run dev; plain `node index.js` also works
```

The API listens on `PORT` (default 5000).
