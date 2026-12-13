# ADR-0001: Service and product monorepo boundaries

- Status: Accepted as repository organization policy
- Decision date: 2026-12-13
- Decision owners: corporate architecture authority and division leadership; named individuals remain to be assigned.

## Context
Separate reusable AI platform/service capabilities from customer-facing AI product experiences and keep division governance discoverable.

## Decision
service-monorepo/ contains deployable model APIs, inference, agent, retrieval, evaluation and automation services plus service infrastructure. product-monorepo/ contains product applications, product-specific API composition, SDKs and customer experience. Shared standards remain in docs/. Metadusk retains corporate product ownership.

## Consequences
Clarifies ownership, safety gates and release responsibilities. Model and data lineage must cross the service/product boundary through documented contracts. Shared libraries require explicit maintainers. Directory roots are organizational structure, not proof of implementation.
