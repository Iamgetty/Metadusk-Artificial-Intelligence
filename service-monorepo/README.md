# Metadusk Artificial Intelligence — Service Monorepo

For deployable AI backend capabilities: model gateways, inference services, agent orchestration, retrieval services, evaluation workers, automation APIs, adapters and service infrastructure listed in [the catalogue](../docs/catalogue.md).

Suggested roots: services/<service-id>/; libs/<library-id>/; contracts/<domain>/; models/registry-metadata/; evals/<system-id>/; policies/; infra/<platform-or-environment>/; ops/runbooks/; tests/contract/; tests/safety/; tests/integration/; docs/adr/. Do not commit proprietary weights, datasets or secrets without approved rights, storage and access controls. Every service needs owner, intended use, model/provider versions, interfaces, data classification, tool permissions, evaluation gates, deployment, SLO and runbook. No placeholder deployables.
