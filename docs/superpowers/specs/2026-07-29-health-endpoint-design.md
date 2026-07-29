# Health Endpoint Design

## Goal

Create a minimal TypeScript Fastify service with a documentation-worthy health endpoint so the local ReadMe AI Writer integration can be tested from a GitHub pull request.

## Application

The repository will use npm, TypeScript, and Fastify. The Fastify application will be constructed separately from the process that starts the HTTP listener, allowing tests to exercise it without binding a network port.

`GET /health` will respond with HTTP 200 and this JSON body:

```json
{
  "status": "ok"
}
```

The server will listen on a configurable `PORT`, defaulting to `3000`, and bind to `0.0.0.0` for predictable local and container use.

## Documentation

The README will explain installation, development startup, and how to call `GET /health`. This makes the repository understandable on its own and gives AI Writer concrete API behavior to evaluate for documentation changes.

## Testing

A route test will use Fastify's built-in request injection. It will assert the HTTP status and exact JSON response without opening a real port. Type checking and the automated test will be exposed as npm scripts.

## Scope

The initial project intentionally excludes authentication, databases, deployment configuration, and additional endpoints.
