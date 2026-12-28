# Context Authority Registry (CAR)

**Working Draft 0.12**\
**December 27, 2026**\
**Status:** Consolidated Working Draft

## 1. Abstract

The Context Authority Registry (CAR) defines a standardized mechanism for registering, describing and discovering Context Authorities (CAs) within an interoperable agent ecosystem.

A Context Authority is an entity possessing the necessary means and authority to exercise control over underlying Information Resources within its declared scope.

CAR provides a machine-accessible directory through which agents, hosts and other protocol participants can identify Context Authorities relevant to their contextual requirements, understand their declared authority scope and obtain the connection information necessary to interact with them.

A CAR-compatible registry MUST expose its discovery interface through the Model Context Protocol (MCP), allowing MCP-compatible agents to discover Context Authorities programmatically.

CAR defines Context Authority identity, registration, description, discovery, endpoint publication, registration lifecycle and registry interoperability. It also defines an optional provider model through which a CA Provider may provision and maintain Context Authority registrations on behalf of organizations. It does not define the internal architecture of a Context Authority or the semantics of its contextual information model.

A Context Authority MUST expose its semantic model and contextual interaction capabilities through the Context Retrieval Protocol (CRP) over MCP. This includes machine-interpretable definitions of the Resource Types, Relationship Types and capabilities it supports. CAR enables discovery of the authority and provides the information required to connect to it; CRP enables the consumer to discover and interpret the authority's semantic model and interact with its contextual information.

CAR supports multiple independent registries, including public, private, organizational, industry-specific and federated registries. It does not require a single global registry.

## 2. Motivation

As AI agents increasingly interact with enterprise systems, applications and information environments, the ability to identify authoritative sources of information becomes an important requirement.

Existing service registries and capability directories primarily facilitate discovery of software services, APIs and executable capabilities. However, identifying a service that exposes information is not equivalent to identifying an authority that controls that information.

Several systems may contain information about the same subject. An architecture repository may maintain approved architecture decisions; a document repository may contain copies of architecture policies; a knowledge platform may index architecture documentation; and a governance platform may manage architectural policies and their applicability. Although each system may expose relevant information, they do not necessarily exercise the same authority over it.

Agents need to distinguish between a system that can provide information and an authority that has the means and authority to control the underlying Information Resources.

Discovery also requires more than finding a matching label. An agent needs to understand the meaning of the Resource Types an authority supports, the semantic relationships it recognizes, the representations and schemas it uses, the lifecycle state and version of those definitions, and the capabilities through which it supports contextual interaction.

A directory containing only string labels for resource types and capabilities cannot provide that understanding. The definitions must be available from the Context Authority in a machine-interpretable form.

CAR addresses the discovery of Context Authorities. CRP provides the contextual interaction mechanism through which an agent can discover and interpret each authority's semantic model.

## 3. Objectives

CAR has the following objectives:

1. Establish a standardized registration model for Context Authorities.
2. Establish persistent identity for Context Authorities independently of vendors, products, MCP servers and endpoints.
3. Define a machine-readable Context Authority Description (CAD).
4. Enable discovery based on Information Domains, declared authority scope and semantic-model references.
5. Provide sufficient information to understand the declared boundaries of a Context Authority.
6. Provide connection information required to establish communication with discovered Context Authorities.
7. Require direct, agent-accessible registry discovery through MCP.
8. Establish that Context Authorities expose their semantic models and contextual capabilities through CRP over MCP.
9. Support multiple independent registry implementations.
10. Support public, private and federated registry deployments.
11. Establish consistent registration, versioning and lifecycle-management semantics.
12. Preserve the distinction between declared authority, registry verification and access authorization.
13. Enable interoperability without prescribing the internal implementation of Context Authorities or registries.
14. Represent the organization for which a Context Authority is provisioned and the provider responsible for hosting or operating it.
15. Support securely delegated provider registration and maintenance without weakening tenant isolation or registration namespace controls.

## 4. Scope and Non-goals

### 4.1 Scope

CAR defines:

- Context Authority identity and registration.
- Context Authority Description structure.
- Declared authority scope and Information Domain declarations.
- Discovery metadata and references to a Context Authority's semantic model.
- MCP endpoint descriptions and their association with Context Authorities.
- Registry discovery semantics and MCP interface requirements.
- Registration, publication, update and lifecycle management.
- Registry interoperability and federation considerations.
- Registration identity, trust and optional verification mechanisms.
- CA Provider identity, registration and delegated provisioning.
- Provider namespace allocation and tenant-scoped registration authorization.
- Security considerations for registry discovery, provider provisioning and endpoint information.
- The division of responsibility between CAR, CRP and MCP.

### 4.2 Non-goals

CAR does not:

- Define contextual query or resolution semantics.
- Define the internal architecture of a Context Authority.
- Define the semantic meaning of Resource Types, Relationship Types or capabilities belonging to a Context Authority.
- Define the internal representation or storage of Information Resources.
- Host or become the authoritative repository for every Context Authority's semantic definitions.
- Define a universal trust or certification authority.
- Guarantee the correctness or completeness of information maintained by a Context Authority.
- Replace MCP or general-purpose service registries.
- Require all Context Authorities to register with a single central registry.
- Grant authorization to access a Context Authority or its Information Resources.
- Require a registry to proxy or mediate contextual interactions between agents and Context Authorities.
- Require every CAR-compatible registry to support CA Provider provisioning.

The Context Authority defines and governs its own semantic model. It MUST make that model discoverable through CRP over MCP. CAR provides discovery and connection information, not a competing semantic-definition mechanism.

## 5. Terminology

### 5.1 Context Authority (CA)

An entity that possesses the necessary means and authority to exercise control over the underlying Information Resources within its declared scope.

Control MUST exist whether the underlying Information Resources reside within systems operated directly by the Context Authority or within external systems.

Physical storage, ownership or direct authorship of information is not, by itself, a requirement for being a Context Authority. However, merely accessing, reading, referencing, aggregating, indexing, curating or interpreting information without the ability and authority to control the underlying Information Resources does not establish Context Authority.

A Context Authority MAY exercise control through intermediary systems, proxies or integrations, provided that the necessary ability and authority to control the underlying Information Resources are retained.

### 5.2 Context Authority Description (CAD)

A machine-readable description of a Context Authority, including its identity, purpose, declared authority scope, semantic-model discovery information, supported protocol versions and connection information.

### 5.3 Context Authority Registry (CAR)

A registry implementation conforming to this specification that maintains and exposes Context Authority registration records.

### 5.4 Information Domain

A declared area or domain of information within which a Context Authority exercises authority over specified Information Resources.

An Information Domain classifies the authority's scope. It does not, by itself, establish authority over every Information Resource within that domain.

### 5.5 Information Resource

An identifiable information resource subject to the authority of a Context Authority. Its contextual representation and semantics are defined by CRP and the applicable Context Authority.

### 5.6 Context Resource

An Information Resource made available for contextual discovery or resolution through CRP.

### 5.7 Resource Type

A semantic definition that identifies and describes a class of Context Resources. A Resource Type definition is not merely a string label. It can define meaning, properties, representation, schema, constraints, lifecycle, version and semantic relationships to other definitions.

### 5.8 Relationship Type

A semantic definition that identifies and describes a class of relationship between Context Resources or other semantic entities. Its meaning, directionality, inverse semantics, participating types, properties and constraints are defined by the Context Authority.

### 5.9 Capability

A defined contextual operation or function supported by a Context Authority. A capability definition describes the purpose and semantics of the capability, its applicability, inputs, outputs, constraints, lifecycle and applicable protocol binding. It is distinct from the MCP mechanism used to expose or invoke an operation.

### 5.10 Semantic Model

The machine-interpretable model through which a Context Authority defines and relates its Resource Types, Relationship Types, capabilities, schemas, vocabularies and other semantic definitions.

### 5.11 Publisher

The individual, organization or entity responsible for submitting and maintaining a Context Authority registration. A publisher is not necessarily the Context Authority itself.

### 5.12 CA Provider

An entity that hosts, operates or manages one or more Context Authorities on behalf of other organizations. A CA Provider may provision and maintain Context Authority registrations within a registry under the authorization and namespace allocations granted by that registry.

A CA Provider is distinct from a Context Authority, Publisher and Registry Operator. A CA Provider does not automatically qualify as a Context Authority merely by hosting or operating one.

### 5.13 Served Organization

An organization on whose behalf a Context Authority is provisioned and whose information or organizational context falls within the declared authority scope of that Context Authority.

### 5.14 Registry Operator

The entity responsible for operating a CAR-compatible registry and maintaining its registration and discovery infrastructure.

### 5.15 MCP Endpoint

A network-accessible endpoint through which an MCP server exposes capabilities associated with one or more Context Authorities.

### 5.16 Design Authority

An entity possessing the mandate to make or approve decisions within a defined area of responsibility. A Design Authority may also be a Context Authority if it possesses the necessary means and authority to control the underlying Information Resources within its scope. The two concepts are distinct and MUST NOT be treated as interchangeable.

### 5.17 Source System of Record (SSoR)

A system maintaining the authoritative recorded state of particular information. A Source System of Record does not automatically qualify as a Context Authority; it must also satisfy the definition of a Context Authority.

## 6. Architectural Model

CAR operates as discovery infrastructure for Context Authorities. A CAR-compatible registry exposes its discovery interface through MCP, enabling agents and hosts to discover Context Authorities without requiring a human-operated marketplace or intermediary discovery service.

The agent first connects to a registry and discovers Context Authorities using declared discovery criteria. The registry returns matching Context Authority Descriptions and the connection information required to reach those authorities. The agent then establishes a separate MCP connection to a selected Context Authority. Contextual interaction, including discovery of the authority's semantic model, takes place between the agent and that Context Authority using CRP over MCP.

The registry is not in the runtime contextual-interaction path after discovery.

### 6.1 Architecture Diagram

```mermaid
flowchart TB
    A["AI Agent / MCP Host<br/>Contextual requirement"]

    subgraph REG["Context Authority Registry"]
        R["CAR Registry MCP Server<br/>Authority discovery<br/>CAD retrieval<br/>Endpoint information"]
        D[("Registration records<br/>Authority identity · declared scope<br/>Semantic-model discovery reference<br/>Endpoint metadata")]
        R --- D
    end

    subgraph CA1["Context Authority A"]
        M1["MCP Server / Endpoint"]
        C1["CRP Interface"]
        S1[["Authority semantic model<br/>Resource Type definitions<br/>Relationship Type definitions<br/>Capability definitions<br/>Schemas · versions · lifecycle"]]
        X1[("Controlled Information Resources<br/>and Context Relationships")]
        M1 --- C1
        C1 --- S1
        C1 --- X1
    end

    subgraph CA2["Context Authority B"]
        M2["MCP Server / Endpoint"]
        C2["CRP Interface"]
        S2[["Authority semantic model<br/>Resource Type definitions<br/>Relationship Type definitions<br/>Capability definitions<br/>Schemas · versions · lifecycle"]]
        X2[("Controlled Information Resources<br/>and Context Relationships")]
        M2 --- C2
        C2 --- S2
        C2 --- X2
    end

    A -->|"1. MCP: CAR discovery request"| R
    R -->|"2. Matching CADs and endpoint details"| A
    A -->|"3. Separate MCP connection"| M1
    A -.->|"3. Or connect to another discovered CA"| M2
    A <-->|"4. CRP contextual interaction<br/>including semantic-model discovery"| C1
    A <-->|"CRP contextual interaction"| C2
```

The diagram illustrates logical responsibilities and interaction paths. It does not prescribe physical deployment, storage architecture, the number of MCP servers, or the internal implementation of a Context Authority. Multiple Context Authorities MAY share an MCP endpoint, and a Context Authority MAY expose multiple endpoints.

### 6.2 Logical Separation

The registry and Context Authorities are logically independent.

A registry maintains registration information about Context Authorities. A Context Authority controls the underlying Information Resources within its declared scope and is responsible for the semantic definitions required to interpret those resources.

The registry MUST NOT be treated as the authority over the information merely because it registers or describes the Context Authority.

### 6.3 Registry as a Context Authority

A registry is not automatically a Context Authority for the Information Resources described by its registration records.

A registry MAY itself qualify as a Context Authority for its own registration information if it possesses the necessary means and authority to control those records.

Maintaining a directory of Context Authorities does not confer authority over the underlying Information Resources controlled by those authorities.

## 7. Context Authority Identity

Every registered Context Authority MUST have a unique and persistent identifier.

The identifier MUST remain stable throughout the operational lifetime of the Context Authority, including changes to its publisher, vendor, implementation, MCP server or endpoint arrangements.

The identity of a Context Authority MUST be independent of:

- Its publisher.
- Its CA Provider, where one is used.
- The organization for which it is provisioned.
- The product implementing it.
- The MCP server exposing its capabilities.
- The physical location of its underlying Information Resources.
- The endpoint address through which it is accessed.

A vendor product MAY expose multiple logically independent Context Authorities, including Context Authorities provisioned for different organizations. A Context Authority MAY operate across multiple systems, services and infrastructure components. Multiple Context Authorities MAY share an MCP server or endpoint. A single Context Authority MAY expose multiple MCP endpoints.

The registry MUST preserve the logical identity of each Context Authority independently of these implementation arrangements.

### 7.1 Identifier Requirements

A Context Authority identifier MUST be unique, persistent and usable as a stable reference in registration and discovery operations. It MUST NOT depend on a mutable endpoint URI and SHOULD use a globally unique identifier representation.

The precise identifier scheme remains an open design matter. URN-based, domain-based and other globally unique identifier schemes MAY be considered.

A registry MUST detect and reject conflicting registrations that attempt to claim an existing Context Authority identifier without satisfying its registration ownership requirements.

A registry MUST NOT silently assign a different authority identity merely because a registration is transferred, updated or published through another registry.

## 8. Context Authority Description

Every registered Context Authority MUST provide a machine-readable Context Authority Description (CAD).

The CAD communicates the identity, purpose, declared authority scope, semantic-model discovery information, supported protocol versions and connection information of the Context Authority.

The CAD is the primary interoperability object exchanged between a Context Authority operator and a registry, and between a registry and a discovery client.

A CAD MUST distinguish publisher-declared information from information independently verified by a registry.

### 8.1 Required Attributes

| Attribute | Description |
| --- | --- |
| `authorityId` | Unique and persistent Context Authority identifier. |
| `name` | Human-readable name. |
| `description` | Description of the Context Authority and its purpose. |
| `domains` | Information Domains within its declared authority scope. |
| `scope` | Explicit description of authority boundaries and limitations, including the identifiers of the Resource Types the authority controls. |
| `semanticModel` | Discovery reference and protocol information for obtaining the authority's semantic model through CRP. |
| `mcpEndpoints` | MCP endpoints through which the authority can be accessed. |
| `protocolSupport` | Applicable MCP and CRP versions supported by the authority. |
| `version` | Version of the Context Authority Description. |
| `status` | Registration and operational status, with their meanings distinguished. |

### 8.2 Optional Attributes

| Attribute | Description |
| --- | --- |
| `publisher` | Organization or entity responsible for publishing the registration. |
| `organization` | Organization for which the Context Authority is provisioned. Section 9.5 defines its identifier for a provider-hosted Context Authority. |
| `provider` | CA Provider hosting or operating the Context Authority. |
| `documentation` | References to supporting documentation. |
| `lastUpdated` | Timestamp of the most recent description update. |
| `resourceReferences` | References to specific Information Resources or collections, where appropriate and safe to disclose. |
| `verification` | Registry or third-party verification information, where available. |
| `extensions` | Namespaced, interoperable extension metadata. |

