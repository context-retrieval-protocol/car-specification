# Context Authority Registry (CAR)

**Working Draft 0.3**<br>**December 21, 2026**<br>**Status:** Consolidated Working Draft

## 1. Abstract

The Context Authority Registry (CAR) defines a standardized mechanism for registering, describing and discovering Context Authorities (CAs) within an interoperable agent ecosystem.

A Context Authority is an entity possessing the necessary means and authority to exercise control over underlying Information Resources within its declared scope.

CAR provides a machine-accessible directory through which agents, hosts and other protocol participants can identify Context Authorities relevant to their contextual requirements, understand their declared authority scope and obtain the connection information necessary to interact with them.

A CAR-compatible registry MUST expose its discovery interface through the Model Context Protocol (MCP), allowing MCP-compatible agents to discover Context Authorities programmatically.

CAR defines Context Authority identity, registration, description, discovery, endpoint publication, registration lifecycle and registry interoperability. It does not define the internal architecture of a Context Authority or the semantics of its contextual information model.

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
- Security considerations for registry discovery and endpoint information.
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

### 5.12 Registry Operator

The entity responsible for operating a CAR-compatible registry and maintaining its registration and discovery infrastructure.

### 5.13 MCP Endpoint

A network-accessible endpoint through which an MCP server exposes capabilities associated with one or more Context Authorities.

### 5.14 Design Authority

An entity possessing the mandate to make or approve decisions within a defined area of responsibility. A Design Authority may also be a Context Authority if it possesses the necessary means and authority to control the underlying Information Resources within its scope. The two concepts are distinct and MUST NOT be treated as interchangeable.

### 5.15 Source System of Record (SSoR)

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

- Its vendor or owning organization.
- The product implementing it.
- The MCP server exposing its capabilities.
- The physical location of its underlying Information Resources.
- The endpoint address through which it is accessed.

A vendor product MAY expose multiple logically independent Context Authorities. A Context Authority MAY operate across multiple systems, services and infrastructure components. Multiple Context Authorities MAY share an MCP server or endpoint. A single Context Authority MAY expose multiple MCP endpoints.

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
| `scope` | Explicit description of authority boundaries and limitations. |
| `semanticModel` | Discovery reference and protocol information for obtaining the authority's semantic model through CRP. |
| `mcpEndpoints` | MCP endpoints through which the authority can be accessed. |
| `protocolSupport` | Applicable MCP and CRP versions supported by the authority. |
| `version` | Version of the Context Authority Description. |
| `status` | Registration and operational status, with their meanings distinguished. |

### 8.2 Optional Attributes

| Attribute | Description |
| --- | --- |
| `publisher` | Organization or entity responsible for publishing the registration. |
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

The exact structure of this reference is to be defined by the CRP and CAR schemas. CAR MUST NOT prescribe a vendor-specific catalogue format or require the registry to store a complete copy of the semantic model.

### 8.4 Resource Types, Relationship Types and Capabilities Are Not String Keywords

The CAD MUST NOT treat Resource Types, Relationship Types or capabilities as bare string labels that are expected to be self-explanatory.

The CAD MAY include identifiers or summaries for indexing and discovery. Such identifiers MUST resolve to machine-interpretable definitions exposed by the Context Authority through CRP.

The authoritative definitions remain with the Context Authority. A registry MAY index or cache selected metadata to support discovery, but MUST preserve the source authority, definition identity, version and provenance. A cached or indexed summary MUST NOT silently replace the authoritative definition.

### 8.5 Illustrative CAD

The following is an illustrative conceptual record, not a finalized JSON Schema. It intentionally uses structured semantic-model discovery information rather than treating resource types and capabilities as unqualified strings.

```json
{
  "authorityId": "urn:car:example:architecture",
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
    "limitations": [
      "Does not claim authority over enterprise HR, procurement or financial policies."
    ]
  },
  "semanticModel": {
    "protocol": "CRP",
    "discovery": "Available through the CRP interface exposed by the registered MCP endpoint.",
    "definitionCategories": [
      "resource-type",
      "relationship-type",
      "capability"
    ]
  },
  "mcpEndpoints": [
    {
      "uri": "https://example.com/mcp",
      "transport": "streamable-http"
    }
  ],
  "protocolSupport": {
    "mcp": ["version-to-be-specified"],
    "crp": ["version-to-be-specified"]
  },
  "version": "1.0",
  "status": {
    "registration": "active",
    "operation": "available"
  }
}
```

