[![LinkedIn](https://img.shields.io/badge/LinkedIn-ashutoshrana-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/ashutoshr)
[![Medium](https://img.shields.io/badge/Medium-@rana.ashutosh-black?style=flat&logo=medium)](https://medium.com/@rana.ashutosh)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-citations-4285F4?style=flat&logo=google-scholar)](https://scholar.google.co.in/citations?user=51PebpQAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--5838--1204-A6CE39?style=flat&logo=orcid)](https://orcid.org/0009-0007-5838-1204)

# Enterprise AI tools and integration patterns

I build libraries for retrieval access boundaries, pre-action policy checks, reliable integration, and voice handoffs. Start with the specific boundary your application needs to enforce.

**New to these projects?** Read the [project guide](PROJECT_GUIDE.md) for a package
comparison, installation commands, practical use cases, and how the libraries can
work together.

| Need | Repository | First thing to verify |
|---|---|---|
| Keep unauthorized documents out of model context | [enterprise-rag-patterns](https://github.com/ashutoshrana/enterprise-rag-patterns) | Retrieval metadata, principal context, and actual store integration |
| Evaluate policy before invoking a tool | [regulated-ai-governance](https://github.com/ashutoshrana/regulated-ai-governance) | Protected execution path and required audit configuration |
| Retry integrations without duplicate business effects | [integration-automation-patterns](https://github.com/ashutoshrana/integration-automation-patterns) | Durable deduplication and crash/replay behavior |
| Apply access filters in Haystack | [haystack-ferpa-filter](https://github.com/ashutoshrana/haystack-ferpa-filter) | Canonical source for the `ferpa-haystack` distribution; metadata contracts |
| Preserve context during voice handoffs | [voice-ai-governance](https://github.com/ashutoshrana/voice-ai-governance) | Redaction configuration, Redis behavior, and transfer lifecycle |
| Escalate uncertain responses or gate a proposed action | [confidence-escalation](https://github.com/ashutoshrana/confidence-escalation) | Difference between post-response evaluation and pre-action checks |

These are implementation tools and reference patterns. Regulatory labels describe intended use cases, not certification or a guarantee of compliance. Scores are heuristics unless calibrated against representative labeled outcomes. See each repository's README, tests, and changelog for supported behavior and unpublished changes; a source branch can differ from its package release.

## Try one library

Use an isolated environment and start from the selected repository's source instructions. Run its documented examples and tests with synthetic data before adding production integrations. A passing test covers its specific scenario; it does not establish all framework/store combinations or production adoption.

For a combined example, use the [governed service demo](https://github.com/ashutoshrana/integration-automation-patterns/blob/main/docs/GOVERNED_SERVICE_DEMO.md), which connects retrieval, policy checks, escalation, durable delivery, and a voice handoff using synthetic data.

## Upstream contributions and historical work

[CONTRIBUTIONS.md](CONTRIBUTIONS.md) separates independently maintained libraries from upstream contribution forks. Fork presence does not imply upstream ownership or merged contribution status; inspect individual pull requests and upstream releases.

[ltngoutDemo](https://github.com/ashutoshrana/ltngoutDemo) is a historical static mockup plus a separately configured Lightning Out experiment. [heroku](https://github.com/ashutoshrana/heroku) is a historical workshop placeholder.

## Published writing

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

## Published books

- [From Silos to Synergy: The New Enterprise Landscape](https://www.amazon.com/dp/B0GZC6LNC7) *(co-author, April 2026)* — Covers compliance-aware AI deployment, multi-system orchestration, and enterprise integration patterns for regulated environments.

- [AI Made Simple: The Everyday Guide to Using AI Assistants to Save Time, Work Smarter and Live Better](https://www.amazon.com/dp/B0HNQWJH2Z) *(co-author, October 2026)*
- [AI for Electric Vehicle Batteries: A Hands-On Python Guide to State of Charge, State of Health, Remaining Life and Smart Charging](https://www.amazon.com/dp/B0HLPBS44W) *(co-author, October 2026)*
- [TinyML and Edge AI with ESP32 and Raspberry Pi: A Hands-On Guide to Building Intelligent, Offline AI Devices](https://www.amazon.com/dp/B0HJV4LRRK) *(co-author, September 2026)*
- [AI and Deep Learning with Arduino and Raspberry Pi: A Hands-On Guide to Smart IoT Projects](https://www.amazon.com/dp/B0HJVBVX11) *(co-author, September 2026)*

## Live demos

- [FERPA RAG Compliance Demo](https://huggingface.co/spaces/ashuenterprise/enterprise-context-demo) — live filtering demonstration on HuggingFace Spaces

## Reliability validation

[Implementation, reproducible checks, and validation limits](RELIABILITY_VALIDATION.md) covers the governed workflow across these libraries.
