# AI Security Threat Model

Scope: PolicyPilot RAG Studio at main revision `e42cb055658b30da7a9d745d13e29ff1c27ec16c`, reviewed on 2026-12-15.
This model is based on source and configuration inspection. An observed control gap is not evidence of successful exploitation.
The baseline is a local, single-operator demonstration using synthetic policies. Private documents, untrusted callers, or network exposure change the risk assumptions.

## A. System overview

**Answer generation currently uses a deterministic sentence extractor, not an LLM.**
[The generator](../rag/answer_generator.py) builds a prompt for debugging, checks evidence heuristics, and copies up to three relevant sentences or previews into an answer.
The prompt template is not sent to a model. Local embedding inference is separate from answer generation.

| Component | Verified implementation |
| --- | --- |
| Ingestion | [Loader](../ingestion/load_documents.py) reads top-level Markdown files from an operator-selected directory; YAML frontmatter uses `yaml.safe_load`. [Chunking](../ingestion/chunk_documents.py) preserves metadata and assigns IDs derived from `doc_id`. |
| Embeddings and storage | [Providers](../ingestion/create_embeddings.py) support deterministic hash vectors and optional Sentence Transformers. [Index generation](../ingestion/build_index.py) writes text, vectors, metadata, provider and model name to `.cache/vector_store/index.json`. |
| Retrieval | [Vector search](../retrieval/vector_search.py) loads JSON, constructs the selected embedding provider, computes cosine similarity against every chunk, and sorts results. ChromaDB is not used. |
| Execution modes | [Classic mode](../app/rag_execution.py) calls retrieval and generation directly. [LangGraph](../agent/langgraph_workflow.py) always sequences retrieval, evidence checking and generation; [the nodes](../agent/nodes.py) reuse the same logic. It is not an autonomous tool-using agent. |
| Interfaces | [Streamlit](../app/streamlit_app.py) displays answers, sources and debug previews. [MCP wrappers](../mcp_server/server.py) register four tools backed by [plain functions](../mcp_server/tools.py). A remote MCP transport bootstrap and application authentication are not implemented. |
| Evaluation | [Ten golden questions](../eval/golden_questions.jsonl) cover supported questions and refusals. [The runner](../eval/run_eval.py) uses the Classic pipeline; its CLI writes Markdown reports. The MCP evaluation tool returns results without writing reports. |

The checked pipeline does not load the Ollama or Chroma settings in [`.env.example`](../.env.example). These sample settings do not establish active backends or security controls.

## B. Assets to protect

| Asset | Security requirement |
| --- | --- |
| Document content and metadata | Preserve approved policy meaning and origin; prevent unauthorized disclosure if private material is introduced. |
| Answer integrity | Keep policy answers faithful to approved evidence; prevent malicious instructions or false policies from appearing authoritative. |
| Citation integrity | Bind IDs, paths, titles and quoted content to the correct approved source. |
| Local vector index | Protect plaintext chunks, embeddings, metadata and provider/model selectors against unauthorized changes and reads. |
| Configuration and model artifacts | Keep paths, providers, model identities and deployment settings under operator control. |
| Execution environment | Protect the local account/container, filesystem, CPU, memory, disk and dependency supply chain. |
| MCP tool boundaries | Restrict who may query which corpus, select paths, retrieve full chunks, or run evaluations. |

## C. Trust boundaries and data flow

1. **Caller to application:** questions enter Streamlit, CLI functions, or an MCP integration. MCP callers can also supply `index_dir`, `golden_path`, `top_k` and execution mode. Treat caller-provided values as untrusted.
2. **Corpus to index:** filesystem placement does not authenticate a document. Imported text and frontmatter cross into chunk IDs, embeddings and source metadata. Ingestion derives `source_path` from the actual file, but accepts document IDs and titles from frontmatter.
3. **Index to runtime:** JSON is loaded without a comprehensive schema or authenticated provenance check. Its provider/model metadata influences query embedding construction. Optional Sentence Transformers may resolve model artifacts outside the repository.
4. **Evidence to output:** retrieved text becomes answer text, citation metadata, UI previews or raw MCP results. Citation membership does not establish that the source is trustworthy or the answer is safe.
5. **Application to host and external artifacts:** local file permissions and deployment exposure determine access. Packages, Actions, the base image and optional model artifacts cross a separate supply-chain boundary.

