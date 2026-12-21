# AI Operations Libraries (AOL)

**A proposed set of libraries for standardizing how AI manages tasks**

Public technical concept paper | 21 December 2026 | Proposal and preliminary requirements

- [English edition (PDF)](AI_Operations_Libraries_Concept_EN.pdf)
- [日本語版（PDF）](AI_Operations_Libraries_Concept_JA.pdf)

## Background and scope

Following the [Standard Library Architecture and CRDU application reports](../04-standard-library-architecture/README.md), this study looks beyond database search performance at the recurring checks required to start, resume and complete AI-assisted work. It proposes three independent libraries on StdLib R0.3.1, with common I/O and workflow-specific adapters.

| Library | Proposed responsibility |
| --- | --- |
| Context | Select applicable source versions and information, and identify what needs to be retrieved again. |
| Governance | Check applicable rules, approval scope, expiry and conflicts; hold actions if authorization cannot be verified. |
| Workflow | Check completion and duplicates, and identify possible restart points. |

AI remains responsible for interpreting evidence, evaluating results and analyzing exceptions. Individual workflows retain their approvals, authoritative records, execution and recovery responsibilities.

## Preliminary evidence and requirements

- A History database observation placed related-record searches at 0.475 s of approximately 320 s from work resumption to progress preservation (0.15%).
- In a single matched comparison across ten Entertainment database music-catalog queries, CRDU result size decreased from 20,051 B (baseline SQL) to 9,384 B (53.20% reduction), with matching results.
- The study identified 38 preliminary requirements: 24 candidates for the new libraries (7 Context, 10 Governance, 7 Workflow), 2 using existing functions, 5 retained with individual workflows and 7 across layers.

The paper also presents calculated reductions in the sizes of selected records and conditional estimates of reduced AI intervention. These figures have different measurement units and scopes. They do not establish AOL performance, final specification baselining, actual model token savings or improved end-to-end task time.

The paper reflects the study and proposal dated 21 December 2026. Implementation, operational evaluation and acceptance are separate stages.

## 日本語

標準ライブラリ（StdLib）の開発とCRDUへの適用に続き、検索前後にAIが繰り返す情報の選択、権限の照合、工程の管理を対象とした技術構想資料です。StdLib R0.3.1を基盤に、Context、Governance、Workflowの3ライブラリを独立して利用できる構成を提案します。

歴史DBの業務記録及び娯楽DBの音楽カタログ等の業務記録を用いて、構想時点の予備要求38件を整理しています。音楽カタログに関する同一10検索の単発比較では、検索結果の容量が20,051 Bから9,384 B（53.20%削減）となりました。

掲載する観測値・試算は対象範囲を限定したものです。AOLの実装結果、正式要求仕様の確定、業務全体の時間短縮、総トークン削減及び実製品での稼働実績は、本資料の報告範囲に含みません。

- [StdLib構想・開発・CRDU適用報告](../04-standard-library-architecture/README.md)
- [Back to Research and Design Documents](../README.md)
