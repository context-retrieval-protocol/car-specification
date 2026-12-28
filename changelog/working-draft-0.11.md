# Working Draft 0.11

**Date:** 27 December 2026\
**Previous draft:** Working Draft 0.10 (23 December 2026)\
**Status:** Working draft, open for review. Not a released version.

Working Draft 0.11 adds **CA Providers**: products or services that host and operate Context Authorities on behalf of organizations. A registry can recognize a provider once, then grant it separate, tenant-scoped permissions for each organization it serves. The provider model is an optional registry capability. Ordinary publisher registration is unchanged, and a registry that does not support provider provisioning remains CAR-compatible.

The CAR, CRP and MCP separation is unchanged. The provider model changes how registration and hosting are represented, not how agents interact with a Context Authority.

## Normative additions

- **CA Provider and Served Organization** are defined terms (sections 5.12 and 5.13). A CA Provider is distinct from a Context Authority, Publisher and Registry Operator, and hosting a Context Authority does not make a provider the Context Authority.
- **CAD `organization` and `provider` properties** (sections 8.2 and 8.5). Both are optional. `organization` requires `organizationId` and `name`; `provider` requires `providerId`, `name` and `uri`. `publisher` remains an independent property. A provider-hosted CAD identifies the served organization and the CA Provider with these properties (section 20.2).
- **Section 9, CA Providers and Delegated Registration:** provider identity and registration (9.1), tenant-specific namespace allocation (9.2), the provider and organization relationship, including administrator authorization to link an existing tenant (9.3), provisioning discovery metadata at `/.well-known/car-provisioning` (9.4), the administrator-authorized provisioning flow (9.5), the signed provisioning assertion (9.6), provider client authorization (9.7), tenant governance of publication (9.8), provider disconnection and revocation (9.9), and continued availability of ordinary registration (9.10).
- **Section 14.11, Provider Provisioning Schemas:** provisioning metadata (14.11.1), provider registration record (14.11.2), namespace allocation record (14.11.3) and the provisioning assertion claim profile (14.11.4). These schemas are normative only for registries that advertise provider provisioning (section 23).
- **Provider lifecycles:** provider registration lifecycle (15.7) and provider authorization lifecycle (15.8).
- **Security considerations:** provider authentication and compromise (19.7), provisioning assertion security (19.8), tenant isolation and namespace allocation (19.9), return URI and authorization-code security (19.10) and provider disconnection (19.11).
- **Conformance:** a registry that advertises provider provisioning implements sections 9 and 14.11 (20.1, item 13), and a new conformance class, CAR-Compatible CA Provider (20.4).
- **Architectural principles 13 to 15:** provider hosting does not transfer authority, delegated registration is tenant-scoped, and tenant governance remains with the tenant (section 22).

## Normative changes

- All schema identifiers move from `0.10` to `0.11`. The 0.11 registry-operation and registration-record schemas (sections 14.9 and 14.10) are otherwise identical to 0.10. The 0.11 CAD schema differs from 0.10 only by the `organization` and `provider` properties. The 0.10 schemas and examples stay in this repository unchanged.
- A CAD that is valid under 0.10 is also valid under 0.11.
- Section 7: the identity of a Context Authority MUST be independent of its publisher, its CA Provider (where one is used) and the organization for which it is provisioned. Working Draft 0.10 listed "its vendor or owning organization".

## Normative removals

None.

## Other changes

- Abstract, objectives (items 14 and 15), scope and non-goals mention the optional provider model. Registries are not required to support CA Provider provisioning (section 4.2).
- Open design questions (section 21): *Identity model* and *Registration ownership* are no longer listed. Three questions are added: *Provider assertion profile*, *Provider organization identity* and *Provider namespace syntax*.
- Sections 9 to 24 of Working Draft 0.10 are renumbered 10 to 25, and cross-references are updated.

## Editorial

- Section 12.1 refers to section 11 (Semantic Model Discovery and Definition Lifecycle). The 0.11 source text still referred to section 10, the pre-renumbering number.
- The draft published on 23 December 2026 was labelled "Working Draft 0.1 (consolidated)". Its version is 0.10, as its schema paths show, and this repository now refers to it as Working Draft 0.10.

## Files

| Added | |
| --- | --- |
| [`schemas/cad/0.11/`](../schemas/cad/0.11/), [`schemas/car/0.11/`](../schemas/car/0.11/) | 0.11 CAD and registry schemas |
| [`schemas/provider-provisioning/0.11/`](../schemas/provider-provisioning/0.11/) | Provider provisioning schemas (section 14.11) |
| [`examples/cad/0.11/`](../examples/cad/0.11/), [`examples/car/0.11/`](../examples/car/0.11/), [`examples/provider-provisioning/0.11/`](../examples/provider-provisioning/0.11/) | One example for each 0.11 schema, and the section 14.11.4 claim profile example |
