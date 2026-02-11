# Fullstack Monorepo

React (Vite) frontend + Node/Express backend in a single repository.

## Structure

```
├── client/          React app (Vite, port 3000)
│   └── src/
├── server/          Express API (port 4000)
├── Dockerfile       Multi-stage production build
└── package.json     Root scripts
```

## Development

```bash
npm install                     # root deps (concurrently)
npm --prefix client install     # client deps
npm --prefix server install     # server deps
npm run dev                     # starts both client & server
```

- Client: http://localhost:3000 (proxies `/api` to server)
- Server: http://localhost:4000

## API

| Method | Endpoint       | Description          |
|--------|----------------|----------------------|
| GET    | /api/health    | Health check         |
| GET    | /api/items     | List all items       |
| POST   | /api/items     | Create item (`{title}`) |

## Docker

```bash
docker build -t fullstack-app .
docker run -p 4000:4000 fullstack-app
```

In production the Express server serves the built React app at port 4000.
