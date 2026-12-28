# Proposal 0001: Provider provisioning protocol

| | |
|---|---|
| **Status** | Accepted, 27 December 2026: adopted in [Working Draft 0.12](../changelog/working-draft-0.12.md) |
| **Date** | 27 December 2026 |
| **Applies to** | Working Draft 0.11, section 9 (CA Providers and Delegated Registration) and section 14.11 (Provider Provisioning Schemas) |
| **Target** | Working Draft 0.12 |
| **Answers open questions** | 13 (provider assertion profile), 14 (provider organization identity), 15 (provider namespace syntax) |
| **Note on adoption** | Working Draft 0.12 answers open questions 13 and 15. Question 14 stays open: the URI form in section 8 of this proposal gives a provider's own organization identifier a URI, but it is not the interoperable organization identity that question asks about. |

This proposal is not normative. The text under "Proposed text" in each section shows how the change would read in the specification if it is accepted.

## Summary

Working Draft 0.11 defines who the parties in provider provisioning are, what the registry records about them, and what each step must achieve. It does not define the messages that pass between a CA Provider and a registry. Two independent implementations of 0.11 can each conform and still fail to provision with each other: they have no common way to register a provider, start a provisioning, carry the provisioning assertion, or exchange the one-time code.

This proposal closes those gaps with eight additions. They complete the protocol from both sides, using existing OAuth and OpenID Connect mechanisms wherever one fits:

| # | Gap in 0.11 | Addition |
|---|---|---|
| 1 | How a provider is registered with a registry | A provider registration request and a domain challenge |
| 2 | How a provider's back end authenticates to the registry | OAuth client authentication; `private_key_jwt` recommended |
| 3 | How the registry becomes an OpenID Connect client of the provider | Stated as a requirement; the registry's callback address published in its metadata |
| 4 | What the assertion's audience is | A registry identifier, `registryId`, published in the metadata |
| 5 | The request that starts provisioning | Defined parameters, and OAuth-style results |
| 6 | What carries the provisioning assertion | OAuth 2.0 Token Exchange (RFC 8693) at the provider, returning an explicitly typed JWT |
| 7 | The one-time code exchange | A token endpoint, request and response |
| 8 | Organization identifiers that do not fit together | A URI form for provider-scoped organization identifiers, and prefix matching rules |

The provider provisioning capability stays optional. Ordinary publisher registration, the CAD, discovery and the CAR, CRP and MCP split are unchanged.

## The parties in the examples

- **P**: a CA Provider, `https://provider.example`, whose OpenID Connect issuer is `https://login.provider.example`.
- **R**: a registry, `https://registry.example`.
- **Acme**: an organization that uses P's product. P's identifier for it is `org-456`.
- **Priya**: an administrator of Acme inside P's product.

## The protocol at a glance

Setup happens once, between P and R, before any organization provisions anything:

```mermaid
sequenceDiagram
    autonumber
    participant P as CA Provider (P)
    participant R as Registry (R)
    P->>R: GET /.well-known/car-provisioning
    R-->>P: registryId, callbackUri, endpoints
    Note over P: Registers R as an OpenID Connect client<br/>at its issuer, with R's callbackUri
    P->>R: Provider registration request<br/>(issuer, jwksUri, registryClientId, ...)
    R-->>P: providerId, status pending, domain challenge
    Note over P: Publishes TXT _car-provider-challenge.provider.example
    R->>R: Verifies the challenge, status active
```

