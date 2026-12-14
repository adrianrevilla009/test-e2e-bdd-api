# test-e2e-bdd-api

The same small Orders API scenarios (create, fetch, reject a zero quantity, unknown id is 404) written four ways, so you can compare REST Assured, Karate, Cucumber and Playwright side by side.

## What is inside

| Folder | What it shows | Run |
| --- | --- | --- |
| [`restassured`](./restassured) | Fluent given/when/then API tests in plain JUnit 5 against an in-process stub | `mvn -B test` |
| [`karate`](./karate) | The same four scenarios as a Karate feature file, no step code | `mvn -B test` |
| [`cucumber`](./cucumber) | Gherkin business wording with Java step definitions | `mvn -B test` |
| [`playwright-compose`](./playwright-compose) | Playwright Test against an Orders API in Docker Compose, with flakiness controls | `./run.sh` |

## Repository layout

```
.
├── restassured/          Maven project: OrdersApiTest + OrdersStub (JDK HttpServer)
├── karate/               Maven project: orders.feature + OrdersKarateTest + OrdersStub
├── cucumber/             Maven project: orders.feature + OrderSteps + RunCucumberTest + OrdersStub
├── playwright-compose/   Node project: server.js, compose.yaml, tests/orders.spec.js, run.sh
├── LICENSE               MIT
└── README.md
```

Each folder is independent: there is no parent POM, so run commands from inside the folder you want.

## The shared scenarios

| # | Scenario | Request | Expected |
| --- | --- | --- | --- |
| 1 | Create an order | `POST /orders` with `{"sku":"ABC","qty":2}` | `201`, status `NEW`, `qty` 2 |
| 2 | Fetch a created order | `POST /orders` then `GET /orders/{id}` | `200`, `qty` 3 |
| 3 | Reject an invalid quantity | `POST /orders` with `qty` 0 | `400` |
| 4 | Unknown order | `GET /orders/99999` | `404` |

The three Maven folders each carry their own copy of `OrdersStub.java` (an in-memory JDK `HttpServer` on a free port). `playwright-compose` implements the same API in `server.js` (Node, no dependencies) and also exposes `GET /health` for the Compose healthcheck.

## Prerequisites

- Java 21 and Maven 3.9 or newer (`restassured`, `karate`, `cucumber`)
- Docker with Compose v2, Node 22 and npm (`playwright-compose`)

## Quick start

```bash
# JVM styles: run each one from its own folder
(cd restassured && mvn -B test)
(cd karate      && mvn -B test)
(cd cucumber    && mvn -B test)

# Playwright against Docker Compose
(cd playwright-compose && ./run.sh)
```

Without Docker you can still run the Playwright specs: start `node server.js` in `playwright-compose`, then in another terminal run `npm ci && npx playwright test` there (the default base URL is `http://127.0.0.1:3000`, overridable with `API_URL`).

## Comparing the styles

| | REST Assured | Karate | Cucumber | Playwright |
| --- | --- | --- | --- | --- |
| Scenarios written in | Java | Karate DSL | Gherkin + Java steps | JavaScript |
| Readable by non-developers | No | Partly | Yes | No |
| Service under test | In-process stub | In-process stub | In-process stub | Container via Compose |
| Needs Docker | No | No | No | Yes (or run `server.js` by hand) |

## How to read it

Start with `restassured`, then open `karate` and `cucumber` to see how the same scenarios read in each style. Finish with `playwright-compose`, the only folder that talks to a real container over the network.

## License

MIT, see [`LICENSE`](./LICENSE).