The values and field names in this example are illustrative. The formal CAD schema and exact CRP discovery references remain to be specified.

## 9. Authority Scope and Information Resource Declaration

A Context Authority MUST explicitly declare the Information Domains within which it exercises control and MUST describe the boundaries of that control.

The declaration MUST be sufficiently specific to distinguish the information within its authority from other information that may exist within the same broader domain.

The declaration of an Information Domain alone MUST NOT imply authority over every Information Resource within that domain.

### 9.1 Resource-Centric Scope

Authority scope MUST be understood in relation to the Information Resources over which the Context Authority exercises control.

A Context Authority MUST make its supported Resource Type definitions discoverable through CRP. Where appropriate, it MAY additionally identify specific Information Resources, collections, namespaces, classifications or other scope-defining references in its CAD.

A Context Authority MUST NOT claim authority over Information Resources that it cannot control.

### 9.2 Authority Over External Information Resources

A Context Authority MAY exercise control over Information Resources residing in systems operated by other entities.

The physical location or storage ownership of an Information Resource does not, by itself, determine its Context Authority.

However, the Context Authority MUST retain the necessary means and authority to control the underlying Information Resource. An intermediary system, integration or proxy MAY be used to exercise that control.

A system that merely provides access to information without the ability and authority to control the underlying Information Resource MUST NOT claim Context Authority over that information.

### 9.3 Scope Boundaries

A Context Authority SHOULD declare material limitations and exclusions within its scope.

Where its authority is restricted to particular organizations, business units, environments, jurisdictions or other boundaries, those limitations SHOULD be explicitly represented.

### 9.4 Scope Declaration and Verification

CAR records the declared scope of a Context Authority. Registration alone does not independently establish the truth of an authority claim.

A registry MAY offer verification services, but MUST distinguish verified claims from publisher-declared claims. Responsibility for exercising actual control remains with the Context Authority.

## 10. Semantic Model Discovery and Definition Lifecycle

A Context Authority's semantic model is part of the contextual information it governs and exposes. It is not merely a static vocabulary attached to its registry entry.

A Context Authority MUST expose its semantic model through CRP over MCP. A consumer MUST be able to discover the definitions required to interpret the Context Resources and contextual capabilities offered by that authority.

CAR does not define the internal structure of the semantic model or duplicate its definitions. This section establishes the registration and interoperability requirements that follow from the CA's obligation to expose them.

### 10.1 Definition Categories

The semantic model MUST support discovery of, at minimum, the following categories where they are applicable to the Context Authority:

1. **Resource Type definitions** --- define classes of Context Resources and their semantics.
2. **Relationship Type definitions** --- define semantic relationships and the types of entities or resources that may participate in them.
3. **Capability definitions** --- define contextual operations or functions supported by the Context Authority.

A Context Authority MAY expose additional categories of semantic definitions.

### 10.2 Resource Type Definitions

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

### 10.3 Relationship Type Definitions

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

### 10.4 Capability Definitions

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

### 10.5 Semantic Relationships Between Definitions

Resource Type, Relationship Type and Capability definitions MAY refer to one another through semantic relationships.

Those relationships MUST use the CRP relationship model and its applicable semantics. They MUST NOT be reduced to untyped string references where a semantic relationship is intended.

The relationship model can express, where defined by the authority, relationships such as refinement, derivation, governance, implementation, supersession, conflict or association. The precise relationship types and their meanings are defined by the relevant Context Authority and exposed through CRP.

A consumer MUST be able to discover the definition of a relationship type before relying on its semantics, unless that definition is already available from a previously established and compatible semantic model.

### 10.6 Definition Identity and Versioning

Each semantic definition MUST have a stable identity distinct from its version.

A definition version MUST identify a particular revision of the definition. A change to a definition MUST NOT silently alter the meaning of an already published version.

A Context Authority MUST make the applicable definition version discoverable.

A Context Authority SHOULD preserve access to prior definition versions for as long as required to interpret resources or interactions that reference them, subject to its retention and access policies.

A Resource Type definition version MUST NOT be confused with the version of an individual Context Resource instance. Likewise, a capability definition version MUST NOT be confused with the version of an MCP protocol or tool implementation.

### 10.7 Definition Lifecycle

Semantic definitions MUST expose lifecycle information sufficient for a consumer to distinguish definitions that are being introduced, are current, have been deprecated or are no longer applicable.

