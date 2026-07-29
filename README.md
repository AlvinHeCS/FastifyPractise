# Fastify Practise

A minimal TypeScript Fastify service with a health endpoint.

## Install

```sh
npm install
```

## Run locally

```sh
npm run dev
```

The service listens on `http://localhost:3000` by default. Set `PORT` to use a different port:

```sh
PORT=4000 npm run dev
```

## Health endpoint

Check whether the service is running:

```sh
curl http://localhost:3000/health
```

The endpoint returns HTTP 200 with:

```json
{
  "status": "ok"
}
```

## Verify

Run the automated test and TypeScript checks:

```sh
npm test -- --run
npm run typecheck
npm run build
```

Run the compiled service with:

```sh
npm start
```
