# Marco Melo

**Technical Support Engineering · AI Automation · SaaS Integrations**

I combine customer-facing engineering, software development and mathematics to solve complex technical problems and build reliable tools. My background includes leading international support teams, troubleshooting enterprise SaaS integrations, mentoring engineers and turning recurring operational problems into reusable workflows.

I am especially interested in applying AI to technical support and engineering: agents that work with real evidence, respect operational constraints and can be evaluated rather than simply trusted. I am currently pursuing postgraduate studies in AI for Developers.

## Technical toolkit

| Area | Skills & technologies |
| --- | --- |
| **AI engineering** | OpenAI and Anthropic APIs, LLM agents, Model Context Protocol (MCP), reusable agent skills, multi-agent workflows, RAG, prompt and context engineering, token budgeting, evaluation harnesses and human-in-the-loop guardrails |
| **Support & integrations** | B2B SaaS, REST APIs, HTTP, JSON, Postman, Swagger, SSO and access control, incident triage, root cause analysis, SQL, data reconciliation and SLA management |
| **Software & data** | Python, SQL, PostgreSQL, pgvector, data analysis, validation, debugging, automated regression testing and API integration |
| **Infrastructure & reliability** | Linux, Docker, VPS architecture, CI/CD, Git and GitHub Actions, deployment workflows, layered security, observability and release validation |
| **Leadership & enablement** | Technical team leadership, customer communication, knowledge management, training and mentoring, translating complex findings into clear decisions |

## Featured projects

The repositories below are independent, runnable demonstrations inspired by real engineering problems. All systems, companies, people and tickets used in them are fictional; they contain no employer or customer implementations.

### AI workflows and support engineering

| Repository | What it shows |
| --- | --- |
| [agent-skills-support-playbook](https://github.com/mxml2112/agent-skills-support-playbook) | Agent skills for support work with explicit guardrails: read-only by default, drafts instead of sends, deterministic checks, and a human for every outward-facing action. |
| [integration-triage-lab](https://github.com/mxml2112/integration-triage-lab) | Evidence-first triage of API and catalog integrations: transport errors separated from data drift, and a validated handoff for AI-drafted escalations. |
| [support-casebook](https://github.com/mxml2112/support-casebook) | Reproducible support investigations: a small system with a defect, its logs, tests that isolate the cause and a reply to the customer. |
| [support-ops-board](https://github.com/mxml2112/support-ops-board) | A local board that answers "which tickets are my turn right now?" with explainable rules, SLA clocks and detection of misfiled tickets. [Live demo](https://mxml2112.github.io/support-ops-board/). |
| [incident-paging-drill-kit](https://github.com/mxml2112/incident-paging-drill-kit) | Major-incident paging made rehearsable: severity criteria as data, readiness checks, on-call policy simulation and scored drills. [Sample drill report](https://mxml2112.github.io/incident-paging-drill-kit/). |
| [support-kpi-report-studio](https://github.com/mxml2112/support-kpi-report-studio) | A helpdesk CSV export turned into KPIs, rule-based insights and an editable PowerPoint deck in one command. |

### Customer data and onboarding

| Repository | What it shows |
| --- | --- |
| [hierarchy-load-toolkit](https://github.com/mxml2112/hierarchy-load-toolkit) | A pre-flight linter and batch planner for bulk-loading an organisational hierarchy: lint, plan, verify, promote. |
| [user-list-matcher](https://github.com/mxml2112/user-list-matcher) | Matching messy lists of people against a user directory, with precision first, explainable scores and measured precision and recall. [Live review page](https://mxml2112.github.io/user-list-matcher/). |

### Maps and geodata

| Repository | What it shows |
| --- | --- |
| [map-overlay-pipeline](https://github.com/mxml2112/map-overlay-pipeline) | A georeferenced site plan turned into map tiles: Web Mercator maths, MBTiles packaging, validation and a web viewer. [Live demo](https://mxml2112.github.io/map-overlay-pipeline/). |

## Engineering principles

- **Evidence before conclusions.** A claim links to an observation, and a report says what was not checked.
- **Deterministic where possible.** Rules, linters and tests decide what is checkable; a person decides the rest.
- **Security by design.** Respect access boundaries, minimise data exposure and require approval for consequential actions.
- **Small and runnable.** Python, mostly standard library, with tests and CI in every featured repository.

## Use of AI

AI tools wrote most of the code, the tests and the first drafts of the text in these repositories. The problems, the methods and the design choices come from my own support work, and I review what is published.
