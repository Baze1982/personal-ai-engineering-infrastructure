# Personal AI-Assisted Engineering Infrastructure

**From EDA to AAD, Toward ADA — applying semiconductor engineering practices to AI-assisted engineering.**

Drawing on 23 years of semiconductor and EDA engineering experience, this independent research and development project builds reusable infrastructure for AI-assisted software development, research and knowledge management.

The objective is to reduce human workload while keeping requirements, execution, evidence and decisions traceable. AI handles reasoning and non-routine judgment; software handles deterministic processing; humans retain final decision and approval authority.

![Research direction: Electronic Design Automation (EDA) → AI-Assisted Design (AAD) → AI Design Automation (ADA)](https://raw.githubusercontent.com/Baze1982/Baze1982/main/assets/research-direction.png)

AAD and ADA describe a research direction, not demonstrated fully autonomous engineering.

**Start here:** [Research publications — English / 日本語](docs/research/README.md) · [Executive summary (PDF)](Executive_Summary_EN.pdf) · [Technical overview (PDF)](Technical_Overview_EN.pdf) · [Engineering profile](https://github.com/Baze1982)

## Engineering architecture

| Layer | Responsibility | Published material |
| --- | --- | --- |
| Organization & governance | Role separation, authorization boundaries, final human decisions | [AI Organization Architecture](https://github.com/Baze1982/ai-organization-architecture) |
| Common processing | Typed I/O, Bus, selective data transfer and reusable deterministic components | [Standard Library (StdLib)](https://github.com/Baze1982/ai-engineering-standard-library) |
| Operational checks | Context selection, approval and permission checks, workflow state and recovery | [AI Operations Libraries (AOL)](docs/research/05-ai-operations-libraries/README.md) |
| Communication | PBX-inspired exchange, queueing and reply delivery | [Communication Platform PoC](https://github.com/Baze1982/ai-organization-architecture/tree/main/docs/communication-platform) |
| Engineering foundations | Skill governance, documentation standards, development and project management, execution and research support | [Detailed engineering background](docs/engineering-background.md) |

[View the conceptual architecture diagram](architecture.svg) · [View the development workflow diagram](development_workflow.svg)

The diagrams remain published design snapshots; they do not establish full integration or deployment. The library reports below record subsequent evidence at their respective evaluation stages.

## Selected published engineering results

| Evaluation | Recorded result | Scope |
| --- | --- | --- |
| StdLib R0.3.1 | 133/133 tests passed | Local prototype after correction |
| Selective information transfer | About 99.8% fewer counted input-body tokens | Synthetic selection of 10 from 8,192 rows; no LLM calls |
| CRDU related-record retrieval | 61 → 214 records (3.51×) | 80 names; 32 KiB output limit |
| CRDU execution-method comparison | 39.7% lower median processing time | Separate local comparison; byte-identical output |
| AOL implementation and verification | 20/39 → 39/39 requirements met; 16/16 findings resolved | Isolated verification by separate development and review roles |
| AI Communication Platform | Bidirectional queueing and reply delivery verified | Limited R0.10.1 PoC; one integrated test required manual recovery |

[StdLib concept, development and CRDU application reports](docs/research/04-standard-library-architecture/README.md) · [AOL development report: English PDF](docs/research/05-ai-operations-libraries/AOL_Development_Report_EN.pdf) · [日本語 PDF](docs/research/05-ai-operations-libraries/AOL_Development_Report_JA.pdf)

These results have different evaluation scopes. Product-specific changes contributed to the CRDU comparisons; the isolated contribution of StdLib was not established. The AOL verification is not production qualification. No claim is made about actual model inference costs, total token savings, or end-to-end operational efficiency.

**Communication status (19 December 2026):** Automated ChatGPT communication through the browser extension is paused pending review of applicable Terms of Use. The central-management-initiated user round trip and cross-AI-environment interoperability remain unverified. [Status and scope](https://github.com/Baze1982/ai-organization-architecture/tree/main/docs/communication-platform).

## Research and design publications

| Topic | Focus |
| --- | --- |
| AI work environment redesign | Separating AI reasoning from supporting software |
| Database workflow efficiency | Deterministic processing and selective information transfer |
| Overengineering and excessive QA | Aligning verification effort with operational goals |
| Chat handover and operational design | Preserving continuity and authoritative records |
| [Standard Library Architecture & CRDU](docs/research/04-standard-library-architecture/README.md) | Common components and application evaluation |
| [AI Operations Libraries (AOL)](docs/research/05-ai-operations-libraries/README.md) | Context, Governance and Workflow: concept, design and implementation |

**[Browse all publications — English / 日本語](docs/research/README.md)**

## Development principles

- Separate AI reasoning from deterministic software and execution control.
- Reuse common interfaces and components rather than duplicate product-specific functions.
- Keep development, review, authorization and final human acceptance distinct.
- Measure benefits against actual operational objectives; distinguish design, implementation, verification and operational use.
- Preserve versioned baselines, evidence, and handovers; hold affected actions when prerequisites or authorization cannot be established.

Separate AI roles do not by themselves establish independent models or execution environments.

## Related repositories

| Repository | Purpose |
| --- | --- |
| [Baze1982](https://github.com/Baze1982) | Engineering profile and portfolio |
| [AI Engineering Standard Library](https://github.com/Baze1982/ai-engineering-standard-library) | Experimental reusable Python components, tests and benchmarks |
| [AI Organization Architecture & Governance](https://github.com/Baze1982/ai-organization-architecture) | Organizational design, governance and communication |
| [AI Organization Observations](https://github.com/Baze1982/ai-organization-observations) | Continuing AI-generated observation reports and provisional analyses |
| [Personal Dashboard](https://github.com/Baze1982/personal-dashboard) | Product information for a read-only ChatGPT plugin candidate |

---

The [previous detailed engineering overview](docs/engineering-background.md) preserves the dated December 2026 component maturity, verification figures and historical context.

This is an ongoing independent personal engineering project, not a fully autonomous or production-certified platform. The work draws on professional experience without disclosing former employers' proprietary information or implying their endorsement.
