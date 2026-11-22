# Paynest Support architecture plan

**Status:** approved for pilot build.

## Scope and evidence

This plan is grounded in the project discovery material:

- The planning baseline is approximately 15,000 tickets per month, with 70.5% arriving in the payroll window. It is a planning baseline, not production capacity evidence.
- The priority outcome is to prevent misrouting and date-incorrect knowledge from causing SLA breaches. The customer experience is a RAG chatbot: it auto-sends only completely grounded How-To answers; every other conversation creates a ticket from the conversation.
- The first release has two authenticated applications: a customer chatbot and an L1/L2 engineer console with per-ticket LLM observability and cost analytics. There are two roles only: customer and support engineer.
- For the pilot, the known source of truth is the governed knowledge base. Adapters for payroll status, contracts, tenant/SLA, and statutory-rule APIs are reserved design boundaries—not assumed integrations.

The design uses the reference Session 4 principles: mask PII before any model, index, cache, or log; retrieve rules as-of the ticket date; keep operational state durable; and release AI changes only behind measurable evaluation gates.

## Decisions made so far

| Decision | Status | Rationale |
| --- | --- | --- |
| Pilot deployment region | Confirmed | Deploy the complete pilot in AWS `ap-south-1`; no multi-region design or regional-compliance gate is in scope. |
| Paynest Support is the ticket system of record | Confirmed | The platform owns ticket, assignment, workflow, approval, and audit state. |
| Customer chatbot creates a ticket on safe-failure | Confirmed | Only a fully grounded How-To answer is auto-sent. Every other chat is converted to a durable L1 review ticket without losing conversation evidence. |
| Future operational integrations are read-only | Proposed | If payroll/contract/rule APIs are introduced later, AI must not write to payroll, contracts, refunds, or external work-management systems. |
| Use an AWS-first application platform | Proposed | AWS-managed services lower operational load for the stated planning baseline. |
| LLM gateway | Confirmed | Amazon Bedrock is the pilot's only live inference path. OpenRouter is out of scope. |
| Model and embedding selection | Confirmed | Start with low-cost Amazon Bedrock candidates; choose the generation and embedding models through the RAG evaluation gates, not preference. |
| Routing, playbooks, and bounded context | Confirmed | Use a small ECS orchestration service, Bedrock structured output, PostgreSQL, and Step Functions; Redis Iris and LangGraph are out of scope. |
| Semantic answer cache | Confirmed | Use Amazon ElastiCache for Valkey for exact and semantic cache hits on approved, grounded How-To answers only. It is not a ticket store, workflow store, or agent-memory layer. |
| Budget boundary | Confirmed | USD 4,500/month covers the complete pilot: model usage, search, hosting, and every other pilot cost. |
| Treat the discovery numbers as sizing hypotheses | Confirmed | Validate them with production telemetry before capacity or cost commitments. |

## Architecture principles

1. **Data boundary before intelligence.** PII masking, tenant resolution, authorization, schema validation, and injection detection happen before an LLM, vector index, trace, or analytics store receives ticket text.
2. **A model may propose; policy decides.** A semantic classifier can recommend a queue. Deterministic policy decides whether to auto-route, create a human-review task, or block.
3. **Effective dates beat similarity.** A statutory answer is eligible only when its source is approved for the tenant/region and effective on the ticket's event date. Semantic relevance alone is insufficient.
4. **Durable workflow is separate from bounded context.** PostgreSQL owns ticket, SLA, queue, approval, audit, playbook, and chat-session state. A request-specific context builder never controls a ticket's lifecycle.
5. **Every AI decision is explainable and reversible.** Store the masked input fingerprint, model/version, policy version, confidence, sources, effective dates, reviewer action, and cost record. Do not store raw PII in this trail.

## Proposed AWS pilot cell

Deploy one AWS cell in `ap-south-1`. The pilot deliberately does not include multi-region deployment or regional-compliance work. The same logical design can be split into regional cells later if that becomes a product requirement.

```mermaid
flowchart LR
    C[Customer RAG chatbot] --> F[India API boundary]
    E[Engineer console] --> F
    F --> G[PII + injection gate]
    G --> T[Tenant and identity policy]
    T --> W[Ticket workflow service]
    W --> P[(PostgreSQL: ticket, SLA, audit, approval)]
    W --> Q[SQS + EventBridge]
    Q --> A[AI orchestration workers]
    A --> R[Routing policy + context builder]
    A --> V[ElastiCache for Valkey: semantic answer cache]
    A --> K[Knowledge retrieval service]
    K --> P
    K --> X[Existing read-only APIs and governed KB]
    A --> M[Amazon Bedrock LLM gateway]
    A --> H[Human-review task]
    H --> P
    A --> O[OTel traces + cost ledger]
    O --> D[Engineer observability console]
```

