# Development status

**Active development · pre-release**  
This overview reflects private repository and documentation snapshots reviewed on 9 December 2026. A repository snapshot is not the same as a live server deployment; verification status is stated separately below.

| Area | Development evidence | Next validation |
| --- | --- | --- |
| Character and appearance | Resources for creation, clothing and selection are present. | Current integration and in-game acceptance. |
| Animation | A documented menu supports catalog, favorites and partner interaction work. An earlier build documents 5,145 compatible IDs including four actions. | Visible in-game checks remain open in that build; the animated own-character preview was not implemented there. |
| HUD, support and world | Development resources exist across these areas. | Component-specific and current gameplay tests. |
| Inventory, vehicles and garages | Resource snapshots and a shared-UI development environment exist. | Clean installation and end-to-end gameplay validation. |
| Shared in-game UI | A development snapshot documents a common shell and participating modules. | Full integration and clean-server acceptance. |
| Portal and workspace | A separate private web repository documents user, support and administrative areas, integrations, a game bridge, Kanban and document-service work. | Feature-level deployment, permissions and end-to-end acceptance. |
| LSOS | Five component directories appear in the reviewed central server snapshot. Internal documentation describes app, device and permission concepts. | Current component integration and in-game acceptance. |

## Snapshot counts

- The central server snapshot contains **14 named custom resource directories**, excluding two developer probes.
- A separate developer snapshot contains **25 named custom resource directories**. These overlap with the central snapshot and must not be added together as unique systems.
- The central server snapshot contains **five LSOS directories**, distinct from its custom-resource directory count.
- The animation catalog figure above belongs to a documented earlier build, not a current deployment benchmark.

Directory counts do not measure feature completeness, originality or successful tests. Private repositories contain test tooling and historical test reports; results are build- and environment-specific, so no cumulative test-pass figure is asserted here. For release gates see the [roadmap](ROADMAP.md).
