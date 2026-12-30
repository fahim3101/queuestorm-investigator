# QueueStorm Investigator

Express + Zod support-ticket analysis API with a zero-crash error
shield: malformed payloads return structured validation errors
instead of crashing the process.

## Run locally

```bash
cp .env.example .env
npm install
npm run dev     # or: npm start
```

## Endpoints

- `GET /` — service banner
- `GET /health` — liveness probe
- `POST /analyze-ticket` — validate and analyze a support ticket
  (schema in `schemas/`, errors handled by `middlewares/errorHandler.js`)

See `runbook.md` for operations notes and `brain.md` for the
system design knowledge matrix.
