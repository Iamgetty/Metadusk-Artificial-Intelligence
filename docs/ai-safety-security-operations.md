# AI safety, security, privacy and operations

## Risk and safety management
Classify each AI system by intended use, autonomy, affected users, data sensitivity, consequence of error and misuse potential. Define prohibited uses and risk controls before build. Use risk-proportionate evaluation and human oversight. For high-impact or consequential workflows, require human authorization and appeal/escalation paths; do not make automated decisions outside approved scope. Maintain model/system cards, dataset provenance, known limitations and evaluation reports.

## Security baseline
Align secure development to NIST SSDF. Threat-model APIs, model endpoints, training pipelines, registries, vector stores and agent tools. Apply least privilege, workload identity, tenant isolation, short-lived credentials and approved secret management. Encrypt data and model artefacts in transit/at rest. Protect against prompt injection, retrieval poisoning, model extraction, data leakage, supply-chain compromise, insecure deserialization and unauthorized tool execution. Use signed/provenanced artefacts where supported; maintain SBOMs, dependency scans, secret scans, SAST and patch SLAs.

## Data and privacy
Classify data Public/Internal/Confidential/Restricted. Document purpose, lawful basis where applicable, provenance, rights/licences, subjects, fields, sources, recipients, locations, retention, deletion, processors and cross-border transfers. Minimize data and retrieval scope. Apply tenant-aware retrieval authorization before context reaches a model. Provide deletion/re-indexing controls and retention for prompts, traces, embeddings and outputs. No training on customer data without documented authorization and applicable legal/contractual basis.

## Evaluation and release gates
Before release, test task quality, factuality/grounding, robustness, safety policy adherence, privacy leakage, bias/fairness where relevant, prompt injection, tool authorization, latency, cost and failure behaviour. Set use-case-specific acceptance thresholds; do not present generic benchmark scores as proof of safety. High-risk findings block release unless formally accepted by an authorized approver with expiry and compensating controls. Re-evaluate after model, prompt, retrieval, tool, dataset or provider changes.

## Production operations
Named model/system, service and on-call owners; approved use case and threat model; model/data lineage; evaluation report; dashboards and alerts; runbooks; SLOs; capacity/cost limits; access/secrets review; rollback/fallback; tested backups/restores; documented RTO/RPO; incident escalation and user communication. Monitor quality/drift, unsafe outputs, tool calls, latency, token/compute use, retrieval quality, provider health and abuse while minimizing sensitive logging.

## Incident and continuity
On incident: contain model/tool access, disable unsafe capabilities, preserve evidence, assess user/data impact, notify authorized stakeholders, provide safe fallback, recover and validate, then conduct a blameless review. Test provider outage, compromised model artefact, prompt injection, data leakage, retrieval poisoning, regional failure and accidental deletion scenarios. Assign cost owner and budgets; no paid resources without approved budget/change authority.
