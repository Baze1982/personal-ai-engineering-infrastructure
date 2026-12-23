# AI Operations Libraries (AOL)

**Concept, design and implementation of reusable checks for AI-assisted workflows**

## Publications

| Report | English | 日本語 | Scope |
| --- | --- | --- | --- |
| Technical concept | [PDF](AI_Operations_Libraries_Concept_EN.pdf) | [PDF](AI_Operations_Libraries_Concept_JA.pdf) | Proposal and 38 preliminary requirements; 21 December 2026 |
| Conceptual design report | [PDF](AOL_Conceptual_Design_Report_EN.pdf) | [PDF](AOL_Conceptual_Design_Report_JA.pdf) | Design and synthetic verification of 39 requirements; 21 December 2026 |
| Development report | [PDF](AOL_Development_Report_EN.pdf) | [PDF](AOL_Development_Report_JA.pdf) | Implementation and isolated verification, 22 December 2026 |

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

## Conceptual design outcomes

The conceptual design adds one development requirement to preserve standalone StdLib operation and backward compatibility with its Bus mechanism. It assigns all 39 requirements to responsible layers and defines their acceptance criteria. Context, Governance and Workflow remain independently selectable; actual execution and authoritative records remain with the host application.

| Design-stage verification | Recorded result |
| --- | --- |
| Requirement allocation | 39/39 assigned without duplication or omission |
| Standalone StdLib regression | 133/133 existing tests passed |
| Step-start prerequisites (synthetic model) | Only 1 of 1,080 combinations met all prerequisites and reached the host's final checks |
| Post-attempt conditions across six states (synthetic model) | 11,664/11,664 matched expectations |
| Split transfers and receipt checks (synthetic model) | 58,608/58,608 matched expectations |

These are different verification scopes; they are not additive. A correct hold counts as an expected result. The conceptual model does not establish AOL implementation acceptance, live deployment or measured workload, token or end-to-end time savings.

## Implementation and verification

The development report documents implementation and verification in an isolated environment. Separate development and review roles within the same AI-assisted project assessed 39 requirements. The initial review confirmed 20. After corrections, all 39 were met and all 16 findings were resolved. The compatibility checks covered CRDU 0.5 (History Rev744 RC2 and Hobby RC2). CRDU Next was outside scope. Production performance and end-to-end savings remain unverified.

## 日本語

標準ライブラリ（StdLib）の開発とCRDUへの適用に続き、検索前後にAIが繰り返す情報の選択、権限の照合、工程の管理を対象とした技術構想資料です。StdLib R0.3.1を基盤に、Context、Governance、Workflowの3ライブラリを独立して利用できる構成を提案します。

歴史DBの業務記録及び娯楽DBの音楽カタログ等の業務記録を用いて、構想時点の予備要求38件を整理しています。音楽カタログに関する同一10検索の単発比較では、検索結果の容量が20,051 Bから9,384 B（53.20%削減）となりました。

掲載する観測値・試算は対象範囲を限定したものです。AOLの実装結果、正式要求仕様の確定、業務全体の時間短縮、総トークン削減及び実製品での稼働実績は、本資料の報告範囲に含みません。

概念設計報告書では、StdLib単独動作とBus互換性の維持を独立要件として追加し、全39要求の責任分担と確認条件を整理しました。既存StdLibの回帰試験133件が合格し、合成モデルでは試行後条件11,664通り及び分割搬送・受領確認58,608通りが期待値と一致しました。操作を止めるべき条件で保留することも期待結果に含みます。設計段階の確認であり、AOL実装の受入認定、実環境起動、業務効率化の実測値を示すものではありません。

開発報告書では、同一のAI支援プロジェクト内で開発と検証の担当を分け、隔離環境で実装を検証しました。初回は39要求中20件が適合し、修正後は全39件が適合しました。指摘16件はすべて解消しました。互換性の検証対象はCRDU 0.5（歴史DB Rev744 RC2・娯楽DB RC2）です。CRDU Nextは対象外で、実運用時の性能や業務全体の削減効果は未検証です。

- [StdLib構想・開発・CRDU適用報告](../04-standard-library-architecture/README.md)
- [Back to Research and Design Documents](../README.md)
