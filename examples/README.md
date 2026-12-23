# Examples

This folder holds examples that illustrate the specification. Examples are not normative.

Each example conforms to the schema of the same name in [`schemas/`](../schemas/): `<name>.example.json` is an instance of `<name>.schema.json`. The CAD example is the one in section 8.6 of the specification; the registry examples embed it.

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
  -s schemas/car/0.10/registration-record.schema.json \
  -r schemas/cad/0.10/cad.schema.json \
  -d examples/car/0.10/registration-record.example.json
```
