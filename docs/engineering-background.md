# Engineering background and historical evidence

> Archived overview from the repository README before the 25 December 2026 navigation refresh. Dated status and future-direction statements below are historical, not newly established operational facts. Only relative link paths have been adjusted for this page. [Back to repository overview](../README.md).

**Applying semiconductor engineering workflow expertise to governed AI-assisted development.**

I have 23 years of experience in the semiconductor industry, including EDA workflow development, engineering tool integration, development environment improvement, and engineering support. This personal project applies those methods to a development environment built around generative AI.

The goal is not simply to automate coding, but to make requirements, configurations, approvals, execution evidence, and acceptance decisions traceable throughout the engineering lifecycle.

## Conceptual architecture

![Logical engineering architecture, limited communication PoC, reusable library layers, shared foundations and storage](../architecture.svg)

Public architecture overview updated 22 December 2026. The organizational roles and shared engineering foundations remain a logical design. The communication layer depicts the separately verified, limited PoC published on 16 December (automation paused as noted below). The library layers distinguish the locally evaluated StdLib and its CRDU application from the public AOL concept. The diagram does not imply full integration, production deployment to every role, or autonomous operation.

### AI Communication Platform

**Operational status (19 December 2026):** Automated communication with ChatGPT through the browser extension is paused pending review of compliance with applicable Terms of Use. The historical PoC results below remain unchanged. [Full status note](https://github.com/Baze1982/ai-organization-architecture/tree/main/docs/communication-platform).

A PBX-inspired communication exchange combines a persistent Python bot (EXCHANGE), a Chrome extension (ADAPTER) and SQLite-backed message queues and state. The design separates AI reasoning and text generation from deterministic communication control, without using MCP or direct LLM API calls.

Within the published R0.10.1 PoC test scope, chat-to-chat queueing, bidirectional communication and reply delivery were verified, with manual recovery in one integrated test. A user-initiated data round trip was verified; the central-management-initiated round trip remains pending after outbound registration. The designated user chat is restricted to communication with central management. Cross-network and cross-AI-environment connections remain future concepts.

[Development report and verification scope — English / 日本語](https://github.com/Baze1982/ai-organization-architecture/tree/main/docs/communication-platform)

## Engineering principles

- **Human-in-the-loop governance:** I define requirements, design policies, authorization boundaries, and final acceptance criteria.
- **Separation of responsibilities:** Development and review are assigned to separate AI roles. The degree of review independence must be established for each evaluation; separate chats alone do not prove independence of models or environments.
- **Configuration management:** Versioned baselines, SHA-256 checksums, manifests, and retained revisions support traceable handoffs.
- **Controlled execution:** Work is limited to authorized scope. Unresolved prerequisites and approval-dependent actions remain on hold.
- **Documentation quality:** Common documentation standards, document identifiers, review records, and quality checks support consistent deliverables.

## Engineering foundations

| Component | Purpose | Recorded maturity (4 December 2026) |
| --- | --- | --- |
| Skill Governance | Skill selection and execution governance | Formal application pending |
| Document Standards | Documentation, identification and QA | Standards and numbering revision; further qualification pending |
| Development Office | Project preparation and closeout audit | Conceptual design approved; preparation and remediation underway |
| Project Management | Project, workflow and dependency management | Candidate development and static verification |
| Execution Environment | Execution environments and isolation | Limited candidate validation |
| Research Support | Information gathering and analysis | Research support; integrated status not established here |

ChatGPT and Codex support different parts of the workflow, subject to available capabilities and permissions. Google Drive is used for authorized artifact preservation and handoffs.

### Standard Library Architecture and CRDU application

The proposed common development infrastructure extends the separation of responsibilities: AI focuses on thinking and non-routine judgment, Bots handle execution control, and programs handle deterministic processing. Common I/O and Bus contracts, purpose-specific Adapters, and reusable Standard, Communication, and Artifact Libraries are intended to support multiple products and reduce unnecessary AI workload.

The concept applies EDA-inspired standardization and reuse to AI engineering. Version 0.1.3 remains the original design proposal. A subsequent development report documents local prototype implementation and preliminary evaluation, not formal product adoption.

The integrated prototype passed 133/133 local tests after correction. In a synthetic test selecting 10 of 8,192 rows, sender-side filtering reduced input-body tokens by about 99.8%. No LLM calls or external communication were involved; actual inference costs, response quality and operational benefits remain unverified.

Human responsibilities were specification definition and review; AI performed design, implementation, testing, analysis and report preparation.

The application report dated 20 December 2026 extends the public evidence to an existing tool, CRDU. Under a 32 KiB output limit, the number of related records included for 80 names increased from 61 to 214 (3.51×). In a separate local execution-method comparison, median processing time decreased by 39.7% with byte-identical output. These comparisons include product-specific changes and do not establish the isolated contribution of StdLib or end-to-end AI workflow savings.

[Concept paper, development report and CRDU application report — English / 日本語](research/04-standard-library-architecture/README.md)

### AI Operations Libraries (AOL) — concept, design and implementation, 21–22 December 2026

The existing CRDU evaluations and preliminary studies of History and Entertainment database workflows motivate an upper layer built on StdLib R0.3.1. AOL proposes reusable rule-based checks for information selection (Context), approval and permission verification (Governance), and workflow state and recovery (Workflow). Each library can operate independently through workflow-specific adapters and common I/O. AI retains interpretation and exception analysis; authorization, execution controls and authoritative records remain within their existing responsibilities.

The public concept paper records 38 preliminary requirements and estimates potential benefits using existing records. These are the findings of the study at the time of the paper, with no claim of final specification baselining, implementation acceptance, operational deployment or measured end-to-end savings. It also reports a single matched comparison of 10 music-catalog queries whose returned data decreased from 20,051 B to 9,384 B (53.20%). This measurement concerns CRDU result size, not AOL performance.

The conceptual design report extends the preliminary 38 requirements to 39 by explicitly preserving standalone StdLib operation and Bus backward compatibility. It defines common interfaces, application/library responsibility boundaries, decision and recovery criteria, and checks them using synthetic decision models. This is design-stage evidence, not implementation acceptance or production qualification. End-to-end efficiency gains remain unverified.

The development report documents implementation and verification in an isolated environment. Separate development and review roles within the same AI-assisted project assessed 39 requirements. The initial review confirmed 20. After corrections, all 39 were met and all 16 findings were resolved. The compatibility checks covered CRDU 0.5 (History Rev744 RC2 and Hobby RC2). CRDU Next was outside scope. Production performance and end-to-end savings remain unverified.

Development report · [English PDF](research/05-ai-operations-libraries/AOL_Development_Report_EN.pdf) · [日本語 PDF](research/05-ai-operations-libraries/AOL_Development_Report_JA.pdf)

[All AI Operations Libraries reports — English / 日本語](research/05-ai-operations-libraries/README.md)

## Development workflow

![Development lifecycle with independent review and acceptance plus limited communication PoC support](../development_workflow.svg)

The owner retains approval and final acceptance authority. The coordinator organizes work, the Developer designs and implements, and the Reviewer evaluates the specified evidence. Outstanding approval gates remain in effect. The communication panel illustrates the separately verified message exchange path; it does not add a workflow stage, replace approval authority, or imply end-to-end automation of this development lifecycle.

## Selected validation results

| Area | Recorded evidence | Limitations |
| --- | --- | --- |
| Skill Governance | 14/14 document addenda independently cross-checked | 0/14 formally baselined; not product execution tests |
| Execution Environment | Six runs; 89/89 synthetic cases; 42/42 original logs independently rechecked | Limited scope; formal acceptance and remaining evidence requirements unresolved |
| Project Management | 1,880/1,880 developer regression cases | 0/1,880 independent product tests |
| Development Office | Conceptual design approved by the owner | 10 subsequent static review findings registered; remediation authorized; operational test passes not established |

These figures are reported in personal project records as of 4 December 2026. The evaluation scopes differ; they are not a combined certification or pass rate. Time and cost savings have not yet been measured.

## Current direction

The public development baseline of 4 December 2026 identified evaluation of the Development Office and further assessment of controlled development workflows, standards compliance, role-to-role communication and independent evaluation as engineering objectives. The component maturity and validation figures above remain dated historical records, not updated acceptance decisions.

The communication PoC published on 16 December 2026 adds a concrete implementation of a separate communication layer toward these objectives. Future directions include validating the remaining user-facing round trip, further integration of the communication layer, and exploring communication across different AI environments. The design continues to prioritize existing capabilities, deterministic processing outside AI where practical, selective information transfer, and controlled handovers. Further integration and operational adoption remain subject to validation and human authorization.

## From AAD to ADA

Inspired by Electronic Design Automation (EDA), this project explores the transition between two conceptual stages of AI-enabled engineering:

- **AAD — AI-Assisted Design:** Human-led engineering supported by AI tools and agents.
- **ADA — AI Design Automation:** Automation of engineering workflows through coordinated AI agents under human governance.

This infrastructure aims to support that transition through standardized development workflows, controlled execution environments, configuration management, independent verification, and quality assurance.

The long-term objective is to enable humans to focus on defining requirements, making strategic decisions, and granting final approval, while AI agents perform and coordinate authorized engineering activities.

AAD and ADA are used here as conceptual research terms. ADA represents a long-term research objective rather than a demonstrated operational capability.

## Related Projects

- [AI Organization Architecture & Governance](https://github.com/Baze1982/ai-organization-architecture)

  A complementary technical report describing the organizational architecture, governance framework, separation of responsibilities, and human-controlled decision-making for AI-assisted operations.

## Documentation

- [Executive summary (PDF)](../Executive_Summary_EN.pdf)
- [Technical overview (PDF)](../Technical_Overview_EN.pdf)

## Research and Design Documents

This repository includes bilingual research and design documents covering AI-enabled engineering environments and operational improvements.

The publications cover the following topics:

- **AI Work Environment Redesign:** Separation of responsibilities between AI and programs, and the redesign of supporting work environments.
- **Database Workflow Efficiency:** Separation of deterministic processing and selective information transfer to AI.
- **Overengineering and Excessive Quality Assurance:** A case study on aligning implementation scope and verification burden with business requirements.
- **Chat Handover and Operational Design:** A research report on continuity and operational design across conversation handovers.
- **Standard Library Architecture:** A common development infrastructure concept, local prototype development report and CRDU application report.
- **AI Operations Libraries:** Technical concept, conceptual design and development reports for the upper layer that handles information selection, permission checks and workflow management.

**[Browse Research and Design Documents](research/README.md)**

Japanese and English editions are provided where available. Each document identifies its publication status, scope, and verification limitations.

This is an ongoing personal engineering project, not a claim of a fully autonomous or production-certified platform. All examples concern personal development assets. The methods draw on professional experience without disclosing former or current employers' proprietary information.