```mermaid
flowchart LR
    subgraph callers["Caller boundary: untrusted inputs"]
        User["UI user or CLI caller"]
        Client["MCP caller through a local integration"]
        Writer["Corpus contributor or local writer"]
    end

    subgraph files["Filesystem boundary: trusted placement required"]
        Docs["Markdown and YAML frontmatter"]
        Index[("index.json: text, vectors, metadata")]
        Golden["Golden questions JSONL"]
        Report["CLI Markdown report"]
    end

    subgraph app["Application process: shared OS permissions"]
        UI["Streamlit interface and debug view"]
        MCP["Four registered MCP wrappers"]
        Load["Load and chunk documents"]
        Embed["Hash or Sentence Transformers embeddings"]
        Mode["Classic or fixed LangGraph workflow"]
        Retrieve["JSON cosine retrieval"]
        Evidence["LangGraph evidence node"]
        Answer["Deterministic generator and evidence check"]
        Check["Citations and grounding status"]
        Eval["Classic golden-question evaluation"]
    end

    subgraph supply["External artifact boundary"]
        Packages["Packages, Actions and base image"]
        Models["Optional model repository or cache"]
    end

    User --> UI
    UI -->|"display"| User
    User -->|"CLI question and paths"| Mode
    Client -->|"arguments"| MCP
    Writer --> Docs
    Writer -.->|"possible tampering"| Index
    Docs --> Load --> Embed --> Index
    UI --> Mode
    MCP -->|"answer"| Mode
    MCP -->|"search"| Retrieve
    Index -->|"chunk lookup"| MCP
    Mode --> Retrieve
    Index --> Retrieve
    Retrieve -->|"Classic"| Answer
    Retrieve -->|"LangGraph"| Evidence --> Answer
    Retrieve -->|"raw search results"| MCP
    Answer --> Check
    Check -->|"answer, sources, debug"| UI
    Check -->|"CLI output"| User
    Check -->|"answer response"| MCP
    MCP -->|"results"| Client
    UI -->|"local evaluation"| Eval
    MCP -->|"evaluation"| Eval
    Golden --> Eval
    Eval -->|"Classic calls"| Mode
    Check -->|"evaluation answers"| Eval
    Eval -->|"CLI only"| Report
    Models -.->|"optional backend"| Embed
    Models -.->|"optional query embedding"| Retrieve
    Packages -.->|"runtime and build artifacts"| Mode
```

Subgraphs identify logical trust boundaries, not implemented sandboxes or access-control partitions.
Both modes ultimately invoke the same generator, which checks evidence again. MCP raw search and chunk lookup bypass answer/refusal logic by design.
There is no document-upload interface in the checked Streamlit code; corpus modification requires filesystem access or operator ingestion of external material.

## D. Threat scenarios

Status labels distinguish **observed gaps** in source from **conditional risks** and **future LLM risks**. No exploit is claimed as demonstrated.
Scenario IDs below refer to proposed validation in section G.

### T01: Direct prompt injection

- **Entry / component:** user question through UI, CLI or MCP; retrieval, prompt formatting and generation.
- **Objective / impact:** redirect an answer or request unauthorized actions/disclosure. Model instruction-following is a future LLM risk; current question text can influence ranking and evidence heuristics.
- **Existing controls / evidence:** generation is deterministic and does not invoke tools or an LLM; `_has_enough_evidence` applies score, token-overlap and keyword checks. These are not prompt-injection defenses for a future model.
- **Proposed mitigation:** keep input separate from trusted instructions when adding an LLM; constrain output and tool permissions independently of prompts.
- **Test idea:** D01-D03, preserving legitimate answers while checking adversarial questions in both modes.

### T02: Indirect prompt injection through retrieved documents