Provisioning happens once per organization, started by its administrator inside P's product:

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrator (Priya)
    participant P as CA Provider (P)
    participant R as Registry (R)
    A->>P: "Provision in a registry"
    P-->>A: Redirect to R's provisioningEndpoint<br/>(provider_id, return_uri, state)
    A->>R: Start request
    R-->>A: Redirect to P's issuer (OpenID Connect, PKCE, nonce N)
    A->>P: Signs in (or already signed in)
    P-->>A: Redirect to R's callbackUri with an authorization code
    A->>R: Callback
    R->>P: Code for ID token (nonce N)
    R->>P: Token exchange: ID token for a provisioning assertion
    P-->>R: Provisioning assertion (aud registryId, nonce N, jti)
    R-->>A: Consent page
    A->>R: Allow
    R-->>A: Redirect to return_uri with a one-time code
    A->>P: Return
    P->>R: Code exchange at tokenEndpoint (authenticated)
    R-->>P: Tenant, allocation, provider client
    P->>R: Registers CADs through the ordinary registration interface
```

## 1. Provider registration

### Problem

Section 9.1 says what a provider registration identifies and that the provider must demonstrate control over its domain. It does not say how a provider applies, what it submits, or how domain control is demonstrated. Each registry would invent its own onboarding, and a provider serving several registries would follow a different process at each.

### Proposed text

A provider applies by submitting a provider registration request. Its content is normative. Its delivery channel is registry-defined: a registry MAY accept it at a `providerRegistrationEndpoint` advertised in its provisioning metadata, and MAY require operator approval before it acts on a request.

The request MUST contain the provider's `name`, `domain`, OpenID Connect `issuer`, `jwksUri`, `returnUriOrigins`, `provisioningAssertionEndpoint` (section 6), `registryClientId` (section 3), `administratorRoles` and `tokenEndpointAuthMethod` (section 2). It MAY contain `contacts` and a `documentationUri`. It MUST NOT contain private keys or client secrets.

The registry assigns a persistent `providerId`. It SHOULD use `https://<domain>` when that value is not already registered.

The registry then issues a domain challenge, and the record stays `pending` until the challenge is met:

- A registry MUST support the `dns-txt` method: a TXT record at `_car-provider-challenge.<domain>` whose value is the registry-issued challenge value.
- A registry MAY support the `https-well-known` method: the challenge value served at `https://<domain>/.well-known/car-provider-challenge`.
- The challenge value MUST contain at least 128 bits of randomness and MUST be specific to the registry and the provider.

A registry SHOULD re-verify the challenge periodically. While the challenge fails, the registry MUST NOT accept new provisioning transactions from the provider. It MAY suspend the provider under its own policy.

### Schema changes

- A new **provider registration request** schema: `schemas/provider-provisioning/0.12/provider-registration-request.schema.json`.
- A new **provider registration response** schema: `providerId`, `status`, and `challenge` (`method`, `name`, `value`, `expiresAt`).
- **Provider registration record**: adds `provisioningAssertionEndpoint`, `registryClientId`, `administratorRoles` and `tokenEndpointAuthMethod`; `verificationMethod` becomes an enumeration (`dns-txt`, `https-well-known`).

## 2. Provider back-end authentication

### Problem

Section 19.7 requires the registry to authenticate provider back-end requests "using credentials bound to the registered provider". It does not say which credentials or how they are presented, so a provider cannot know in advance what a registry expects.

### Proposed text

A provider's back end authenticates to the registry using OAuth 2.0 client authentication. The client identifier is the `providerId`.

- `private_key_jwt` (RFC 7523, as profiled by OpenID Connect Core section 9) is RECOMMENDED. It uses keys from the provider's registered `jwksUri`, so no shared secret exists. The client assertion's `aud` MUST be the registry's `tokenEndpoint`.
- `client_secret_basic` is permitted. The registry generates the secret, shows it to the provider once, and stores only a hash.

The method in use is recorded as `tokenEndpointAuthMethod`. A registry MUST support `private_key_jwt` and MAY support `client_secret_basic`.

## 3. The registry as an OpenID Connect client of the provider

### Problem

Section 9.5 step 3 says the registry "authenticates the administrator using the registered provider's OpenID Connect issuer". That requires the registry to be a registered client at the provider's issuer, but the specification never states the requirement, nor how the provider learns the registry's callback address.

