# Examples

This folder holds examples that illustrate the specification. Examples are not normative.

Each example conforms to the schema of the same name in [`schemas/`](../schemas/): `<name>.example.json` is an instance of `<name>.schema.json`. The CAD example is the one in section 8.6 of the specification, and the registry examples embed it. The provisioning assertion claims example is the one in section 14.11.4; it has no schema, because the specification defines a claim profile for a signed JWT, not a JSON Schema. The provider provisioning examples describe the same provider, organization and authority identifiers as that claims example.

## Working Draft 0.11

| Example | Schema |
|---|---|
| [cad/0.11/cad.example.json](cad/0.11/cad.example.json) | [cad/0.11/cad.schema.json](../schemas/cad/0.11/cad.schema.json) |
| [car/0.11/authority-discovery-request.example.json](car/0.11/authority-discovery-request.example.json) | [car/0.11/authority-discovery-request.schema.json](../schemas/car/0.11/authority-discovery-request.schema.json) |
| [car/0.11/authority-discovery-response.example.json](car/0.11/authority-discovery-response.example.json) | [car/0.11/authority-discovery-response.schema.json](../schemas/car/0.11/authority-discovery-response.schema.json) |
| [car/0.11/authority-description-request.example.json](car/0.11/authority-description-request.example.json) | [car/0.11/authority-description-request.schema.json](../schemas/car/0.11/authority-description-request.schema.json) |
| [car/0.11/authority-description-response.example.json](car/0.11/authority-description-response.example.json) | [car/0.11/authority-description-response.schema.json](../schemas/car/0.11/authority-description-response.schema.json) |
| [car/0.11/endpoint-retrieval-request.example.json](car/0.11/endpoint-retrieval-request.example.json) | [car/0.11/endpoint-retrieval-request.schema.json](../schemas/car/0.11/endpoint-retrieval-request.schema.json) |
| [car/0.11/endpoint-retrieval-response.example.json](car/0.11/endpoint-retrieval-response.example.json) | [car/0.11/endpoint-retrieval-response.schema.json](../schemas/car/0.11/endpoint-retrieval-response.schema.json) |
| [car/0.11/registration-request.example.json](car/0.11/registration-request.example.json) | [car/0.11/registration-request.schema.json](../schemas/car/0.11/registration-request.schema.json) |
| [car/0.11/registration-response.example.json](car/0.11/registration-response.example.json) | [car/0.11/registration-response.schema.json](../schemas/car/0.11/registration-response.schema.json) |
| [car/0.11/error.example.json](car/0.11/error.example.json) | [car/0.11/error.schema.json](../schemas/car/0.11/error.schema.json) |
| [car/0.11/registration-record.example.json](car/0.11/registration-record.example.json) | [car/0.11/registration-record.schema.json](../schemas/car/0.11/registration-record.schema.json) |
| [provider-provisioning/0.11/metadata.example.json](provider-provisioning/0.11/metadata.example.json) | [provider-provisioning/0.11/metadata.schema.json](../schemas/provider-provisioning/0.11/metadata.schema.json) |
| [provider-provisioning/0.11/provider-record.example.json](provider-provisioning/0.11/provider-record.example.json) | [provider-provisioning/0.11/provider-record.schema.json](../schemas/provider-provisioning/0.11/provider-record.schema.json) |
| [provider-provisioning/0.11/namespace-allocation.example.json](provider-provisioning/0.11/namespace-allocation.example.json) | [provider-provisioning/0.11/namespace-allocation.schema.json](../schemas/provider-provisioning/0.11/namespace-allocation.schema.json) |
| [provider-provisioning/0.11/provisioning-assertion-claims.example.json](provider-provisioning/0.11/provisioning-assertion-claims.example.json) | None: the claim profile in section 14.11.4 is not a JSON Schema |

## Working Draft 0.10

| Example | Schema |
|---|---|
| [cad/0.10/cad.example.json](cad/0.10/cad.example.json) | [cad/0.10/cad.schema.json](../schemas/cad/0.10/cad.schema.json) |
| [car/0.10/authority-discovery-request.example.json](car/0.10/authority-discovery-request.example.json) | [car/0.10/authority-discovery-request.schema.json](../schemas/car/0.10/authority-discovery-request.schema.json) |
| [car/0.10/authority-discovery-response.example.json](car/0.10/authority-discovery-response.example.json) | [car/0.10/authority-discovery-response.schema.json](../schemas/car/0.10/authority-discovery-response.schema.json) |
| [car/0.10/authority-description-request.example.json](car/0.10/authority-description-request.example.json) | [car/0.10/authority-description-request.schema.json](../schemas/car/0.10/authority-description-request.schema.json) |
| [car/0.10/authority-description-response.example.json](car/0.10/authority-description-response.example.json) | [car/0.10/authority-description-response.schema.json](../schemas/car/0.10/authority-description-response.schema.json) |
| [car/0.10/endpoint-retrieval-request.example.json](car/0.10/endpoint-retrieval-request.example.json) | [car/0.10/endpoint-retrieval-request.schema.json](../schemas/car/0.10/endpoint-retrieval-request.schema.json) |
| [car/0.10/endpoint-retrieval-response.example.json](car/0.10/endpoint-retrieval-response.example.json) | [car/0.10/endpoint-retrieval-response.schema.json](../schemas/car/0.10/endpoint-retrieval-response.schema.json) |
| [car/0.10/registration-request.example.json](car/0.10/registration-request.example.json) | [car/0.10/registration-request.schema.json](../schemas/car/0.10/registration-request.schema.json) |
| [car/0.10/registration-response.example.json](car/0.10/registration-response.example.json) | [car/0.10/registration-response.schema.json](../schemas/car/0.10/registration-response.schema.json) |
| [car/0.10/error.example.json](car/0.10/error.example.json) | [car/0.10/error.schema.json](../schemas/car/0.10/error.schema.json) |
| [car/0.10/registration-record.example.json](car/0.10/registration-record.example.json) | [car/0.10/registration-record.schema.json](../schemas/car/0.10/registration-record.schema.json) |

## Validating the examples

Any JSON Schema Draft 2020-12 validator can check the examples. With [Ajv](https://ajv.js.org/), name the schema to validate against with `-s` and each schema it refers to with `-r`. For example:

```sh
npx -p ajv-cli -p ajv-formats ajv validate --spec=draft2020 -c ajv-formats \
  -s schemas/car/0.11/registration-record.schema.json \
  -r schemas/cad/0.11/cad.schema.json \
  -d examples/car/0.11/registration-record.example.json
```