### 8.3 Semantic-Model Discovery Reference

The CAD MUST identify how a consumer can discover the Context Authority's semantic model through CRP over MCP.

The semantic-model reference MUST provide sufficient information to establish that:

- The Context Authority exposes semantic-model discovery through CRP.
- The relevant MCP endpoint or endpoints can be identified.
- The consumer can discover the supported semantic definition categories.
- The consumer can retrieve definitions and their associated schemas or schema references.
- The consumer can identify definition versions and lifecycle states.

The reference MAY include a CRP-addressable URI, a semantic-model entry reference, supported CRP version information or other protocol-defined discovery metadata.

The structure of the CAD semantic-model reference is defined by the CAD schema in this specification. CRP defines the semantic-model discovery and interaction semantics used after the consumer connects to the Context Authority. CAR MUST NOT prescribe a vendor-specific catalogue format or require the registry to store a complete copy of the semantic model.

### 8.4 Resource Types, Relationship Types and Capabilities Are Not String Keywords

The CAD MUST NOT treat Resource Types, Relationship Types or capabilities as bare string labels that are expected to be self-explanatory.

The CAD MAY include identifiers or summaries for indexing and discovery. Such identifiers MUST resolve to machine-interpretable definitions exposed by the Context Authority through CRP.

The authoritative definitions remain with the Context Authority. A registry MAY index or cache selected metadata to support discovery, but MUST preserve the source authority, definition identity, version and provenance. A cached or indexed summary MUST NOT silently replace the authoritative definition.

### 8.5 Normative CAD JSON Schema

This specification defines the machine-validatable structure of a Context Authority Description (CAD). The schema below is authoritative for the CAD object exchanged during registration, discovery and description retrieval.

The schema uses JSON Schema Draft 2020-12. Implementations MUST validate CAD documents against this schema and MUST reject documents that violate its required fields, types, enumerations or structural constraints. Implementations MAY define additional namespaced extension properties under `extensions`. They MUST NOT add unnamespaced properties to the core CAD object.

The schema defines the registration description, not proof that the publisher's authority claims are true. Declared information and independently verified information remain distinct.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/cad/0.12/cad.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/cad/0.12/cad.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/cad/0.12/cad.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/cad/0.12/cad.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/cad/0.12/cad.schema.json",
  "title": "Context Authority Description",
  "description": "Machine-readable description of a Context Authority registered with a CAR-compatible registry.",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "authorityId",
    "name",
    "description",
    "domains",
    "scope",
    "semanticModel",
    "capabilities",
    "mcpEndpoints",
    "protocolSupport",
    "version",
    "status"
  ],
  "properties": {
    "authorityId": {
      "$ref": "#/$defs/authorityId"
    },
    "name": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "description": {
      "type": "string",
      "minLength": 1,
      "maxLength": 8192
    },
    "domains": {
      "type": "array",
      "minItems": 1,
      "items": {
        "$ref": "#/$defs/informationDomain"
      },
      "uniqueItems": true
    },
    "scope": {
      "$ref": "#/$defs/authorityScope"
    },
    "semanticModel": {
      "$ref": "#/$defs/semanticModelReference"
    },
    "capabilities": {
      "type": "array",
      "description": "Explicit declarations of the CRP capabilities supported or not supported by this Context Authority. Every CAD MUST explicitly declare context.graph and context.intent support status.",
      "items": {
        "$ref": "#/$defs/capabilityDeclaration"
      },
      "uniqueItems": true,
      "allOf": [
        {
          "contains": {
            "type": "object",
            "properties": {
              "capabilityId": {"const": "urn:crp:capability:context-graph"}
            },
            "required": ["capabilityId", "supported"]
          },
          "minContains": 1
        },
        {
          "contains": {
            "type": "object",
            "properties": {
              "capabilityId": {"const": "urn:crp:capability:context-intent"}
            },
            "required": ["capabilityId", "supported"]
          },
          "minContains": 1
        }
      ]
    },
    "mcpEndpoints": {
      "type": "array",
      "minItems": 1,
      "items": {
        "$ref": "#/$defs/mcpEndpoint"
      },
      "uniqueItems": true
    },
    "protocolSupport": {
      "$ref": "#/$defs/protocolSupport"
    },
    "version": {
      "$ref": "#/$defs/cadVersion"
    },
    "status": {
      "$ref": "#/$defs/authorityStatus"
    },
    "publisher": {
      "$ref": "#/$defs/publisher"
    },
    "organization": {
      "$ref": "#/$defs/organization"
    },
    "provider": {
      "$ref": "#/$defs/provider"
    },
    "documentation": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/documentationReference"
      },
      "uniqueItems": true
    },
    "createdAt": {
      "type": "string",
      "format": "date-time"
    },
    "updatedAt": {
      "type": "string",
      "format": "date-time"
    },
    "verification": {
      "$ref": "#/$defs/verification"
    },
    "resourceReferences": {
      "type": "array",
      "description": "Optional references that further delimit the resources or collections within the authority scope. These references do not replace the scope declaration.",
      "items": {
        "$ref": "#/$defs/resourceReference"
      },
      "uniqueItems": true
    },
    "extensions": {
      "type": "object",
      "description": "Namespaced extension properties. Extension semantics are defined by the extension publisher.",
      "propertyNames": {
        "pattern": "^[A-Za-z][A-Za-z0-9._-]*:[A-Za-z][A-Za-z0-9._-]*$"
      },
      "additionalProperties": true
    }
  },
  "$defs": {
    "authorityId": {
      "type": "string",
      "minLength": 1,
      "maxLength": 2048,
      "format": "uri",
      "description": "Persistent identifier of the Context Authority. It is independent of endpoint and publisher identity."
    },
    "informationDomain": {
      "type": "object",
      "additionalProperties": false,
      "required": ["id", "name", "description"],
      "properties": {
        "id": {
          "type": "string",
          "format": "uri",
          "minLength": 1
        },
        "name": {
          "type": "string",
          "minLength": 1,
          "maxLength": 256
        },
        "description": {
          "type": "string",
          "minLength": 1,
          "maxLength": 4096
        },
        "vocabulary": {
          "$ref": "#/$defs/definitionReference"
        }
      }
    },
    "authorityScope": {
      "type": "object",
      "additionalProperties": false,
      "required": ["description", "resourceTypeIds"],
      "properties": {
        "description": {
          "type": "string",
          "minLength": 1,
          "maxLength": 8192
        },
        "limitations": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1,
            "maxLength": 2048
          },
          "uniqueItems": true
        },
        "resourceTypeIds": {
          "type": "array",
          "description": "Identifiers of the Information Resource Types the Context Authority controls. Each identifier MUST resolve to a definition exposed by the Context Authority through CRP.",
          "minItems": 1,
          "items": {
            "type": "string",
            "format": "uri"
          },
          "uniqueItems": true
        },
        "inclusions": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1,
            "maxLength": 2048
          },
          "uniqueItems": true
        },
        "exclusions": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1,
            "maxLength": 2048
          },
          "uniqueItems": true
        },
        "boundaries": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/scopeBoundary"
          }
        }
      }
    },
    "scopeBoundary": {
      "type": "object",
      "additionalProperties": false,
      "required": ["dimension", "value"],
      "properties": {
        "dimension": {
          "type": "string",
          "minLength": 1,
          "maxLength": 128
        },
        "value": {
          "type": "string",
          "minLength": 1,
          "maxLength": 2048
        },
        "description": {
          "type": "string",
          "maxLength": 2048
        }
      }
    },
    "semanticModelReference": {
      "type": "object",
      "additionalProperties": false,
      "required": ["protocol", "discovery"],
      "properties": {
        "protocol": {
          "const": "CRP"
        },
        "discovery": {
          "$ref": "#/$defs/discoveryReference"
        },
        "definitionCategories": {
          "type": "array",
          "minItems": 1,
          "uniqueItems": true,
          "items": {
            "type": "string",
            "enum": [
              "resource-type",
              "relationship-type",
              "capability",
              "schema",
              "vocabulary",
              "extension"
            ]
          }
        },
        "semanticModelVersion": {
          "type": "string",
          "minLength": 1,
          "maxLength": 128
        }
      }
    },
    "discoveryReference": {
      "type": "object",
      "additionalProperties": false,
      "required": ["uri"],
      "properties": {
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "capabilityId": {
          "type": "string",
          "format": "uri"
        },
        "description": {
          "type": "string",
          "maxLength": 2048
        },
        "endpointIds": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1
          },
          "uniqueItems": true
        }
      }
    },
    "mcpEndpoint": {
      "type": "object",
      "additionalProperties": false,
      "required": ["endpointId", "uri", "transport"],
      "properties": {
        "endpointId": {
          "type": "string",
          "minLength": 1,
          "maxLength": 256
        },
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "transport": {
          "type": "string",
          "minLength": 1,
          "maxLength": 128
        },
        "protocolVersions": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "mcp": {
              "type": "array",
              "minItems": 1,
              "items": {
                "type": "string",
                "minLength": 1
              },
              "uniqueItems": true
            },
            "crp": {
              "type": "array",
              "minItems": 1,
              "items": {
                "type": "string",
                "minLength": 1
              },
              "uniqueItems": true
            }
          }
        },
        "authoritySelector": {
          "type": "object",
          "description": "Required by the endpoint's routing contract when multiple Context Authorities share this endpoint.",
          "additionalProperties": false,
          "properties": {
            "parameter": {
              "type": "string",
              "minLength": 1
            },
            "location": {
              "type": "string",
              "enum": ["initialization", "request", "header", "other"]
            },
            "description": {
              "type": "string",
              "maxLength": 2048
            }
          },
          "required": ["parameter", "location"]
        },
        "capabilityIds": {
          "type": "array",
          "items": {
            "type": "string",
            "format": "uri"
          },
          "uniqueItems": true
        },
        "authentication": {
          "$ref": "#/$defs/authenticationRequirements"
        },
        "connectionRequirements": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1,
            "maxLength": 2048
          },
          "uniqueItems": true
        },
        "status": {
          "type": "string",
          "enum": ["available", "unavailable", "degraded", "unknown"]
        }
      }
    },
    "authenticationRequirements": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "required": {
          "type": "boolean"
        },
        "schemes": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1
          },
          "uniqueItems": true
        },
        "documentationUri": {
          "type": "string",
          "format": "uri"
        }
      }
    },
    "protocolSupport": {
      "type": "object",
      "additionalProperties": false,
      "required": ["mcp", "crp"],
      "properties": {
        "mcp": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "string",
            "minLength": 1
          },
          "uniqueItems": true
        },
        "crp": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "string",
            "minLength": 1
          },
          "uniqueItems": true
        }
      }
    },
    "capabilityDeclaration": {
      "type": "object",
      "additionalProperties": false,
      "required": ["capabilityId", "supported"],
      "properties": {
        "capabilityId": {
          "type": "string",
          "format": "uri",
          "description": "Persistent identifier of the CRP capability definition."
        },
        "supported": {
          "type": "boolean",
          "description": "Whether this Context Authority supports the capability within its declared scope."
        },
        "versions": {
          "type": "array",
          "items": {"type": "string", "minLength": 1},
          "uniqueItems": true
        },
        "limitations": {
          "type": "array",
          "items": {"type": "string", "minLength": 1, "maxLength": 2048},
          "uniqueItems": true
        },
        "dependencies": {
          "type": "array",
          "items": {"type": "string", "format": "uri"},
          "uniqueItems": true
        },
        "definitionUri": {
          "type": "string",
          "format": "uri",
          "description": "CRP-addressable reference to the authoritative machine-interpretable capability definition hosted by the Context Authority."
        }
      }
    },
    "cadVersion": {
      "type": "string",
      "minLength": 1,
      "maxLength": 128
    },
    "authorityStatus": {
      "type": "object",
      "additionalProperties": false,
      "required": ["registration", "operation"],
      "properties": {
        "registration": {
          "type": "string",
          "enum": ["pending", "active", "suspended", "deprecated", "withdrawn"]
        },
        "operation": {
          "type": "string",
          "enum": ["available", "unavailable", "degraded", "unknown"]
        },
        "statusDescription": {
          "type": "string",
          "maxLength": 2048
        },
        "effectiveAt": {
          "type": "string",
          "format": "date-time"
        }
      }
    },
    "publisher": {
      "type": "object",
      "additionalProperties": false,
      "required": ["publisherId", "name"],
      "properties": {
        "publisherId": {
          "type": "string",
          "minLength": 1,
          "maxLength": 2048
        },
        "name": {
          "type": "string",
          "minLength": 1,
          "maxLength": 256
        },
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "contact": {
          "type": "string",
          "maxLength": 2048
        }
      }
    },
    "organization": {
      "type": "object",
      "additionalProperties": false,
      "required": ["organizationId", "name"],
      "properties": {
        "organizationId": {
          "type": "string",
          "format": "uri",
          "minLength": 1,
          "maxLength": 2048
        },
        "name": {
          "type": "string",
          "minLength": 1,
          "maxLength": 256
        }
      }
    },
    "provider": {
      "type": "object",
      "additionalProperties": false,
      "required": ["providerId", "name", "uri"],
      "properties": {
        "providerId": {
          "type": "string",
          "format": "uri",
          "minLength": 1,
          "maxLength": 2048
        },
        "name": {
          "type": "string",
          "minLength": 1,
          "maxLength": 256
        },
        "uri": {
          "type": "string",
          "format": "uri"
        }
      }
    },
    "documentationReference": {
      "type": "object",
      "additionalProperties": false,
      "required": ["uri"],
      "properties": {
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "title": {
          "type": "string",
          "maxLength": 256
        },
        "mediaType": {
          "type": "string",
          "maxLength": 128
        }
      }
    },
    "verification": {
      "type": "object",
      "additionalProperties": false,
      "required": ["state"],
      "properties": {
        "state": {
          "type": "string",
          "enum": ["not-verified", "pending", "verified", "rejected", "expired"]
        },
        "verifiedClaims": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1
          },
          "uniqueItems": true
        },
        "verifierId": {
          "type": "string",
          "minLength": 1
        },
        "verifiedAt": {
          "type": "string",
          "format": "date-time"
        },
        "expiresAt": {
          "type": "string",
          "format": "date-time"
        },
        "evidenceReferences": {
          "type": "array",
          "items": {
            "type": "string",
            "format": "uri"
          },
          "uniqueItems": true
        }
      }
    },
    "resourceReference": {
      "type": "object",
      "additionalProperties": false,
      "required": ["uri"],
      "properties": {
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "resourceTypeId": {
          "type": "string",
          "format": "uri"
        },
        "description": {
          "type": "string",
          "maxLength": 2048
        }
      }
    },
    "definitionReference": {
      "type": "object",
      "additionalProperties": false,
      "required": ["uri"],
      "properties": {
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "version": {
          "type": "string",
          "minLength": 1
        }
      }
    }
  }
}
```

The `definitionCategories` property is a list of category identifiers, not a substitute for semantic definitions. Each category indicates which classes of definitions can be discovered through the CRP discovery reference. The actual Resource Type, Relationship Type and Capability definitions remain authoritative at the Context Authority.

The `authoritySelector` property is relevant only where an endpoint is shared by multiple Context Authorities. The endpoint's routing contract MUST make the selector unambiguous. A consumer MUST NOT guess the authority-selection mechanism.

The CAD `capabilities` array is the explicit declaration of the Context Authority's supported CRP capabilities. Each entry MUST identify a capability by its persistent identifier and MUST state whether it is supported. An entry with `supported: false` communicates that the capability is recognized but not supported by this authority. Omission does not establish support.

At minimum, the core capability identifiers used by this specification are:

- `urn:crp:capability:context-resolution`
- `urn:crp:capability:context-lenses`
- `urn:crp:capability:context-graph`
- `urn:crp:capability:context-intent`

The `context-resolution` capability supports query interactions and progressive contextual resolution. The `context-graph` capability supports construction and return of Context Graphs or subgraphs. The `context-intent` capability supports intent interactions. A Context Authority MAY support query interactions without supporting intent interactions. A consumer MUST NOT infer `context-intent` support from `context-resolution` support.

Capability definitions remain authoritative at the Context Authority and are discoverable through CRP. The CAD declaration advertises support; it does not replace the machine-interpretable capability definition.

### 8.6 CAD Example Conforming to the Schema

Example file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/cad/0.12/cad.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/cad/0.12/cad.example.json)

```json
{
  "authorityId": "urn:example:context-authority:enterprise-architecture",
  "name": "Enterprise Architecture Authority",
  "description": "Context Authority for enterprise architecture governance information.",
  "domains": [
    {
      "id": "urn:example:domain:enterprise-architecture",
      "name": "Enterprise Architecture",
      "description": "Architectural governance information within the declared authority scope."
    }
  ],
  "scope": {
    "description": "Architectural governance information controlled by the authority.",
    "resourceTypeIds": [
      "urn:example:resource-type:architecture-decision"
    ],
    "limitations": [
      "Does not claim authority over enterprise HR, procurement or financial policies."
    ]
  },
  "semanticModel": {
    "protocol": "CRP",
    "discovery": {
      "uri": "https://example.com/crp/semantic-model",
      "description": "CRP semantic-model discovery entry point.",
      "endpointIds": ["primary"]
    },
    "definitionCategories": [
      "resource-type",
      "relationship-type",
      "capability",
      "schema"
    ]
  },
  "capabilities": [
    {
      "capabilityId": "urn:crp:capability:context-resolution",
      "supported": true,
      "versions": ["0.7"],
      "definitionUri": "https://example.com/crp/definitions/capabilities/context-resolution"
    },
    {
      "capabilityId": "urn:crp:capability:context-lenses",
      "supported": true,
      "versions": ["0.7"],
      "definitionUri": "https://example.com/crp/definitions/capabilities/context-lenses"
    },
    {
      "capabilityId": "urn:crp:capability:context-graph",
      "supported": false,
      "versions": ["0.7"],
      "limitations": ["Context Graph construction and retrieval are not supported by this authority."],
      "definitionUri": "https://example.com/crp/definitions/capabilities/context-graph"
    },
    {
      "capabilityId": "urn:crp:capability:context-intent",
      "supported": false,
      "versions": ["0.7"],
      "limitations": ["Intent interactions are not supported by this authority."],
      "definitionUri": "https://example.com/crp/definitions/capabilities/context-intent"
    }
  ],
  "mcpEndpoints": [
    {
      "endpointId": "primary",
      "uri": "https://example.com/mcp",
      "transport": "streamable-http",
      "protocolVersions": {
        "mcp": ["version-to-be-specified"],
        "crp": ["0.7"]
      },
      "capabilityIds": [
        "urn:crp:capability:context-resolution"
      ],
      "authentication": {
        "required": true,
        "schemes": ["oauth2"]
      },
      "status": "available"
    }
  ],
  "protocolSupport": {
    "mcp": ["version-to-be-specified"],
    "crp": ["0.7"]
  },
  "version": "1.0.0",
  "status": {
    "registration": "active",
    "operation": "available"
  },
  "publisher": {
    "publisherId": "urn:example:publisher:architecture-office",
    "name": "Architecture Office"
  },
  "organization": {
    "organizationId": "urn:car:provider:provider.example:org:org-456",
    "name": "Acme"
  },
  "provider": {
    "providerId": "https://provider.example",
    "name": "Example CA Provider",
    "uri": "https://provider.example"
  },
  "updatedAt": "2026-12-23T15:00:00Z",
  "verification": {
    "state": "not-verified"
  }
}
```

## 9. CA Providers and Delegated Registration

A CA Provider is an entity that hosts, operates or manages Context Authorities on behalf of other organizations. Provider support enables a registry to recognize and authorize a provider once, then establish separate tenant-scoped permissions for the Context Authorities that the provider operates for each organization.

The provider model does not change the definition of a Context Authority. A provider-hosted entity MUST satisfy the Context Authority definition independently of the provider relationship.

Provider provisioning is an optional CAR registry capability. A registry that does not support provider provisioning remains CAR-compatible and MUST continue to support the ordinary registration model defined in this specification.

### 9.1 Provider Identity and Registration

A registry supporting provider provisioning MUST maintain a provider registration record for each accepted CA Provider.

A provider registration MUST identify:

- A persistent `providerId`.
- The provider's human-readable name.
- The provider's domain or namespace authority claims.
- The provider's OpenID Connect issuer.
- The provider's registered signing-key discovery information.
- The provider's permitted redirect or return URI origins.
- The provider's provider-authentication configuration.
- Provider registration and operational status.

A provider applies to a registry by submitting a provider registration request. The content of the request is normative and is defined by the JSON Schema in Section 14.11.5. Its delivery channel is registry-defined: a registry MAY accept requests at a `providerRegistrationEndpoint` advertised in its provisioning metadata, and MAY require operator approval before it acts on a request.

The request MUST contain the provider's name, domain, OpenID Connect issuer, `jwksUri`, return URI origins, provisioning assertion endpoint (Section 9.9), the registry's client identifier at the provider (Section 9.3), the provider roles that establish administrative status, and the provider's token endpoint authentication method (Section 9.3). It MAY contain contacts and a documentation URI. It MUST NOT contain private keys, client secrets or other confidential authentication material.

The registry assigns a persistent `providerId`, which is a URI. A registry SHOULD use `https://<domain>` when that value is not already registered. The registry answers the request with the `providerId`, the registration status and, while the status is `pending`, a domain challenge (Section 9.2). The JSON Schema for the response is defined in Section 14.11.6.

