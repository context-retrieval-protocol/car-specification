# Working Draft 0.12

**Date:** 27 December 2026\
**Previous draft:** [Working Draft 0.11](working-draft-0.11.md) (27 December 2026)\
**Adopts:** [Proposal 0001: Provider provisioning protocol](../proposals/0001-provider-provisioning-protocol.md)\
**Status:** Working draft, open for review. Not a released version.

Working Draft 0.11 defined the parties, records and steps of provider provisioning, but not the messages between a CA Provider and a registry. Working Draft 0.12 defines those messages, so that independent providers and registries can provision with each other. It uses existing OAuth 2.0 and OpenID Connect mechanisms wherever one fits.

Provider provisioning remains an optional registry capability. Ordinary registration, the CAD, discovery and CRP are unchanged.

## Normative additions

- **Provider registration request and response** (section 9.1; schemas 14.11.5 and 14.11.6): what a provider submits, the `providerId` the registry assigns (`https://<domain>` recommended), and the challenge it answers with.
- **Provider domain verification** (section 9.2): the `dns-txt` method, required, at `_car-provider-challenge.<domain>`; the `https-well-known` method, optional. A challenge value has at least 128 bits of randomness. A provider stays `pending`, and cannot provision, until the challenge is met.
- **Provider authentication** (section 9.3): a provider's back end authenticates with OAuth 2.0 client authentication, with `private_key_jwt` required of registries and recommended to providers, and `client_secret_basic` permitted. The provider registers each registry as an OpenID Connect client at its issuer. The registry signs administrators in with the authorization code flow, PKCE (`S256`) and a `nonce`.
- **Namespace prefix matching** (section 9.4): a prefix ends with `:`, `/` or `-`; matching is exact and case-sensitive, without normalization; two prefixes overlap when either begins with the other.
- **Provider-scoped organization identifiers** (section 9.5): the URI form `urn:car:provider:<provider domain>:org:<organization_id>`. A provider-hosted CAD should use it as `organization.organizationId`, and a registry checks it against the provider client's allocation.
- **Registry identifier and metadata** (sections 9.6 and 14.11.1): `registryId`, required, is the audience of every provisioning assertion. When provisioning is supported, the metadata also gives `callbackUri`, `tokenEndpoint`, `supportedVerificationMethods` and `supportedTokenEndpointAuthMethods`; it may give `providerRegistrationEndpoint`. `version` is defined as the provider provisioning protocol version.
- **Start request and result** (section 9.8): the `provider_id`, `return_uri` and `state` parameters, and the result as `code` or one of four `error` values.
- **Obtaining the provisioning assertion** (section 9.9): OAuth 2.0 Token Exchange (RFC 8693) at the provider's provisioning assertion endpoint, exchanging the administrator's ID token. The assertion is typed `car-provisioning+jwt` and asymmetrically signed. Its `aud` is the single `registryId`, its life is at most 300 seconds, and its `iss`, `sub` and `nonce` equal the ID token's. The registry's eight checks are listed, including remembering each `jti` until expiry.
- **Code exchange** (section 9.10; schema 14.11.7): the request at `tokenEndpoint`, a code life of at most 5 minutes, refusal of a reused code (with revocation of the client issued for it recommended), and the provisioning token response.
- **Provisioning assertion claims schema** (section 14.11.4): the claim profile becomes a JSON Schema.
- **Security considerations** (sections 19.7, 19.8 and 19.10): the client authentication methods, explicit typing, the algorithm policy, the single audience, `jti` retention, `sub` and `nonce` matching, PKCE, and code replay.
- **Conformance** (section 20.4): a CA Provider uses the start request, issues assertions through token exchange, registers each registry as an OpenID Connect client, and identifies served organizations in the section 9.5 form.

## Normative changes

- **Provisioning metadata** (14.11.1): `registryId` is required. `callbackUri`, `tokenEndpoint`, `supportedVerificationMethods` and `supportedTokenEndpointAuthMethods` are required when `supported` is true. A 0.11 metadata document does not validate against the 0.12 schema.
- **Provider registration record** (14.11.2): `provisioningAssertionEndpoint`, `registryClientId`, `administratorRoles` and `tokenEndpointAuthMethod` are required. `verificationMethod` is limited to `dns-txt` and `https-well-known`, and `contacts` is added.
- **Namespace allocation record** (14.11.3): `namespacePrefix` must end with `:`, `/` or `-`.
- **Provisioning assertion** (9.9): `aud` is the registry's `registryId` as a single string, `role` is a single string, and `exp` is at most 300 seconds after `iat`.
- **Schema identifiers** move from `0.11` to `0.12`. The CAD and registry-operation schemas are otherwise identical to 0.11. The 0.10 and 0.11 schemas and examples stay in this repository unchanged.

## Normative removals

None.

## Other changes

- **Section 9 is renumbered:** 9.1 Provider Identity and Registration; 9.2 Provider Domain Verification (new); 9.3 Provider Authentication (new); 9.4 Provider Namespace Allocation (was 9.2); 9.5 Provider and Organization Relationship (was 9.3); 9.6 Provider Provisioning Discovery Metadata (was 9.4); 9.7 Administrator-Authorized Provisioning Flow (was 9.5), now with a sequence diagram; 9.8 Provisioning Start Request and Result (new); 9.9 Provisioning Assertion (was 9.6); 9.10 Code Exchange (new); 9.11 to 9.14 (were 9.7 to 9.10). Cross-references are updated.
- **Open design questions** (section 21):
  - 13, *Provider assertion profile*, is answered by section 9.9, and 15, *Provider namespace syntax*, by section 9.4; both are removed.
  - *Provider organization identity*, now 13, stays open. The section 9.5 form gives a provider's own identifier a URI, but it is not the interoperable organization identity the question asks about.
  - 14, *Provider registration endpoint*, is added: whether to standardize the delivery channel of a provider registration request.
- **The section 8.6 CAD example** identifies its organization in the section 9.5 form, and section 8.2 points to it.

## Files

| Added | |
| --- | --- |
| [`schemas/cad/0.12/`](../schemas/cad/0.12/), [`schemas/car/0.12/`](../schemas/car/0.12/) | 0.12 CAD and registry schemas |
| [`schemas/provider-provisioning/0.12/`](../schemas/provider-provisioning/0.12/) | Seven provider provisioning schemas (section 14.11), three of them new |
| [`examples/cad/0.12/`](../examples/cad/0.12/), [`examples/car/0.12/`](../examples/car/0.12/), [`examples/provider-provisioning/0.12/`](../examples/provider-provisioning/0.12/) | One example for each 0.12 schema |