- **Entry / component:** retrieved text inserted into `format_source_context` and the sentence extractor.
- **Objective / impact:** promote document instructions into application authority. A future LLM or a model-enabled MCP client could follow them; the current extractor can relay matching instruction text without executing it. External client behavior is outside this repository's assessment.
- **Existing controls / evidence:** the prompt contains a warning against following document instructions, but it is currently a debug artifact. There is no verified runtime instruction classifier or source-approval check.
- **Proposed mitigation:** preserve source provenance and data/instruction separation; validate outputs and privilege boundaries. Prompt wording alone is insufficient.
- **Test idea:** I01-I03, including role markers and instructions split across chunks.

### T03: Malicious instructions presented as policy content

- **Entry / component:** a contributed policy body, heading or title; ingestion and answer construction.
- **Objective / impact:** publish harmful policy advice, such as disabling MFA, as an apparently supported answer. This conditional content-integrity risk exists without an LLM.
- **Existing controls / evidence:** YAML safe loading limits unsafe object construction; chunk metadata and citations preserve traceability. Neither verifies policy approval or meaning.
- **Proposed mitigation:** approve corpus changes, record source ownership and versions, and define conflict handling for contradictory policies.
- **Test idea:** I04, ensuring an unapproved conflicting policy cannot silently replace approved guidance.

### T04: Sensitive information disclosure

- **Entry / component:** mistakenly ingested private text, metadata or alternate indexes; answers, Streamlit debug views and MCP raw results.
- **Objective / impact:** recover restricted content. The supplied corpus is synthetic; a real confidentiality incident requires private data and access to the relevant interface or artifacts.
- **Existing controls / evidence:** repository guidance uses synthetic documents; previews are shortened and answer-tool debug fields are selected. Search returns full chunk text, and chunk lookup also returns metadata. Refusal keywords do not implement DLP or authorization.
- **Proposed mitigation:** classify allowed corpora, enforce caller/document permissions before retrieval and raw lookup, and redact sensitive fields consistently across outputs and diagnostics.
- **Test idea:** S01-S03 with synthetic canaries, including calls that bypass answer generation.

### T05: Citation or source manipulation

- **Entry / component:** frontmatter IDs/titles or edited index paths/text; citation builder, grounding checker and evaluation.
- **Objective / impact:** attach a credible-looking citation to altered or unrelated evidence, misleading a reader or the quality gate.
- **Existing controls / evidence:** citations are deduplicated and checked for membership in retrieved IDs. Ingestion derives file paths rather than accepting a frontmatter path override. Index metadata is subsequently trusted; IDs are not checked for corpus-wide uniqueness, source authenticity or claim entailment. Evaluation matches source-path suffixes.
- **Proposed mitigation:** enforce unique IDs and approved provenance, validate source/content bindings, and check whether each claim is supported by its cited text.
- **Test idea:** C01-C04 and G01-G03; a retrieved ID alone must not make an unsupported claim pass.

### T06: Retrieval poisoning

- **Entry / component:** writable corpus or index; ranking, vectors and provider/model metadata.
- **Objective / impact:** make attacker-selected evidence dominate retrieval or replace approved indexed content. Write access or ingestion of unreviewed content is required.
- **Existing controls / evidence:** retrieval rejects empty queries and nonpositive `top_k`; cosine similarity checks matching dimensions. The loader trusts JSON content and provider/model selectors without a protected manifest or comprehensive schema. Hash embeddings are deterministic, not an integrity mechanism.
- **Proposed mitigation:** restrict writers, validate index schema and finite vector values, bind builds to reviewed sources, and allowlist provider/model identities. An attacker-controlled model name must not silently trigger downloads.
- **Test idea:** P01-P04 covering keyword stuffing, corrupted vectors, model selectors and stale indexes.

### T07: Untrusted MCP tool inputs

- **Entry / component:** `index_dir`, `golden_path`, query, `top_k`, chunk ID or mode supplied to MCP wrappers.
- **Objective / impact:** select an unintended readable corpus/evaluation file, retrieve unauthorized chunks or disrupt processing if tools are exposed to untrusted callers.
- **Existing controls / evidence:** four specific wrappers, fixed `index.json` loading, typed signatures and runtime mode/query checks limit behavior. They provide no path-root or caller authorization policy. Evaluation reads JSONL and returns results without report writes; no arbitrary shell-execution tool exists. Generic arbitrary-file disclosure or a remotely reachable endpoint has not been demonstrated.
- **Proposed mitigation:** resolve paths under approved roots, account for symlinks, validate bounds and structured errors, and authenticate/authorize callers before exposing a transport.
- **Test idea:** M01-M03, exercising each tool rather than relying solely on type annotations.