### Proposed text

Before it registers with a registry, the provider MUST register that registry as an OpenID Connect client at its issuer, with the registry's `callbackUri` (from the registry's provisioning metadata) as the only redirect URI. The provider MAY use OpenID Connect Dynamic Client Registration for this. The resulting client identifier is submitted as `registryClientId`.

The registry MUST use the authorization code flow with PKCE (`S256`) and a `nonce` for this sign-in. How the registry authenticates as this client is agreed between the provider and the registry. Any secret involved MUST NOT appear in the provider registration record.

### Schema changes

- **Provisioning metadata**: adds `callbackUri` (required when `supported` is true).

## 4. The registry identifier

### Problem

Section 9.6 requires the assertion to be "audience-bound to the intended registry", but a registry has no defined identifier. Implementations must guess whether the audience is the registry's URL, its provisioning endpoint, or its client identifier at the provider.

### Proposed text

Every registry that supports provider provisioning publishes a `registryId`: an HTTPS URI that identifies it, such as `https://registry.example`. The `aud` claim of a provisioning assertion MUST be a single string equal to the registry's `registryId`. A registry MUST reject an assertion whose `aud` is an array or any other value.

### Schema changes

- **Provisioning metadata**: adds `registryId` (required).

## 5. The start request

### Problem

Section 9.5 step 2 says the provider directs the administrator's browser to the registry's provisioning endpoint. It does not define what the provider sends there, or how the registry answers at the end.

### Proposed text

The provider starts a provisioning transaction by redirecting the administrator's browser to the registry's `provisioningEndpoint` with these query parameters:

| Parameter | Requirement |
|---|---|
| `provider_id` | REQUIRED. The provider's `providerId`. |
| `return_uri` | REQUIRED. An HTTPS URI with no fragment, whose origin is one of the provider's `returnUriOrigins`. |
| `state` | REQUIRED. An opaque value of at most 512 characters, returned unchanged. |

The registry MUST validate `provider_id` and `return_uri` before it redirects anywhere. If either is invalid, the registry MUST show the error on its own page and MUST NOT redirect to `return_uri`.

The registry SHOULD bind the transaction to the browser that started it, for example with a cookie, so that a later step cannot be completed from another browser.

The transaction ends with a redirect to `return_uri`, carrying `state` and either:

