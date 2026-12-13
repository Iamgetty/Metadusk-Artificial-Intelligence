# Engineering standards and roadmap

## Engineering standards
Use supported runtimes, reproducible dependency locks, strict typing where available, runtime validation at trust boundaries and documented APIs/configuration. Version prompts, policies, tools, datasets, model artefacts and evaluation suites. Keep reproducible experiment metadata without retaining unnecessary personal data. Separate offline evaluation from production traffic. Tests include unit, integration, API contract, data validation, retrieval/tenant isolation, safety, red-team, regression, performance, cost and recovery. Use synthetic or approved masked data.

Public contracts define authentication, authorization, quotas, idempotency, errors and deprecation. CI runs lint, type checks, tests, SAST, secret/dependency/licence/SBOM scans and infrastructure validation as applicable. Release artefacts record source commit, model/provider/version, prompt/policy versions, dataset lineage where permitted, evaluation report and approvals. Rollout supports canary, fallback and rollback. Feature flags require owner, expiry and cleanup issue.

## Roadmap gates (no dates implied)
1. Foundation: assign product/model/service/safety owners; reconcile catalogue with Metadusk Inc; establish risk classification, branch protection, CI and ADR process.
2. Design: define initial approved use cases, intended/prohibited uses, data boundaries, model/provider evaluation and acceptance criteria.
3. Build/validate: implement bounded services; validate data rights, retrieval isolation, safety, security, quality, latency, cost and failure behaviour.
4. Operate/scale: monitoring, human escalation, incident response, drift reviews, cost governance and periodic access/evaluation reviews.
5. Lifecycle: model/provider upgrades, retraining approval, dataset deletion, model retirement and customer migration.

Each item records owner, status, outcome, dependencies, risks, evaluation evidence, next decision and last-updated date. Do not invent dates or mark complete without evidence.