A provider MUST demonstrate control over the domain or namespace from which it derives provider-controlled Context Authority identifiers. Domain verification establishes control of the namespace root; it does not, by itself, authorize the provider to register every identifier under that root.

The registry MUST distinguish provider identity verification from verification of the authority claims made by individual Context Authorities.

### 9.2 Provider Domain Verification

A provider registration remains `pending` until the provider has met the registry's domain challenge. A registry MUST NOT accept provisioning transactions from a `pending` provider.

A registry MUST support the `dns-txt` verification method: the provider publishes a DNS TXT record at `_car-provider-challenge.<domain>` whose value is the registry-issued challenge value.

A registry MAY support the `https-well-known` verification method: the provider serves the challenge value at `https://<domain>/.well-known/car-provider-challenge`.

The challenge value MUST contain at least 128 bits of randomness and MUST be specific to the registry and the provider. A challenge MAY expire; an expired challenge MUST NOT be accepted.

A registry SHOULD re-verify the challenge periodically. While re-verification fails, the registry MUST NOT accept new provisioning transactions from the provider, and MAY suspend the provider according to its policy.

### 9.3 Provider Authentication

**Provider back end to registry.** A provider's back end authenticates to the registry using OAuth 2.0 client authentication, with the `providerId` as its client identifier.

- `private_key_jwt`, as defined in RFC 7523 and profiled in OpenID Connect Core section 9, is RECOMMENDED. The client assertion MUST be signed with a key from the provider's registered `jwksUri`, and its `aud` MUST be the registry's `tokenEndpoint`. A registry MUST support this method.
- `client_secret_basic` is permitted. The registry generates the secret, shows it to the provider once and stores only a value from which the secret cannot be recovered. A registry MAY support this method.

The method in use is recorded in the provider registration record as `tokenEndpointAuthMethod`.

**Registry to provider.** Before it registers with a registry, the provider MUST register that registry as an OpenID Connect client at its issuer, with the registry's `callbackUri` (Section 9.6) as the only redirect URI. The provider MAY use OpenID Connect Dynamic Client Registration for this. The resulting client identifier is submitted in the provider registration request as `registryClientId`.

The registry MUST use the OpenID Connect authorization code flow with PKCE (`S256`) and a `nonce` when it authenticates an administrator at the provider. How the registry authenticates as this client is agreed between the provider and the registry. Any secret involved MUST NOT appear in the provider registration record.

### 9.4 Provider Namespace Allocation

A registry MAY allocate a namespace or an explicit set of Context Authority identifiers to a provider for use on behalf of a particular organization or registry tenant.

A namespace allocation MUST be bound to all of the following:

- The registered CA Provider.
- The registry tenant or organization association.
- The namespace or explicit identifier set.
- The permitted registration operations.
- The allocation status and lifecycle.

A provider MUST NOT register, update or withdraw a Context Authority outside the identifiers allocated to it for the relevant tenant.

Namespace allocations MUST NOT overlap in a manner that permits one tenant's provider client to act on another tenant's identifiers.

A namespace allocation MAY be expressed as a namespace prefix or as an explicit set of identifiers. A prefix is an allocation rule and MUST NOT be treated as a Context Authority identifier.

Namespace prefixes are matched as follows:

- A `namespacePrefix` MUST end with `:`, `/` or `-`, so that a prefix cannot match part of a word.
- An identifier is within a prefix allocation when it begins with the prefix under exact, case-sensitive string comparison and is longer than the prefix.
- A registry MUST NOT normalize identifiers before comparing them.
- Two prefixes overlap when either begins with the other.
- A registry MUST refuse an allocation that overlaps another tenant's allocation, and MUST refuse an explicit identifier that lies within another tenant's prefix allocation.

The registry MUST validate each complete Context Authority identifier against the allocation before accepting a provider-originated registration operation. The registry MUST NOT rely solely on provider software to enforce allocation boundaries.

A provider MUST NOT use its verified domain to claim identifiers outside its allocated tenant-specific namespace. A tenant administrator MUST NOT be granted authority to publish or modify identifiers under a provider-controlled namespace unless the registry separately grants that authority.

### 9.5 Provider and Organization Relationship

A provider MAY host Context Authorities for multiple organizations. Each provider-to-organization relationship MUST be represented as a distinct registry authorization binding.

The registry MUST maintain an unambiguous association between:

- The provider identity.
- The provider's stable identifier for the organization.
- The registry tenant, where one exists.
- The namespace allocations or explicit authority identifiers granted for that organization.
- The permissions granted to the provider client.

A provider's organization identifier MUST be treated as an identifier within the provider's identity domain. It MUST NOT be assumed to be a globally unique organization identifier unless the registry has independently established that property.

The URI form of a provider's organization identifier is:

```text
urn:car:provider:<provider domain>:org:<organization_id>
```

The `<organization_id>` is percent-encoded where it contains characters outside the URN namespace-specific string grammar of RFC 8141. For example, organization `org-456` of the provider whose domain is `provider.example` is `urn:car:provider:provider.example:org:org-456`.

A provider-hosted CAD SHOULD use this form as `organization.organizationId`. A registry MUST check that a CAD submitted by a provider client either omits `organization` or identifies, in this form, the organization of the client's allocation.

Where a registry tenant already exists, linking a provider organization to that tenant MUST require authorization from an administrator of the existing tenant. Provider-side administrator status alone MUST NOT authorize the link.

### 9.6 Provider Provisioning Discovery Metadata

A registry supporting provider provisioning MUST publish a provisioning metadata document at:

`/.well-known/car-provisioning`

The document MUST identify the registry's provisioning endpoint and supported provisioning protocol version. It MUST indicate whether provider provisioning is enabled and MUST provide sufficient information for a provider to initiate the defined provisioning flow.

The document MUST include the registry's `registryId`: an HTTPS URI that identifies the registry, such as `https://registry.example`. The `registryId` is the audience of every provisioning assertion issued for the registry (Section 9.9).

When provider provisioning is enabled, the document MUST also include the registry's `callbackUri`, at which the registry receives the result of an administrator's sign-in at the provider, its `tokenEndpoint` for the code exchange (Section 9.10), and the verification methods and token endpoint authentication methods it supports. It MAY include a `providerRegistrationEndpoint` (Section 9.1).

The `version` property identifies the version of the provider provisioning protocol, which is the CAR working draft or release that defines it.

The document MAY identify accepted providers. A registry MAY restrict the visibility of its accepted-provider list according to its registration and security policies.

The metadata document MUST NOT contain provider credentials, signing private keys, client secrets or other confidential authentication material.

The normative JSON Schema for the provisioning metadata document is defined in Section 14.11.1.

### 9.7 Administrator-Authorized Provisioning Flow

Provider provisioning MUST be initiated by an administrator of the organization within the provider's product or service.

The provisioning flow MUST include the following logical steps:

1. The provider discovers the registry's provisioning metadata.
2. The provider initiates a provisioning transaction and directs the administrator's browser to the registry's provisioning endpoint (Section 9.8).
3. The registry authenticates the administrator using the registered provider's OpenID Connect issuer (Section 9.3).
4. The provider supplies a signed provisioning assertion identifying the provider, the administrator, the provider organization and the complete Context Authority identifiers proposed for allocation (Section 9.9).
5. The registry validates the assertion, including issuer, signature, audience, expiry, transaction binding and replay protection.
6. The registry establishes that the administrator has an appropriate administrative role in the provider's organization.
7. The registry creates a tenant or associates the provider organization with an existing tenant, subject to the existing-tenant authorization requirement in Section 9.5.
8. The administrator is presented with the provider identity, the organization association, the proposed authority identifiers and the permissions requested by the provider.
9. The administrator explicitly consents to the provider publishing and maintaining the identified registrations and reading their registration status.
10. The registry creates or authorizes a provider client with permissions limited to the approved tenant and authority identifiers.
11. The registry returns a one-time authorization code to the provider's registered return URI (Section 9.8).
12. The provider back end exchanges the code using its provider credentials and receives the scoped client credentials (Section 9.10).
13. The provider submits and maintains the relevant CADs through the ordinary registration and update interface.

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrator
    participant P as CA Provider
    participant R as Registry
    A->>P: Starts provisioning in the provider's product
    P-->>A: Redirect to R's provisioningEndpoint (provider_id, return_uri, state)
    A->>R: Start request
    R-->>A: Redirect to P's issuer (authorization code flow, PKCE, nonce)
    A->>P: Signs in
    P-->>A: Redirect to R's callbackUri
    A->>R: Callback with authorization code
    R->>P: Authorization code for ID token
    R->>P: Token exchange: ID token for provisioning assertion
    P-->>R: Provisioning assertion
    R-->>A: Consent page
    A->>R: Consents
    R-->>A: Redirect to return_uri with one-time code and state
    A->>P: Return
    P->>R: Code exchange at tokenEndpoint
    R-->>P: Tenant, allocation and provider client
    P->>R: Registers CADs through the ordinary registration interface