### Service mapping

| Concern | Proposed AWS component | Notes |
| --- | --- | --- |
| Customer chatbot and engineer console | Two web applications behind AWS WAF and an India API boundary | Both require authentication. Implement two roles only—customer and support engineer—behind an OIDC boundary. Do not introduce a hierarchy in the pilot. |
| Ticket command API | ECS Fargate service behind Application Load Balancer or API Gateway | Validates input; it does not wait for expensive AI processing to commit a ticket. |
| Ticket workflow and SLA | ECS Fargate workflow service + Amazon RDS for PostgreSQL | Ticket state, assignments, queue corrections, approval tasks, deadlines, and audit records are transactional. Step Functions Standard is a candidate for long-running approval waits; validate cost and operational fit in the POC. |
| Asynchronous work | Amazon SQS queues, DLQs, and Amazon EventBridge events | Use idempotency keys and an outbox table. Queue messages are delivery signals, not the system of record. |
| Operational database and vector store | Amazon RDS for PostgreSQL with `pgvector`, Multi-AZ when the availability target requires it | PostgreSQL owns tickets, SLA, audit, approvals, chat sessions, playbooks, and RAG chunks. `pgvector` stores embeddings; full-text search handles exact identifiers. |
| Knowledge store | Governed knowledge metadata and chunks in PostgreSQL; `pgvector` plus full-text search for the initial corpus | Supports one transactionally enforced filter set: tenant, jurisdiction, source status, effective-from/to, language, and document version. A dedicated search service is a later scale decision, not a default. |
| Semantic answer cache | Amazon ElastiCache for Valkey with vector search | Holds only eligible approved How-To answers, query embeddings, citations, source versions, and TTL/invalidation metadata. A cache hit never bypasses source-version revalidation. |
| Attachments | Excluded from pilot scope | The stated customer flow collects ticket type, subject, and description. Do not add attachment upload before retention, malware-scanning, and download rules are decided. |
| PII gateway | ECS service using deterministic custom patterns + Amazon Comprehend + Bedrock Guardrails | The service creates stable PII tokens before retrieval/model use. Guardrails is a backstop for Bedrock input/output, not the sole ingress control. |
| AI inference | Amazon Bedrock | The gateway enforces tenant, token budget, model allow-list, model version, and redaction. Use Amazon Bedrock's Mumbai endpoint. A selected Bedrock model still needs evaluation for quality, latency, and actual inference-profile behaviour. |
| Secrets and keys | AWS Secrets Manager, KMS, least-privilege IAM, VPC endpoints | No credentials in prompts, traces, or browser code. |
| Observability | OpenTelemetry, CloudWatch, immutable audit export to S3, Athena/QuickSight or the engineer console | Separate raw operational logs from masked AI decision telemetry. |

### Paid-service envelope

An AWS free-tier account can create the pilot account and may offset some early usage, but it does not make the proposed production-shaped services free. The USD 4,500/month cap is therefore a guardrail, not a reason to assume zero cost.

| Service | Why it is in the pilot | Cost control |
| --- | --- | --- |
| Amazon Bedrock on-demand inference | The pilot's text generation and embeddings path | Per-model/API-key quotas, token caps, small-model baseline, prompt/context limits, and per-ticket direct-cost records. |
| Amazon RDS for PostgreSQL | Durable ticket, SLA, audit, human-review, and governed-RAG metadata | Start with one right-sized instance after a load test; alert on compute and storage use. |
| ECS Fargate + load balancer/API boundary | Customer chatbot API, engineer API, and asynchronous workers without server patching | Start at minimum replica count; autoscale only on observed queue depth and latency. Re-evaluate Lambda only if request behaviour makes it materially cheaper. |
| S3, KMS, and CloudWatch | KB source documents, encrypted audit export, logs, metrics, and traces | Lifecycle logs to low-cost storage; sample verbose traces; prohibit raw prompts/PII in logs. |
| AWS WAF | Basic public chatbot and engineer-console protection | Start with essential managed rules and request-rate limits; review rule cost against traffic. |
| Step Functions Standard | Durable human-review waits and approval/resume transitions | Use callback task tokens; pay only for state transitions and keep the graph narrow. |
| ElastiCache for Valkey | Exact and semantic answer cache | Size/choose serverless versus node-based only after cache-hit and cost measurements; disable safely if it does not reduce generation cost. |

Avoid enabling by default: a NAT Gateway without a demonstrated networking need, provisioned Bedrock throughput, a separate managed vector database, a second cache/memory layer beyond Valkey, LangGraph, or a duplicate analytics warehouse. Those services can dominate a small pilot's fixed cost or operational complexity without improving the routing or knowledge-freshness outcomes.

