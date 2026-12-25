## Software Testing & Test Automation

> **A green result has to be earned.**
> I test one real system at a time, end to end: requirements, test design, automation, one official run, bug reports and traceability, with checks shown to fail before their passes are trusted.

![Playwright](https://img.shields.io/badge/Playwright-UI_%26_API-2EAD33?logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-pytest-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQL_testing-4169E1?logo=postgresql&logoColor=white)
![k6](https://img.shields.io/badge/k6-Performance-7D64FF?logo=k6&logoColor=white)
![ZAP](https://img.shields.io/badge/ZAP-Security-00549E)
![Pact](https://img.shields.io/badge/Pact-Contract_testing-0B6B9A)
![Docker](https://img.shields.io/badge/Docker-Local_test_systems-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?logo=githubactions&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-AI_agents_%2B_human_gates-D97757?logo=anthropic&logoColor=white)
![ISTQB](https://img.shields.io/badge/ISTQB-CTFL_v4.0.1_%C2%B7_CT--AI_v2.0-2563EB)

---

## Featured projects

Each project targets one working system and reports what was actually found, including what failed and what could not be concluded.

| Project | System under test | Scope | Outcome | CI |
|---|---|---|---|:-:|
| **[playwright-ai-qa-portfolio](https://github.com/MyHanhYuuki/playwright-ai-qa-portfolio)** | SauceDemo, Restful-Booker (public practice sites) | Web UI and REST API, 5 features | 231 test cases · 57 bugs (3 Critical) · 34/34 acceptance criteria traced | [![CI](https://github.com/MyHanhYuuki/playwright-ai-qa-portfolio/actions/workflows/playwright.yml/badge.svg)](https://github.com/MyHanhYuuki/playwright-ai-qa-portfolio/actions/workflows/playwright.yml) |
| **[ai-chatbot-testing](https://github.com/MyHanhYuuki/ai-chatbot-testing)** | RAG customer-support chatbot built in the project (Ollama, FastAPI) | Accuracy, hallucination, consistency, prompt injection, data leakage | Release `bot-v0.4.1` · red team of 112 attacks · [system card](https://github.com/MyHanhYuuki/ai-chatbot-testing/blob/main/docs/system-card.md) · [demo](https://myhanhyuuki.github.io/ai-chatbot-testing/) | — |
| **[qa-security-zap-playwright-by-template](https://github.com/MyHanhYuuki/qa-security-zap-playwright-by-template)** | OWASP Juice Shop 20.5.0 (local) | Access control of the basket and order API, passive ZAP scan | 12 test cases · 4 access-control bugs (2 Critical) | [![CI](https://github.com/MyHanhYuuki/qa-security-zap-playwright-by-template/actions/workflows/checks.yml/badge.svg)](https://github.com/MyHanhYuuki/qa-security-zap-playwright-by-template/actions/workflows/checks.yml) |
| **[qa-performance-k6-by-template](https://github.com/MyHanhYuuki/qa-performance-k6-by-template)** | QuickPizza 0.15.32 + PostgreSQL (local) | One journey against 9 NFRs: load, stress, spike, soak | Expected load p95 109 ms (limit 1,000 ms), 0% errors · spike reported as inconclusive | [![CI](https://github.com/MyHanhYuuki/qa-performance-k6-by-template/actions/workflows/checks.yml/badge.svg)](https://github.com/MyHanhYuuki/qa-performance-k6-by-template/actions/workflows/checks.yml) |
| **[qa-database-sql-by-template](https://github.com/MyHanhYuuki/qa-database-sql-by-template)** | Pagila on PostgreSQL 18.7 (local) | Constraints, functions, triggers, partitions, migration, concurrency | 25 test cases · 4 High product bugs · 3 data-quality bugs (1 Critical) · race results as x/20 | [![CI](https://github.com/MyHanhYuuki/qa-database-sql-by-template/actions/workflows/checks.yml/badge.svg)](https://github.com/MyHanhYuuki/qa-database-sql-by-template/actions/workflows/checks.yml) |
| **[qa-api-contract-testing-pact](https://github.com/MyHanhYuuki/qa-api-contract-testing-pact)** | Spring PetClinic Microservices 4.2.0 (local) | Consumer-driven contracts with Pact and a Pact Broker, resilience of the gateway with Toxiproxy | 21 test cases · 8/8 acceptance criteria · 5/5 negative controls red · circuit breaker opened at call 97 of 100 as configured · no product bugs | [![CI](https://github.com/MyHanhYuuki/qa-api-contract-testing-pact/actions/workflows/checks.yml/badge.svg)](https://github.com/MyHanhYuuki/qa-api-contract-testing-pact/actions/workflows/checks.yml) |
| **[qa-api-fuzzing-schemathesis](https://github.com/MyHanhYuuki/qa-api-fuzzing-schemathesis)** | Toolshop sprint5 with bugs and sprint5 reference (local) | OpenAPI fuzzing with Schemathesis and property-based tests with Hypothesis on the catalog and cart API, two versions compared | 13 test cases · 2,666 generated cases · 11 bugs, all reproduced (1 Critical: delete without a token) · 4/4 negative controls red | [![CI](https://github.com/MyHanhYuuki/qa-api-fuzzing-schemathesis/actions/workflows/checks.yml/badge.svg)](https://github.com/MyHanhYuuki/qa-api-fuzzing-schemathesis/actions/workflows/checks.yml) |
| **[qa-web-api-playwright-by-template](https://github.com/MyHanhYuuki/qa-web-api-playwright-by-template)** | Toolshop (local) | Login, UI and API | 19 test cases · 4 bugs | [![CI](https://github.com/MyHanhYuuki/qa-web-api-playwright-by-template/actions/workflows/checks.yml/badge.svg)](https://github.com/MyHanhYuuki/qa-web-api-playwright-by-template/actions/workflows/checks.yml) |

## QA Agent Kit

**[qa-agent-kit](https://github.com/MyHanhYuuki/qa-agent-kit)** turns what these projects learned into a reusable kit: rules, 18 agent definitions, pipelines, checklists, starter code and lessons learned. A new test project copies it and only has to provide the system under test.

```mermaid
flowchart LR
    T[Template for a test type] --> P[Real project built from it]
    P --> L[Lessons and review findings]
    L --> T
```

- **v0.2.0**: topics for web and API, security, performance and databases; each `-by-template` project above is the real run of one topic
- **v0.3.0, advanced API testing**: contract testing with Pact, run for real in `qa-api-contract-testing-pact`; API fuzzing and property-based testing with Schemathesis, run for real in `qa-api-fuzzing-schemathesis`
- **Quality of the kit itself**: an automated checker for links, codes, counts and privacy; one PM review and one QA review per topic

## How I work

- **Human gates, AI hands.** Claude Code agents draft, script and run; a person approves each gate and a separate reviewer agent checks every step before it is committed.
- **No false greens.** Each check is first shown to fail on a broken case; a run that could pass for the wrong reason counts as a defect of the test setup.
- **One official run.** Results are not rerun until green; nondeterministic results are reported as x/N, and inconclusive ones are called inconclusive.
- **Oracles from requirements.** Expected results come from the specification or an independent query, never from the code under test; data anomalies become questions before they become bugs.
- **Reproducible by design.** Pinned versions and image digests, test data downloaded by checksum, systems under test running locally, CI on every project built from the kit.

## Learning

- **[istqb-study](https://github.com/MyHanhYuuki/istqb-study)**: ISTQB self-study for CTFL v4.0.1, CT-AI v2.0, CTAL-TA v4.0 and CTAL-TAE v2.0: lessons per learning objective, bilingual English/Vietnamese practice questions and timed mock exams, usable on the [study site](https://myhanhyuuki.github.io/qa-learning-notes/#istqb)
- **[qa-learning-notes](https://github.com/MyHanhYuuki/qa-learning-notes)**: senior-level study notes in Vietnamese (test design, test management, quality leadership, API, automation, SQL, non-functional testing, review question banks), with a [study site](https://myhanhyuuki.github.io/qa-learning-notes/)
- **[learn-ai-automation-test](https://github.com/MyHanhYuuki/learn-ai-automation-test)**: the first QA pipeline with Claude Code subagents and Playwright
- **Earlier software projects (2021–2023)**: C#, Java, C++, Dart, ASP.NET MVC, .NET Core with Angular, HTML/CSS/JavaScript

---

<sub>Systems under test are open-source demo applications run locally or public practice sites used within a request budget. No company code, credentials or production data are used.</sub>