The lifecycle vocabulary and transition rules are defined by the Context Authority's semantic model, subject to CRP interoperability requirements.

A lifecycle status MUST NOT be confused with operational availability. For example, a capability definition may remain current while the corresponding operation is temporarily unavailable.

A Context Authority MUST communicate material lifecycle transitions and MUST NOT silently present a deprecated or retired definition as current.

Where a definition is superseded, the Context Authority SHOULD expose the semantic relationship to the successor definition.

### 10.8 Representation and Schema

A Resource Type definition MUST identify how instances of that type are represented, including the applicable representation format or media type.

Where a Resource Type has a specific schema, the definition MUST expose the schema or a resolvable reference to it.

A schema reference MUST identify the schema version or other mechanism required to resolve the intended schema unambiguously.

Capability definitions MUST similarly expose or reference their input and output schemas where applicable.

CAR does not mandate a particular schema language, serialization format or representation technology. These are declared by the Context Authority and discovered through CRP.

### 10.9 Authority of Definitions

The Context Authority is responsible for the semantic definitions it publishes within its declared scope.

A registry MAY index selected definition metadata to improve discovery, but the Context Authority remains the authoritative source for those definitions.

A registry MUST preserve the originating Context Authority and definition identity when it caches, indexes or redistributes definition metadata.

A registry MUST NOT independently rewrite semantic definitions or imply that it has authority to define their meaning.

## 11. CRP Interface of a Context Authority

A registered Context Authority MUST expose its contextual interaction interface through CRP over MCP.

The CRP interface is the mechanism through which an agent discovers and interprets the authority's semantic model and interacts with its contextual information.

### 11.1 Semantic Model Discovery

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

### 11.2 Contextual Information Discovery

The CRP interface MUST provide the applicable CRP mechanisms for discovering and resolving Context Resources and Context Relationships within the Context Authority's declared scope.

The semantic definitions discovered under Section 10 MUST be usable to interpret the resources, relationships and contextual operations exposed by the authority.

### 11.3 Capability Discovery and Invocation

A consumer MUST be able to discover the meaning and contract of a capability through CRP.

Where the capability is exposed as an MCP operation, the consumer uses the applicable MCP mechanism to invoke it. Discovery of a capability definition does not itself invoke the capability or grant authorization to do so.

The Context Authority MUST ensure that the capability definition and its exposed MCP operation binding are consistent.

### 11.4 No Separate Semantic Catalogue Protocol

A Context Authority MUST NOT require a consumer to use a vendor-specific semantic catalogue protocol as the only means of understanding the Resource Types, Relationship Types or capabilities needed for CRP interoperability.

A Context Authority MAY provide supplementary documentation, APIs or catalogues. These do not replace the required CRP-based discovery mechanism.

## 12. MCP Endpoint Registration

A Context Authority registration MUST provide sufficient endpoint information for an authorized agent or host to establish communication with the authority.

### 12.1 Endpoint Description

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

### 12.2 Multiple Endpoints

A Context Authority MAY expose multiple MCP endpoints. Different endpoints MAY support different transport mechanisms, protocol versions, capabilities or authentication requirements.

The CAD MUST preserve the association between each endpoint and the Context Authority it exposes.

### 12.3 Shared Endpoints

Multiple Context Authorities MAY be accessible through the same MCP server or endpoint.

In such cases, the endpoint description MUST provide sufficient information to identify the intended Context Authority when establishing or using the connection.

A shared endpoint MUST NOT cause the logical identities of the participating Context Authorities to become ambiguous.

The mechanism by which a shared endpoint identifies or routes requests to a particular Context Authority MUST be discoverable by the consuming client. The exact routing representation remains subject to the formal endpoint schema.

### 12.4 Endpoint Identity

The Context Authority identifier MUST remain distinct from MCP server identity, MCP endpoint URI, vendor or product identity, and publisher identity.

An endpoint URI MUST NOT be used as the sole identity of a Context Authority.

### 12.5 Endpoint Lifecycle

Endpoint information MUST be maintained as part of the Context Authority registration. Changes to endpoint arrangements MUST be reflected in the registration record.

A registry SHOULD preserve sufficient version history to allow consumers to identify endpoint changes.

### 12.6 Runtime Interaction

The registry does not proxy or mediate runtime contextual interactions between agents and Context Authorities.

Following discovery, an agent or host establishes a separate MCP connection to the selected Context Authority endpoint.

