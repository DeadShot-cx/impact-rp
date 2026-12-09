# Architecture overview

IMPACT combines modular FiveM resources with separate web-based community services. This overview shows conceptual relationships observed in development; it does not expose internal interfaces or deployment configuration.

```mermaid
flowchart TB
    Player["Players and staff"]
    Game["FiveM game environment"]
    UI["Shared in-game UI"]
    Systems["Game resources"]
    LSOS["LSOS in-game computing"]
    Portal["Community portal"]
    Workspace["Kanban and document services"]
    Player --> Game
    Game --> UI
    Game --> Systems
    Game --> LSOS
    Systems -. "game and portal bridge" .- Portal
    Player --> Portal
    Portal -. "workspace integration" .- Workspace
```

Dashed connections represent documented integration work; they are not a statement that every feature is deployed or independently accepted.

## System responsibilities

- **Game resources** cover character, gameplay, vehicles, world and support functionality. Development snapshots include Qbox and supporting FiveM dependencies.
- **Shared UI** provides a common presentation and communication environment for participating modules. Not every resource is necessarily migrated.
- **LSOS** separates a core application environment from device, storage/network and vehicle-device components. Server-side authorization and app boundaries are part of the documented design.
- **Community portal** provides user, support and administration workflows and integrates with the game through a separate bridge.
- **Workspace services** include Kanban and document integration under development. The inspected contract describes permission-aware document access; it does not establish a complete office-suite feature set.

## Development and release

```mermaid
flowchart LR
    Dev["Private development"] --> Review["Review and checks"]
    Review --> Integration["Integration testing"]
    Integration --> Beta["Integrated public beta"]
```

The public beta is a planned milestone. Integration, security, rights and acceptance criteria are described in the [roadmap](ROADMAP.md). Repository snapshots and running deployments can differ.