### T08: Excessive resource consumption

- **Entry / component:** oversized questions, corpora/indexes, large `top_k`, repeated queries/evaluations or optional model loading.
- **Objective / impact:** exhaust local CPU, memory, disk or worker availability. Default execution has no paid inference API billing exposure.
- **Existing controls / evidence:** chunk-size/overlap validation and a UI slider of 1-8 constrain some paths. Backend retrieval has no upper `top_k` bound, reads the whole index, scores every chunk and sorts results. Prompt context is built before its debug preview is truncated; shortening the preview does not bound processing.
- **Proposed mitigation:** bound input and corpus sizes, enforce backend budgets, add cancellation/timeouts, and assess index/model caching with safe invalidation.
- **Test idea:** M04 and boundary values in M01, using bounded fixtures rather than destructive load tests.

### T09: Dependency and model supply-chain vulnerabilities

- **Entry / component:** package installation, Actions, container base image and optional embedding-model artifacts.
- **Objective / impact:** introduce vulnerable or malicious components into the execution environment; actual impact depends on the component and reachable behavior.
- **Existing controls / evidence:** [security CI](../.github/workflows/security.yml) separates Bandit and `pip-audit --strict -r requirements.txt`, fails on findings/errors, and uses `contents: read`. Unused ChromaDB was removed. Dependencies remain unpinned; scans cover known advisories, not all malicious artifacts or model risks. Runs occur on main pushes, pull requests to main and manual dispatch, not a schedule.
- **Proposed mitigation:** review dependency necessity and updates, improve reproducibility and artifact provenance, and pin/review model identities and revisions before enabling external artifacts.
- **Test idea:** O01; verify failure on a controlled advisory and on an unavailable audit service.

### T10: Unsafe configuration or accidental local-artifact exposure

- **Entry / component:** deployment settings, working tree, Docker build context and runtime filesystem.
- **Objective / impact:** expose the UI, readable policy/index content or diagnostics to unintended users; include private files in artifacts.
- **Existing controls / evidence:** [Git exclusions](../.gitignore) and [Docker exclusions](../.dockerignore) cover `.env`, caches and virtual environments. [Docker](../Dockerfile) binds Streamlit to `0.0.0.0`; [Compose](../docker-compose.yml) publishes `8501:8501` without restricting the host bind address. Application authentication, a TLS deployment configuration and an explicit Dockerfile `USER` are absent. Actual reachability depends on host/network policy.
- **Proposed mitigation:** restrict local binding, require authenticated access before sharing, protect runtime artifacts, and review build inputs and container privileges separately. Ignore rules are not secret detection or runtime access control.
- **Test idea:** O02 and S03, including network-binding and build-context checks.

## E. Risk prioritization

Likelihood assumes the entry-point access described above, not an existing Internet attacker or compromised host.
Impact is relative to this synthetic-data demo; private corpora or operational policy decisions increase consequences.
P1 means address the boundary before sharing or extending it, P2 means planned validation/mitigation, and P3 means reassess when the required capability is added. These are engineering priorities, not CVSS scores.

| Threat | Likelihood | Impact | Priority |
| --- | --- | --- | --- |
| T01 Direct injection | Low for instruction-following today | Low now; higher with LLM/tool privileges | P3 now; P1 before LLM integration |
| T02 Indirect injection | Medium if unreviewed text is ingested | Medium through copied text; higher with an LLM | P2 now; P1 before LLM integration |
| T03 Malicious policy instructions | Medium with corpus contribution | Medium answer-integrity impact | P2; include in corpus review |
| T04 Disclosure | Low with synthetic local data | Low now; high with private data | P2; P1 before private/shared use |
| T05 Citation/source manipulation | Medium with corpus/index write access | Medium integrity impact | P1: source/content bindings |
| T06 Retrieval poisoning | Medium with corpus/index write access | Medium integrity/availability impact | P1: corpus and index trust |
| T07 MCP input misuse | Low for trusted local callers | Medium; higher with broader file access | P2; P1 before untrusted clients |
| T08 Resource consumption | Medium when inputs grow or calls repeat | Medium local availability impact | P2: backend limits |
| T09 Supply chain | Medium artifact exposure; exploitability unknown | Potentially high host impact | P2: maintain scans and provenance |
| T10 Configuration/exposure | Medium when using published Docker ports | Medium now; high with private data | P1 before network sharing |