```

The registry MUST validate the return URI against the registered provider configuration. It MUST NOT redirect authorization codes to unregistered or unvalidated return URI origins.

The authorization code MUST be short-lived, single-use and bound to the provider client and provisioning transaction. The provider back end MUST authenticate when exchanging the code.

The registry MUST retain an auditable record of the administrator consent, the permissions granted, the tenant association and the namespace allocation.

### 9.8 Provisioning Start Request and Result

The provider starts a provisioning transaction by redirecting the administrator's browser to the registry's `provisioningEndpoint` with the following query parameters:

| Parameter | Requirement |
| --- | --- |
| `provider_id` | REQUIRED. The provider's `providerId`. |
| `return_uri` | REQUIRED. An HTTPS URI with no fragment, whose origin is one of the provider's registered return URI origins. |
| `state` | REQUIRED. An opaque value of at most 512 characters, returned to the provider unchanged. |

The registry MUST validate `provider_id` and `return_uri` before it redirects anywhere. If either is invalid, the registry MUST show the error on its own page and MUST NOT redirect to `return_uri`.

The registry SHOULD bind the transaction to the browser that started it, for example with a cookie, so that a later step of the transaction cannot be completed from another browser.

The transaction ends with a redirect to `return_uri`, carrying `state` and either:

- `code`: the one-time authorization code (Section 9.10); or
- `error` and `error_description`, where `error` is one of:

| `error` | Meaning |
| --- | --- |
| `access_denied` | The administrator declined, or the administrator's role is not accepted. |
| `invalid_request` | The provisioning assertion or its identifiers were refused. |
| `unauthorized_client` | The provider is not active at the registry. |
| `server_error` | The registry could not complete the transaction. |

### 9.9 Provisioning Assertion

The provider MUST issue a signed provisioning assertion for the provisioning transaction. The assertion MUST be cryptographically validated using signing keys associated with the provider's registered issuer.

The assertion MUST contain, at minimum, the following claims:

| Claim | Requirement |
| --- | --- |
| `iss` | Registered provider issuer. |
| `aud` | The registry's `registryId`, as a single string. |
| `sub` | Stable identifier of the person initiating provisioning within the provider identity domain. |
| `iat` | Assertion issuance time. |
| `exp` | Assertion expiry time, at most 300 seconds after `iat`. |
| `jti` | Unique assertion identifier used for replay prevention. |
| `nonce` | Value bound to the provisioning transaction: the `nonce` of the administrator's sign-in. |
| `organization_id` | Provider's stable identifier for the organization. |
| `organization_name` | Human-readable organization name. |
| `role` | Provider-side role establishing the person's administrative status, as a single string. |
| `authority_ids` | Array of complete Context Authority identifier URIs proposed for allocation to the organization. |

The `authority_ids` claim MUST be an array of complete identifiers. It MUST NOT contain wildcard patterns or namespace expressions. Namespace allocation is established by the registry as a separate authorization record.

The registry MUST verify that every identifier in `authority_ids` is within a namespace controlled by the provider and is eligible for allocation to the identified organization. The registry MUST reject duplicate identifiers and identifiers already allocated to another tenant.

The assertion MUST be audience-bound to the intended registry and MUST have a short validity period. The registry MUST enforce single-use semantics using `jti` or an equivalent replay-prevention mechanism. The `nonce` MUST be bound to the provisioning transaction and MUST be validated before the assertion is accepted.

The registry MUST NOT treat a provider-supplied role claim as sufficient without validating the assertion's issuer and signature and confirming that the registered provider is authorized to make that assertion. The registry MAY require additional evidence or independent administrator authentication according to its security policy.

**Obtaining the assertion.** After the administrator's sign-in (Section 9.3), the registry holds the provider's ID token, bound to the transaction by its `nonce`. The registry obtains the provisioning assertion from the provider using OAuth 2.0 Token Exchange (RFC 8693), at the provider's registered provisioning assertion endpoint:

```http
POST /car/provisioning-assertion HTTP/1.1
Host: login.provider.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<the ID token>
&subject_token_type=urn:ietf:params:oauth:token-type:id_token
&requested_token_type=urn:car:params:oauth:token-type:provisioning-assertion
&audience=https://registry.example
```

The registry authenticates as its OpenID Connect client at the provider (`registryClientId`). The provider MUST verify that the subject token is an ID token it issued to that client, and MUST refuse the request otherwise. The provider decides, from its own records, whether the person administers the organization and which complete identifiers it proposes. A successful answer is:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "<the provisioning assertion>",
  "issued_token_type": "urn:car:params:oauth:token-type:provisioning-assertion",
  "token_type": "N_A",
  "expires_in": 300
}
```

Errors follow RFC 8693, section 2.2.2.

**Form of the assertion.** The provisioning assertion is a JWS-signed JWT:

- Its header `typ` MUST be `car-provisioning+jwt`, so that it cannot be mistaken for an ID token or an access token (RFC 8725, section 3.11).
- It MUST be signed with an asymmetric algorithm, using a key in the provider's registered `jwksUri`. Registries MUST support `ES256` and `RS256`, and MUST reject `none` and symmetric algorithms.
- Its `iss`, `sub` and `nonce` MUST equal those of the ID token it was exchanged for, and its `aud` MUST be the registry's `registryId`.

The registry MUST check, in addition to the requirements above:

1. `typ` is `car-provisioning+jwt`, and the signature verifies with a key from the registered `jwksUri`.
2. `iss` equals the registered issuer and the ID token's `iss`.
3. `sub` equals the ID token's `sub`.
4. `aud` is a single string equal to its own `registryId`.
5. `nonce` equals the nonce of this transaction.
6. `iat` is not in the future, allowing at most 60 seconds of clock difference, and `exp` has not passed.
7. `jti` has not been seen before. The registry MUST remember each `jti` until its assertion expires.
8. `role` is one of the provider's registered administrator roles.

The normative JSON Schema for the assertion's claims is defined in Section 14.11.4.

### 9.10 Code Exchange

The provider's back end exchanges the one-time authorization code at the registry's `tokenEndpoint`, authenticated as in Section 9.3:

```http
POST /provision/token HTTP/1.1
Host: registry.example
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=<the one-time code>
&redirect_uri=<the return_uri of the start request>
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<the provider's client assertion>
```

- The code MUST expire within 5 minutes and MUST be redeemable once, by the provider it was issued to, with the same `redirect_uri` as the start request.
- If a code is presented a second time, the registry MUST refuse it and SHOULD revoke the provider client issued for it, because the code may have been intercepted.
- Errors follow RFC 6749 section 5.2. An unknown, used or expired code is `invalid_grant`.

A successful response identifies the tenant, the provider's organization identifier in URI form (Section 9.5), the namespace allocation record, the provider client and the registry endpoints the provider uses. When the provider client uses `private_key_jwt`, the response contains no secret. When it uses `client_secret_basic`, the response contains the client secret, once. The normative JSON Schema for the response is defined in Section 14.11.7.

The transport binding of the registration endpoint named in the response remains registry-defined until the binding of the logical registry operations is standardized (Section 21).

### 9.11 Provider Client Authorization

A provider client created through provisioning MUST be scoped to the approved tenant and the authority identifiers or namespace allocation consented to by the administrator.

At minimum, the provider client MAY be granted permissions to:

- Submit registrations for allocated authority identifiers.
- Update registrations for allocated authority identifiers.
- Read registration and operational status for those identifiers.
- Withdraw registrations that the provider maintains, subject to the registry's withdrawal policy.

The provider client MUST NOT receive unrestricted tenant-administrator permissions by virtue of provider provisioning.

The provider client MUST NOT be able to modify tenant membership, tenant-wide visibility settings, tenant review policies or registrations outside its allocation unless those permissions are separately granted through an independent authorization process.

A registry MUST enforce provider-client scope on every operation, including reads that expose non-public registration information.

### 9.12 Publication and Tenant Governance

Provider-created registrations MUST remain subject to the registry tenant's visibility, review and publication policies.

Unless the tenant administrator explicitly chooses otherwise, provider registrations MUST remain private to the tenant until approved for public publication.

The tenant administrator MUST retain the ability to review provider registrations and control their visibility according to registry policy.

A provider MUST NOT be able to override tenant-level publication or review settings through its provider client.

### 9.13 Provider Disconnection and Revocation

A registry MUST provide a means to revoke a provider's authorization for a tenant without deleting the tenant.

Upon disconnection or revocation, the registry MUST invalidate or revoke the provider client credentials and MUST reject subsequent operations using those credentials.

Registrations maintained by the provider MUST be withdrawn, suspended or otherwise made inactive according to the tenant's selected disconnection policy. The registry MUST preserve sufficient records for audit and identifier integrity.

Provider disconnection MUST NOT delete the registry tenant or automatically withdraw registrations independently maintained by the tenant or another authorized publisher.

A registry MUST support suspension of a provider registration and revocation of provider credentials where provider compromise or other security concerns require it.

### 9.14 Ordinary Registration Remains Available

The provider provisioning model does not replace ordinary publisher registration.

An organization that controls a namespace MAY continue to register Context Authorities directly or authorize a product to publish registrations under that organization's namespace using the registry's ordinary authentication and authorization mechanisms.

Provider provisioning is not required where the organization can directly establish publisher authorization for the identifiers being registered.

## 10. Authority Scope and Information Resource Declaration

A Context Authority MUST explicitly declare the Information Domains within which it exercises control and MUST describe the boundaries of that control.

The declaration MUST be sufficiently specific to distinguish the information within its authority from other information that may exist within the same broader domain.

The declaration of an Information Domain alone MUST NOT imply authority over every Information Resource within that domain.

### 10.1 Resource-Centric Scope

Authority scope MUST be understood in relation to the Information Resources over which the Context Authority exercises control.

A Context Authority MUST make its supported Resource Type definitions discoverable through CRP. It MUST identify the Resource Types it controls in the scope of its CAD. Where appropriate, it MAY additionally identify specific Information Resources, collections, namespaces, classifications or other scope-defining references in its CAD.

A Context Authority MUST NOT claim authority over Information Resources that it cannot control.

### 10.2 Authority Over External Information Resources

A Context Authority MAY exercise control over Information Resources residing in systems operated by other entities.

The physical location or storage ownership of an Information Resource does not, by itself, determine its Context Authority.

However, the Context Authority MUST retain the necessary means and authority to control the underlying Information Resource. An intermediary system, integration or proxy MAY be used to exercise that control.

A system that merely provides access to information without the ability and authority to control the underlying Information Resource MUST NOT claim Context Authority over that information.

### 10.3 Scope Boundaries

A Context Authority SHOULD declare material limitations and exclusions within its scope.

Where its authority is restricted to particular organizations, business units, environments, jurisdictions or other boundaries, those limitations SHOULD be explicitly represented.

### 10.4 Scope Declaration and Verification

CAR records the declared scope of a Context Authority. Registration alone does not independently establish the truth of an authority claim.

A registry MAY offer verification services, but MUST distinguish verified claims from publisher-declared claims. Responsibility for exercising actual control remains with the Context Authority.

## 11. Semantic Model Discovery and Definition Lifecycle

A Context Authority's semantic model is part of the contextual information it governs and exposes. It is not merely a static vocabulary attached to its registry entry.

A Context Authority MUST expose its semantic model through CRP over MCP. A consumer MUST be able to discover the definitions required to interpret the Context Resources and contextual capabilities offered by that authority.

CAR does not define the internal structure of the semantic model or duplicate its definitions. This section establishes the registration and interoperability requirements that follow from the CA's obligation to expose them.

### 11.1 Definition Categories

The semantic model MUST support discovery of, at minimum, the following categories where they are applicable to the Context Authority:

1. **Resource Type definitions** — define classes of Context Resources and their semantics.
2. **Relationship Type definitions** — define semantic relationships and the types of entities or resources that may participate in them.
3. **Capability definitions** — define contextual operations or functions supported by the Context Authority.

A Context Authority MAY expose additional categories of semantic definitions.

### 11.2 Resource Type Definitions

A Resource Type definition MUST be discoverable as a machine-interpretable definition, not merely as a string label.

A definition SHOULD be capable of expressing, as applicable:

- Persistent type identity.
- Name and human-readable description.
- Semantic meaning and intended use.
- Definition version.
- Lifecycle status.
- Representation type, including applicable media type or representation format.
- A type-specific schema, or a resolvable reference to that schema.
- Defined properties and their semantics.
- Structural and semantic constraints.
- Supported or applicable Relationship Types.
- Semantic relationships to other Resource Type definitions.
- Provenance and the authority responsible for the definition.
- Validity or temporal applicability.

A Resource Type definition MAY itself be related to other definitions using the semantic relationship model defined by CRP. Such relationships may express refinement, derivation, supersession, governance or other declared semantics.

The definition MUST identify the schema language or format when a schema is provided or referenced. A schema reference MUST be resolvable under the applicable access and security requirements.

### 11.3 Relationship Type Definitions

A Relationship Type definition MUST be discoverable as a machine-interpretable definition.

A definition SHOULD be capable of expressing, as applicable:

- Persistent relationship-type identity.
- Name and human-readable description.
- Semantic meaning.
- Definition version and lifecycle status.
- Directionality and inverse semantics.
- Whether the relationship is symmetric or directional.
- The Resource Types or semantic definition types that may participate.
- Properties carried by relationship instances.
- Structural and semantic constraints.
- Provenance and the authority responsible for the definition.
- Validity or temporal applicability.
- Semantic relationships to other Relationship Type definitions.

Relationship Type definitions MUST use the CRP semantic relationship model when expressing relationships between semantic definitions. CAR MUST NOT introduce a competing relationship vocabulary or representation.

### 11.4 Capability Definitions

A Capability definition MUST be discoverable as a machine-interpretable definition.

A definition SHOULD be capable of expressing, as applicable:

- Persistent capability identity.
- Name and human-readable description.
- Purpose and semantic meaning.
- Definition version and lifecycle status.
- Inputs and their schemas.
- Outputs and their schemas.
- Preconditions and applicable constraints.
- Resource Types, Relationship Types or contextual situations to which the capability applies.
- Dependencies on other capabilities.
- Semantic relationships to other capability and resource definitions.
- The protocol binding through which the capability is exposed or invoked.
- Provenance and the authority responsible for the definition.

A capability definition describes the meaning and contract of a capability. It is distinct from the MCP operation that exposes or invokes it.

Where a capability is exposed as an MCP tool, its definition SHOULD identify the corresponding MCP tool binding and the applicable input and output schemas. The MCP tool schema remains the executable interface contract; the CRP-discoverable capability definition supplies the contextual and semantic meaning needed to interpret it.

### 11.5 Semantic Relationships Between Definitions

Resource Type, Relationship Type and Capability definitions MAY refer to one another through semantic relationships.

Those relationships MUST use the CRP relationship model and its applicable semantics. They MUST NOT be reduced to untyped string references where a semantic relationship is intended.

The relationship model can express, where defined by the authority, relationships such as refinement, derivation, governance, implementation, supersession, conflict or association. The precise relationship types and their meanings are defined by the relevant Context Authority and exposed through CRP.

A consumer MUST be able to discover the definition of a relationship type before relying on its semantics, unless that definition is already available from a previously established and compatible semantic model.

### 11.6 Definition Identity and Versioning

Each semantic definition MUST have a stable identity distinct from its version.

A definition version MUST identify a particular revision of the definition. A change to a definition MUST NOT silently alter the meaning of an already published version.

A Context Authority MUST make the applicable definition version discoverable.

A Context Authority SHOULD preserve access to prior definition versions for as long as required to interpret resources or interactions that reference them, subject to its retention and access policies.

A Resource Type definition version MUST NOT be confused with the version of an individual Context Resource instance. Likewise, a capability definition version MUST NOT be confused with the version of an MCP protocol or tool implementation.

### 11.7 Definition Lifecycle

Semantic definitions MUST expose lifecycle information sufficient for a consumer to distinguish definitions that are being introduced, are current, have been deprecated or are no longer applicable.

The lifecycle vocabulary and transition rules are defined by the Context Authority's semantic model, subject to CRP interoperability requirements.

A lifecycle status MUST NOT be confused with operational availability. For example, a capability definition may remain current while the corresponding operation is temporarily unavailable.

A Context Authority MUST communicate material lifecycle transitions and MUST NOT silently present a deprecated or retired definition as current.

Where a definition is superseded, the Context Authority SHOULD expose the semantic relationship to the successor definition.

### 11.8 Representation and Schema