Authentication and authorization are performed according to the requirements of that Context Authority and its supporting security infrastructure.

## 13. Registry Interface

A CAR-compatible registry MUST expose a machine-accessible discovery interface through MCP.

The interface MUST allow agents and other authorized participants to discover Context Authorities, retrieve their descriptions and obtain endpoint information.

MCP provides the communication and invocation mechanism. CAR defines the registry-specific discovery semantics and information model.

### 13.1 Required Logical Capabilities

A CAR-compatible registry MUST support:

| Capability | Purpose |
| --- | --- |
| Authority discovery | Discover Context Authorities matching specified criteria. |
| Authority description retrieval | Retrieve a Context Authority Description using its identifier. |
| Endpoint discovery | Retrieve endpoint information associated with a Context Authority. |
| Domain discovery | Discover registered Information Domains. |
| Semantic-model discovery metadata | Discover whether and how a CA exposes its semantic model through CRP. |

Resource Type, Relationship Type and capability definitions themselves are discovered from the Context Authority through CRP. A registry MAY index selected definition metadata, but it is not required to host the complete semantic model.

### 13.2 Proposed Logical Operations

The following operation names are proposed logical identifiers, not finalized MCP tool names:

| Operation | Purpose |
| --- | --- |
| `ca.discover` | Discover Context Authorities matching specified criteria. |
| `ca.describe` | Retrieve a Context Authority Description. |
| `ca.endpoints` | Retrieve connection information for a Context Authority. |
| `ca.list_domains` | Discover registered Information Domains. |

The exact MCP tool names, input schemas and output schemas MUST be defined by the formal CAR interface specification.

A registry MAY expose additional capabilities for registration management, verification and administration. Registration management operations MAY be restricted to authorized publishers and registry administrators.

### 13.3 Authority Discovery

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

### 13.4 Discovery Results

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

### 13.5 Neutrality of Discovery

A registry MUST return matching Context Authorities according to the supplied discovery criteria and its declared discovery semantics.

The core CAR specification MUST NOT require a registry to rank Context Authorities according to perceived quality, authority, reliability, relevance or preference.

A registry MAY support optional sorting or filtering mechanisms, provided these are explicitly identified and do not alter the meaning of the underlying discovery criteria.

A registry MUST NOT imply that the first result is inherently more authoritative or preferable than subsequent results.

The selection of an appropriate Context Authority remains the responsibility of the consuming agent, host or application, subject to applicable organizational policies.

### 13.6 Description Retrieval

An agent MUST be able to retrieve a complete CAD using its unique identifier.

The returned description MUST identify its version and registration status.

The registry MUST NOT silently substitute a different Context Authority description for the requested identifier.

### 13.7 Endpoint Retrieval

An agent MUST be able to retrieve the MCP connection details associated with a Context Authority.

The endpoint response MUST distinguish between available endpoints and applicable authentication or access requirements.

Endpoint retrieval MUST NOT be interpreted as authorization to access the endpoint.

### 13.8 Pagination and Completeness

A registry SHOULD support pagination for discovery operations that may return a large number of matching Context Authorities.

Paginated responses MUST provide sufficient information for clients to retrieve subsequent result pages.

A registry MUST distinguish between a complete result set, a partial result set requiring further pagination, and a failed or incomplete discovery operation.

A client MUST NOT interpret an incomplete result set as proof that no additional matching Context Authorities exist.

## 14. Registration and Lifecycle Management

The Context Authority operator is responsible for publishing and maintaining its registration information.

The registry is responsible for accepting, validating, maintaining and exposing published registration records according to its registration policies.

### 14.1 Registration Lifecycle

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

### 14.2 Registration Ownership

A registry MAY require publisher authentication and verification of control over the namespace or identity used to register a Context Authority.

The registry SHOULD establish that the publisher is authorized to submit or maintain the registration.

Publisher authorization to maintain a registration MUST NOT be confused with proof that the Context Authority exercises the authority it declares.

### 14.3 Registration Updates

Material changes to the following MUST be reflected in the registration record:

- Declared authority scope.
- Supported Information Domains.
- Semantic-model discovery references.
- Supported protocol versions.
- Endpoint information.
- Registration and operational status.
- Publisher information where it affects registration responsibility.

A registration update MUST preserve the persistent identity of the Context Authority.

### 14.4 Version Management

