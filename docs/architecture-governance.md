# Architecture and governance

## Architecture principles
Explicit capability boundaries; modular components before unnecessary microservices; versioned APIs/events and model interfaces; separation of training, evaluation, registry, deployment and inference concerns; secure data/model lineage; reproducibility; measurable quality; human oversight for consequential decisions; privacy, safety, resilience, observability and cost designed in.

## Logical layers
1. Experience/integration: applications, SDKs, partner integrations and public APIs.
2. Identity/policy: approved Metadusk identity/authentication integration, tenant authorization and policy enforcement.
3. AI capabilities: model gateway, inference, agent orchestration, RAG application logic, fine-tuning, evaluation and workflow automation.
4. Data: governed datasets, retrieval indexes and analytics supplied/owned in coordination with Metadusk Data Services.
5. Platform: approved compute, accelerators, storage, network, secrets, CI/CD and observability.
6. Assurance: safety evaluation, policy enforcement, audit, monitoring, incident response and recovery.

## Required AI system design artefacts
System purpose and prohibited uses; intended users and affected parties; model/provider and version; training/fine-tuning data provenance and rights; data-flow and retrieval-source maps; threat model; prompt/tool trust boundaries; evaluation plan and acceptance thresholds; human oversight/escalation; abuse and misuse analysis; latency/capacity/cost assumptions; fallback/rollback; model and prompt change control; monitoring and retirement plan.

## AI-specific controls
Treat prompts, retrieved documents, tool outputs and model responses as untrusted. Defend against prompt injection, data exfiltration, insecure tool invocation and cross-tenant retrieval. Apply tool allowlists, scoped credentials, explicit authorization and confirmation for consequential actions. Separate untrusted content from system policy. Ground outputs where appropriate, expose uncertainty and provide human review paths. Do not use customer data for training without documented authorization and applicable contractual/legal basis. Record model cards/system cards, datasets and evaluation results. Test bias, robustness, privacy leakage, hallucination, harmful output, jailbreaks and drift proportionate to risk.

## Technology decisions
No model vendor, framework, vector store, accelerator, cloud or language is mandated. Evaluate quality, latency, throughput, privacy, residency, security, cost, licence, provider lock-in and fallback. Record model/provider versions, evaluation evidence and exit strategy in ADRs.

## Governance and decision rights
Metadusk owns products and portfolio decisions. Division leadership assigns delivery owners. Product lead owns outcomes/roadmap; model/system owner is accountable for intended use and performance; architecture authority reviews boundaries; security authority governs controls; privacy/legal assess obligations; service owner owns SLOs and incidents; designated AI safety reviewer assesses risk. Repository access does not confer product ownership.

Material model, data, prompt, tool-permission, public API, identity, tenancy or regional-processing changes require review and recorded decisions. Exceptions record risk, mitigations, approver, expiry and remediation. Production changes require peer review, evaluation evidence, traceable releases and rollback. This document does not establish legal incorporation, IP assignment or certification.