A Resource Type definition MUST identify how instances of that type are represented, including the applicable representation format or media type.

Where a Resource Type has a specific schema, the definition MUST expose the schema or a resolvable reference to it.

A schema reference MUST identify the schema version or other mechanism required to resolve the intended schema unambiguously.

Capability definitions MUST similarly expose or reference their input and output schemas where applicable.

CAR does not mandate a particular schema language, serialization format or representation technology. These are declared by the Context Authority and discovered through CRP.

### 11.9 Authority of Definitions

The Context Authority is responsible for the semantic definitions it publishes within its declared scope.

A registry MAY index selected definition metadata to improve discovery, but the Context Authority remains the authoritative source for those definitions.

A registry MUST preserve the originating Context Authority and definition identity when it caches, indexes or redistributes definition metadata.

A registry MUST NOT independently rewrite semantic definitions or imply that it has authority to define their meaning.

## 12. CRP Interface of a Context Authority

A registered Context Authority MUST expose its contextual interaction interface through CRP over MCP.

The CRP interface is the mechanism through which an agent discovers and interprets the authority's semantic model and interacts with its contextual information.

### 12.1 Semantic Model Discovery

The CRP interface MUST provide a mechanism to discover the semantic definitions supported by the Context Authority.

At a minimum, consumers MUST be able to discover:

- Resource Type definitions.
- Relationship Type definitions.
- Capability definitions.
- Definition identities and versions.
- Definition lifecycle states.
- Representation types and schema references, where applicable.
- Semantic relationships between definitions.

The discovery mechanism MUST support progressive retrieval so that a consumer is not required to retrieve the entire semantic model in a single response.

### 12.2 Contextual Information Discovery

The CRP interface MUST provide the applicable CRP mechanisms for discovering and resolving Context Resources and Context Relationships within the Context Authority's declared scope.

The semantic definitions discovered under Section 11 MUST be usable to interpret the resources, relationships and contextual operations exposed by the authority.

### 12.3 Capability Discovery and Invocation

A consumer MUST be able to discover the meaning and contract of a capability through CRP.

Where the capability is exposed as an MCP operation, the consumer uses the applicable MCP mechanism to invoke it. Discovery of a capability definition does not itself invoke the capability or grant authorization to do so.

The Context Authority MUST ensure that the capability definition and its exposed MCP operation binding are consistent.

### 12.4 No Separate Semantic Catalogue Protocol

A Context Authority MUST NOT require a consumer to use a vendor-specific semantic catalogue protocol as the only means of understanding the Resource Types, Relationship Types or capabilities needed for CRP interoperability.

A Context Authority MAY provide supplementary documentation, APIs or catalogues. These do not replace the required CRP-based discovery mechanism.

## 13. MCP Endpoint Registration

A Context Authority registration MUST provide sufficient endpoint information for an authorized agent or host to establish communication with the authority.

### 13.1 Endpoint Description

An endpoint description MUST identify the connection URI.

It SHOULD include:

- Endpoint URI.
- Transport mechanism.
- Supported MCP protocol versions.
- Supported CRP versions.
- Endpoint-specific contextual capabilities.
- Authentication requirements.
- Applicable connection or configuration requirements.

Endpoint-specific capabilities, protocol versions and authentication requirements SHOULD be identified where they differ from the general Context Authority description.

### 13.2 Multiple Endpoints

A Context Authority MAY expose multiple MCP endpoints. Different endpoints MAY support different transport mechanisms, protocol versions, capabilities or authentication requirements.

The CAD MUST preserve the association between each endpoint and the Context Authority it exposes.

### 13.3 Shared Endpoints

Multiple Context Authorities MAY be accessible through the same MCP server or endpoint.

In such cases, the endpoint description MUST provide sufficient information to identify the intended Context Authority when establishing or using the connection.

A shared endpoint MUST NOT cause the logical identities of the participating Context Authorities to become ambiguous.

The mechanism by which a shared endpoint identifies or routes requests to a particular Context Authority MUST be discoverable by the consuming client. The exact routing representation remains subject to the formal endpoint schema.

### 13.4 Endpoint Identity

The Context Authority identifier MUST remain distinct from MCP server identity, MCP endpoint URI, vendor or product identity, and publisher identity.

An endpoint URI MUST NOT be used as the sole identity of a Context Authority.

### 13.5 Endpoint Lifecycle

Endpoint information MUST be maintained as part of the Context Authority registration. Changes to endpoint arrangements MUST be reflected in the registration record.

A registry SHOULD preserve sufficient version history to allow consumers to identify endpoint changes.

### 13.6 Runtime Interaction

The registry does not proxy or mediate runtime contextual interactions between agents and Context Authorities.

Following discovery, an agent or host establishes a separate MCP connection to the selected Context Authority endpoint.

Authentication and authorization are performed according to the requirements of that Context Authority and its supporting security infrastructure.

## 14. Registry Interface

A CAR-compatible registry MUST expose a machine-accessible discovery interface through MCP.

The interface MUST allow agents and other authorized participants to discover Context Authorities, retrieve their descriptions and obtain endpoint information.

MCP provides the communication and invocation mechanism. CAR defines the registry-specific discovery semantics and information model.

### 14.1 Required Logical Capabilities

A CAR-compatible registry MUST support:

| Capability | Purpose |
| --- | --- |
| Authority discovery | Discover Context Authorities matching specified criteria. |
| Authority description retrieval | Retrieve a Context Authority Description using its identifier. |
| Endpoint discovery | Retrieve endpoint information associated with a Context Authority. |
| Domain discovery | Discover registered Information Domains. |
| Semantic-model discovery metadata | Discover whether and how a CA exposes its semantic model through CRP. |

Resource Type, Relationship Type and capability definitions themselves are discovered from the Context Authority through CRP. A registry MAY index selected definition metadata, but it is not required to host the complete semantic model.

### 14.2 Proposed Logical Operations

The following operation names are proposed logical identifiers, not finalized MCP tool names:

| Operation | Purpose |
| --- | --- |
| `ca.discover` | Discover Context Authorities matching specified criteria. |
| `ca.describe` | Retrieve a Context Authority Description. |
| `ca.endpoints` | Retrieve connection information for a Context Authority. |
| `ca.list_domains` | Discover registered Information Domains. |

The exact MCP tool names, input schemas and output schemas MUST be defined by the formal CAR interface specification.

A registry MAY expose additional capabilities for registration management, verification and administration. Registration management operations MAY be restricted to authorized publishers and registry administrators.

### 14.3 Authority Discovery

An agent MUST be able to discover Context Authorities using structured discovery criteria.

Discovery criteria SHOULD support:

- Information Domain.
- Declared authority scope.
- Context Authority identifier.
- Supported MCP and CRP versions.
- Availability and registration status.
- Semantic-model discovery availability.

A registry MAY support additional discovery criteria.

Where a registry indexes Resource Type, Relationship Type or capability metadata, it MUST identify the originating Context Authority and the version or provenance of the indexed definition. Such indexing MUST NOT be treated as a substitute for obtaining the definition from the Context Authority.

### 14.4 Discovery Results

Discovery results MUST identify matching Context Authorities.

Each result MUST provide sufficient information to identify the authority and retrieve its complete CAD.

A discovery response SHOULD include:

- Context Authority identifier.
- Name and description.
- Relevant matching scope information.
- Registration status.
- Semantic-model discovery reference.
- Reference to the complete CAD.

A discovery response MAY include endpoint information directly where this improves discovery efficiency.

### 14.5 Neutrality of Discovery

A registry MUST return matching Context Authorities according to the supplied discovery criteria and its declared discovery semantics.

The core CAR specification MUST NOT require a registry to rank Context Authorities according to perceived quality, authority, reliability, relevance or preference.

A registry MAY support optional sorting or filtering mechanisms, provided these are explicitly identified and do not alter the meaning of the underlying discovery criteria.

A registry MUST NOT imply that the first result is inherently more authoritative or preferable than subsequent results.

The selection of an appropriate Context Authority remains the responsibility of the consuming agent, host or application, subject to applicable organizational policies.

### 14.6 Description Retrieval

An agent MUST be able to retrieve a complete CAD using its unique identifier.

The returned description MUST identify its version and registration status.

The registry MUST NOT silently substitute a different Context Authority description for the requested identifier.

### 14.7 Endpoint Retrieval

An agent MUST be able to retrieve the MCP connection details associated with a Context Authority.

The endpoint response MUST distinguish between available endpoints and applicable authentication or access requirements.

Endpoint retrieval MUST NOT be interpreted as authorization to access the endpoint.

### 14.8 Pagination and Completeness

A registry SHOULD support pagination for discovery operations that may return a large number of matching Context Authorities.

Paginated responses MUST provide sufficient information for clients to retrieve subsequent result pages.

A registry MUST distinguish between a complete result set, a partial result set requiring further pagination, and a failed or incomplete discovery operation.

A client MUST NOT interpret an incomplete result set as proof that no additional matching Context Authorities exist.

### 14.9 Registry Interface Schemas

This section defines the logical request and response objects used by the CAR discovery interface. These objects are carried using MCP mechanisms. They do not define new transport messages or replace MCP's JSON-RPC envelope.

The logical operation identifiers below are stable CAR operation identifiers. The exact MCP Tool names and capability advertisement binding MUST be declared by a CAR implementation and MUST be discoverable through its MCP interface. A client MUST NOT infer support from a tool name alone.

#### 14.9.1 Authority Discovery Request

A discovery request identifies criteria for finding Context Authorities. All criteria are optional, but at least one criterion MUST be supplied. A registry MUST return all matching records within the requested result window and MUST NOT silently rank or suppress matches based on an undisclosed preference model.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/authority-discovery-request.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/authority-discovery-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/authority-discovery-request.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/authority-discovery-request.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/authority-discovery-request.schema.json",
  "title": "CAR Authority Discovery Request",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "authorityIds": {
      "type": "array",
      "items": {"type": "string", "format": "uri"},
      "uniqueItems": true
    },
    "domains": {
      "type": "array",
      "items": {"type": "string", "format": "uri"},
      "uniqueItems": true
    },
    "resourceTypeIds": {
      "type": "array",
      "items": {"type": "string", "format": "uri"},
      "uniqueItems": true,
      "description": "Identifiers used as discovery criteria. Definitions remain hosted by the relevant Context Authorities."
    },
    "relationshipTypeIds": {
      "type": "array",
      "items": {"type": "string", "format": "uri"},
      "uniqueItems": true
    },
    "capabilityIds": {
      "type": "array",
      "items": {"type": "string", "format": "uri"},
      "uniqueItems": true
    },
    "textQuery": {
      "type": "string",
      "minLength": 1,
      "maxLength": 4096
    },
    "protocolRequirements": {
      "$ref": "#/$defs/protocolRequirements"
    },
    "registrationStatuses": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["pending", "active", "suspended", "deprecated", "withdrawn"]
      },
      "uniqueItems": true
    },
    "verificationStates": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["not-verified", "pending", "verified", "rejected", "expired"]
      },
      "uniqueItems": true
    },
    "page": {
      "$ref": "#/$defs/pageRequest"
    }
  },
  "anyOf": [
    {"required": ["authorityIds"]},
    {"required": ["domains"]},
    {"required": ["resourceTypeIds"]},
    {"required": ["relationshipTypeIds"]},
    {"required": ["capabilityIds"]},
    {"required": ["textQuery"]}
  ],
  "$defs": {
    "protocolRequirements": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "mcp": {"type": "array", "items": {"type": "string"}, "uniqueItems": true},
        "crp": {"type": "array", "items": {"type": "string"}, "uniqueItems": true}
      }
    },
    "pageRequest": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "pageSize": {"type": "integer", "minimum": 1, "maximum": 200},
        "cursor": {"type": "string", "minLength": 1, "maxLength": 4096}
      }
    }
  }
}
```

#### 14.9.2 Authority Discovery Response

A discovery response returns CAD records or compact CAD summaries. A consumer that requires the complete authoritative description MUST use the description retrieval operation. A registry MUST identify whether each returned item is complete or a summary.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/authority-discovery-response.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/authority-discovery-response.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/authority-discovery-response.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/authority-discovery-response.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/authority-discovery-response.schema.json",
  "title": "CAR Authority Discovery Response",
  "type": "object",
  "additionalProperties": false,
  "required": ["results", "page"],
  "properties": {
    "results": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["authorityId", "representation", "cad"],
        "properties": {
          "authorityId": {"type": "string", "format": "uri"},
          "representation": {"type": "string", "enum": ["complete", "summary"]},
          "cad": {"$ref": "https://contextauthorityregistry.org/schemas/cad/0.12/cad.schema.json"},
          "summary": {
            "type": "object",
            "additionalProperties": true,
            "description": "Registry-provided summary. It is not authoritative and MUST identify the source CAD version when used."
          },
          "sourceRegistry": {"type": "string", "format": "uri"},
          "retrievedAt": {"type": "string", "format": "date-time"}
        },
        "oneOf": [
          {"properties": {"representation": {"const": "complete"}}, "required": ["cad"]},
          {"properties": {"representation": {"const": "summary"}}, "required": ["summary"]}
        ]
      }
    },
    "page": {"$ref": "#/$defs/pageResponse"},
    "warnings": {
      "type": "array",
      "items": {"type": "string", "minLength": 1}
    }
  },
  "$defs": {
    "pageResponse": {
      "type": "object",
      "additionalProperties": false,
      "required": ["pageSize", "hasMore"],
      "properties": {
        "pageSize": {"type": "integer", "minimum": 1, "maximum": 200},
        "hasMore": {"type": "boolean"},
        "nextCursor": {"type": "string", "minLength": 1, "maxLength": 4096}
      },
      "allOf": [
        {
          "if": {"properties": {"hasMore": {"const": true}}, "required": ["hasMore"]},
          "then": {"required": ["nextCursor"]}
        }
      ]
    }
  }
}
```

#### 14.9.3 Description Retrieval Request and Response

The retrieval request identifies one persistent Context Authority identifier. The response returns the complete CAD and identifies the registry from which it was obtained.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/authority-description-request.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/authority-description-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/authority-description-request.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/authority-description-request.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/authority-description-request.schema.json",
  "title": "CAR Authority Description Request",
  "type": "object",
  "additionalProperties": false,
  "required": ["authorityId"],
  "properties": {
    "authorityId": {"type": "string", "format": "uri"},
    "version": {
      "type": "string",
      "minLength": 1,
      "description": "Optional exact CAD version. If omitted, the registry returns the current published version."
    }
  }
}
```

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/authority-description-response.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/authority-description-response.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/authority-description-response.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/authority-description-response.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/authority-description-response.schema.json",
  "title": "CAR Authority Description Response",
  "type": "object",
  "additionalProperties": false,
  "required": ["cad", "sourceRegistry", "retrievedAt"],
  "properties": {
    "cad": {"$ref": "https://contextauthorityregistry.org/schemas/cad/0.12/cad.schema.json"},
    "sourceRegistry": {"type": "string", "format": "uri"},
    "retrievedAt": {"type": "string", "format": "date-time"},
    "verification": {"$ref": "https://contextauthorityregistry.org/schemas/cad/0.12/cad.schema.json#/$defs/verification"}
  }
}
```

#### 14.9.4 Endpoint Retrieval Request and Response

