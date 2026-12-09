# IMPACT — Modular Roleplay Infrastructure

**Building a connected foundation for the next generation of roleplay communities.**

IMPACT is an independent development project bringing game systems, in-game computing, community management and developer tooling into a coherent roleplay ecosystem. Today we build for **GTA V and FiveM**, with a long-term ambition to make eligible original components available as open-source software.

## Why IMPACT?

Building a roleplay community often means assembling independently maintained resources, reconciling interfaces and repeatedly solving the same infrastructure problems. IMPACT aims to reduce that work with modular systems designed to work together: clear boundaries, reusable interfaces, and a shared approach to user experience, access and quality.

## The ecosystem

- **Modular game systems:** character creation and selection, clothing, animation, HUD, inventory, vehicles, garages, world and support tools are represented in private development snapshots.
- **Shared UI framework:** a common in-game interface shell brings multiple modules into a shared React-based environment for focus, presentation and communication.
- **LSOS:** a modular in-game computing environment spanning applications, devices, network and storage-related components. Its documented design includes device sessions and permission-aware apps.
- **Community portal:** an independent web application for player, support and administrative workflows, with account management, integrations and a bridge to the game environment.
- **Document workspace and Kanban:** project-board and document-service integration work connects community management with collaborative workflows.
- **Engineering foundation:** separate development repositories, automated checks and documented review processes support integration and future releases.

See the [architecture overview](ARCHITECTURE.md) for system boundaries and the [development status](DEVELOPMENT_STATUS.md) for the distinction between repository evidence and acceptance.

## Development at a glance

Our reviewed snapshots include **25 named custom resource directories** in one developer repository and **five LSOS component directories** in the central server repository. These counts describe the inspected snapshots, not finished products or unique modules across all repositories. A documented animation catalog in an earlier reviewed build lists **5,145 compatible IDs**, including four actions; individual visual playback still requires in-game validation. See [development status](DEVELOPMENT_STATUS.md) for context and limitations.

The portal, game resources and development tooling continue to evolve in private repositories. Testing exists at different levels; a passing model or browser check is not substituted for an in-game or deployment acceptance test.

## From private development to an open beta

The public repository currently contains project documentation only. We plan an **integrated open-source beta** once the core is useful as a whole: components must be integrated, reviewed, tested and documented, with ownership and dependency licensing resolved. The first release scope and date are not yet fixed. [Release strategy](RELEASE_STRATEGY.md) · [Roadmap and acceptance criteria](ROADMAP.md)

## Building for a changing landscape

GTA V roleplay has grown into an international creative and technical ecosystem. Rockstar Games' acquisition of Cfx.re reflects its importance. We are designing for adaptability and will evaluate future GTA VI roleplay platforms when their capabilities and terms are available; **GTA VI compatibility is not currently claimed**.

## AI-assisted engineering

We use a coordinated workflow with Claude models for architecture, implementation, review, testing and documentation, combined with developer oversight. The objective is maintainable software and verifiable results.

## Documentation

| Explore | Purpose |
| --- | --- |
| [Architecture](ARCHITECTURE.md) | High-level system relationships |
| [Development status](DEVELOPMENT_STATUS.md) | Evidence and remaining validation |
| [Roadmap](ROADMAP.md) | Milestones and beta acceptance criteria |
| [Release strategy](RELEASE_STRATEGY.md) | How we plan to publish |
| [FAQ](FAQ.md) | Common project questions |
| [Contributing](CONTRIBUTING.md) | Current ways to participate |
| [Security](SECURITY.md) | Private vulnerability reporting |
| [Code of conduct](CODE_OF_CONDUCT.md) | Community expectations |

IMPACT is independent and is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or Cfx.re.