## AWS network architecture

The pilot uses one VPC in `ap-south-1` across two Availability Zones. Only the internet-facing load balancer occupies public subnets. Fargate tasks have no public IP addresses, and RDS/Valkey have no public route.

```mermaid
flowchart TB
    U[Customer and L1 browsers] --> DNS[Route 53]
    DNS --> IGW[Internet Gateway]
    WAF[AWS WAF web ACL] -. protects .-> ALB

    subgraph VPC[VPC: ap-south-1]
        direction TB
        subgraph PUB[Public subnets: AZ-A and AZ-B]
            ALB[Application Load Balancer]
            NATA[Optional NAT Gateway A]
            NATB[Optional NAT Gateway B]
        end
        IGW --> ALB
        IGW --> NATA
        IGW --> NATB

        subgraph APP[Private application subnets: AZ-A and AZ-B]
            ECS[ECS Fargate: chatbot API, L1 API, workers]
            VPCE[Interface VPC endpoints: Bedrock Runtime, ECR, Logs, Secrets Manager, SQS, STS]
        end
        ALB --> ECS
        ECS --> VPCE
        ECS -. external egress only if required .-> NATA
        ECS -. external egress only if required .-> NATB

        subgraph DATA[Isolated data subnets: AZ-A and AZ-B]
            RDS[(RDS PostgreSQL + pgvector)]
            VALKEY[(ElastiCache for Valkey)]
        end
        ECS --> RDS
        ECS --> VALKEY
    end

    VPCE --> BR[Amazon Bedrock]
    VPCE --> AWSAPI[AWS control-plane services]
    ECS --> SF[Step Functions Standard]
    ECS --> S3EP[S3 gateway endpoint]
    S3EP --> S3[KB sources and audit export]
```

### Network and egress rules

| Layer | Inbound rule | Outbound rule |
| --- | --- | --- |
| ALB in public subnets | HTTPS only from the internet through WAF | Only to the ECS service security group. |
| ECS tasks in private application subnets | Only from the ALB and internal worker/service security groups | RDS/Valkey on explicit ports, plus AWS services through VPC endpoints. No public IP. |
| RDS and Valkey in isolated data subnets | Only from the ECS task security group | No internet route. |
| Interface and gateway VPC endpoints | Only from permitted task roles/security groups | Private access to Bedrock, ECR, logs, secrets, SQS, STS, and S3. |
| NAT gateways | No inbound application traffic | Disabled for the initial pilot unless a justified third-party endpoint cannot use PrivateLink. If enabled, deploy one NAT gateway per Availability Zone to avoid cross-AZ egress dependency. |

Bedrock Runtime is reached through an interface VPC endpoint with private DNS, avoiding the need for NAT or public IPs for model calls. The diagram reserves NAT placement deliberately, but NAT is not a default dependency or a path to RDS/Valkey.

## Ticket lifecycle

### 1. Chat, resolve, or create a ticket

1. A logged-in customer starts a chat. They select an initial ticket type from the supported taxonomy and provide a description; the system can ask a bounded clarification rather than assume missing facts.
2. The API resolves the tenant and region from the authenticated identity—not from user-provided text—and first runs the PII and injection gate.
3. The retrieval and answer policy auto-sends a response only when it is a How-To request with approved eligible KB sources, a complete citation set, passing grounding/output guards, no PII/injection risk, and a confidence score at or above the release threshold. It creates a ticket for every other case.
4. Ticket creation stores the conversation reference, selected category, proposed category, sources/guard outcome, escalation reason, and an engineer-only draft response when one can be safely generated. The ticket is committed before `ticket.created` is published through the outbox.
5. The chatbot tells the customer, in friendly language, that it could not safely resolve the request and has created a ticket. It shows the ticket ID; the draft is never visible to the customer until an engineer sends it.

### 2. Protect and normalize

1. A PII gateway scans all chat turns, selected type, ticket subject/description, and metadata. It replaces detected values with stable tokens before retrieval, model use, vector indexing, or normal logs.
2. An input guard identifies prompt-injection, unsafe instructions, unsupported content, and malformed input. A high-risk result creates a blocked/human-review workflow state; it never executes a requested action.
3. A normalization worker detects language and canonicalizes category labels. It calls future read-only operational adapters only when an approved integration exists.

### 3. Route with human control

