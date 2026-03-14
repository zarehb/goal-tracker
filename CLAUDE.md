# CLAUDE.md - Goal Tracker

## Project Overview

Goal Tracker is an early-stage Node.js web application built with Express.js and Jade (Pug) templates. The project is currently scaffolding with no business logic implemented yet — it serves as a starting point for building a goal-tracking application.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js ~4.13.1
- **Template Engine:** Jade ~1.11.0 (now known as Pug)
- **Transpiler:** Babel (configured for React, ES2015, Stage-1 via `.babelrc`)
- **No database, no test framework, no linter currently configured**

## Project Structure

```
goal-tracker/
├── app.js                  # Express app configuration and middleware
├── bin/www                 # HTTP server entry point (port 3000)
├── package.json            # Dependencies and scripts
├── .babelrc                # Babel presets (react, es2015, stage-1)
├── routes/
│   ├── index.js            # GET / — renders home page
│   └── users.js            # GET /users — placeholder route
├── views/
│   ├── layout.jade         # Base HTML layout template
│   ├── index.jade          # Home page view
│   └── error.jade          # Error page view
├── public/
│   └── stylesheets/
│       └── style.css       # Application styles
└── api/                    # Secondary Express app (same structure)
    ├── app.js
    ├── bin/www
    ├── package.json
    ├── routes/
    ├── views/
    └── public/
```

## Commands

### Start the server
```sh
npm start
# Runs: node ./bin/www
# Server listens on port 3000 (or PORT env var)
```

### Install dependencies
```sh
npm install
```

### Start the API server
```sh
cd api && npm start
```

There are **no test, lint, or build scripts** defined.

## Architecture

- **MVC pattern** with server-side rendering
- **Request flow:** HTTP request → Morgan logger → body/cookie parsers → route handler → Jade template → response
- **Error handling:** Development mode shows stack traces; production returns generic errors
- **Static files** served from `public/`

## Environment Variables

| Variable   | Description          | Default |
|------------|----------------------|---------|
| `PORT`     | Server listen port   | 3000    |
| `NODE_ENV` | Environment mode     | development |

## Key Conventions

- Routes go in `routes/` as separate modules, mounted in `app.js`
- Views use Jade template syntax in `views/`
- Static assets (CSS, images, JS) go in `public/`
- The `api/` directory is a separate Express app with its own `package.json` and entry point

## Current State and Notes

- This is generated Express boilerplate — no goal-tracking features exist yet
- The `.babelrc` references React presets but React is not in dependencies (removed historically)
- The `api/` directory duplicates the root app structure; its purpose is not yet differentiated
- No authentication, database, or persistence layer is configured
- The `serve-favicon` middleware is commented out in `app.js` (line 18)
