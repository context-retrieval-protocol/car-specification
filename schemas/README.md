# Schemas

This folder holds the machine-readable JSON schemas of the specification, taken from sections 8.5, 13.9 and 13.10 of [Working Draft 0.1](../specification/context-authority-registry.md). The specification text is authoritative; each schema here is a copy of the schema embedded in it, and the specification links to the file.

The schemas belong to a working draft. They become normative for a version only when that version is released, as described in the [changelog](../changelog/).

All schemas use JSON Schema Draft 2020-12. Each schema's `$id` is its stable identifier, and the file path below mirrors the path of the `$id`. Schemas refer to each other by `$id`, so a validator needs each referenced schema loaded alongside the one it validates against.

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
