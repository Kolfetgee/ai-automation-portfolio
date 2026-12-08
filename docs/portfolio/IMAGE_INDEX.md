# Illustration sources

| Illustration | Source |
| --- | --- |
| [AUTO-SCOUT mini · import and review](images/autoscout-mini-intake.png) | Rendered output from a fresh SQLite database using the public three-record fixture. It shows the first import, exact replay, and manual shortlist decision. [Fixture](../../demos/autoscout/leads.json) |
| [AUTO-SCOUT mini · audit](images/autoscout-mini-audit.png) | Rendered output of `audit` for the same database. It shows three import events and one Owner decision event. [CLI runbook](../../demos/autoscout/README.md) |
| [ORION · workflow](images/orion-workflow.png) | Diagram from the portfolio package showing the documented process for personal projects. The diagram describes the broader process. In the public CLI, Owner decisions are supplied by scripted scenarios, with no evidence of real human approval. |
| [ORION mini · scenarios](images/orion-scenarios.png) | Rendered excerpts from the public CLI scenarios `pass`, `fail`, and `stop`, including scripted Owner decisions. [CLI runbook](../../demos/orion/README.md) |
| [FastAPI · project tree](images/fastapi-project-tree.png) | Diagram of the tracked file tree `6285861310dd` for the separate [FastAPI teaching repository](https://github.com/Kolfetgee/compose-fastapi-postgre/tree/5434fdbdf5eab8d33919b0c60deb5e52e0fb00cf). |
| [FastAPI · Swagger UI](images/fastapi-swagger.png) | Browser capture showing the two GET routes exposed by the locally running app. |
| [FastAPI · GET /](images/fastapi-root.png) | Browser capture of a live HTTP 200 response with the app message. |
| [FastAPI · GET /db-check](images/fastapi-db-check.png) | Browser capture of a live HTTP 200 response with the PostgreSQL 15.20 version from the temporary native test instance. |

The ORION and FastAPI illustrations come from the public portion of the v1.0 portfolio package. The AUTO-SCOUT illustrations were produced from the public mini source and synthetic fixture. The FastAPI browser captures document the Maker’s local run against temporary native PostgreSQL 15.20. Independent reproduction of that native run and execution with Docker Compose remain unverified.
