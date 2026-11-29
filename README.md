# Enterprise AI tools and integration patterns

I build tools that control which records an AI application can retrieve, check permissions before it takes action, and keep enterprise systems in sync when requests are retried.

[Try the demo](#try-the-retrieval-demo) · [Project guide](https://github.com/ashutoshrana/ashutoshrana/blob/main/PROJECT_GUIDE.md) · [Books and chapters](#books-and-chapters) · [Articles and implementation notes](#published-writing)

## Try the retrieval demo

[Open the interactive demo](https://huggingface.co/spaces/ashuenterprise/enterprise-context-demo) to see what changes when a student’s financial records are included in a retrieval request.

1. In the FERPA example, select student `stu-alice` and institution `univ-east`. Enable academic records and shared policies. Leave financial records off and run the filter. Three of seven sample records are allowed.
2. Enable financial records and run the same example again. Four records are now allowed. Alice’s financial-aid record is the only one added.

The demo displays both allowed and blocked records so you can inspect the decision. All seven are synthetic, and you select the scope yourself. [Read the retrieval design](https://github.com/ashutoshrana/enterprise-rag-patterns/blob/main/docs/implementation-note-02.md).

## Choose a project

| Need | Repository | First thing to verify |
|---|---|---|
| Keep unauthorized documents out of model context | [enterprise-rag-patterns](https://github.com/ashutoshrana/enterprise-rag-patterns) | Retrieval metadata, principal context, and actual store integration |
| Evaluate policy before invoking a tool | [regulated-ai-governance](https://github.com/ashutoshrana/regulated-ai-governance) | Protected execution path and required audit configuration |
| Retry integrations without duplicate business effects | [integration-automation-patterns](https://github.com/ashutoshrana/integration-automation-patterns) | Durable deduplication and crash/replay behavior |
| Apply access filters in Haystack | [haystack-ferpa-filter](https://github.com/ashutoshrana/haystack-ferpa-filter) | Canonical source for the `ferpa-haystack` distribution; metadata contracts |
| Preserve context during voice handoffs | [voice-ai-governance](https://github.com/ashutoshrana/voice-ai-governance) | Redaction configuration, Redis behavior, and transfer lifecycle |
| Escalate uncertain responses or gate a proposed action | [confidence-escalation](https://github.com/ashutoshrana/confidence-escalation) | Difference between post-response evaluation and pre-action checks |

For a worked example across libraries, follow the [governed service demo](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/GOVERNED_SERVICE_DEMO.md). It connects retrieval, policy checks, escalation, delivery, and a voice handoff using synthetic data. The [validation notes](https://github.com/ashutoshrana/ashutoshrana/blob/main/RELIABILITY_VALIDATION.md) describe what was tested.

## Upstream contributions

In [OpenMAIC PR #554](https://github.com/THU-MAIC/OpenMAIC/pull/554/files), I updated the classroom director’s summary to distinguish human and agent turns, revised its prompt to route unanswered student questions to an agent, and added tests for the summary labels.

[Other upstream contributions and historical projects](https://github.com/ashutoshrana/ashutoshrana/blob/main/CONTRIBUTIONS.md)

## Business continuity and disaster recovery

I contributed to the multi-site design described in [Bridging Between BC and DR with Component Evolution Process](https://priorart.ip.com/IPCOM/000195172), published in *The IP.com Journal* on April 22, 2010 (IPCOM000195172D).

## Books and chapters

### Published books

- [From Silos to Synergy: The New Enterprise Landscape](https://www.amazon.com/dp/B0GZC6LNC7) *(co-author, April 2026)* — Covers compliance-aware AI deployment, multi-system orchestration, and enterprise integration patterns for regulated environments.

- [AI Made Simple: The Everyday Guide to Using AI Assistants to Save Time, Work Smarter and Live Better](https://www.amazon.com/dp/B0HNQWJH2Z) *(co-author, October 2026)*
- [AI for Electric Vehicle Batteries: A Hands-On Python Guide to State of Charge, State of Health, Remaining Life and Smart Charging](https://www.amazon.com/dp/B0HLPBS44W) *(co-author, October 2026)*
- [TinyML and Edge AI with ESP32 and Raspberry Pi: A Hands-On Guide to Building Intelligent, Offline AI Devices](https://www.amazon.com/dp/B0HJV4LRRK) *(co-author, September 2026)*
- [AI and Deep Learning with Arduino and Raspberry Pi: A Hands-On Guide to Smart IoT Projects](https://www.amazon.com/dp/B0HJVBVX11) *(co-author, September 2026)*

### Co-authored chapters

| Status | Chapter | Book |
|---|---|---|
| Accepted for inclusion | Harnessing Artificial Intelligence for Soil Conservation and Remediation: Navigating the Challenges and Opportunities of Soil Contamination | *Soil Conservation and Remediation Using Artificial Intelligence* |
| In production | Regulatory Frameworks and Standards in Surgical AI and Robotics | *Digital Twins and Predictive Modeling in Robotic Surgery* |
| In production | Practical Implementation of Surgical Digital Twins | *Digital Twins and Predictive Modeling in Robotic Surgery* |

## Published writing

- **Building retrieval controls?** [FERPA-Aware RAG Pipelines: Five Controls to Review Before Deployment](https://dev.to/ashutoshrana/ferpa-compliance-in-rag-pipelines-five-rules-your-enterprise-system-probably-breaks-5762) accompanies the retrieval example above.
- **Retrying an integration?** [Retry-Safe Event Handling and Action Logging](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-01.md) explains how to recognize a repeated event before applying a business action twice.

<details>
<summary>All articles and implementation notes</summary>

### Selected articles

- [The Agentic Era Is Here: 7 AI Trends Every Developer Must Know in 2026](https://dev.to/ashutoshrana/the-agentic-era-is-here-7-ai-trends-every-developer-must-know-in-2026-42dk) *(dev.to, May 2026)*
- [Three Security Issues Specific to Multi-Agent AI Systems (OWASP Agentic AI Top 10)](https://dev.to/ashutoshrana/the-owasp-agentic-ai-top-10-three-attacks-that-actually-happen-in-production-with-code-38o7) *(dev.to, May 2026)*
- [EU AI Act Goes Live in 90 Days: What Developers Building AI Agents Actually Need to Do](https://dev.to/ashutoshrana/eu-ai-act-goes-live-in-90-days-what-developers-building-ai-agents-actually-need-to-do-4bah) *(dev.to, May 2026)*
- [MACF: The 6-Component Framework Every Enterprise Multi-Agent AI System Needs](https://dev.to/ashutoshrana/macf-the-6-component-framework-every-enterprise-multi-agent-ai-system-needs-a0) *(dev.to, April 2026)*
- [Enterprise AI Governance: Put Policy Checks Before Tool and Data Access](https://dev.to/ashutoshrana/every-enterprise-ai-framework-has-a-compliance-gap-heres-the-architecture-that-closes-it-20np) *(dev.to, April 2026; updated November 2026)*
- [Google ADK Has a Compliance Gap — Here's How to Close It](https://dev.to/ashutoshrana/google-adk-has-a-compliance-gap-heres-how-to-close-it-1k18) *(dev.to, April 2026)*
- [FERPA-Aware RAG Pipelines: Five Controls to Review Before Deployment](https://dev.to/ashutoshrana/ferpa-compliance-in-rag-pipelines-five-rules-your-enterprise-system-probably-breaks-5762) *(dev.to, April 2026; updated November 2026)*

### Implementation notes — enterprise-rag-patterns

- [Note 01 — Cross-Channel Continuity with Shared Workflow State](https://github.com/ashutoshrana/enterprise-rag-patterns/blob/main/docs/implementation-note-01.md)
- [Note 02 — FERPA Boundaries in Retrieval-Augmented Generation](https://github.com/ashutoshrana/enterprise-rag-patterns/blob/main/docs/implementation-note-02.md)
- [Note 03 — Context Assembly for Multi-Source Enterprise RAG](https://github.com/ashutoshrana/enterprise-rag-patterns/blob/main/docs/implementation-note-03.md)
- [Agentic Security Trends 2026: RAG Retrieval Security in the Age of Autonomous Agents](https://github.com/ashutoshrana/enterprise-rag-patterns/blob/main/docs/agentic-security-trends-2026.md)

### Implementation notes — integration-automation-patterns

- [Note 01 — Retry-Safe Event Handling and Action Logging](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-01.md)
- [Note 02 — Idempotency in Enterprise Event Processing](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-02.md)
- [Note 03 — Sync Boundaries in CRM-ERP Integration](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-03.md)
- [Note 04 — Observability and Recovery for Enterprise Integration](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-04.md)
- [Note 05 — CQRS in Enterprise Integration: When to Separate Reads from Writes](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-05.md)
- [Note 06 — Approval Workflows: When Human Decision Is a First-Class Event](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-06.md)
- [Note 07 — Backpressure and Retry Storm Prevention](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-07.md)
- [Note 08 — Schema Evolution: How to Change Event Schemas Without Breaking Consumers](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-08.md)
- [Note 09 — Process Manager Pattern for Distributed Transaction Coordination](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-09.md)
- [Note 10 — Temporal Windowing Patterns for Enterprise Event Streams](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-10.md)
- [Note 11 — Distributed Cache Patterns: When Adding a Cache Makes Things Harder](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-11.md)
- [Note 12 — API Gateway Patterns: The Six Problems Every Production Gateway Must Solve](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/implementation-note-12.md)
- [Agentic AI Security Trends 2026: Integration and Tool-Safety Perspective](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/agentic-security-trends-2026.md)

</details>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ashutoshr-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/ashutoshr/)
[![Medium](https://img.shields.io/badge/Medium-@rana.ashutosh-black?style=flat&logo=medium)](https://medium.com/@rana.ashutosh)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-citations-4285F4?style=flat&logo=google-scholar)](https://scholar.google.co.in/citations?user=51PebpQAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--5838--1204-A6CE39?style=flat&logo=orcid)](https://orcid.org/0009-0007-5838-1204)
