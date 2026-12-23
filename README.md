# Marco Melo

Technical support for B2B SaaS platforms: investigating integrations and data problems, onboarding customer data, reporting on support performance, and turning the repeatable parts of that work into tools.

The repositories below show how I work. Every system, company, person and ticket in them is fictional, and none of them is an implementation made for an employer.

## Support engineering

| Repository | What it shows |
| --- | --- |
| [support-casebook](https://github.com/mxml2112/support-casebook) | Support investigations you can run: a small system with a defect, its logs, the tests that isolate the cause and the reply to the client. |
| [integration-triage-lab](https://github.com/mxml2112/integration-triage-lab) | Evidence-first triage of API and catalog integrations: transport errors separated from data drift, and a validated handoff for AI-drafted escalations. |
| [support-ops-board](https://github.com/mxml2112/support-ops-board) | A local board that answers "which tickets are my turn right now?" with explainable rules, SLA clocks and detection of misfiled tickets. [Live demo](https://mxml2112.github.io/support-ops-board/). |
| [support-kpi-report-studio](https://github.com/mxml2112/support-kpi-report-studio) | A helpdesk CSV export turned into KPIs, rule-based insights and an editable PowerPoint deck in one command. |
| [incident-paging-drill-kit](https://github.com/mxml2112/incident-paging-drill-kit) | Major-incident paging made rehearsable: severity criteria as data, readiness checks, on-call policy simulation and scored drills. [Sample drill report](https://mxml2112.github.io/incident-paging-drill-kit/). |

## Customer data and onboarding

| Repository | What it shows |
| --- | --- |
| [hierarchy-load-toolkit](https://github.com/mxml2112/hierarchy-load-toolkit) | A pre-flight linter and batch planner for bulk-loading an organisational hierarchy: lint, plan, verify, promote. |
| [user-list-matcher](https://github.com/mxml2112/user-list-matcher) | Matching messy lists of people against a user directory, with precision first, explainable scores and measured precision and recall. [Live review page](https://mxml2112.github.io/user-list-matcher/). |

## Maps and geodata

| Repository | What it shows |
| --- | --- |
| [map-overlay-pipeline](https://github.com/mxml2112/map-overlay-pipeline) | A georeferenced site plan turned into map tiles: Web Mercator maths, MBTiles packaging, validation and a web viewer. [Live demo](https://mxml2112.github.io/map-overlay-pipeline/). |

## Working with AI agents

| Repository | What it shows |
| --- | --- |
| [agent-skills-support-playbook](https://github.com/mxml2112/agent-skills-support-playbook) | Agent skills for support work with explicit guardrails: read-only by default, drafts instead of sends, deterministic checks, and a human for every outward-facing action. |

## What these have in common

- **Evidence before conclusions.** A claim links to an observation, and a report says what was not checked.
- **Deterministic where it can be.** Rules, linters and tests decide what is checkable; a person decides the rest.
- **Small and runnable.** Python, mostly standard library, with tests and CI in every repository.

## Use of AI

AI tools wrote most of the code, the tests and the first drafts of the text in these repositories. The problems, the methods and the design choices come from my own support work, and I review what is published.
