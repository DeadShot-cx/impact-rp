# Development status

**Pre-release. No source code or playable release is available in this public repository.** The following reflects a review of private repository documentation and directory structure on 9 December 2026. A repository snapshot is not proof of the version deployed on a running server, nor of successful end-to-end testing.

| Area | Evidence and status | Remaining validation |
| --- | --- | --- |
| Character and appearance | Development resources for creation, clothing and character selection are present. | Integration and current in-game acceptance must be verified. |
| Animation | An animation-menu development resource and its documentation are present, including catalog, favorites and partner interaction work. | Its documentation explicitly leaves visible in-game checks open; animated character preview is not implemented in the reviewed version. |
| HUD, support and world | Development resources for HUD, support and world management exist. | Functionality and integration require component-specific review and current gameplay tests. |
| Vehicles, garages and inventory | Vehicle and garage resources and an inventory development environment are present. | Fresh-install and full gameplay behavior must be verified. |
| Shared in-game UI | A development repository describes a shared interface shell and several connected modules. | The documented fresh-server startup was not demonstrated for the initial snapshot. |
| Portal and workspace | A separate private web repository documents user, support and admin areas, identity, integrations and a server bridge. Kanban and document-service integration are present in development. | Current deployment, document editing scope, security and end-to-end acceptance vary by feature. |
| In-game computer / LSOS | The reviewed server snapshot contains five LSOS component directories. Internal documentation describes a modular app environment, device sessions and access control. | Component existence and documented interfaces are not proof of full in-game or end-to-end acceptance; storage and printing services depend on available providers. |

The main server repository contains 14 named custom resource directories in the reviewed snapshot, excluding two developer probes. Directory counts do not measure completeness, independence or functionality. Other development repositories and third-party resources are not included in this number.

Tests and reviews exist in private development, but we are not publishing a global pass count: results are tied to specific versions and environments. No current production verification is asserted here. See [roadmap](ROADMAP.md).
