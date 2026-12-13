# Products

Create one directory per approved product under this folder.

Suggested structure:

```text
products/
  <product-id>/
    README.md
    apps/
    api/
    sdk/
    docs/
    tests/
```

Each product directory should document its corporate product owner, product lead, target users, scope and non-goals, user journeys, architecture, service dependencies, API contracts, data classification, privacy and security controls, accessibility, release process, support model and lifecycle status.

Keep reusable backend services in `service-monorepo/services/`. A directory or portfolio listing is not evidence that a product is implemented, deployed or commercially available.
