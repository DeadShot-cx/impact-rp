# Development roadmap

This roadmap describes milestones and acceptance criteria for a first integrated public beta. No release date is committed, and the final scope remains subject to review.

## 1. Establish the release baseline

- Inventory candidate components, owners, dependencies and versions.
- Identify supported platforms and document known limitations.
- Agree on a coherent core scope and define which components remain optional or deferred.

**Acceptance:** a reviewed component inventory and versioned beta scope exist.

## 2. Integrate the core

- Connect selected gameplay, character, UI, support and portal workflows as applicable to the chosen scope.
- Validate integration contracts, error handling and migration paths.
- Verify installation in a clean representative environment.

**Acceptance:** documented end-to-end scenarios pass against the same candidate build; missing integrations are listed explicitly.

## 3. Verify quality and security

- Expand automated coverage for critical logic and permissions.
- Execute documented browser, game and integration scenarios where relevant.
- Review security, privacy, dependency risks and performance on representative workloads.
- Classify unresolved defects and establish a plan for critical issues.

**Acceptance:** results identify build, environment, test scope and failures; no unresolved release-blocking findings remain.

## 4. Prepare publication

- Review ownership, third-party licenses and assets; select licenses for eligible original components.
- Prepare installation, configuration, upgrade and developer documentation.
- Review the intended release for secrets, personal data and material not cleared for distribution.
- Establish a vulnerability reporting channel and initial maintenance process.

**Acceptance:** a reproducible installation guide, license inventory, release notes and known-issues list are ready and reviewed.

## 5. Release and learn

Publish the approved integrated beta and collect actionable feedback. Prioritize fixes, maintain compatibility notes and evolve contributor guidance. Evaluate future GTA VI platforms separately when suitable interfaces and terms exist.

See [development status](DEVELOPMENT_STATUS.md) and [release strategy](RELEASE_STRATEGY.md).