A registry MUST maintain a version identifier for each published CAD.

The registry SHOULD retain sufficient version history to allow consumers to identify material changes to published descriptions.

The version of a CAD MUST NOT be confused with the version of a CRP definition, MCP protocol, capability definition or underlying Information Resource.

### 14.5 Deprecation and Withdrawal

A registry MUST provide a means to identify deprecated or withdrawn registrations.

A deprecated registration SHOULD remain discoverable for an appropriate transition period, with its status clearly identified.

A withdrawn registration MUST NOT be presented as an active Context Authority.

The registry MAY retain withdrawn registration records for historical reference, audit and identifier integrity.

### 14.6 Registration Integrity

The registry MUST protect registration records against unauthorized modification.

A registry SHOULD retain sufficient audit information to identify material changes to published records, including the publisher and the time of the change.

## 15. Trust, Identity and Verification

CAR distinguishes registration identity, publisher identity, authority claims and independent verification.

Registration establishes that a publisher has successfully submitted a CAD under the registry's registration requirements. It does not automatically establish that the Context Authority exercises the control it claims, that its Information Resources are correct or complete, that its contextual resolution results are reliable, or that its security practices meet a particular standard.

### 15.1 Declared Information

A registry MUST distinguish information declared by a publisher from information independently verified by the registry or another verification provider.

A registry MUST NOT present a publisher-declared authority claim as independently verified unless an applicable verification process has been completed.

### 15.2 Optional Verification

Registry implementations MAY provide additional verification and certification services.

Verification MAY address publisher identity, registration ownership, Context Authority identity, declared authority scope, endpoint ownership or control, or other explicitly defined criteria.

A verification service MUST identify the claims that were verified and the basis or framework used.

CAR does not require a universal verification framework.

### 15.3 Verification Independence

The registry's role in publishing a CAD MUST remain distinct from any optional verification service.

A registry MUST NOT imply that registration itself establishes the Context Authority's authority.

A verification result MUST NOT be interpreted as an unrestricted guarantee of the Context Authority's information quality, completeness or operational reliability.

### 15.4 Authentication and Authorization

Registration does not grant authorization to access a Context Authority.

Authentication and authorization for interactions with Context Authorities remain the responsibility of the relevant authority and its applicable security infrastructure.

A registry MAY restrict access to its own discovery interface, registration records or administrative operations.

## 16. Federation and Multiple Registries

CAR does not require a single global registry.

Independent organizations MAY operate their own CAR-compatible registries, including public registries, enterprise-private registries, industry-specific registries, vendor-operated registries and federated registry networks.

Registries SHOULD use interoperable CAD formats and discovery semantics.

### 16.1 Registry Aggregation

A registry MAY aggregate registrations from other registries.

Aggregation MUST preserve the original identity of each Context Authority.

An aggregating registry MUST preserve the provenance of registration information and MUST NOT silently represent an externally sourced registration as one it independently verified or originated.

Where verification information is provided, the originating verification provider and applicable verification status SHOULD be preserved.

### 16.2 Multiple Registrations

A Context Authority MAY be registered with multiple independent registries.

Its persistent `authorityId` MUST remain consistent across those registrations.

Duplicate registrations SHOULD be identifiable through the persistent authority identifier.

A registry MAY maintain additional local registration identifiers, but these MUST NOT replace the Context Authority's persistent identity.

### 16.3 Federation and Discovery

A registry MAY support federation with other registries to expand its discovery coverage.

Federated discovery MUST preserve the distinction between a registration directly maintained by a registry, a registration aggregated from another registry, a registration independently verified by the registry, and the original publisher responsible for the registration.

A registry MUST NOT imply that federation or aggregation establishes authority over the Context Authority being described.

### 16.4 Registry Independence

Federation MUST NOT require all participating registries to adopt a single operator, governance model or trust authority.

The registry operator remains responsible for its own registration and federation policies.

### 16.5 Registry Selection

CAR does not currently define a universal mechanism through which an agent discovers which registry or registries it should consult.

Registry selection MAY be determined by enterprise configuration, host or application configuration, organizational policy, public registry directories or federated registry discovery mechanisms.

A future CAR extension MAY define interoperable registry discovery and federation mechanisms.

## 17. Relationship with MCP and CRP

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

### 17.1 Relationship with MCP

CAR uses MCP as its agent-facing communication mechanism.

A CAR-compatible registry MUST expose its registry discovery capabilities through an MCP server interface.