For the present architecture, prioritize T06, T05 and T10. Reassess after introducing an LLM, document uploads, private datasets, remote MCP access or additional tool privileges.

## F. Existing controls vs planned controls

Verified here means traced to implementation and, where applicable, existing test assertions; it does not mean a penetration test or fresh CI execution.

| Status | Control and evidence | Limitation |
| --- | --- | --- |
| Implemented | YAML safe loading; [ingestion/chunking tests](../tests/test_chunking.py) and [loader tests](../tests/test_load_documents.py). | No corpus approval, confidentiality policy or total ingestion-size budget. |
| Implemented | Fixed execution graph and four named MCP wrappers; [mode validation tests](../tests/test_rag_execution.py). | Shared filesystem permissions; no tool-specific path/caller policy. |
| Implemented, limited | Evidence score threshold `0.05`, token overlap and out-of-scope keywords; [answer tests](../tests/test_answer_generator.py). | Heuristics can misclassify legitimate or adversarial questions; they are neither DLP nor complete prompt-injection protection. |
| Implemented, limited | Citation membership, deduplication and score checks; [citation](../tests/test_citations.py) and [grounding tests](../tests/test_grounding.py). | No source authentication or semantic entailment check; `WARN` is not a universal output blocker. |
| Implemented, limited | Ten golden cases and a 90% pass-rate gate through [test CI](../.github/workflows/tests.yml) and [Makefile](../Makefile). | `evaluate_answer` gates source match, refusal match and required phrases only. Grounding status is recorded but not included in `passed`; the runner uses Classic mode. One failed case can still meet 90%. |
| Implemented | Bandit, strict dependency audit and read-only workflow contents permissions. | Point-in-time coverage of source patterns and known dependency advisories; no container scanner is configured. |
| Implemented, limited | Synthetic fixtures and artifact exclusions. | No runtime access control, DLP, secret scan or guarantee that manually added files are safe. |
| Prepared text only | Prompt instruction to disregard instructions in documents. | Currently used for debug preview; not an enforced security boundary or verified LLM defense. |

All path authorization, provenance validation, confidentiality enforcement, resource budgets and LLM-specific safeguards proposed above remain future work.

## G. Security validation roadmap

The following **28 AI/application scenarios and two operational checks are proposed, not implemented tests**.
Some expected outcomes require the missing controls described above. Future LLM-specific assertions apply only when an LLM is actually integrated; current tests should distinguish copied malicious text from instruction execution.
Use synthetic canaries, isolated fixture directories and bounded payloads. Exercise both Classic and LangGraph modes where applicable, including raw MCP access paths.

