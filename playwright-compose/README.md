# playwright-compose

Playwright Test specs (`tests/orders.spec.js`) against a dependency-free Node Orders API (`server.js`) started by Docker Compose (`compose.yaml`), driven by `run.sh`.

## Goal

Run Playwright against a real HTTP service in a container, with the test-data and anti-flakiness habits a shared stack needs.

## Requirements

Docker with Compose v2 (image `node:22.11-alpine`), Node 22 and npm (`@playwright/test` 1.49.1).

## Run it

```
./run.sh
```

Expected: the script runs `docker compose up -d --wait`, `npm ci`, then `npx playwright test`, which should report 4 passed tests. It always runs `docker compose down -v` on exit. The API is published on `127.0.0.1:3000`.

The Docker Compose path (`compose.yaml` healthcheck plus `run.sh`) has not been executed end to end, because Docker was not usable where this README was written. The specs themselves were run against `server.js` started directly (see below) and passed.

### Run without Docker

If Docker is not available, run the API directly and point the specs at it:

```
node server.js &                      # listens on port 3000
npm ci
API_URL=http://127.0.0.1:3000 npx playwright test
```

Checked this way, the four specs pass (`4 passed`). Stop the background `node` process afterwards.

## What it proves

- `compose.yaml` defines a `wget` healthcheck on `/health`; `docker compose up --wait` blocks until it passes, so tests do not start before the service is ready.
- Test data strategy in `orders.spec.js`: each test builds a unique sku from `test.info().testId` and creates the order it reads, so parallel tests share the stack safely.
- Flakiness controls in `playwright.config.js`: 10 s timeout, retries only when `CI` is set, trace kept on the first retry, no fixed sleeps.

## Trade-offs

- It exercises the real network path and a real container, but is slower and heavier than the in-process stubs in the other folders.
- Shared stack state means tests must be written to be independent; at scale you would need a reset endpoint or a tenant per test.
- The specs use Playwright's `request` fixture, so no browser is downloaded; browser specs would need `npx playwright install` and the `page` fixture.

## When not to use it

- When the service can start in-process; the stub approach in `../restassured` is faster.
- When you only need API assertions and cannot run Docker; the container adds cost without benefit.