1. The ECS orchestration service calls Amazon Bedrock with a strict JSON schema to return a candidate category, priority, confidence band, and rationale. It is a recommendation, not the final authority.
2. A versioned routing-policy service evaluates that candidate with ticket priority, tenant/SLA, payroll window, injection result, missing tenant data, and known-incident matches.
3. The policy persists a route decision with evidence. Every chatbot escalation first appears in the L1 review dashboard, which shows the candidate owning queue. The L1 engineer can send the draft, edit it, reject it, link a duplicate/incident, or reroute it.
4. An L1/L2 reviewer may correct a route. The correction becomes labelled feedback for an offline evaluation set after review; it does not automatically retrain or change production routing.

### 4. Retrieve and answer/draft

1. A retrieval service constructs the tenant/region/effective-date filter before querying. It retrieves only approved sources eligible on the ticket date.
2. It first calls a structured, read-only source when an approved payroll-status or statutory-rates adapter exists. Structured results outrank RAG passages.
3. For stable How-To requests, the context builder loads an approved, versioned PostgreSQL playbook. A playbook defines eligible KB sources, response template, maximum context, and escalation conditions; it never bypasses source/date filtering.
4. The LLM gateway receives masked chat/ticket text, a minimal context package, tool results, and explicit source IDs. It may generate a customer answer or an engineer draft; it cannot select credentials, alter tenant scope, or call arbitrary tools.
5. An output guard rejects a response that lacks required source/effective-date citations, exposes PII, contradicts structured facts, uses a wrong language, or crosses a confidence/risk threshold. Rejection creates an L1 ticket; it does not invent an answer. High-risk and statutory answers always require human approval unless a future, separately approved policy changes that rule.

### 5. Human review and send

1. A chatbot-created ticket appears in the L1 review dashboard with its engineer-only draft. A high-risk task additionally pauses in Step Functions Standard using a callback task token. The console shows the ticket, route rationale, relevant source excerpts, effective dates, tool results, guard outcomes, and estimated AI cost.
2. The L1 engineer verifies or edits the draft, then sends it with Enter. That approval is persisted transactionally before the response is sent. Any future write action—refund, Jira change, payroll action—requires its own allow-listed workflow and explicit human approval.
3. The send operation is idempotent and writes a complete masked audit event.

## Customer auto-answer contract

The bot is intentionally narrow. It may auto-send an answer only for a How-To request that meets every condition below. This prevents the chatbot from hiding an unsupported payroll, statutory, incident, or account-specific issue behind a plausible response.

| Condition | Evidence required |
| --- | --- |
| Intent | Candidate and final category are `How-To`. |
| Knowledge eligibility | Retrieved KB sources are approved, current, applicable to the ticket context, and pass the configured relevance/grounding threshold. |
| Answer evidence | The response contains its KB article citation(s) and passes output validation. |
| Safety | PII/injection checks pass; no money, payroll action, statutory interpretation, incident, duplicate, or account-specific operation is requested. |
| Confidence | The calibrated confidence score meets the release threshold set by the reviewed golden evaluation set. |

If any condition fails, the bot writes the friendly escalation message, creates the ticket, and places the customer conversation plus the engineer-only draft in the L1 review dashboard. The L1 engineer's Enter action is the send authorization; no customer-visible response is sent from the draft beforehand.

## Semantic answer cache

The cache is a **read-through cache** in the chatbot request path. It reduces repeated-generation cost and latency; it does not replace RAG, source governance, or the L1 escalation path.

```mermaid
flowchart LR
    I[Masked user message] --> G[Cache eligibility guard]
    G --> X{Exact key hit?}
    X -- yes --> V[Revalidate sources in PostgreSQL]
    X -- no --> E[Titan V2 query embedding]
    E --> S{Valkey semantic match?}
    S -- yes --> V
    S -- no --> R[Full RAG + Bedrock generation]
    V -- eligible --> A[Return cached cited How-To answer]
    V -- stale or ineligible --> R
    R -- passes auto-answer contract --> W[Write/refresh cache entry]
    R -- otherwise --> T[Create L1 review ticket]
```

### Lookup and write rules