Endpoint retrieval MAY be used when a discovery client needs endpoint information separately from the CAD. The response MUST preserve the association between the endpoint and its Context Authority.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/endpoint-retrieval-request.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/endpoint-retrieval-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/endpoint-retrieval-request.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/endpoint-retrieval-request.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/endpoint-retrieval-request.schema.json",
  "title": "CAR Endpoint Retrieval Request",
  "type": "object",
  "additionalProperties": false,
  "required": ["authorityId"],
  "properties": {
    "authorityId": {"type": "string", "format": "uri"},
    "endpointIds": {
      "type": "array",
      "items": {"type": "string", "minLength": 1},
      "uniqueItems": true
    }
  }
}
```

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/endpoint-retrieval-response.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/endpoint-retrieval-response.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/endpoint-retrieval-response.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/endpoint-retrieval-response.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/endpoint-retrieval-response.schema.json",
  "title": "CAR Endpoint Retrieval Response",
  "type": "object",
  "additionalProperties": false,
  "required": ["authorityId", "endpoints", "retrievedAt"],
  "properties": {
    "authorityId": {"type": "string", "format": "uri"},
    "endpoints": {
      "type": "array",
      "items": {"$ref": "https://contextauthorityregistry.org/schemas/cad/0.12/cad.schema.json#/$defs/mcpEndpoint"}
    },
    "retrievedAt": {"type": "string", "format": "date-time"}
  }
}
```

#### 14.9.5 Registration Submission and Update

Registration submission and update are registry-management operations. They are distinct from public or consumer discovery. A registry MUST authenticate and authorize the publisher before accepting these operations.

The submission and update request carries a complete CAD document. Updates replace the submitted CAD representation as a whole unless a registry explicitly advertises a separately defined patch capability. A registry MUST NOT silently merge conflicting fields.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/registration-request.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/registration-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/registration-request.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/registration-request.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/registration-request.schema.json",
  "title": "CAR Registration Request",
  "type": "object",
  "additionalProperties": false,
  "required": ["cad", "operation"],
  "properties": {
    "operation": {"type": "string", "enum": ["register", "update"]},
    "cad": {"$ref": "https://contextauthorityregistry.org/schemas/cad/0.12/cad.schema.json"},
    "expectedVersion": {
      "type": "string",
      "minLength": 1,
      "description": "Required for update to prevent lost updates."
    },
    "registrationEvidence": {
      "type": "array",
      "items": {"type": "string", "format": "uri"},
      "uniqueItems": true
    }
  },
  "allOf": [
    {
      "if": {"properties": {"operation": {"const": "update"}}, "required": ["operation"]},
      "then": {"required": ["expectedVersion"]}
    }
  ]
}
```

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/registration-response.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/registration-response.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/registration-response.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/registration-response.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/registration-response.schema.json",
  "title": "CAR Registration Response",
  "type": "object",
  "additionalProperties": false,
  "required": ["authorityId", "result", "cadVersion", "recordedAt"],
  "properties": {
    "authorityId": {"type": "string", "format": "uri"},
    "result": {"type": "string", "enum": ["accepted", "rejected", "pending-review"]},
    "cadVersion": {"type": "string", "minLength": 1},
    "recordedAt": {"type": "string", "format": "date-time"},
    "message": {"type": "string", "maxLength": 4096},
    "validationErrors": {
      "type": "array",
      "items": {"$ref": "#/$defs/validationError"}
    }
  },
  "$defs": {
    "validationError": {
      "type": "object",
      "additionalProperties": false,
      "required": ["path", "code", "message"],
      "properties": {
        "path": {"type": "string"},
        "code": {"type": "string"},
        "message": {"type": "string"}
      }
    }
  }
}
```

#### 14.9.6 Registry Error Object

Errors returned by CAR operations MUST distinguish invalid requests, authorization failures, unknown authorities, conflicts and temporary registry failures. The error object below is the CAR application-level error payload. MCP and JSON-RPC errors continue to follow their native protocol requirements.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/error.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/error.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/error.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/error.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/error.schema.json",
  "title": "CAR Error",
  "type": "object",
  "additionalProperties": false,
  "required": ["code", "message", "retryable"],
  "properties": {
    "code": {
      "type": "string",
      "enum": [
        "invalid-request",
        "invalid-cad",
        "authority-not-found",
        "registration-conflict",
        "version-conflict",
        "publisher-unauthorized",
        "operation-not-supported",
        "registry-unavailable",
        "internal-error"
      ]
    },
    "message": {"type": "string", "minLength": 1, "maxLength": 4096},
    "retryable": {"type": "boolean"},
    "details": {"type": "array", "items": {"type": "string"}},
    "correlationId": {"type": "string", "minLength": 1}
  }
}
```

#### 14.9.7 Pagination Semantics

A registry MUST provide stable cursor-based pagination for discovery results. A cursor MUST be opaque to the client and bound to the discovery criteria and registry state from which it was issued. A consumer MUST use the returned cursor without modifying it.

A registry MUST set `hasMore` to `true` when additional results are available and MUST provide `nextCursor` in that case. When no further results are available, it MUST set `hasMore` to `false` and omit `nextCursor`.

A registry SHOULD preserve a consistent result snapshot across pages. If snapshot consistency cannot be provided, the registry MUST document the behaviour and communicate when the result set may have changed between pages.

### 14.10 Registration Record and Lifecycle Schema

The CAD describes the Context Authority. The registry's registration record describes the registry's handling of that CAD. These are different objects. A registry MUST NOT insert registry verification claims into publisher-declared CAD fields without preserving their separate provenance.

The following schema defines a registry-side record envelope. It is not required to be published as part of the CAD.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/registration-record.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/car/0.12/registration-record.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/registration-record.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/car/0.12/registration-record.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/car/0.12/registration-record.schema.json",
  "title": "CAR Registration Record",
  "type": "object",
  "additionalProperties": false,
  "required": ["authorityId", "cad", "registration", "recordVersion", "createdAt", "updatedAt"],
  "properties": {
    "authorityId": {"type": "string", "format": "uri"},
    "cad": {"$ref": "https://contextauthorityregistry.org/schemas/cad/0.12/cad.schema.json"},
    "registration": {
      "type": "object",
      "additionalProperties": false,
      "required": ["state", "registeredAt"],
      "properties": {
        "state": {"type": "string", "enum": ["pending", "active", "suspended", "deprecated", "withdrawn"]},
        "registeredAt": {"type": "string", "format": "date-time"},
        "effectiveAt": {"type": "string", "format": "date-time"},
        "reason": {"type": "string", "maxLength": 4096},
        "publisherId": {"type": "string", "minLength": 1}
      }
    },
    "recordVersion": {"type": "string", "minLength": 1},
    "createdAt": {"type": "string", "format": "date-time"},
    "updatedAt": {"type": "string", "format": "date-time"},
    "registryId": {"type": "string", "format": "uri"},
    "verification": {"$ref": "https://contextauthorityregistry.org/schemas/cad/0.12/cad.schema.json#/$defs/verification"}
  }
}
```

### 14.11 Provider Provisioning Schemas

This section defines the normative machine-readable structures used by registries that implement the optional provider provisioning capability. A registry that does not support provider provisioning is not required to expose these operations or metadata documents.

#### 14.11.1 Provisioning Metadata JSON Schema

The registry MUST publish the provisioning metadata document at `/.well-known/car-provisioning` when provider provisioning is supported.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/metadata.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/metadata.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/metadata.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/metadata.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/metadata.schema.json",
  "title": "CAR Provider Provisioning Metadata",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "specification",
    "version",
    "supported",
    "registryId",
    "provisioningEndpoint",
    "supportedAuthorizationProtocols"
  ],
  "properties": {
    "specification": {
      "const": "CAR Provider Provisioning"
    },
    "version": {
      "type": "string",
      "minLength": 1,
      "maxLength": 128
    },
    "supported": {
      "type": "boolean"
    },
    "registryId": {
      "type": "string",
      "format": "uri",
      "pattern": "^https://"
    },
    "provisioningEndpoint": {
      "type": "string",
      "format": "uri"
    },
    "callbackUri": {
      "type": "string",
      "format": "uri"
    },
    "tokenEndpoint": {
      "type": "string",
      "format": "uri"
    },
    "providerRegistrationEndpoint": {
      "type": "string",
      "format": "uri"
    },
    "acceptedProviders": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      },
      "uniqueItems": true
    },
    "supportedAuthorizationProtocols": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string",
        "minLength": 1
      },
      "uniqueItems": true
    },
    "supportedVerificationMethods": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["dns-txt", "https-well-known"]
      },
      "contains": {"const": "dns-txt"},
      "uniqueItems": true
    },
    "supportedTokenEndpointAuthMethods": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["private_key_jwt", "client_secret_basic"]
      },
      "contains": {"const": "private_key_jwt"},
      "uniqueItems": true
    },
    "documentationUri": {
      "type": "string",
      "format": "uri"
    }
  },
  "if": {
    "properties": {"supported": {"const": true}}
  },
  "then": {
    "required": [
      "callbackUri",
      "tokenEndpoint",
      "supportedVerificationMethods",
      "supportedTokenEndpointAuthMethods"
    ]
  }
}
```

When `supported` is false, the registry MUST NOT advertise an active provisioning endpoint as available for new provisioning transactions. The `acceptedProviders` property MAY be omitted or access-controlled according to registry policy.

#### 14.11.2 Provider Registration Record JSON Schema

A registry supporting provider provisioning MUST maintain a provider registration record. The following schema defines the minimum interoperable record structure. Provider credentials and private signing keys MUST NOT be stored in or exposed through this record.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provider-record.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provider-record.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provider-record.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provider-record.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provider-record.schema.json",
  "title": "CAR Provider Registration Record",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "providerId",
    "name",
    "domain",
    "issuer",
    "jwksUri",
    "returnUriOrigins",
    "provisioningAssertionEndpoint",
    "registryClientId",
    "administratorRoles",
    "tokenEndpointAuthMethod",
    "status",
    "version"
  ],
  "properties": {
    "providerId": {
      "type": "string",
      "format": "uri"
    },
    "name": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "domain": {
      "type": "string",
      "minLength": 1,
      "maxLength": 253
    },
    "issuer": {
      "type": "string",
      "format": "uri"
    },
    "jwksUri": {
      "type": "string",
      "format": "uri"
    },
    "returnUriOrigins": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string",
        "format": "uri"
      },
      "uniqueItems": true
    },
    "provisioningAssertionEndpoint": {
      "type": "string",
      "format": "uri"
    },
    "registryClientId": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "administratorRoles": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string",
        "minLength": 1,
        "maxLength": 256
      },
      "uniqueItems": true
    },
    "tokenEndpointAuthMethod": {
      "type": "string",
      "enum": ["private_key_jwt", "client_secret_basic"]
    },
    "status": {
      "type": "string",
      "enum": ["pending", "active", "suspended", "revoked"]
    },
    "version": {
      "type": "string",
      "minLength": 1,
      "maxLength": 128
    },
    "verifiedAt": {
      "type": "string",
      "format": "date-time"
    },
    "verificationMethod": {
      "type": "string",
      "enum": ["dns-txt", "https-well-known"]
    },
    "contacts": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      },
      "uniqueItems": true
    },
    "documentationUri": {
      "type": "string",
      "format": "uri"
    }
  }
}
```

The `jwksUri` identifies the provider's public signing-key set. It MUST be associated with the registered issuer and validated under the applicable OpenID Connect and JWT security requirements. Private signing-key material MUST remain under the provider's control.

#### 14.11.3 Namespace Allocation Record JSON Schema

A registry MUST maintain a distinct namespace allocation record for each provider-to-tenant allocation. The record MUST identify the provider, tenant, allocation form, allocated identifiers or namespace prefix, permissions and lifecycle status.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/namespace-allocation.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/namespace-allocation.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/namespace-allocation.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/namespace-allocation.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/namespace-allocation.schema.json",
  "title": "CAR Provider Namespace Allocation",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "allocationId",
    "providerId",
    "tenantId",
    "organizationId",
    "allocationType",
    "permissions",
    "status",
    "createdAt"
  ],
  "properties": {
    "allocationId": {
      "type": "string",
      "format": "uri"
    },
    "providerId": {
      "type": "string",
      "format": "uri"
    },
    "tenantId": {
      "type": "string",
      "minLength": 1
    },
    "organizationId": {
      "type": "string",
      "minLength": 1
    },
    "allocationType": {
      "type": "string",
      "enum": ["namespace-prefix", "explicit-identifiers"]
    },
    "namespacePrefix": {
      "type": "string",
      "minLength": 1,
      "format": "uri",
      "pattern": "[:/-]$"
    },
    "authorityIds": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      },
      "uniqueItems": true
    },
    "permissions": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string",
        "enum": [
          "registration:create",
          "registration:update",
          "registration:read",
          "registration:withdraw"
        ]
      },
      "uniqueItems": true
    },
    "status": {
      "type": "string",
      "enum": ["pending", "active", "suspended", "revoked"]
    },
    "createdAt": {
      "type": "string",
      "format": "date-time"
    },
    "expiresAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "oneOf": [
    {
      "properties": {
        "allocationType": {"const": "namespace-prefix"}
      },
      "required": ["namespacePrefix"],
      "not": {"required": ["authorityIds"]}
    },
    {
      "properties": {
        "allocationType": {"const": "explicit-identifiers"}
      },
      "required": ["authorityIds"],
      "not": {"required": ["namespacePrefix"]}
    }
  ]
}
```

The `organizationId` is the provider's own identifier for the organization, as carried in the provisioning assertion's `organization_id` claim.

A registry MUST additionally enforce allocation non-overlap and tenant/provider binding rules (Section 9.4). Those constraints are semantic and authorization constraints and cannot be fully established by validating the individual JSON object in isolation.

#### 14.11.4 Provisioning Assertion Claims JSON Schema

A provisioning assertion MUST be a signed JWT whose header `typ` is `car-provisioning+jwt` (Section 9.9). The following schema defines its claims set: the decoded JWT payload. It does not replace validation of the signature, header and claim values described in Section 9.9. A claims set MAY contain other claims.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provisioning-assertion-claims.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provisioning-assertion-claims.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provisioning-assertion-claims.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provisioning-assertion-claims.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provisioning-assertion-claims.schema.json",
  "title": "CAR Provisioning Assertion Claims",
  "type": "object",
  "required": [
    "iss",
    "aud",
    "sub",
    "iat",
    "exp",
    "jti",
    "nonce",
    "organization_id",
    "organization_name",
    "role",
    "authority_ids"
  ],
  "properties": {
    "iss": {
      "type": "string",
      "format": "uri"
    },
    "aud": {
      "type": "string",
      "format": "uri"
    },
    "sub": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "iat": {
      "type": "integer",
      "minimum": 0
    },
    "exp": {
      "type": "integer",
      "minimum": 0
    },
    "jti": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "nonce": {
      "type": "string",
      "minLength": 1,
      "maxLength": 512
    },
    "organization_id": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "organization_name": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "role": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "authority_ids": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string",
        "format": "uri",
        "not": {"pattern": "[*?]"}
      },
      "uniqueItems": true
    }
  }
}
```

The `aud` claim is a single string; an array is not accepted. The schema cannot check that `exp` is at most 300 seconds after `iat`, or that the claims match the transaction and the ID token; the registry checks these as specified in Section 9.9.

Example claims set:

Example file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provisioning-assertion-claims.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provisioning-assertion-claims.example.json)

```json
{
  "iss": "https://login.provider.example",
  "aud": "https://registry.example",
  "sub": "provider-user-123",
  "iat": 1798390800,
  "exp": 1798391100,
  "jti": "5f1c2b7e-0d3a-4e58-9a61-2c8f4b7d9e10",
  "nonce": "Qm9vdHN0cmFwLW5vbmNlLTg0Mg",
  "organization_id": "org-456",
  "organization_name": "Acme",
  "role": "organization-administrator",
  "authority_ids": [
    "urn:car:provider.example:acme-steering",
    "urn:car:provider.example:acme-architecture"
  ]
}
```

