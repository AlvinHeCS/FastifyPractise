# Health Endpoint Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a minimal TypeScript Fastify service whose `GET /health` endpoint returns `{ "status": "ok" }`.

**Architecture:** `src/app.ts` constructs the Fastify instance and owns route registration, while `src/server.ts` owns process startup and port binding. Tests import the app factory and use Fastify injection, avoiding a live TCP listener.

**Tech Stack:** Node.js, npm, TypeScript, Fastify, Vitest, tsx

## Global Constraints

- `GET /health` must return HTTP 200 and exactly `{ "status": "ok" }`.
- The server must use `PORT` when supplied, default to `3000`, and bind to `0.0.0.0`.
- Authentication, databases, deployment configuration, and additional endpoints are out of scope.

---

### Task 1: Fastify health service

**Files:**
- Create: `package.json`
- Create: `tsconfig.json`
- Create: `src/app.ts`
- Create: `src/server.ts`
- Create: `test/health.test.ts`

**Interfaces:**
- Produces: `buildApp(): FastifyInstance` from `src/app.ts`.
- Produces: `GET /health` returning `{ status: "ok" }`.

- [ ] **Step 1: Create project configuration and a failing route test**

Create npm scripts for `dev`, `build`, `start`, `test`, and `typecheck`. Add Fastify as a runtime dependency and TypeScript, tsx, Vitest, and Node types as development dependencies. Write `test/health.test.ts` to build the app, inject `GET /health`, and assert status 200 and the exact response object.

- [ ] **Step 2: Install dependencies and verify the test fails**

Run: `npm install`

Run: `npm test -- --run`

Expected: FAIL because `src/app.ts` does not exist yet.

- [ ] **Step 3: Implement the application and server entry point**

Create `src/app.ts` with a `buildApp()` factory that registers `GET /health`. Create `src/server.ts` to call `listen()` with `port: Number(process.env.PORT ?? 3000)` and `host: '0.0.0.0'`, logging startup failures and setting a nonzero exit code.

- [ ] **Step 4: Verify behavior**

Run: `npm test -- --run`

Expected: PASS with one health-route test.

Run: `npm run typecheck`

Expected: PASS with no TypeScript diagnostics.

Run: `npm run build`

Expected: PASS and emit JavaScript into `dist/`.

- [ ] **Step 5: Commit the working service**

```bash
git add package.json package-lock.json tsconfig.json src/app.ts src/server.ts test/health.test.ts
git commit -m "feat: add health endpoint"
```

### Task 2: Usage documentation

**Files:**
- Create: `README.md`
- Create: `.gitignore`

**Interfaces:**
- Consumes: the `dev`, `test`, and `build` npm scripts and `GET /health` behavior from Task 1.
- Produces: developer instructions and HTTP endpoint documentation.

- [ ] **Step 1: Document the service**

Create a README covering `npm install`, `npm run dev`, the default `http://localhost:3000` address, `PORT` configuration, a `curl http://localhost:3000/health` example, the exact JSON response, and test/build commands. Ignore `node_modules/`, `dist/`, and local environment files.

- [ ] **Step 2: Re-run verification**

Run: `npm test -- --run && npm run typecheck && npm run build`

Expected: all commands succeed.

- [ ] **Step 3: Commit documentation**

```bash
git add README.md .gitignore
git commit -m "docs: document health endpoint"
```

### Task 3: GitHub pull request trigger

**Files:**
- No additional repository files.

**Interfaces:**
- Consumes: a pushed `main` baseline and the completed feature commits.
- Produces: a ready-for-review GitHub pull request that triggers ReadMe AI Writer.

- [ ] **Step 1: Push the design baseline to `main`**

Push the existing design commit to `origin/main` before branching, ensuring the health implementation appears as the PR diff.

- [ ] **Step 2: Push the feature branch**

Create and push `feat/health-endpoint` containing Tasks 1 and 2.

- [ ] **Step 3: Open a ready-for-review PR**

Create a non-draft pull request titled `feat: add health endpoint`. The body must explain that it adds `GET /health`, returns `{ "status": "ok" }`, and adds usage documentation and automated coverage.

- [ ] **Step 4: Confirm webhook delivery**

Verify the PR exists and tell the user to inspect ngrok, the AI logs, and ReadMe Branch Reviews for the AI Writer result.