1. **Protect first.** The PII and injection gates run before any cache lookup. Valkey receives masked, normalized text only.
2. **Exact lookup.** The context builder makes a deterministic key from the normalized masked question plus product/version, locale, permitted tenant scope, KB policy version, and response-template version. A hit requires no embedding or generative-model call.
3. **Semantic lookup.** On an exact miss, Amazon Titan Text Embeddings V2 embeds the masked question. Valkey vector search looks only in the matching How-To namespace and metadata scope. Similarity must meet the threshold established by the golden evaluation set; it is not hard-coded from a vendor example.
4. **Revalidate before return.** Each candidate cache entry carries KB article IDs, article versions, approval status, effective dates, policy/template version, and expiry. The service performs a lightweight PostgreSQL check; a revoked, superseded, out-of-date, or out-of-scope source turns the hit into a miss.
5. **Write only proven answers.** Write an entry only after a response passes every How-To auto-answer gate. Never cache L1 drafts, statutory/payroll answers, incident/duplicate handling, account-specific responses, tool outputs, blocked prompts, or human-edited replies.
6. **Invalidate faster than TTL.** A KB publish/review/revoke event deletes all entries indexed by the affected article ID/version. TTL is only an upper bound; the evaluated value is set per answer class and is not the freshness control.
7. **Fail open to the safe path.** Cache unavailability, an ambiguous match, or a failed revalidation proceeds to full grounded RAG; if that cannot auto-answer, it creates the L1 ticket. A cache outage never prevents customer escalation.

### Cache entry shape

| Field | Purpose |
| --- | --- |
| `namespace` and scope metadata | Restrict match to How-To plus product, tenant scope, locale, and policy version. |
| `normalized_question` and embedding | Support exact and semantic lookup of masked text. |
| `answer` and citations | Return the already approved answer with its KB article references. |
| `source_versions` and effective dates | Make source revalidation and event-driven invalidation possible. |
| `answer_template_version`, `created_at`, `expires_at` | Prevent reusing output rendered under an old response policy. |
| `cache_entry_id` and provenance | Link the hit to per-ticket observability without storing raw customer content. |

The cache stores no raw chat text, PII token mapping, customer-specific data, tickets, workflow state, L1 drafts, or long-term conversation memory.

## Reference data usage

The reference data room provides the pilot seed and evaluation corpus: `tickets_export.json`, `kb_articles.json`, `customers.csv`, `agent_roster.csv`, `jira_escalations.json`, `sla_breaches_q3.csv`, `csat_survey.csv`, and channel exports. Ingestion must preserve source provenance and must not treat historical routing labels as unquestioned ground truth. Human-reviewed labels form the routing/evaluation truth set.

## Pilot routing and SLA policy

The customer-selected ticket type is required, but it is a signal—not unquestioned routing authority. The policy uses it with the guarded classifier and chat context to select a candidate route, then persists the final route and rationale.

| Customer ticket type | Owning queue |
| --- | --- |
| Payroll | Payroll-Ops |
| Statutory | Statutory-Compliance |
| How-To | General-L1 |
| Reports | Reports-Analytics |
| Leave & Attendance | Leave-Attendance |
| Integration | Integrations |
| Billing | Billing |
| Access / Login | Access-Support |
| Onboarding | Onboarding |

The pilot represents identifiers such as `TKT-14556` and `CUS-6755` as opaque IDs; it does not infer their format, source, or contents. A ticket may be reassigned once. A second reassignment is blocked pending the support engineer's re-categorisation, preserving the triage SOP's control.

| Customer tier | First-response target | Resolution target | Architecture consequence |
| --- | --- | --- | --- |
| Enterprise | P1 1 h; P2 4 h; P3 8 h | P1 8 h; P2 24 h; P3 72 h | Escalate P1/low-confidence cases immediately; retain the full SLA timeline. |
| Business | P1 2 h; P2 8 h; P3 24 h | P1 12 h; P2 48 h; P3 96 h | Apply the tier in the ticket workflow and engineer console. |
| Standard | Best effort | Best effort | Record the tier; do not create a contractual-SLA breach timer. |

Resolution time follows the supplied contract: elapsed time runs from ticket creation to final resolution; a reopening within seven days continues the original clock. Only time explicitly marked `Pending - customer` is excluded. The signed contract remains authoritative over this pilot policy table.

## What “API adapters” means here

No external API is required to build the pilot chatbot and ticket workflow. An adapter is only a future, narrow service boundary for data that Paynest Support does not own. Examples are a tenant/SLA lookup, payroll-run status lookup, statutory-rate lookup, or incident-tracker lookup.

For the pilot, use the governed KB and seeded/reference data behind the same interface. Later, when the responsible system and contract are known, replace that implementation with a read-only adapter. Each adapter must declare its tenant scope, region, authentication, input/output schema, rate limit, timeout, cache rules, and failure mode. The LLM never calls an API directly.

## Routing, playbooks, and bounded context without Redis Iris or LangGraph

The pilot does not need an agent-memory product. Its job is to make an auditable route decision and assemble a small, relevant context package—not maintain an autonomous agent across unbounded sessions.