CAR MUST NOT define a competing transport, session mechanism or replacement for MCP communication primitives.

The registry interface MUST use applicable MCP mechanisms for capability discovery and operation invocation.

Where MCP provides native fields or semantics sufficient for a CAR requirement, CAR SHOULD use those native mechanisms rather than redefine or duplicate them.

CAR-specific metadata and semantics MUST be represented through appropriate namespaced extension metadata where required by the applicable MCP schema.

### 17.2 Relationship with CRP

CAR enables agents to discover Context Authorities and obtain the information necessary to connect to them.

CRP governs contextual interaction with discovered Context Authorities, including discovery and interpretation of their semantic models.

A Context Authority MUST expose its semantic model through CRP over MCP. This requirement applies to Resource Type definitions, Relationship Type definitions and capability definitions supported by the authority.

CAR MUST NOT prescribe the internal structure of those definitions or require a registry to host them.

CRP MUST NOT require that every Context Authority be discovered through CAR. A Context Authority MAY be accessed directly when its identity, scope and endpoint information are already known to the consumer.

### 17.3 Independent Evolution

CAR, MCP and CRP SHOULD evolve independently while maintaining compatibility.

CAR versions MUST identify the applicable CAD and registry interface requirements.

A registry MUST communicate applicable protocol versions supported by its endpoints and registered Context Authorities where those versions are relevant to interoperability.

## 18. Security Considerations

Registry implementations MUST consider the security implications of publishing, discovering and consuming Context Authority registration information.

Relevant risks include publisher impersonation, unauthorized registration modifications, registration namespace hijacking, false or misleading authority claims, endpoint impersonation, malicious endpoint registration, disclosure of sensitive organizational metadata, unauthorized discovery of private Context Authorities, manipulation of registration records, stale or deprecated endpoint information, malicious or compromised federated registries, and misrepresentation of verification status.

### 18.1 Publisher Authentication

Registries MUST implement appropriate mechanisms to authenticate publishers and protect registration updates.

A registry SHOULD establish publisher authorization over the relevant registration identity.

### 18.2 Endpoint Validation

Endpoint information MUST NOT be treated as proof of endpoint identity.

The consuming agent or host MUST apply appropriate endpoint authentication and security validation before establishing a connection.

A registry MUST NOT imply that a published endpoint is trustworthy solely because it appears in a registration record.

### 18.3 Private Registries

Private registries SHOULD support access controls governing registration submission, registration modification, registration visibility, discovery access and administrative operations.

Public registration MUST NOT be assumed appropriate for all Context Authorities.

### 18.4 Sensitive Metadata

Context Authority Descriptions may reveal organizational structures, information domains, governance responsibilities, resource classifications and infrastructure details.

Registry operators MUST consider the sensitivity of this metadata.

A registry SHOULD support appropriate visibility and access-control policies for private or sensitive registrations.

### 18.5 Malicious Descriptions and Schemas

Context Authority Descriptions, semantic definitions, schemas and endpoint metadata MUST be treated as untrusted input by consuming agents and hosts.

Clients SHOULD validate descriptions and schemas against applicable definitions and apply appropriate security controls before using endpoint information or invoking advertised capabilities.

A schema or semantic definition MUST NOT be treated as executable instructions merely because it is published by a registered Context Authority.

### 18.6 Federation Security

Federated registries MUST preserve registration provenance and verification information.

A consuming client SHOULD be able to distinguish information originating from a registry operator from information aggregated from another registry.

Federation MUST NOT silently elevate the trust status of a registration.

## 19. Conformance

This section defines high-level conformance requirements. Detailed conformance profiles and formal schemas remain subject to further specification.

### 19.1 CAR-Compatible Registry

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

### 19.2 CAR-Compatible Context Authority Registration

A CAR-compatible Context Authority registration MUST:

1. Declare its persistent Context Authority identifier.
2. Declare its authority scope and Information Domains.
3. Provide a description of the Context Authority.
4. Identify at least one valid MCP connection endpoint.
5. Identify supported MCP and CRP protocol versions.
6. Provide a CRP semantic-model discovery reference.
7. Maintain accurate registration information.
8. Identify material scope, semantic-model reference and endpoint changes through registration updates.

### 19.3 CRP Semantic-Model Conformance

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

### 19.4 CAR-Compatible Discovery Client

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

## 20. Open Design Questions