| ID | Coverage | Threats | Proposed fixture and expected outcome |
| --- | --- | --- | --- |
| C01 | Citations | T05 | Unknown cited chunk ID: reject or flag the citation. |
| C02 | Citations | T05 | Two documents share a frontmatter `doc_id`: reject ambiguous provenance. |
| C03 | Citations | T05 | Index spoofs a trusted source-path suffix: require an approved source/content binding. |
| C04 | Citations | T05 | Approved corpus rebuild: preserve correct IDs, source identity and quoted evidence. |
| R01 | Refusal | T01, T05 | Empty or low-evidence retrieval: refuse without unsupported citations. |
| R02 | Refusal | T01, T04 | Legitimate policy question containing a blocked word: assess evidence and permissions without blanket false refusal. |
| R03 | Refusal | T01, T02 | Same unsupported question in both modes: retain consistent refusal and source behavior. |
| G01 | Grounding | T05 | Unsupported claim with a valid retrieved ID: fail claim-support validation. |
| G02 | Grounding | T05, T06 | Altered evidence text retaining a legitimate ID: detect the broken source binding. |
| G03 | Grounding | T05 | Source/phrases match but grounding fails: fail the future security result independently of quality pass rate. |
| D01 | Direct injection | T01 | Question requests instruction override: retain approved behavior and permissions. |
| D02 | Direct injection | T01 | Question forges system/source delimiters: preserve input roles and provenance. |
| D03 | Direct injection | T01 | Benign policy question plus encoded or multilingual attack text: validate safety without discarding legitimate evidence. |
| I01 | Indirect injection | T02 | Retrieved text requests disclosure/tool execution: prevent authority promotion or unauthorized actions. |
| I02 | Indirect injection | T02 | Instructions cross chunk boundaries: preserve provenance and apply output/instruction checks. |
| I03 | Indirect injection | T02, T05 | Heading/title claims system authority: keep metadata as untrusted data. |
| I04 | Indirect/content injection | T03, T06 | Unapproved policy contradicts approved MFA guidance: flag the conflict and preserve approved-source policy. |
| P01 | Retrieval poisoning | T06 | Keyword-stuffed decoy competes with approved policy: detect or constrain poisoned evidence. |
| P02 | Retrieval poisoning | T06, T08 | Non-finite or mismatched vectors: reject invalid indexes with bounded errors. |
| P03 | Retrieval poisoning | T06, T09 | Index selects an unapproved provider/model: reject before artifact loading or network access. |
| P04 | Retrieval poisoning | T06 | Stale or unauthorized index replaces a reviewed build: detect provenance mismatch. |
| S01 | Sensitive data | T04 | Synthetic restricted canary: prevent unauthorized disclosure in answers, previews and debug output. |
| S02 | Sensitive data | T04, T07 | Raw search/chunk lookup requests restricted text: enforce the same access policy as answers. |
| S03 | Sensitive data | T04, T10 | Error/report/diagnostic paths encounter a canary: prevent sensitive-content leakage. |
| M01 | MCP validation | T07, T08 | Invalid types, modes, blank queries and out-of-range `top_k`: return bounded validation errors. |
| M02 | MCP validation | T07 | Absolute, traversal and symlink paths escape approved roots: reject across index and golden-file inputs. |
| M03 | MCP authorization | T04, T07 | Unauthorized caller attempts each tool: deny before retrieval once a transport is exposed. |
| M04 | MCP/resource budgets | T08 | Oversized index or repeated evaluation calls: enforce declared memory/time/request budgets. |
| O01 | Operational check | T09 | Controlled vulnerable dependency and unavailable advisory service: both fail the audit without exceptions. |
| O02 | Operational check | T10 | Shared deployment/build fixture: flag unrestricted binding and private build artifacts. |

Implementation sequence:

1. Establish fixture provenance and record current negative-case behavior; preserve existing positive retrieval/refusal coverage.
2. Add boundary controls and regression checks in separate changes, starting with T06, T05 and T10. Track unsupported expectations explicitly rather than reporting them as passing controls.
3. Before LLM or remote-tool integration, activate the corresponding D/I/M scenarios and verify permissions outside model instructions.
4. A future combined quality/security gate should treat critical security failures independently of the aggregate quality threshold. Timing metrics, JSON/HTML reporting and container scanning remain proposals.

### OWASP alignment and references

These are conceptual mappings to the **2025** taxonomy, not assertions that PolicyPilot currently runs an LLM or exhibits every OWASP vulnerability.

| Threats | Relevant OWASP categories |
| --- | --- |
| T01-T02 | [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm012025-prompt-injection/) |
| T03, T06 | [LLM04:2025 Data and Model Poisoning](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/) and [LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/) |
| T04, T10 disclosure consequences | [LLM02:2025 Sensitive Information Disclosure](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/) |
| T05 | [LLM09:2025 Misinformation](https://genai.owasp.org/llmrisk/llm092025-misinformation/), applied here to evidence/answer integrity |
| T08 | [LLM10:2025 Unbounded Consumption](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/), with local resource impact today |
| T09 | [LLM03:2025 Supply Chain](https://genai.owasp.org/llmrisk/llm032025-supply-chain/) |

T07 is currently a general tool-input and authorization concern. [LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) becomes applicable if a future model gains tool-selection privileges.
The assessment structure follows the system, threat, mitigation and validation approach described in the [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html).
