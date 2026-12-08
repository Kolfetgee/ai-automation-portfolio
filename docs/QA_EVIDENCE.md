# Test evidence

## Verified baseline — 20 November 2026

**Local:** CPython 3.13.5 in a Linux container; `python -W error::ResourceWarning -m unittest discover -s tests -q` — **43 passed**.

**GitHub Actions:** [run #44710353523](https://github.com/Kolfetgee/ai-automation-portfolio/actions/runs/44710353523) for commit `d595f452d0880fe382ebd636042054c868477983` — **6/6 jobs passed**, covering:

| Operating system | Python versions |
| --- | --- |
| Ubuntu | 3.11, 3.12, 3.13 |
| Windows | 3.11, 3.12, 3.13 |

These results apply to the initial published commit. The documentation integration requires its own CI result after publication.

## What is tested

- **AUTO-SCOUT (15):** database setup, atomic import, duplicate/conflict handling, validation, manual decisions, audit events, integrity checks, and backup safety.
- **ORION (14):** valid and invalid Maker/Checker/Owner transitions, failed reviews, event history, and STOP.
- **MAI mock (14):** memory limits, response modes, STOP/resume, HTTP routes, JSON validation, and oversized requests.

During initial assembly, the empty `remember:` case was fixed to reject invalid notes, and SQLite connections were explicitly closed to avoid resource warnings.

## Inherited Windows issue

The oversized-request test in the MAI mock can fail on Windows when the connection is aborted or reset. In the prior Codex Checker probe of 200 requests, 179 returned HTTP 400, 20 raised `WinError 10053`, and one raised `WinError 10054`. Ten of ten full 43-test runs on the prior candidate passed in the same Checker review. Behavior depends on timing. This documentation integration leaves the demo code, test, and workflow untouched. A fix is a separate task.

## Separate FastAPI + PostgreSQL exercise

The [pinned external revision](https://github.com/Kolfetgee/compose-fastapi-postgre/tree/5434fdbdf5eab8d33919b0c60deb5e52e0fb00cf) was checked by the Maker against temporary native PostgreSQL 15.20. The Maker observed HTTP 200 for `GET /` and `GET /db-check`, HTTP 500 from `/db-check` during database shutdown, and HTTP 200 after recovery. See the [figure sources](portfolio/IMAGE_INDEX.md). The native run has no independent reproduction, and Docker Compose execution remains unverified. This revision uses manual HTTP checks and has no automated test suite.

## Outside this evidence

The tests cover synthetic implementations. Real LLM and RAG behavior, identity and independent role separation, real human approval, authentication, production deployment, high-concurrency safety, privacy compliance, CRM integration, and business ROI are outside their scope.

Use the test results and GitHub Actions run for the exact published SHA when reporting new CI evidence.