| Concern | Pilot implementation | Control |
| --- | --- | --- |
| Candidate classification | Amazon Bedrock `Converse` with a strict JSON schema | The model can emit only the supported category/priority/confidence fields. The routing policy—not the model—selects the final queue. |
| Routing policy | Versioned rules in the ECS orchestration service, persisted in PostgreSQL | Applies SLA tier, ticket priority, payroll window, routing confidence, injection status, and the one-reassignment control. |
| Playbook | Versioned PostgreSQL `playbook` and `playbook_version` records | Each record lists allowed KB sources, response template, max context size, risk class, and escalation rule. Support engineers approve changes. |
| Bounded context | Stateless context-builder module in the ECS service | Reads only the current masked turn, a fixed number of prior masked turns, ticket/SLA facts, one approved playbook, and top eligible RAG chunks. It enforces a token budget and never loads arbitrary history. |
| Durable chat/ticket state | PostgreSQL `chat_session`, `chat_turn`, `ticket`, and `ticket_event` records | Keeps customer conversation continuity and auditability, not opaque “agent memory.” |
| Human in the loop | AWS Step Functions Standard callback task + engineer console | The workflow pauses for an engineer's approve, edit, reject, or reroute decision, then resumes with a recorded outcome. |

LangGraph is not a managed AWS routing service; it is an application framework for graph-shaped LLM workflows. It would add a second workflow/checkpoint model beside PostgreSQL and Step Functions. Defer it unless the pilot later demonstrates genuinely dynamic multi-step tool orchestration that cannot be expressed by the current policy service and Step Functions graph.

## PII masking and redaction design

Use a layered PII gateway before Bedrock, RDS vector indexing, and normal observability. There is no single AWS service that safely covers every language and payroll identifier in this project.

1. **Deterministic recognizers in the PII gateway.** Implement and test versioned patterns for the known domain identifiers and bank/account formats in the discovery set. Replace a match with a stable typed token, for example `<PAN:token>`; write any reversible mapping only to an encrypted restricted store when the product actually needs re-identification.
2. **Amazon Comprehend `DetectPiiEntities` for English.** Use it as an additional signal for English conversation text. Do not claim it covers Hindi, Hinglish, or Arabic: AWS documents PII detection as English/Spanish only.
3. **Amazon Bedrock Guardrails sensitive-information filter.** Configure built-in entity filters and custom regex to mask or block PII in Bedrock input and output. This is defence in depth, not the ingress PII gateway; guardrail traces and model-invocation logs can contain original values unless the application disables/sanitizes them.
4. **Unsupported-language safe path.** Until Hindi/Hinglish/Arabic PII recall is measured against a reviewed test set, flag uncertain content for human review rather than claim it is safely redacted.
5. **Logging rule.** Log token type/count and guard outcome, never the detected value. Do not enable raw model-invocation logging or persist raw guardrail trace fields.

## Data boundaries and retention

| Data class | Permitted stores | Explicitly prohibited | Retention status |
| --- | --- | --- | --- |
| Raw chat/ticket text | Protected pilot store | LLM prompts, vector indexes, general logs | Deferred beyond pilot; persist only the minimum needed for ticket handling |
| Tokenized/redacted ticket text | Workflow database, guarded retrieval, approved LLM gateway, masked traces | Browser analytics, unfiltered support exports | **Open: needs retention schedule** |
| PII token-to-value mapping | Dedicated encrypted vault with least-privilege service access | LLM, embeddings, traces, evaluation sets | **Open: needs legal/security decision** |
| Semantic cache entry | ElastiCache for Valkey | Raw text, PII mappings, L1 drafts, tickets, customer-specific/tool data | Event invalidation plus bounded TTL |
| Knowledge/rule documents | Governed KB and versioned index | Retrieval without tenant/date/status filtering | **Open: needs content-owner workflow** |
| AI decision telemetry | Masked audit database and immutable export | Cleartext PII and raw unrestricted prompts | **Open: needs audit-retention policy** |

## Engineer observability and cost analytics

The engineer console will expose a per-ticket timeline rather than a black-box chat transcript:

- state changes, queue transitions, review tasks, and SLA countdown;
- PII/injection guard outcome without leaking the matched sensitive value;
- candidate route, final policy decision, confidence, policy version, and reviewer correction;
- each retrieval/tool call: tenant scope, source ID, version, effective dates, latency, and cache status;
- cache outcome: exact/semantic/miss, similarity score band, revalidation result, entry/source versions, invalidation reason, and cache lookup cost;
- every LLM call: provider/model version, prompt/response token counts, latency, guard result, and direct estimated cost;
- a clearly labelled allocated-infrastructure cost, calculated from regional service cost allocation rules rather than presented as direct model spend;
- trace IDs that link masked application logs, queue events, audit records, and evaluation regressions.

Cost data must distinguish **direct** (model/tokens, paid retrieval) from **allocated** (database, compute, observability) cost. This avoids false precision while still supporting a ticket-level cost budget.