- `code`: the one-time authorization code (section 7); or
- `error` and `error_description`, where `error` is one of `access_denied` (the administrator declined, or the administrator's role is not accepted), `invalid_request` (the assertion or its identifiers were refused), `unauthorized_client` (the provider is not active) or `server_error`.

## 6. Carrying the provisioning assertion: token exchange

### Problem

Section 9.6 defines the assertion's claims but not how it reaches the registry. Open question 13 asks whether CAR should publish a formal assertion profile. Without one, providers choose different carriers and registries cannot rely on any of them.

### Proposed text

After the administrator's sign-in (section 3), the registry holds the provider's ID token, bound to the transaction by its `nonce`. The registry then obtains the provisioning assertion from the provider using OAuth 2.0 Token Exchange (RFC 8693), at the provider's registered `provisioningAssertionEndpoint`:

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

The registry authenticates as its OpenID Connect client at the provider (`registryClientId`). The provider MUST verify that the subject token is an ID token it issued to that client, and MUST refuse the request otherwise. The provider decides, from its own records, whether the person administers the organization and which complete identifiers it proposes. It answers:

```json
{
  "access_token": "<the provisioning assertion>",
  "issued_token_type": "urn:car:params:oauth:token-type:provisioning-assertion",
  "token_type": "N_A",
  "expires_in": 300
}
```

The provisioning assertion is a JWS-signed JWT:

- Its header `typ` MUST be `car-provisioning+jwt`, so it can never be mistaken for an ID token or an access token (RFC 8725, section 3.11).
- It MUST be signed with an asymmetric algorithm, using a key in the provider's registered `jwksUri`. Registries MUST support `ES256` and `RS256`, and MUST reject `none` and symmetric algorithms.
- Its claims are those of section 9.6, with these values:
  - `iss`: the provider's registered issuer.
  - `sub`: the `sub` of the ID token it was exchanged for.
  - `aud`: the registry's `registryId` (section 4).
  - `nonce`: the `nonce` of the ID token it was exchanged for.
  - `exp`: at most 300 seconds after `iat`.
  - `jti`: unique per assertion.
  - `role`: a single string.
  - `organization_id`, `organization_name` and `authority_ids`: as in section 9.6.

The registry MUST check, in addition to the requirements of section 9.6:

1. `typ` is `car-provisioning+jwt`, and the signature verifies with a key from the registered `jwksUri`;
2. `iss` equals the registered issuer and the ID token's `iss`;
3. `sub` equals the ID token's `sub`;
4. `aud` equals its own `registryId`;
5. `nonce` equals the nonce of this transaction;
6. `iat` is not in the future, allowing at most 60 seconds of clock difference, and `exp` has not passed;
7. `jti` has not been seen before. The registry MUST remember each `jti` until its assertion expires;
8. `role` is one of the provider's registered `administratorRoles`.

### Why token exchange

- **It keeps sign-in and authorization apart.** The ID token says who signed in, and its audience is the registry's client at the provider. The assertion says what that person authorizes this registry to do, and its audience is the registry itself. Each token has one meaning and one audience.
- **It needs no change to the provider's ID tokens.** Many identity products cannot add arbitrary claims to ID tokens, or do so for every client. The exchange endpoint is the provider's own code, which already knows its organizations and identifiers.
- **It adds no round trip for transaction binding.** The nonce comes from the sign-in the registry already performs, and is carried into the assertion.
- **It reuses a standard.** RFC 8693 defines the request, the response, client authentication and error handling.

### Alternatives considered

- **The ID token is the assertion.** The provider adds the section 9.6 claims to the ID token it issues to the registry. This is simpler: one token and no extra endpoint. However, the ID token's audience is a client identifier rather than the registry, ID tokens need not carry `jti`, and providers whose identity products cannot add these claims to ID tokens could not take part.
- **A separate JWT pushed by the provider's back end.** The provider signs an assertion before it redirects the browser. To bind that assertion to the transaction, the provider must first fetch a nonce from the registry: an extra round trip, and a second pair of messages for both sides to build.

## 7. The code exchange

### Problem

Section 9.5 steps 11 and 12 say the registry returns a one-time code and the provider's back end exchanges it. The specification defines neither the endpoint nor the response, so the provider cannot know where to send the code or what it receives.

### Proposed text

The provider's back end exchanges the code at the registry's `tokenEndpoint`, authenticated as in section 2:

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

- The code MUST expire within 5 minutes and MUST be redeemable once, by the provider it was issued to, with the same `redirect_uri`.
- If a code is presented a second time, the registry MUST refuse it and SHOULD revoke the provider client issued for it, because the code may have been intercepted.
- Errors follow RFC 6749 section 5.2, for example `invalid_grant` for an unknown, used or expired code.

A successful response conforms to a new **provisioning token response** schema:

```json
{
  "tenantId": "acme",
  "organizationId": "urn:car:provider:provider.example:org:org-456",
  "allocation": { "allocationId": "...", "allocationType": "explicit-identifiers", "...": "the namespace allocation record (14.11.3)" },
  "client": {
    "clientId": "...",
    "tokenEndpointAuthMethod": "private_key_jwt",
    "tokenEndpoint": "https://registry.example/t/acme/oauth/token"
  },
  "endpoints": {
    "registration": "https://registry.example/t/acme/v1/registrations",
    "mcp": "https://registry.example/t/acme/mcp"
  }
}
```

When the provider client uses `private_key_jwt`, the response contains no secret. When it uses `client_secret_basic`, it contains `client.clientSecret` once. The transport binding of the `registration` endpoint stays registry-defined until open question 12 is settled.

### Schema changes

- **Provisioning metadata**: adds `tokenEndpoint` (required when `supported` is true).
- A new **provisioning token response** schema, which embeds the namespace allocation record.

## 8. Organization identifiers and namespace prefixes

### Problem

- **Organization identity.** The CAD's `organization.organizationId` must be a URI (section 8.5). The assertion's `organization_id` is the provider's own identifier, such as `org-456`, which section 9.3 says must not be treated as globally unique. A provider-hosted CAD cannot carry the identifier the provisioning used. This is open question 14.
- **Prefix matching.** Section 9.2 allows namespace-prefix allocations but defines no matching rule. Without one, registries can disagree about whether `urn:car:provider.example:acme` covers `urn:car:provider.example:acme2`. This is open question 15.

### Proposed text

**Provider-scoped organization identifiers.** The URI form of a provider's organization identifier is:

```text
urn:car:provider:<provider domain>:org:<organization_id>
```

The `<organization_id>` is percent-encoded where it contains characters outside the URN `NSS` grammar (RFC 8141). A provider-hosted CAD SHOULD use this form as `organization.organizationId`. The registry MUST check that a CAD submitted by a provider client either omits `organization` or uses this form with the organization of the client's allocation.

**Prefix matching.**

- A `namespacePrefix` MUST end with `:`, `/` or `-`, so that a prefix cannot match part of a word.
- An identifier is within a prefix allocation when it begins with the prefix under exact, case-sensitive string comparison and is longer than the prefix.
- Registries MUST NOT normalize identifiers before comparing them.
- Two prefixes overlap when either begins with the other.
- A registry MUST refuse an allocation that overlaps another tenant's allocation, and MUST refuse an explicit identifier that lies within another tenant's prefix.

## Provisioning metadata in 0.12

Combining the changes above, a registry's `/.well-known/car-provisioning` would read:

```json
{
  "specification": "CAR Provider Provisioning",
  "version": "0.12",
  "supported": true,
  "registryId": "https://registry.example",
  "provisioningEndpoint": "https://registry.example/provision",
  "callbackUri": "https://registry.example/provision/callback",
  "tokenEndpoint": "https://registry.example/provision/token",
  "providerRegistrationEndpoint": "https://registry.example/providers",
  "supportedAuthorizationProtocols": ["openid-connect"],
  "supportedVerificationMethods": ["dns-txt"],
  "supportedTokenEndpointAuthMethods": ["private_key_jwt"],
  "acceptedProviders": ["https://provider.example"],
  "documentationUri": "https://registry.example/docs/provider-provisioning"
}
```

`version` is defined as the version of the provider provisioning protocol, which is the CAR working draft that defines it.

## Compatibility

- **Ordinary registration, the CAD schema, discovery and CRP:** unchanged.
- **Provider provisioning:** this is an optional capability, and every change here is confined to it. The 0.12 provisioning metadata and provider registration record gain required properties, so a 0.11 metadata document does not validate against the 0.12 schema. That is expected between working drafts, and the 0.11 schemas stay published unchanged.
- **Security considerations:** sections 19.7 to 19.10 gain the explicit typing, single audience, `jti` retention, PKCE and code-replay requirements above.

## Questions for reviewers

1. Is OAuth 2.0 Token Exchange the right carrier for the assertion, or is one of the alternatives preferable?
2. Should `https-well-known` be required alongside `dns-txt`, for providers that cannot publish DNS records quickly?
3. Should `client_secret_basic` be removed, so that only `private_key_jwt` is allowed?
4. Is 300 seconds the right maximum life for an assertion, and 5 minutes for a code?
5. Should the provider registration request have a standard endpoint, rather than only standard content?
