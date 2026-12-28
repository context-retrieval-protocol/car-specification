# Schemas

This folder holds the machine-readable JSON schemas of the specification, taken from sections 8.5, 14.9, 14.10 and 14.11 of [Working Draft 0.12](../specification/context-authority-registry.md). The specification text is authoritative; each schema here is a copy of the schema embedded in it, and the specification links to the file.

The schemas belong to a working draft. They become normative for a version only when that version is released, as described in the [changelog](../changelog/). The provider provisioning schemas (section 14.11) apply only to registries that advertise provider provisioning.

All schemas use JSON Schema Draft 2020-12. Each schema's `$id` is its stable identifier, and the file path below mirrors the path of the `$id`. Schemas refer to each other by `$id`, so a validator needs each referenced schema loaded alongside the one it validates against.

Each draft's schemas sit in a folder named after its version. A folder is never changed once its draft is published: a change to a schema appears in the next draft's folder.

## Working Draft 0.12

| Schema | `$id` | Specification section | Example |
|---|---|---|---|
| [Context Authority Description](cad/0.12/cad.schema.json) | `https://contextauthorityregistry.org/schemas/cad/0.12/cad.schema.json` | 8.5 | [cad.example.json](../examples/cad/0.12/cad.example.json) |
| [CAR Authority Discovery Request](car/0.12/authority-discovery-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/authority-discovery-request.schema.json` | 14.9.1 | [authority-discovery-request.example.json](../examples/car/0.12/authority-discovery-request.example.json) |
| [CAR Authority Discovery Response](car/0.12/authority-discovery-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/authority-discovery-response.schema.json` | 14.9.2 | [authority-discovery-response.example.json](../examples/car/0.12/authority-discovery-response.example.json) |
| [CAR Authority Description Request](car/0.12/authority-description-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/authority-description-request.schema.json` | 14.9.3 | [authority-description-request.example.json](../examples/car/0.12/authority-description-request.example.json) |
| [CAR Authority Description Response](car/0.12/authority-description-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/authority-description-response.schema.json` | 14.9.3 | [authority-description-response.example.json](../examples/car/0.12/authority-description-response.example.json) |
| [CAR Endpoint Retrieval Request](car/0.12/endpoint-retrieval-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/endpoint-retrieval-request.schema.json` | 14.9.4 | [endpoint-retrieval-request.example.json](../examples/car/0.12/endpoint-retrieval-request.example.json) |
| [CAR Endpoint Retrieval Response](car/0.12/endpoint-retrieval-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/endpoint-retrieval-response.schema.json` | 14.9.4 | [endpoint-retrieval-response.example.json](../examples/car/0.12/endpoint-retrieval-response.example.json) |
| [CAR Registration Request](car/0.12/registration-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/registration-request.schema.json` | 14.9.5 | [registration-request.example.json](../examples/car/0.12/registration-request.example.json) |
| [CAR Registration Response](car/0.12/registration-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/registration-response.schema.json` | 14.9.5 | [registration-response.example.json](../examples/car/0.12/registration-response.example.json) |
| [CAR Error](car/0.12/error.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/error.schema.json` | 14.9.6 | [error.example.json](../examples/car/0.12/error.example.json) |
| [CAR Registration Record](car/0.12/registration-record.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.12/registration-record.schema.json` | 14.10 | [registration-record.example.json](../examples/car/0.12/registration-record.example.json) |
| [CAR Provider Provisioning Metadata](provider-provisioning/0.12/metadata.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/metadata.schema.json` | 14.11.1 | [metadata.example.json](../examples/provider-provisioning/0.12/metadata.example.json) |
| [CAR Provider Registration Record](provider-provisioning/0.12/provider-record.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provider-record.schema.json` | 14.11.2 | [provider-record.example.json](../examples/provider-provisioning/0.12/provider-record.example.json) |
| [CAR Provider Namespace Allocation](provider-provisioning/0.12/namespace-allocation.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/namespace-allocation.schema.json` | 14.11.3 | [namespace-allocation.example.json](../examples/provider-provisioning/0.12/namespace-allocation.example.json) |
| [CAR Provisioning Assertion Claims](provider-provisioning/0.12/provisioning-assertion-claims.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provisioning-assertion-claims.schema.json` | 14.11.4 | [provisioning-assertion-claims.example.json](../examples/provider-provisioning/0.12/provisioning-assertion-claims.example.json) |
| [CAR Provider Registration Request](provider-provisioning/0.12/provider-registration-request.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provider-registration-request.schema.json` | 14.11.5 | [provider-registration-request.example.json](../examples/provider-provisioning/0.12/provider-registration-request.example.json) |
| [CAR Provider Registration Response](provider-provisioning/0.12/provider-registration-response.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provider-registration-response.schema.json` | 14.11.6 | [provider-registration-response.example.json](../examples/provider-provisioning/0.12/provider-registration-response.example.json) |
| [CAR Provisioning Token Response](provider-provisioning/0.12/provisioning-token-response.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provisioning-token-response.schema.json` | 14.11.7 | [provisioning-token-response.example.json](../examples/provider-provisioning/0.12/provisioning-token-response.example.json) |

## Working Draft 0.11

Section numbers below are those of Working Draft 0.11.

| Schema | `$id` | Specification section | Example |
|---|---|---|---|
| [Context Authority Description](cad/0.11/cad.schema.json) | `https://contextauthorityregistry.org/schemas/cad/0.11/cad.schema.json` | 8.5 | [cad.example.json](../examples/cad/0.11/cad.example.json) |
| [CAR Authority Discovery Request](car/0.11/authority-discovery-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/authority-discovery-request.schema.json` | 14.9.1 | [authority-discovery-request.example.json](../examples/car/0.11/authority-discovery-request.example.json) |
| [CAR Authority Discovery Response](car/0.11/authority-discovery-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/authority-discovery-response.schema.json` | 14.9.2 | [authority-discovery-response.example.json](../examples/car/0.11/authority-discovery-response.example.json) |
| [CAR Authority Description Request](car/0.11/authority-description-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/authority-description-request.schema.json` | 14.9.3 | [authority-description-request.example.json](../examples/car/0.11/authority-description-request.example.json) |
| [CAR Authority Description Response](car/0.11/authority-description-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/authority-description-response.schema.json` | 14.9.3 | [authority-description-response.example.json](../examples/car/0.11/authority-description-response.example.json) |
| [CAR Endpoint Retrieval Request](car/0.11/endpoint-retrieval-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/endpoint-retrieval-request.schema.json` | 14.9.4 | [endpoint-retrieval-request.example.json](../examples/car/0.11/endpoint-retrieval-request.example.json) |
| [CAR Endpoint Retrieval Response](car/0.11/endpoint-retrieval-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/endpoint-retrieval-response.schema.json` | 14.9.4 | [endpoint-retrieval-response.example.json](../examples/car/0.11/endpoint-retrieval-response.example.json) |
| [CAR Registration Request](car/0.11/registration-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/registration-request.schema.json` | 14.9.5 | [registration-request.example.json](../examples/car/0.11/registration-request.example.json) |
| [CAR Registration Response](car/0.11/registration-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/registration-response.schema.json` | 14.9.5 | [registration-response.example.json](../examples/car/0.11/registration-response.example.json) |
| [CAR Error](car/0.11/error.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/error.schema.json` | 14.9.6 | [error.example.json](../examples/car/0.11/error.example.json) |
| [CAR Registration Record](car/0.11/registration-record.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.11/registration-record.schema.json` | 14.10 | [registration-record.example.json](../examples/car/0.11/registration-record.example.json) |
| [CAR Provider Provisioning Metadata](provider-provisioning/0.11/metadata.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.11/metadata.schema.json` | 14.11.1 | [metadata.example.json](../examples/provider-provisioning/0.11/metadata.example.json) |
| [CAR Provider Registration Record](provider-provisioning/0.11/provider-record.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.11/provider-record.schema.json` | 14.11.2 | [provider-record.example.json](../examples/provider-provisioning/0.11/provider-record.example.json) |
| [CAR Provider Namespace Allocation](provider-provisioning/0.11/namespace-allocation.schema.json) | `https://contextauthorityregistry.org/schemas/provider-provisioning/0.11/namespace-allocation.schema.json` | 14.11.3 | [namespace-allocation.example.json](../examples/provider-provisioning/0.11/namespace-allocation.example.json) |

## Working Draft 0.10

Section numbers below are those of Working Draft 0.10.

| Schema | `$id` | Specification section | Example |
|---|---|---|---|
| [Context Authority Description](cad/0.10/cad.schema.json) | `https://contextauthorityregistry.org/schemas/cad/0.10/cad.schema.json` | 8.5 | [cad.example.json](../examples/cad/0.10/cad.example.json) |
| [CAR Authority Discovery Request](car/0.10/authority-discovery-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/authority-discovery-request.schema.json` | 13.9.1 | [authority-discovery-request.example.json](../examples/car/0.10/authority-discovery-request.example.json) |
| [CAR Authority Discovery Response](car/0.10/authority-discovery-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/authority-discovery-response.schema.json` | 13.9.2 | [authority-discovery-response.example.json](../examples/car/0.10/authority-discovery-response.example.json) |
| [CAR Authority Description Request](car/0.10/authority-description-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/authority-description-request.schema.json` | 13.9.3 | [authority-description-request.example.json](../examples/car/0.10/authority-description-request.example.json) |
| [CAR Authority Description Response](car/0.10/authority-description-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/authority-description-response.schema.json` | 13.9.3 | [authority-description-response.example.json](../examples/car/0.10/authority-description-response.example.json) |
| [CAR Endpoint Retrieval Request](car/0.10/endpoint-retrieval-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/endpoint-retrieval-request.schema.json` | 13.9.4 | [endpoint-retrieval-request.example.json](../examples/car/0.10/endpoint-retrieval-request.example.json) |
| [CAR Endpoint Retrieval Response](car/0.10/endpoint-retrieval-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/endpoint-retrieval-response.schema.json` | 13.9.4 | [endpoint-retrieval-response.example.json](../examples/car/0.10/endpoint-retrieval-response.example.json) |
| [CAR Registration Request](car/0.10/registration-request.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/registration-request.schema.json` | 13.9.5 | [registration-request.example.json](../examples/car/0.10/registration-request.example.json) |
| [CAR Registration Response](car/0.10/registration-response.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/registration-response.schema.json` | 13.9.5 | [registration-response.example.json](../examples/car/0.10/registration-response.example.json) |
| [CAR Error](car/0.10/error.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/error.schema.json` | 13.9.6 | [error.example.json](../examples/car/0.10/error.example.json) |
| [CAR Registration Record](car/0.10/registration-record.schema.json) | `https://contextauthorityregistry.org/schemas/car/0.10/registration-record.schema.json` | 13.10 | [registration-record.example.json](../examples/car/0.10/registration-record.example.json) |

Licensed under the [Apache License 2.0](../LICENSE).