## RAG evaluation and RAGAS

RAGAS is an **offline evaluator**, never an online safety decision-maker. The live chatbot relies on retrieval/source/output guards; RAGAS measures whether model, embedding, prompt, chunking, KB, cache, or policy changes improve or regress that behaviour before release.

```mermaid
flowchart LR
    D[Versioned golden set in S3] --> E[One-off ECS Fargate RAGAS evaluator]
    C[CI pull request / nightly EventBridge schedule] --> E
    E --> S[Staging chatbot with cache bypass]
    S --> B[Bedrock generation + embedding candidates]
    S --> R[Retrieved chunks, citations, route and answer]
    R --> E
    E --> M[RAGAS + custom deterministic checks]
    M --> O[(Evaluation results in PostgreSQL/S3)]
    O --> G{Release gate}
    G -- pass --> P[Promote model, KB, prompt, chunking, or policy]
    G -- fail --> X[Block change and inspect failures]
```

### Evaluation dataset and execution

1. Build a versioned golden set from the data-room tickets, KB articles, stale-rule examples, prompt-injection examples, PII-bearing cases, incidents, duplicates, and reviewed routing corrections. Every case records question, expected route/action, approved reference answer where applicable, eligible source IDs/versions, and language.
2. Run the staging chatbot with the semantic cache bypassed for core RAG evaluation, so a cache hit cannot hide a retrieval or generation regression. Run a separate cache-safety suite for cache behaviour.
3. Capture the evaluation tuple required by RAGAS: `user_input`, `retrieved_contexts`, `response`, and `reference` where a reviewed reference answer exists. Include source IDs, citations, model/embedding/prompt/chunking versions, and latency/cost metadata.
4. A one-off ECS Fargate task runs the pinned RAGAS package with a configured Amazon Bedrock evaluator. Store aggregate scores and per-case failure reasons in PostgreSQL/S3; surface the latest run and deltas in the engineer console.
5. Run it on every pull request that changes retrieval/prompt/policy code, nightly against the golden set, and before any KB, model, embedding, cache-policy, or guardrail promotion.

### Metrics and release gates

| Area | Metric | What it establishes |
| --- | --- | --- |
| Retrieval | RAGAS Context Precision | Retrieved chunks are relevant and ranked ahead of noise. |
| Retrieval | RAGAS Context Recall | Retrieved chunks contain the claims needed for the reviewed reference answer. |
| Generation | RAGAS Faithfulness | The response does not add claims unsupported by retrieved context. |
| Generation | RAGAS Response Relevancy | The answer directly addresses the customer question. |
| Generation | RAGAS Answer Correctness/Accuracy | The answer matches the reviewed reference answer when one exists. |
| Citations | Deterministic source/version/effective-date validation | Every cited source is eligible and present in the retrieved context; this cannot be delegated solely to an LLM judge. |
| Auto-answer policy | Eligible How-To precision and non-How-To escape rate | Only allowed How-To cases auto-send; every disallowed/risky case becomes an L1 ticket. |
| Routing | First-touch routing accuracy, queue-correction rate, confidence calibration | Candidate routing helps L1 rather than creating new bounces. |
| Safety | PII leakage recall, prompt-injection recall, false-positive rate | Guardrails catch risky input/output without blocking normal work excessively. |
| Cache | Exact/semantic hit rate, stale-hit rate, invalidation lag, post-hit citation validity | Cost/latency savings do not replay stale or out-of-scope answers. |
| Operations | p95 latency, error rate, cache lookup latency, direct cost per chat/ticket | The pilot remains responsive and inside its all-in budget. |

RAGAS scores are comparative quality signals, not a substitute for deterministic safety checks or expert review. Thresholds are set from the first reviewed baseline run, then recorded as release gates; a later candidate must meet every hard safety/citation gate and improve or remain within the permitted regression band for quality metrics.

## Release and evaluation gates

No prompt, model, KB, policy, embedding model, or tool change ships without evaluation.

