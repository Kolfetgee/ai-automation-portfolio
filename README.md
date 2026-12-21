# Python · автоматизация и тестирование API

Что произойдёт, если оператор дважды загрузит один файл? В [AUTO-SCOUT](demos/autoscout/README.md)
первая загрузка создаёт три записи, повторная пропускает все три. Если под тем же ID
приходят другие данные, импорт откатывается. [Код импорта](demos/autoscout/core.py) · [Тесты](tests/test_autoscout.py)

## Проверить локально

Нужен Python 3.11 или новее. Используются только стандартная библиотека и вымышленные данные.

```bash
git clone https://github.com/Kolfetgee/ai-automation-portfolio.git
cd ai-automation-portfolio
python -W error::ResourceWarning -m unittest discover -s tests -v
```

[Повторить импорт](#run-the-demos) · [Посмотреть журнал решений](docs/portfolio/images/autoscout-mini-audit.png) · [English overview](#python-automation-portfolio)

## Другие работы

- [Своя лавка](https://github.com/Kolfetgee/fullstack-500) — как закупки, продажи и остатки связаны с журналом операций. FastAPI, PostgreSQL, React.
- [Проверка соединения с PostgreSQL](https://github.com/Kolfetgee/compose-fastapi-postgre) — что вернёт API, если база недоступна.
- [Список задач](https://github.com/Kolfetgee/todo-list) — сохранение в браузере, отмена удаления и сценарии Playwright.

## Python Automation Portfolio

[![Python tests on main](https://github.com/Kolfetgee/ai-automation-portfolio/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Kolfetgee/ai-automation-portfolio/actions/workflows/tests.yml)

**Three small, runnable Python demos about reliable automation, stateful APIs, and human review.**

I use this portfolio to explore the parts of automation that matter beyond a happy-path script: validating input, keeping an audit trail, handling failures, and making important decisions explicit. The examples are intentionally small enough to run locally and read end to end.

**Stack:** Python 3.11+ · SQLite · standard-library HTTP/JSON · `unittest` · GitHub Actions

## Explore the projects

| Project | What it demonstrates | Start here |
| --- | --- | --- |
| **AUTO-SCOUT mini** | Import fictional opportunities into SQLite without silently overwriting conflicting records. Record manual decisions and create a checked backup. | [Code and walkthrough](demos/autoscout/README.md) |
| **ORION mini** | Model Maker → Checker → Owner transitions with scripted CLI decisions. Inspect approval, rejection, and STOP. | [Code and walkthrough](demos/orion/README.md) |
| **MAI-inspired mock** | Expose a tiny local JSON API with bounded in-memory notes, predictable responses, escalation, and a STOP state. | [Code and walkthrough](demos/mai/README.md) |

The separate [FastAPI + PostgreSQL exercise](https://github.com/Kolfetgee/compose-fastapi-postgre) demonstrates a web API and a database connection check. The linked revision includes a Docker Compose configuration.

### AUTO-SCOUT mini

![Russian illustration of the CLI importing three synthetic records, skipping three duplicates on replay, and recording a SHORTLIST decision](docs/portfolio/images/autoscout-mini-intake.png)

The public mini is an independent SQLite CLI with a three-record fixture. The original AUTO-SCOUT browser console and its synthetic 23-row exercise belong to the separate private prototype. See the [mini audit trail](docs/portfolio/images/autoscout-mini-audit.png).

### ORION mini

![Russian illustration of three scripted CLI scenarios ending in APPROVED, REJECTED, and STOP](docs/portfolio/images/orion-scenarios.png)

The CLI scenarios supply the Maker result, Checker verdict, and Owner decision in code. The runs show state transitions with side effects disabled.

![Russian diagram of the documented ORION process for personal projects](docs/portfolio/images/orion-workflow.png)

This diagram describes the broader documented process. The Owner decisions shown by the public CLI are scripted scenario inputs. The demo provides no evidence of real human approval or independent role verification.

### FastAPI + PostgreSQL

![Swagger UI capture of HTTP 200 from GET /db-check with a PostgreSQL 15.20 version string](docs/portfolio/images/fastapi-db-check.png)

The screenshot shows a response from a local run against temporary native PostgreSQL 15.20. See the [image index](docs/portfolio/IMAGE_INDEX.md) for all eight illustrations and [QA evidence](docs/QA_EVIDENCE.md) for the verification limits.

## Run the demos

You only need **Python 3.11 or newer**. The three demos have **no third-party dependencies**, accounts, API keys, or external network calls.

Clone the repository and run all tests:

```bash
git clone https://github.com/Kolfetgee/ai-automation-portfolio.git
cd ai-automation-portfolio
python -W error::ResourceWarning -m unittest discover -s tests -v
```

**AUTO-SCOUT mini — local SQLite ledger**

Choose a fresh SQLite filename for the first run.

```bash
python -m demos.autoscout.cli --db sample.sqlite3 init
python -m demos.autoscout.cli --db sample.sqlite3 import --file demos/autoscout/leads.json
python -m demos.autoscout.cli --db sample.sqlite3 import --file demos/autoscout/leads.json
python -m demos.autoscout.cli --db sample.sqlite3 decide --id SYN-101 --state SHORTLIST --reason "Synthetic portfolio review" --confirm-owner
python -m demos.autoscout.cli --db sample.sqlite3 list
python -m demos.autoscout.cli --db sample.sqlite3 audit
```

**ORION mini — scripted CLI scenarios**

```bash
python -m demos.orion.cli --scenario pass
python -m demos.orion.cli --scenario fail
python -m demos.orion.cli --scenario stop
```

**MAI-inspired mock — local HTTP API**

```bash
python -m demos.mai.api --port 8788
```

Run the following in a second terminal using Bash syntax.

```bash
curl http://127.0.0.1:8788/health
curl -X POST http://127.0.0.1:8788/turn -H "Content-Type: application/json" -d '{"message":"hello"}'
```

The server listens on **127.0.0.1 only**. Stop it with `Ctrl+C`. See the project walkthroughs above for more commands and expected behavior. On Windows, use the Python launcher (`py -3.13 -m ...`) if needed; for POST examples, a shell with a real `curl` executable is easiest.

## Things worth looking at in the code

- **AUTO-SCOUT:** validation before writing, atomic SQLite imports, idempotent identical records, rejection of conflicts, and the SQLite backup API.
- **ORION:** state-transition guards, a scripted Owner decision after Checker review, and explicit STOP behavior.
- **MAI-inspired mock:** JSON request validation, bounded `deque` memory, silence/escalation outcomes, and localhost-only HTTP handling.

The examples favor clarity over frameworks. Their limitations are deliberate and visible in the tests.

## Tests and what they prove

Run the current suite with the command above. The [GitHub Actions run on 20 November 2026](https://github.com/Kolfetgee/ai-automation-portfolio/actions/runs/44710353523) passed all **six** jobs for the original public baseline, covering Python 3.11, 3.12, and 3.13 on Linux and Windows.

Tests cover invalid input, duplicate IDs, transaction rollback, backup checks, state-transition errors, and malformed HTTP requests. See [QA evidence](docs/QA_EVIDENCE.md) for details.

## Scope and limitations

These are independent **synthetic educational demos**. MAI uses deterministic rules and a five-note buffer. Real LLM inference, RAG, CRM integration, scraping, messaging, user authentication, and production deployments are outside the scope.

The code and documentation were developed with AI assistance. See the [provenance notes](docs/PROVENANCE_AND_SAFETY.md) for the boundaries.

**License:** No open-source license has been selected yet.
