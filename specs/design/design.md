---
skillsApplied:
  - high-level-architecture
  - go
  - openapi-conventions
---

# Design Document

## Overview

A minimal "Hello World" backend API. It exposes a single public endpoint
that returns a friendly greeting, plus a health-check endpoint, and serves as
a reference for demonstrating the platform's build, deploy, and API-exposure
pipeline end to end.

## Components

- **hello-api** (`service`) — Go HTTP service exposing `GET /hello` and
  `GET /health`; stateless, no database, publicly accessible without
  authentication.

## Capabilities

### hello-api

- **Greeting** — responds to `GET /hello` with a consistent JSON greeting
  body; responds `405 Method Not Allowed` for any other HTTP method on that
  path.
- **Health check** — responds to `GET /health` with `200 OK`, unauthenticated,
  for readiness/liveness probing.
- **Error handling** — undefined routes return `404 Not Found` with a JSON
  error body; unexpected failures return `500 Internal Server Error` with a
  JSON error body that hides internal details.
- **Public CORS access** — permits cross-origin browser requests to `/hello`
  without requiring an auth token.

## Data model

None — the service is stateless and holds no persistent entities. The
greeting response is a simple in-memory constructed value:

- **GreetingResponse** — `message: string`.
- **Error** — `code: integer`, `message: string`.

## Roles & access

- **Client** — any caller (browser or script), anonymous. May call `/hello`
  and `/health` with no credentials.

There are no authenticated roles; the entire API is public per Requirement 3.

## Interactions

- Client (browser or script) → hello-api: `GET /hello`, `GET /health` over
  HTTP(S), no authentication required.

No component-to-component or external integrations exist — this is a single,
self-contained service.

## Data flow

1. Client sends `GET /hello` → hello-api responds `200 OK` with
   `{"message": "Hello, World!"}`.
2. Client sends an unsupported method (e.g. `POST /hello`) → hello-api
   responds `405 Method Not Allowed` with a JSON error body.
3. Client requests an undefined route → hello-api responds `404 Not Found`
   with a JSON error body.
4. An operator or the platform's readiness probe sends `GET /health` →
   hello-api responds `200 OK` without requiring authentication.