#### 14.11.5 Provider Registration Request JSON Schema

A provider submits this request to apply for registration at a registry (Section 9.1). It MUST NOT contain private keys or client secrets.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provider-registration-request.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provider-registration-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provider-registration-request.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provider-registration-request.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provider-registration-request.schema.json",
  "title": "CAR Provider Registration Request",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "name",
    "domain",
    "issuer",
    "jwksUri",
    "returnUriOrigins",
    "provisioningAssertionEndpoint",
    "registryClientId",
    "administratorRoles",
    "tokenEndpointAuthMethod"
  ],
  "properties": {
    "name": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "domain": {
      "type": "string",
      "minLength": 1,
      "maxLength": 253
    },
    "issuer": {
      "type": "string",
      "format": "uri"
    },
    "jwksUri": {
      "type": "string",
      "format": "uri"
    },
    "returnUriOrigins": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string",
        "format": "uri"
      },
      "uniqueItems": true
    },
    "provisioningAssertionEndpoint": {
      "type": "string",
      "format": "uri"
    },
    "registryClientId": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "administratorRoles": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string",
        "minLength": 1,
        "maxLength": 256
      },
      "uniqueItems": true
    },
    "tokenEndpointAuthMethod": {
      "type": "string",
      "enum": ["private_key_jwt", "client_secret_basic"]
    },
    "contacts": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      },
      "uniqueItems": true
    },
    "documentationUri": {
      "type": "string",
      "format": "uri"
    }
  }
}
```

#### 14.11.6 Provider Registration Response JSON Schema

The registry answers a provider registration request with the assigned `providerId`, the registration status and, while the status is `pending`, a domain challenge (Section 9.2).

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provider-registration-response.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provider-registration-response.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provider-registration-response.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provider-registration-response.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provider-registration-response.schema.json",
  "title": "CAR Provider Registration Response",
  "type": "object",
  "additionalProperties": false,
  "required": ["providerId", "status"],
  "properties": {
    "providerId": {
      "type": "string",
      "format": "uri"
    },
    "status": {
      "type": "string",
      "enum": ["pending", "active", "suspended", "revoked"]
    },
    "challenge": {
      "type": "object",
      "additionalProperties": false,
      "required": ["method", "name", "value"],
      "properties": {
        "method": {
          "type": "string",
          "enum": ["dns-txt", "https-well-known"]
        },
        "name": {
          "type": "string",
          "minLength": 1,
          "maxLength": 2048
        },
        "value": {
          "type": "string",
          "minLength": 22,
          "maxLength": 512
        },
        "expiresAt": {
          "type": "string",
          "format": "date-time"
        }
      }
    },
    "clientSecret": {
      "type": "string",
      "minLength": 22,
      "maxLength": 512
    }
  },
  "if": {
    "properties": {"status": {"const": "pending"}}
  },
  "then": {
    "required": ["challenge"]
  }
}
```

For the `dns-txt` method, `name` is the DNS name of the TXT record. For the `https-well-known` method, it is the URL at which the value is served. The `clientSecret` is present only when the provider registered with `client_secret_basic` (Section 9.3), and only in the response that issues it.

#### 14.11.7 Provisioning Token Response JSON Schema

The registry answers a successful code exchange (Section 9.10) with the tenant, the provider's organization identifier in URI form (Section 9.5), the namespace allocation record (Section 14.11.3), the provider client and the registry endpoints the provider uses.

