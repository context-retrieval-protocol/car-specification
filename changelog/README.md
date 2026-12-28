# Changelog

Every released version of the specification has an explicit version number and an entry in this folder listing its normative changes.

## Versioning

- Released versions are tagged in this repository and published as GitHub releases, so every released version stays accessible.
- Each entry lists normative additions, changes, deprecations and removals separately from editorial changes.

## Deprecation

A feature is marked as deprecated in a released version, and in that version's changelog entry, before it is removed. Removal happens only in a later major version.

## Working drafts

Working drafts are not released versions. Each published working draft is tagged `draft-<version>` (for example `draft-0.11`). From Working Draft 0.11 on, each one is also published as a GitHub pre-release whose notes are its changelog entry, so every draft stays citable after the next one replaces it on `main`.

| Working draft | Date | Notes |
|---|---|---|
| 0.3 | 21 December 2026 | First published working draft. |
| 0.10 | 23 December 2026 | Consolidated working draft, first published as "Working Draft 0.1 (consolidated)". Adds the normative CAD JSON schema (section 8.5) and the registry interface and registration record schemas (sections 13.9 and 13.10), published as files in `schemas/` with examples in `examples/`. |
| [0.11](working-draft-0.11.md) | 27 December 2026 | Adds CA Providers and delegated registration (section 9), the CAD `organization` and `provider` properties, and the provider provisioning schemas (section 14.11). |
| [0.12](working-draft-0.12.md) | 27 December 2026 | Defines the provider provisioning protocol (Proposal 0001): provider registration and domain verification, OAuth 2.0 client authentication, the start request, the provisioning assertion through OAuth 2.0 Token Exchange, and the code exchange. |

No versions have been released yet.