The following matters require further specification work. Their presence does not weaken the architectural requirements established in this draft; they identify areas where exact wire-level schemas or operational conventions remain to be defined.

1. **Identity model:** Should Context Authority identifiers use URNs, domain-based identifiers or another globally unique identifier scheme?
2. **Registration ownership:** What evidence should a registry require to establish that a publisher is authorized to register or maintain a particular Context Authority?
3. **Authority verification:** Should CAR define an optional verification framework, or leave verification entirely to independent registry operators?
4. **CAD schema:** What exact JSON Schema should define the Context Authority Description, including its semantic-model discovery reference?
5. **Semantic-model entry point:** What exact CRP-addressable reference should a CAD publish to enable semantic-model discovery?
6. **Definition identity:** What identifier and versioning conventions should be recommended for Resource Type, Relationship Type and capability definitions?
7. **Definition lifecycle:** Which lifecycle states and transition semantics should CRP standardize, and which should remain authority-defined?
8. **Schema representation:** Which schema languages and representation formats should be supported or recommended, and how should schema references be resolved securely?
9. **Shared endpoints:** How should shared MCP endpoints identify the intended Context Authority and route interactions?
10. **Registry indexing:** What semantic-definition metadata may a registry index for discovery, and how should freshness and provenance be represented?
11. **Federation:** Should CAR define a standard registry-to-registry discovery interface?
12. **Discovery semantics:** Should discovery support semantic matching of contextual requirements against declared authority scope, in addition to structured filtering?
13. **Registry trust:** How should agents distinguish publisher-declared registrations from independently verified registrations?
14. **Registry selection:** How does an agent discover which registry or registries it should consult?
15. **Registry governance:** Should CAR define a registry governance model, or leave this to independent operators?
16. **Formal interface:** What exact MCP tool names, request and response schemas, pagination conventions and error semantics should the registry interface define?

## 21. Architectural Principles

**1. Authority is distinct from access.**<br>The ability to access or expose information does not, by itself, establish authority over that information.

**2. Authority is resource-centric.**<br>A Context Authority exercises control over underlying Information Resources within an explicitly declared scope.

**3. Identity is independent of implementation.**<br>A Context Authority retains its identity independently of its publisher, vendor, product, MCP server or endpoint.

**4. Discovery is independent of contextual interaction.**<br>CAR enables discovery. CRP governs contextual interaction with discovered Context Authorities.

**5. The Context Authority owns its semantic model.**<br>Resource Type, Relationship Type and capability definitions are governed and exposed by the Context Authority. A registry may index their metadata but does not become their semantic authority.

**6. Semantic definitions are discoverable contextual information.**<br>Definitions must be machine-interpretable, versioned and lifecycle-aware. Bare string labels are insufficient for interoperable interpretation.

**7. Registration is not verification.**<br>A registry records declared authority. Independent verification is a distinct and optional function.

**8. Discovery does not grant authorization.**<br>Discovering a Context Authority or its endpoint does not grant permission to access it.

**9. Registries are independent.**<br>CAR does not require a single global registry or universal registry operator.

**10. Discovery remains neutral.**<br>The core specification does not require registries to rank or recommend Context Authorities.

**11. MCP provides the communication mechanism.**<br>CAR uses MCP rather than introducing an independent agent-to-registry communication protocol.

**12. The Context Authority retains responsibility for its information.**<br>The registry does not become the authority over underlying Information Resources merely by registering or describing a Context Authority.

## 22. Architectural Summary

CAR establishes a discovery layer for an ecosystem in which agents need to identify and interact with authorities over information, rather than simply locate services that expose information.

The responsibilities are distinct:

- **MCP** provides the communication mechanism and the primitives for exposing and invoking server capabilities.
- **CAR** defines how Context Authorities are identified, described, registered and discovered, and how agents obtain the information needed to connect to them.
- **CRP** defines how agents interact with Context Authorities to discover, retrieve and progressively resolve contextual information, including the semantic models that give that information meaning.

A registry does not determine what an organization should trust, which authority should govern a particular decision or which Context Authority is best. It provides structured information required to make those determinations.

The Context Authority remains responsible for exercising control over its declared Information Resources and for publishing the semantic definitions required to interpret them. The registry remains responsible for the integrity and availability of its registration and discovery infrastructure.

This separation supports multiple authorities, independent registries, heterogeneous implementations and evolving contextual interaction protocols without introducing a single centralized authority over enterprise context.