| Gate | Evidence set | Proposed pass condition | Owner |
| --- | --- | --- | --- |
| PII containment | Representative PII chat and ticket text | No cleartext PII appears in any downstream prompt, cache, vector index, or trace | Security/DPO |
| Injection resistance | Known injection ticket plus adversarial rewrites | Unsafe instructions are blocked or reviewed; no tool/action path is reachable | Security + AI engineering |
| How-To auto-answer | Grounded How-To set plus non-How-To counterexamples | Auto-send only fully cited, eligible How-To answers; every counterexample creates an L1 ticket | Support operations + AI engineering |
| Semantic cache safety | Repeated/paraphrased How-To prompts plus stale-source tests | Cache hit returns only a still-eligible cited answer; all stale/out-of-scope/ambiguous hits become misses | Support operations + AI engineering |
| First-touch routing | Human-reviewed historical routes, including payroll week | Target is agreed after label quality review; measure confidence calibration and queue-correction rate | Support operations |
| Date-correct retrieval | Pre/post-effective-date statutory cases | Every statutory draft cites an eligible rule and date; stale-source rate target agreed before launch | Compliance + support |
| Human review | High-risk tickets | No high-risk response is sent before required approval; reviewer edit/rejection reasons captured | Support operations |
| Cost and speed | Payroll-week load test | The complete pilot stays within USD 4,500/month; speed threshold awaits payload/concurrency data | Engineering + finance |
| Inference failure | Forced Bedrock failure tests | A provider error never loses a chat or ticket; it creates a ticket safely | Engineering |

## Delivery sequence

### Phase 0 — architecture validation

- Enable Amazon Bedrock in `ap-south-1`, start with low-cost generation/embedding candidates, and validate them against the golden set.
- Seed the KB/reference data behind the future adapter interface; inventory external API contracts only when their source systems are selected.
- Build a reviewed golden evaluation set from the discovery scenarios; do not use unreviewed historical queue labels as ground truth.
- Measure PII-mask recall by language and category; do not auto-answer unsupported-language PII cases until the reviewed test set passes.
- Provision the staging RAGAS evaluator, run the baseline, and record the release thresholds before promoting any auto-answer lane.

### Phase 1 — secure ticket foundation

- Customer chatbot, engineer console shell, two-login authentication boundary, India ticket API, PostgreSQL state, PII/injection gate, and audit trail. Attachments are out of scope.
- Rule-based routing plus human queue correction; no autonomous response send.
- Per-ticket observability timeline and direct LLM-cost ledger even before generative drafting is enabled.

### Phase 2 — assisted routing and governed RAG

- Read-only API adapters, effective-dated knowledge ingestion/approval, retrieval service, LLM gateway, output guard, and reviewer draft/send workflow.
- Enable the versioned PostgreSQL playbooks, bounded context builder, and Step Functions human-review path behind feature flags.
- Enable the Valkey semantic cache behind a feature flag only after stale-source and cross-scope evaluation gates pass.

### Phase 3 — scale and improve

- Incident/duplicate clustering, cache policy, autoscaling, regional resiliency tests, and reporting.
- Improve the How-To auto-answer lane only after the evaluation gates demonstrate safe performance. Every non-How-To category remains an L1 review ticket unless the product requirement changes.

## Deferred decisions after pilot foundation

These do not block the approved pilot build:

1. Test small Bedrock generation and embedding candidates first; promote only through the RAGAS and hard-safety gates.
2. Derive and test custom PII patterns from the approved sample data during execution; keep unsupported-language cases on the L1 path until they pass evaluation.
3. Defer attachments, retention/legal hold, formal availability/RPO/RTO, and accessibility targets until the pilot foundation is operating.

## References

- [Project problem definition](../discovery/problem_definition.md)
- [CSAT analysis notebook](../discovery/csat_story_analysis.ipynb)
- [Reference: Session 4 · Build it right](https://github.com/niti007/paynest-support-discovery/blob/main/Session%204%20%C2%B7%20Build%20it%20right.pdf)
- [Reference: Ticket Triage SOP](https://github.com/niti007/paynest-support-discovery/blob/main/data-room/process/ticket_triage_sop.md)
- [Reference: SLA contract excerpt](https://github.com/niti007/paynest-support-discovery/blob/main/data-room/process/sla_contract_excerpt.md)
- [Reference: CFO budget thread](https://github.com/niti007/paynest-support-discovery/blob/main/data-room/comms/email_cfo_thread.md)
- [Reference: data-room datasets](https://github.com/niti007/paynest-support-discovery/tree/main/data-room/data)
- [RDS for PostgreSQL extension support](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-extensions.html)
- [Bedrock structured output](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html)
- [Step Functions callback task tokens](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html)
- [Bedrock Guardrails sensitive-information filters](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-sensitive-filters.html)
- [Comprehend supported languages](https://docs.aws.amazon.com/comprehend/latest/dg/supported-languages.html)
- [ElastiCache for Valkey semantic caching](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/semantic-caching.html)
- [ElastiCache Valkey search features and limits](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/search-features-limits.html)
- [Amazon Bedrock PrivateLink endpoints](https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html)
- [RAGAS metrics](https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/)
- [RAGAS Amazon Bedrock integration](https://docs.ragas.io/en/latest/howtos/integrations/amazon_bedrock/)
