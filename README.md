# UnEarthed

A CodePath Web103 tutorial project that builds a gift discovery experience with a vanilla front-end and a Node/Express/PostgreSQL back end.

## Project Overview

`UnEarthed` showcases a simple full-stack app with:

- Front-end: plain HTML/CSS/JavaScript using Vite for development.
- Back-end: Express server with a PostgreSQL database.
- Data: a seeded `gifts` table with sample gift cards.
- API: GET `/gifts` returns gift metadata in JSON.
- Routing: dynamic gift preview routes at `/gifts/:giftId`.

## Repository Structure

- `client/`
  - `index.html` — main front-end entry point
  - `style.css` — page styles
  - `vite.config.js` — Vite config for local development
  - `public/scripts/` — front-end JavaScript for rendering the UI
- `server/`
  - `server.js` — Express application entry point
  - `routes/gifts.js` — gift route definitions
  - `controllers/gifts.js` — database controller logic
  - `config/`
    - `database.js` — PostgreSQL pool setup
    - `dotenv.js` — loads `.env` settings
    - `reset.js` — recreates and seeds the `gifts` table
  - `data/gifts.js` — seed data for gift cards
  - `public/` — static files and built assets served by Express

## Features

- Displays a list of gift cards with images, price range, and audience.
- Fetches gift data from the server API.
- Supports direct gift detail routing using `/gifts/:giftId`.
- Seeds a sample database on server start via `npm run reset`.

## Local Setup

### 1. Configure environment variables

Create a `.env` file inside `server/` with your PostgreSQL connection values:

```env
PGUSER=your_db_username
PGPASSWORD=your_db_password
PGHOST=your_db_host
PGPORT=your_db_port
PGDATABASE=your_db_name
```

### 2. Install server dependencies

```bash
cd server
npm install
```

### 3. Start the server

```bash
npm run start
```

This runs the reset script first, then launches the Express app with `nodemon`.

### 4. Start the client locally (optional)

If you want the Vite development server for the front-end:

```bash
cd client
npm install
npm run dev
```

## Usage

- Open the server UI in your browser at `http://localhost:3001`
- The app fetches gift data from `GET /gifts`
- Clicking `Read More >` navigates to `/gifts/:giftId`

## API Endpoints

- `GET /gifts` — returns all gift entries as JSON.
- `GET /gifts/:giftId` — serves the gift detail HTML page.

## Notes

- The server uses PostgreSQL with SSL enabled for secure database connections.
- The `server/config/reset.js` script drops and recreates the `gifts` table before seeding sample data.
- The front-end is lightweight and intentionally uses vanilla JS for DOM rendering.

## Troubleshooting

- If the server fails to connect to PostgreSQL, verify your `.env` values and network access.
- If the page does not render scripts, ensure static content is served from `server/public`.

---

This README reflects the current updated CodePath tutorial project structure and workflow.
