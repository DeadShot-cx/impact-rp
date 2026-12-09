# Architecture overview

IMPACT is being developed as an interconnected ecosystem. The current implementation targets GTA V and FiveM. This is a conceptual overview, not an installation guide or an assertion that all integration paths are production-ready.

- **Game layer:** modular client and server resources provide character, user interface, gameplay, vehicle and support functions. The development stack includes Qbox and supporting FiveM resources.
- **Interface layer:** in-game interfaces include browser-based UI; an experimental shared UI shell brings multiple modules into a common interface.
- **Portal layer:** a separate web application covers user, support and administrative areas. Development includes identity, access control, tickets, third-party integrations and Kanban project management.
- **Document workspace:** related development connects document and file services to the portal and Kanban. Its capabilities and deployment readiness must be assessed separately; it is not presented as a complete replacement for any commercial suite.
- **In-game computing (LSOS):** a modular in-game computer environment includes core, device, storage/network and vehicle-device components in the reviewed snapshot. Internal documentation describes app registration, user permissions and device sessions. The presence of these components does not establish full end-to-end readiness.
- **Integration:** the portal and game server are separate components with an integration bridge. Boundaries, compatibility and behavior require testing for each release.
- **Quality:** private repositories contain automated checks and test tooling. Test coverage and live validation vary by component.

Plans include workspace features such as document and file management. Their maturity varies; no feature-completeness claim is implied. Platform adaptation for GTA VI remains contingent on future tools and interfaces.

See [development status](DEVELOPMENT_STATUS.md) and [release strategy](RELEASE_STRATEGY.md).
