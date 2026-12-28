# Context Authority Registry (CAR) Specification

The Context Authority Registry (CAR) is an open companion specification to the [Context Retrieval Protocol (CRP)](https://github.com/context-retrieval-protocol/crp-specification). It defines how Context Authorities register their identity, authority scope, capabilities and interaction endpoints so that agents can discover them.

> **Status:** Working draft. [Working Draft 0.12](specification/context-authority-registry.md) (27 December 2026) is published for review. It is not a released version: its requirements may still change, and its open design questions are listed in section 21. See [what changed in 0.12](changelog/working-draft-0.12.md).

## Areas the specification covers

- **Context Authority identity:** how a Context Authority is identified.
- **Context Authority Description:** how a Context Authority describes itself.
- **Authority scope:** the scope over which a Context Authority is authoritative.
- **Information Domains and Resource Types:** what a Context Authority declares it provides.
- **Registration and lifecycle management:** registering, updating and retiring Context Authorities.
- **CA Providers and delegated registration:** how a product that hosts Context Authorities for many organizations registers and maintains them, within tenant-scoped permissions each organization approves. The provisioning protocol between provider and registry uses OAuth 2.0 and OpenID Connect. This is an optional registry capability.
- **Registry discovery:** how agents find registries.
- **MCP-based registry interface:** how agents interact with a registry through the Model Context Protocol (MCP).
- **Endpoint discovery:** how agents find a Context Authority's interaction endpoints.
- **Trust and verification:** how registrations are trusted and verified.
- **Federation and multiple registries:** how many registries coexist and work together.
- **Security and conformance:** security considerations, and what an implementation must do to conform.

## Independent implementations

CAR is designed to be implemented and operated by anyone. It does not mandate commercial capabilities such as ranking, intelligent matching or enterprise trust services; such capabilities may be offered by individual implementations as extensions.

- [car-community](https://github.com/context-retrieval-protocol/car-community) is the open-source, Apache-2.0 community implementation.
- https://registry.contextretrievalprotocol.io is a hosted commercial registry with additional enterprise capabilities. It is not the exclusive implementation of CAR.

Independent implementations are encouraged.

## Repository layout

| Folder | Contents | Normative |
|---|---|---|
| [`specification/`](specification/) | Specification text | Yes |
| [`schemas/`](schemas/) | Machine-readable schemas | Yes, for released versions |
| [`examples/`](examples/) | Illustrative examples | No |
| [`proposals/`](proposals/) | Proposed changes | No |
| [`decisions/`](decisions/) | Accepted decision records | No |
| [`changelog/`](changelog/) | Versions and normative changes | No |

## Versioning

Released versions carry explicit version numbers, are tagged and published as GitHub releases, and are listed with their normative changes in [`changelog/`](changelog/). Implementations should state which specification version they target. Conformance is claimed only after testing.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions require a DCO sign-off. Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

CAR was initiated by rkito. The specification does not require rkito products or services.

## Licensing

This repository uses two licenses:

| Content | License |
|---|---|
| Human-readable specification documentation (`specification/`, proposals, decisions, changelog, README and other prose) | [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CC-BY-4.0) |
| Machine-readable schemas and software artifacts (`schemas/` and any code) | [Apache License 2.0](LICENSE) |

You may use, share and adapt the documentation with attribution. You may use, modify and distribute the schemas and software, including commercially, under the terms of the Apache License 2.0. See [NOTICE](NOTICE).