Schema file: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provisioning-token-response.schema.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/schemas/provider-provisioning/0.12/provisioning-token-response.schema.json) · Example: [`https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provisioning-token-response.example.json`](https://github.com/context-retrieval-protocol/car-specification/blob/main/examples/provider-provisioning/0.12/provisioning-token-response.example.json)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/provisioning-token-response.schema.json",
  "title": "CAR Provisioning Token Response",
  "type": "object",
  "additionalProperties": false,
  "required": ["tenantId", "organizationId", "allocation", "client", "endpoints"],
  "properties": {
    "tenantId": {
      "type": "string",
      "minLength": 1
    },
    "organizationId": {
      "type": "string",
      "format": "uri"
    },
    "allocation": {
      "$ref": "https://contextauthorityregistry.org/schemas/provider-provisioning/0.12/namespace-allocation.schema.json"
    },
    "client": {
      "type": "object",
      "additionalProperties": false,
      "required": ["clientId", "tokenEndpointAuthMethod", "tokenEndpoint"],
      "properties": {
        "clientId": {
          "type": "string",
          "minLength": 1,
          "maxLength": 256
        },
        "tokenEndpointAuthMethod": {
          "type": "string",
          "enum": ["private_key_jwt", "client_secret_basic"]
        },
        "tokenEndpoint": {
          "type": "string",
          "format": "uri"
        },
        "clientSecret": {
          "type": "string",
          "minLength": 22,
          "maxLength": 512
        }
      },
      "allOf": [
        {
          "if": {
            "properties": {"tokenEndpointAuthMethod": {"const": "client_secret_basic"}}
          },
          "then": {"required": ["clientSecret"]},
          "else": {"not": {"required": ["clientSecret"]}}
        }
      ]
    },
    "endpoints": {
      "type": "object",
      "additionalProperties": false,
      "required": ["registration"],
      "properties": {
        "registration": {
          "type": "string",
          "format": "uri"
        },
        "mcp": {
          "type": "string",
          "format": "uri"
        }
      }
    }
  }
}
```

The `client.tokenEndpoint` is where the provider client obtains the tokens it presents to the registration endpoint.

## 15. Registration and Lifecycle Management

The Context Authority operator is responsible for publishing and maintaining its registration information.

The registry is responsible for accepting, validating, maintaining and exposing published registration records according to its registration policies.

### 15.1 Registration Lifecycle

The registration lifecycle SHOULD support:

1. Registration submission.
2. Publisher authentication.
3. Identity and namespace validation.
4. CAD validation.
5. Publication.
6. Registration updates.
7. Version management.
8. Deprecation.
9. Withdrawal or removal.

### 15.2 Registration Ownership

A registry MAY require publisher authentication and verification of control over the namespace or identity used to register a Context Authority.

The registry SHOULD establish that the publisher is authorized to submit or maintain the registration.

Publisher authorization to maintain a registration MUST NOT be confused with proof that the Context Authority exercises the authority it declares.

### 15.3 Registration Updates

Material changes to the following MUST be reflected in the registration record:

- Declared authority scope.
- Supported Information Domains.
- Semantic-model discovery references.
- Supported protocol versions.
- Endpoint information.
- Registration and operational status.
- Publisher information where it affects registration responsibility.

A registration update MUST preserve the persistent identity of the Context Authority.

### 15.4 Version Management

A registry MUST maintain a version identifier for each published CAD.

The registry SHOULD retain sufficient version history to allow consumers to identify material changes to published descriptions.

The version of a CAD MUST NOT be confused with the version of a CRP definition, MCP protocol, capability definition or underlying Information Resource.

### 15.5 Deprecation and Withdrawal

A registry MUST provide a means to identify deprecated or withdrawn registrations.

A deprecated registration SHOULD remain discoverable for an appropriate transition period, with its status clearly identified.

A withdrawn registration MUST NOT be presented as an active Context Authority.

The registry MAY retain withdrawn registration records for historical reference, audit and identifier integrity.

### 15.6 Registration Integrity

The registry MUST protect registration records against unauthorized modification.

A registry SHOULD retain sufficient audit information to identify material changes to published records, including the publisher and the time of the change.

### 15.7 Provider Registration Lifecycle

Provider registration MUST support submission, identity and namespace verification, activation, update, suspension and revocation.

A registry MUST preserve provider identity across routine updates and key rotations. A change to the provider's issuer, domain or signing-key configuration MUST be authenticated and audited.

A suspended or revoked provider MUST NOT be permitted to create or modify Context Authority registrations. A registry MAY retain its provider record and associated allocation history for audit and identifier-integrity purposes.

### 15.8 Provider Authorization Lifecycle

Provider authorization MUST be managed separately for each provider-to-tenant relationship.

A registry MUST support creation, review, modification, suspension and revocation of namespace allocations and provider client permissions.

Changes to the organization association, namespace allocation or provider permissions MUST require appropriate registry authorization and MUST be recorded in the audit history.

A registry MUST ensure that revoking one provider-to-tenant relationship does not revoke unrelated provider relationships or tenant-owned registrations.

## 16. Trust, Identity and Verification

CAR distinguishes registration identity, publisher identity, authority claims and independent verification.

Registration establishes that a publisher has successfully submitted a CAD under the registry's registration requirements. It does not automatically establish that the Context Authority exercises the control it claims, that its Information Resources are correct or complete, that its contextual resolution results are reliable, or that its security practices meet a particular standard.

### 16.1 Declared Information

A registry MUST distinguish information declared by a publisher from information independently verified by the registry or another verification provider.

A registry MUST NOT present a publisher-declared authority claim as independently verified unless an applicable verification process has been completed.

### 16.2 Optional Verification

Registry implementations MAY provide additional verification and certification services.

Verification MAY address publisher identity, registration ownership, Context Authority identity, declared authority scope, endpoint ownership or control, or other explicitly defined criteria.

A verification service MUST identify the claims that were verified and the basis or framework used.

CAR does not require a universal verification framework.

### 16.3 Verification Independence

The registry's role in publishing a CAD MUST remain distinct from any optional verification service.

A registry MUST NOT imply that registration itself establishes the Context Authority's authority.

A verification result MUST NOT be interpreted as an unrestricted guarantee of the Context Authority's information quality, completeness or operational reliability.

### 16.4 Authentication and Authorization

Registration does not grant authorization to access a Context Authority.

Authentication and authorization for interactions with Context Authorities remain the responsibility of the relevant authority and its applicable security infrastructure.

A registry MAY restrict access to its own discovery interface, registration records or administrative operations.

## 17. Federation and Multiple Registries

CAR does not require a single global registry.

Independent organizations MAY operate their own CAR-compatible registries, including public registries, enterprise-private registries, industry-specific registries, vendor-operated registries and federated registry networks.

Registries SHOULD use interoperable CAD formats and discovery semantics.

### 17.1 Registry Aggregation

A registry MAY aggregate registrations from other registries.

Aggregation MUST preserve the original identity of each Context Authority.

An aggregating registry MUST preserve the provenance of registration information and MUST NOT silently represent an externally sourced registration as one it independently verified or originated.

Where verification information is provided, the originating verification provider and applicable verification status SHOULD be preserved.

### 17.2 Multiple Registrations

A Context Authority MAY be registered with multiple independent registries.

Its persistent `authorityId` MUST remain consistent across those registrations.

Duplicate registrations SHOULD be identifiable through the persistent authority identifier.

A registry MAY maintain additional local registration identifiers, but these MUST NOT replace the Context Authority's persistent identity.

### 17.3 Federation and Discovery

A registry MAY support federation with other registries to expand its discovery coverage.

Federated discovery MUST preserve the distinction between a registration directly maintained by a registry, a registration aggregated from another registry, a registration independently verified by the registry, and the original publisher responsible for the registration.

A registry MUST NOT imply that federation or aggregation establishes authority over the Context Authority being described.

### 17.4 Registry Independence

Federation MUST NOT require all participating registries to adopt a single operator, governance model or trust authority.

The registry operator remains responsible for its own registration and federation policies.

### 17.5 Registry Selection

CAR does not currently define a universal mechanism through which an agent discovers which registry or registries it should consult.

Registry selection MAY be determined by enterprise configuration, host or application configuration, organizational policy, public registry directories or federated registry discovery mechanisms.

A future CAR extension MAY define interoperable registry discovery and federation mechanisms.

## 18. Relationship with MCP and CRP

CAR, MCP and CRP address different responsibilities.

| Responsibility | Specification |
| --- | --- |
| Agent-to-server communication | MCP |
| Server capability discovery and invocation | MCP |
| Registry MCP interface | CAR |
| Context Authority identity and description | CAR |
| Context Authority registration and discovery | CAR |
| Authority scope declaration | CAR |
| MCP endpoint registration | CAR |
| Context Resource semantics | CRP |
| Resource Type and Relationship Type semantics | CRP, as defined and published by each CA |
| Semantic relationships and contextual weighting | CRP |
| Capability-definition discovery and contextual meaning | CRP, as defined and published by each CA |
| MCP operation binding and invocation | MCP, with the semantic contract described through CRP |
| Contextual query formulation | CRP |
| Contextual resolution and progressive exploration | CRP |
| Lens and Control representation | CRP |
| Contextual interaction with a Context Authority | CRP over MCP |

### 18.1 Relationship with MCP

CAR uses MCP as its agent-facing communication mechanism.

A CAR-compatible registry MUST expose its registry discovery capabilities through an MCP server interface.

CAR MUST NOT define a competing transport, session mechanism or replacement for MCP communication primitives.

The registry interface MUST use applicable MCP mechanisms for capability discovery and operation invocation.

Where MCP provides native fields or semantics sufficient for a CAR requirement, CAR SHOULD use those native mechanisms rather than redefine or duplicate them.

CAR-specific metadata and semantics MUST be represented through appropriate namespaced extension metadata where required by the applicable MCP schema.

### 18.2 Relationship with CRP

CAR enables agents to discover Context Authorities and obtain the information necessary to connect to them.

CRP governs contextual interaction with discovered Context Authorities, including discovery and interpretation of their semantic models.

A Context Authority MUST expose its semantic model through CRP over MCP. This requirement applies to Resource Type definitions, Relationship Type definitions and capability definitions supported by the authority.

CAR MUST NOT prescribe the internal structure of those definitions or require a registry to host them.

CRP MUST NOT require that every Context Authority be discovered through CAR. A Context Authority MAY be accessed directly when its identity, scope and endpoint information are already known to the consumer.

### 18.3 Independent Evolution

CAR, MCP and CRP define and version their own protocol contracts. An implementation MUST declare the versions it supports for each protocol where those versions are relevant to an advertised endpoint or interaction. A consumer MUST use the declared versions to determine which protocol contract applies. No protocol's version declaration changes the versioning or conformance requirements of another protocol.

## 19. Security Considerations

Registry implementations MUST consider the security implications of publishing, discovering and consuming Context Authority registration information.

Relevant risks include publisher impersonation, unauthorized registration modifications, registration namespace hijacking, false or misleading authority claims, endpoint impersonation, malicious endpoint registration, disclosure of sensitive organizational metadata, unauthorized discovery of private Context Authorities, manipulation of registration records, stale or deprecated endpoint information, malicious or compromised federated registries, and misrepresentation of verification status.

### 19.1 Publisher Authentication

Registries MUST implement appropriate mechanisms to authenticate publishers and protect registration updates.

A registry SHOULD establish publisher authorization over the relevant registration identity.

### 19.2 Endpoint Validation

Endpoint information MUST NOT be treated as proof of endpoint identity.

The consuming agent or host MUST apply appropriate endpoint authentication and security validation before establishing a connection.

A registry MUST NOT imply that a published endpoint is trustworthy solely because it appears in a registration record.

### 19.3 Private Registries

Private registries SHOULD support access controls governing registration submission, registration modification, registration visibility, discovery access and administrative operations.

Public registration MUST NOT be assumed appropriate for all Context Authorities.

### 19.4 Sensitive Metadata

Context Authority Descriptions may reveal organizational structures, information domains, governance responsibilities, resource classifications and infrastructure details.

Registry operators MUST consider the sensitivity of this metadata.

A registry SHOULD support appropriate visibility and access-control policies for private or sensitive registrations.

### 19.5 Malicious Descriptions and Schemas

Context Authority Descriptions, semantic definitions, schemas and endpoint metadata MUST be treated as untrusted input by consuming agents and hosts.

Clients SHOULD validate descriptions and schemas against applicable definitions and apply appropriate security controls before using endpoint information or invoking advertised capabilities.

A schema or semantic definition MUST NOT be treated as executable instructions merely because it is published by a registered Context Authority.

### 19.6 Federation Security

Federated registries MUST preserve registration provenance and verification information.

A consuming client SHOULD be able to distinguish information originating from a registry operator from information aggregated from another registry.

Federation MUST NOT silently elevate the trust status of a registration.

### 19.7 Provider Authentication and Compromise

A registry supporting provider provisioning MUST authenticate provider back-end requests using credentials bound to the registered provider, by the OAuth 2.0 client authentication methods of Section 9.3. `private_key_jwt` avoids a secret shared between provider and registry and is RECOMMENDED. Provider credentials MUST be revocable.

A registry MUST support suspension of a provider and MUST reject provider-originated registration operations while the provider is suspended or revoked.

Provider signing-key rotation MUST be supported. The registry MUST validate provisioning assertions against keys associated with the registered issuer and MUST reject assertions signed by revoked or untrusted keys.

A registry SHOULD define an operational procedure for responding to provider compromise, including credential revocation, provider suspension, review of recent provisioning activity and assessment of affected registrations.

### 19.8 Provisioning Assertion Security

Provisioning assertions MUST be signed and MUST be validated against the registered provider issuer and signing keys.

Assertions MUST be audience-bound to the intended registry, transaction-bound using a nonce or equivalent mechanism, short-lived and single-use. Registries MUST prevent replay using the assertion identifier or an equivalent mechanism.

A registry MUST validate the assertion's organization and administrator claims and MUST NOT accept a provider assertion for a different registered provider.

An assertion MUST be explicitly typed (`car-provisioning+jwt`), so that an ID token or access token cannot be presented in its place, and MUST be signed with an asymmetric algorithm; registries MUST reject `none` and symmetric algorithms. Its audience MUST be the single `registryId` of the intended registry. Registries MUST remember each `jti` until its assertion expires, and MUST check that the assertion's `sub` and `nonce` match the ID token it was exchanged for (Section 9.9).

### 19.9 Tenant Isolation and Namespace Allocation

A registry MUST enforce tenant isolation for provider registration operations. A provider client MUST be restricted to the tenant and authority identifiers covered by its active allocation.

A registry MUST validate each identifier against the provider's verified namespace and tenant-specific allocation. It MUST reject attempts to register, update, read private details of or withdraw identifiers outside that allocation.

A registry MUST prevent overlapping allocations where overlap could permit one tenant's provider client to act on another tenant's registrations.

### 19.10 Return URI and Authorization-Code Security

A registry MUST validate provider return URIs against the registered provider configuration. Authorization codes MUST be short-lived, single-use and bound to the provider and provisioning transaction.

The provider back end MUST authenticate during code exchange. A registry MUST NOT expose provider client credentials or authorization codes to unvalidated browser origins.

The registry's sign-in at the provider MUST use the authorization code flow with PKCE (`S256`) and a `nonce` (Section 9.3). A one-time code MUST expire within 5 minutes. A code presented a second time MUST be refused, and the registry SHOULD revoke the provider client issued for it, because the code may have been intercepted (Section 9.10).

### 19.11 Provider Disconnection

Provider disconnection MUST revoke or invalidate the provider's client credentials for the affected tenant and allocation. The registry MUST reject subsequent operations using revoked credentials.

Disconnection MUST NOT delete the tenant. It MUST NOT automatically withdraw registrations maintained independently by the tenant or other authorized publishers.

The registry MUST apply the tenant's selected policy to registrations maintained by the disconnected provider and MUST preserve audit information sufficient to establish the resulting lifecycle actions.

## 20. Conformance

This section defines high-level conformance requirements. The formal CAD, registry-operation and provider-provisioning schemas are defined in Sections 8.5, 14.9, 14.10 and 14.11.

### 20.1 CAR-Compatible Registry

A CAR-compatible registry MUST:

1. Support the standardized Context Authority Description format.
2. Maintain persistent and unique Context Authority identifiers within its registry.
3. Support registration and retrieval of Context Authority Descriptions.
4. Support discovery based on declared authority scope and Information Domains.
5. Provide MCP endpoint information.
6. Expose its registry discovery interface through MCP.
7. Preserve the distinction between Context Authority identity and endpoint identity.
8. Preserve the distinction between declared and independently verified information.
9. Apply applicable registration and security requirements.
10. Identify registration lifecycle status.
11. Support retrieval of complete Context Authority Descriptions.
12. Preserve the provenance of aggregated registrations and indexed semantic metadata.
13. Where provider provisioning is advertised, implement the provider registration, provisioning, namespace allocation, tenant isolation and revocation requirements of Sections 9 and 14.11.

### 20.2 CAR-Compatible Context Authority Registration

A CAR-compatible Context Authority registration MUST:

1. Declare its persistent Context Authority identifier.
2. Declare its authority scope, Information Domains and controlled Resource Types.
3. Provide a description of the Context Authority.
4. Identify at least one valid MCP connection endpoint.
5. Identify supported MCP and CRP protocol versions.
6. Provide a CRP semantic-model discovery reference.
7. Maintain accurate registration information.
8. Identify material scope, semantic-model reference and endpoint changes through registration updates.
9. Where the CAD is provider-hosted, identify the served organization and CA Provider using the `organization` and `provider` properties.

### 20.3 CRP Semantic-Model Conformance

A registered Context Authority MUST:

1. Expose its semantic model through CRP over MCP.
2. Make supported Resource Type definitions discoverable.
3. Make supported Relationship Type definitions discoverable.
4. Make supported capability definitions discoverable.
5. Expose definition identities, versions and lifecycle states.
6. Expose representation types and applicable schemas or schema references.
7. Use the CRP semantic relationship model to express semantic relationships between definitions.
8. Preserve the distinction between definition lifecycle and operational availability.
9. Ensure that capability definitions are consistent with the MCP operations they describe.

### 20.4 CAR-Compatible CA Provider

A CA Provider conforming to the provider provisioning model MUST:

1. Maintain a registered provider identity with the registry.
2. Authenticate provider back-end requests using its registered credentials.
3. Initiate provisioning only through the registry's published provisioning metadata and endpoint, using the start request of Section 9.8.
4. Issue valid signed provisioning assertions for authorized organization administrators, through OAuth 2.0 Token Exchange at its registered provisioning assertion endpoint (Section 9.9).
5. Identify the organization and complete authority identifiers in each provisioning assertion.
6. Restrict registration operations to the tenant and identifiers allocated by the registry.
7. Keep provider-maintained CADs accurate and synchronized.
8. Protect provider credentials and signing keys and support key rotation.
9. Respect registry and tenant publication, review and visibility policies.
10. Cease operations when provider authorization is suspended, revoked or disconnected.
11. Register each registry it provisions with as an OpenID Connect client at its issuer, with the registry's published `callbackUri` (Section 9.3).
12. Identify the served organization in provider-hosted CADs by the identifier form of Section 9.5.

### 20.5 CAR-Compatible Discovery Client

A CAR-compatible discovery client SHOULD:

1. Discover Context Authorities using structured discovery criteria.
2. Retrieve complete Context Authority Descriptions.
3. Distinguish declared information from independently verified information.
4. Distinguish Context Authority identity from endpoint identity.
5. Validate endpoint information before establishing connections.
6. Apply applicable authentication and authorization requirements.
7. Avoid interpreting discovery results as proof of authority or access permission.
8. Handle incomplete and paginated discovery responses correctly.
9. Retrieve semantic definitions from the Context Authority through CRP rather than relying solely on registry summaries or cached labels.

## 21. Open Design Questions

The core CAD, registry-operation and provider-provisioning schemas are defined in this specification. The remaining questions concern operational conventions, governance and implementation interoperability.

1. **Authority verification:** Should CAR define an optional verification framework, or leave verification entirely to independent registry operators?
2. **Definition identity:** What identifier and versioning conventions should be recommended for Resource Type, Relationship Type and capability definitions?
3. **Definition lifecycle:** Which lifecycle states and transition semantics should CRP standardize, and which should remain authority-defined?
4. **Schema representation:** Which schema languages and representation formats should be supported or recommended for Context Authority semantic definitions, and how should schema references be resolved securely?
5. **Shared endpoints:** How should shared MCP endpoints identify the intended Context Authority and route interactions?
6. **Registry indexing:** What semantic-definition metadata may a registry index for discovery, and how should freshness and provenance be represented?
7. **Federation:** Should CAR define a standard registry-to-registry discovery interface?
8. **Discovery semantics:** Should discovery support semantic matching of contextual requirements against declared authority scope, in addition to structured filtering?
9. **Registry trust:** How should agents distinguish publisher-declared registrations from independently verified registrations?
10. **Registry selection:** How does an agent discover which registry or registries it should consult?
11. **Registry governance:** Should CAR define a registry governance model, or leave this to independent operators?
12. **MCP operation binding:** Which exact MCP tool names and binding conventions should be used for the logical registry operations defined in Section 14? The request, response, pagination and error data structures are defined in Section 14.9.
13. **Provider organization identity:** Should CAR define an optional interoperable organization identifier discovery mechanism, beyond the provider-scoped organization identifier used during provisioning?
14. **Provider registration endpoint:** Section 9.1 standardizes the content of a provider registration request but leaves its delivery channel registry-defined. Should CAR also standardize the endpoint and its error responses?

## 22. Architectural Principles

**1. Authority is distinct from access.**\
The ability to access or expose information does not, by itself, establish authority over that information.

**2. Authority is resource-centric.**\
A Context Authority exercises control over underlying Information Resources within an explicitly declared scope.

**3. Identity is independent of implementation.**\
A Context Authority retains its identity independently of its publisher, vendor, product, MCP server or endpoint.

**4. Discovery is independent of contextual interaction.**\
CAR enables discovery. CRP governs contextual interaction with discovered Context Authorities.

**5. The Context Authority owns its semantic model.**\
Resource Type, Relationship Type and capability definitions are governed and exposed by the Context Authority. A registry may index their metadata but does not become their semantic authority.

**6. Semantic definitions are discoverable contextual information.**\
Definitions must be machine-interpretable, versioned and lifecycle-aware. Bare string labels are insufficient for interoperable interpretation.

**7. Registration is not verification.**\
A registry records declared authority. Independent verification is a distinct and optional function.

**8. Discovery does not grant authorization.**\
Discovering a Context Authority or its endpoint does not grant permission to access it.

**9. Registries are independent.**\
CAR does not require a single global registry or universal registry operator.

**10. Discovery remains neutral.**\
The core specification does not require registries to rank or recommend Context Authorities.

**11. MCP provides the communication mechanism.**\
CAR uses MCP rather than introducing an independent agent-to-registry communication protocol.

**12. The Context Authority retains responsibility for its information.**\
The registry does not become the authority over underlying Information Resources merely by registering or describing a Context Authority.

**13. Provider hosting does not transfer authority.**\
A CA Provider's hosting or operational role does not, by itself, establish that the provider is the Context Authority or owns the underlying Information Resources.

**14. Delegated registration is tenant-scoped.**\
A provider's registration permissions are limited to the tenant and authority identifiers allocated by the registry. Provider identity verification does not confer unrestricted namespace or tenant access.

**15. Tenant governance remains with the tenant.**\
Provider-maintained registrations remain subject to the tenant's visibility, review and publication policies.

## 23. Schema Governance and Versioning

The JSON Schemas defined in Sections 8.5, 14.9, 14.10 and 14.11 are normative for this CAR specification. Provider-provisioning schemas are normative only for registries that advertise support for provider provisioning. They use JSON Schema Draft 2020-12. Implementations MUST validate CAD documents and registry-operation payloads against the applicable schemas.

Each published schema MUST have a stable, version-specific `$id`. A published schema identifier MUST identify one immutable schema contract. A change that alters validation behaviour or the meaning of a field MUST be published under a new schema identifier. Implementations MUST declare the schema identifiers they support, and consumers MUST NOT assume support for an undeclared schema identifier.

The CAD schema is owned by CAR. The semantic definitions referenced by the CAD, including Resource Types, Relationship Types and Capability definitions, are owned by the Context Authority and are discovered through CRP. CRP MAY reference the CAD schema when it needs to identify the structure of a CAD, but MUST NOT duplicate or redefine it.

## 24. Architectural Summary

CAR establishes a discovery layer for an ecosystem in which agents need to identify and interact with authorities over information, rather than simply locate services that expose information.

The responsibilities are distinct:

- **MCP** provides the communication mechanism and the primitives for exposing and invoking server capabilities.
- **CAR** defines how Context Authorities are identified, described, registered and discovered, and how agents obtain the information needed to connect to them. It also defines optional provider provisioning through which a provider can maintain registrations for an organization under registry-enforced tenant and namespace authorization boundaries.
- **CRP** defines how agents interact with Context Authorities to discover, retrieve and progressively resolve contextual information, including the semantic models that give that information meaning.

A registry does not determine what an organization should trust, which authority should govern a particular decision or which Context Authority is best. It provides structured information required to make those determinations.

The Context Authority remains responsible for exercising control over its declared Information Resources and for publishing the semantic definitions required to interpret them. Where a provider hosts or operates a Context Authority, that operational relationship is declared separately and does not replace the authority relationship. The registry remains responsible for the integrity and availability of its registration, provider authorization and discovery infrastructure.

This separation supports multiple authorities, independent registries, heterogeneous implementations and evolving contextual interaction protocols without introducing a single centralized authority over enterprise context.

## 25. CRP Interaction and Capability Alignment

CAR capability declarations identify which CRP capabilities a Context Authority supports. They MUST NOT conflate interaction types with capabilities. CRP defines two interaction types: `query` and `intent`. The capability identifiers below are separately declared by each Context Authority.

The canonical capability identifiers are:

- `urn:crp:capability:context-resolution` (`context.resolution`): supports progressive contextual discovery and resolution for query interactions.
- `urn:crp:capability:context-lenses` (`context.lenses`): supports discovery of applicable Lenses, Checklists and Controls.
- `urn:crp:capability:context-graph` (`context.graph`): supports construction and return of a Context Graph or subgraph. This capability is independent of individual resource/relationship retrieval and of contextual resolution. A CA that cannot construct and return a graph MUST declare it unsupported.
- `urn:crp:capability:context-intent` (`context.intent`): supports intent interactions, including contextual consideration of an intended outcome and, where supported, evaluation against applicable Controls and constraints.

A CAD MUST explicitly declare both `context.graph` and `context.intent` as supported or unsupported. A CA MUST NOT imply `context.graph` support merely because it exposes resources and relationships or internally uses a graph representation. A CA MUST NOT imply `context.intent` support merely because it supports query, resolution, Lens discovery or Control retrieval.

Control evaluations are relevant to intent interactions. A query may retrieve Control definitions and applicability information but MUST NOT be represented as having evaluated those Controls. An intent interaction retrieves and resolves context in relation to a Change Intention and MAY return Control evaluations, findings and projected contextual views. It does not request or perform a change to context. Context is derived from underlying authoritative information; any actual modification is performed through the relevant Source System of Record and its authorized processes. An intent interaction does not itself imply approval, authorization or commitment of a source-record change.

Capability definitions are authoritative definitions published by the CA and discovered through CRP over MCP. CAR records and indexes capability declarations for discovery; CAR does not define or replace the semantics of CRP capabilities. Capability declarations MUST use the canonical identifiers above. Endpoint-level capability identifiers, where supplied, MUST use the same identifiers and MUST be consistent with the parent CAD declaration.
