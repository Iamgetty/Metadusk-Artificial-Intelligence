# Services

Create one directory per service under this folder.

Suggested structure:

```text
services/
  <service-id>/
    README.md
    src/
    tests/
    config/
    docs/
```

Each service directory should document its purpose, accountable owner, interfaces, dependencies, data classification, security controls, configuration, deployment method, health checks, SLOs, runbooks and lifecycle status.

Do not put customer-facing product applications here. Those belong in `product-monorepo/products/`. Do not create a service directory until its scope and owner are known; replace this guidance with real service content when implementation begins.
