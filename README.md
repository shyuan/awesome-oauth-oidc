# Awesome OAuth 2.0 and OpenID Connect

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> A curated list of resources for OAuth 2.0 and OpenID Connect (OIDC) — specifications, articles, books, playgrounds, and more.

## Contents

- [Site](#site)
- [Specification](#specification)
- [Article](#article)
- [Book](#book)
- [Server Implementation](#server-implementation)
- [Client Library](#client-library)
- [Tool](#tool)
- [Video](#video)
- [Social Media](#social-media)
- [Community](#community)

## Site
* [OAuth on Wikipedia](https://en.wikipedia.org/wiki/OAuth)
* [OAuth.net by Okta](https://oauth.net/)
* [OAuth.com by Okta](https://www.oauth.com/)
* [OpenID Connect Explained by Connect2id](https://connect2id.com/learn/openid-connect)
* [Connect2id Learn Portal](https://connect2id.com/learn)
* [OpenID Certification](https://openid.net/certification/)
* [oauth.tw（台灣正體中文）](https://oauth.tw/)

## Specification

### IETF RFC
* [The OAuth 2.0 Authorization Framework (RFC 6749)](https://datatracker.ietf.org/doc/html/rfc6749)
* [The OAuth 2.0 Authorization Framework: Bearer Token Usage (RFC 6750)](https://datatracker.ietf.org/doc/html/rfc6750)
* [OAuth 2.0 Threat Model and Security Considerations (RFC 6819)](https://datatracker.ietf.org/doc/html/rfc6819)
* [OAuth 2.0 Token Revocation (RFC 7009)](https://datatracker.ietf.org/doc/html/rfc7009)
* [WebFinger (RFC 7033)](https://datatracker.ietf.org/doc/html/rfc7033)
* [JSON Web Signature (JWS) (RFC 7515)](https://datatracker.ietf.org/doc/html/rfc7515)
* [JSON Web Encryption (JWE) (RFC 7516)](https://datatracker.ietf.org/doc/html/rfc7516)
* [JSON Web Key (JWK) (RFC 7517)](https://datatracker.ietf.org/doc/html/rfc7517)
* [JSON Web Algorithms (JWA) (RFC 7518)](https://datatracker.ietf.org/doc/html/rfc7518)
* [JSON Web Token (JWT) (RFC 7519)](https://datatracker.ietf.org/doc/html/rfc7519)
* [Examples of Protecting Content Using JSON Object Signing and Encryption (JOSE) (RFC 7520)](https://datatracker.ietf.org/doc/html/rfc7520)
* [Assertion Framework for OAuth 2.0 Client Authentication and Authorization Grants (RFC 7521)](https://datatracker.ietf.org/doc/html/rfc7521)
* [SAML 2.0 Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC 7522)](https://datatracker.ietf.org/doc/html/rfc7522)
* [JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC 7523)](https://datatracker.ietf.org/doc/html/rfc7523)
* [OAuth 2.0 Dynamic Client Registration Protocol (RFC 7591)](https://datatracker.ietf.org/doc/html/rfc7591)
* [OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592)](https://datatracker.ietf.org/doc/html/rfc7592)
* [Proof Key for Code Exchange by OAuth Public Clients (RFC 7636)](https://datatracker.ietf.org/doc/html/rfc7636)
* [JSON Web Key (JWK) Thumbprint (RFC 7638)](https://datatracker.ietf.org/doc/html/rfc7638)
* [OAuth 2.0 Token Introspection (RFC 7662)](https://datatracker.ietf.org/doc/html/rfc7662)
* [JSON Web Signature (JWS) Unencoded Payload Option (RFC 7797)](https://datatracker.ietf.org/doc/html/rfc7797)
* [Proof-of-Possession Key Semantics for JSON Web Tokens (JWTs) (RFC 7800)](https://datatracker.ietf.org/doc/html/rfc7800)
* [CFRG Elliptic Curve Diffie-Hellman (ECDH) and Signatures in JSON Object Signing and Encryption (JOSE) (RFC 8037)](https://datatracker.ietf.org/doc/html/rfc8037)
* [Authentication Method Reference Values (RFC 8176)](https://datatracker.ietf.org/doc/html/rfc8176)
* [OAuth 2.0 for Native Apps (RFC 8252)](https://datatracker.ietf.org/doc/html/rfc8252)
* [OAuth 2.0 Authorization Server Metadata (RFC 8414)](https://datatracker.ietf.org/doc/html/rfc8414)
* [Security Event Token (SET) (RFC 8417)](https://datatracker.ietf.org/doc/html/rfc8417)
* [Vectors of Trust (RFC 8485)](https://datatracker.ietf.org/doc/html/rfc8485)
* [OAuth 2.0 Device Authorization Grant (RFC 8628)](https://datatracker.ietf.org/doc/html/rfc8628)
* [OAuth 2.0 Token Exchange (RFC 8693)](https://datatracker.ietf.org/doc/html/rfc8693)
* [OAuth 2.0 Mutual TLS Client Authentication and Certificate-Bound Access Tokens (RFC 8705)](https://datatracker.ietf.org/doc/html/rfc8705)
* [Resource Indicators for OAuth 2.0 (RFC 8707)](https://datatracker.ietf.org/doc/html/rfc8707)
* [JSON Web Token Best Current Practices (RFC 8725)](https://datatracker.ietf.org/doc/html/rfc8725)
* [Push-Based Security Event Token (SET) Delivery Using HTTP (RFC 8935)](https://datatracker.ietf.org/doc/html/rfc8935)
* [Poll-Based Security Event Token (SET) Delivery Using HTTP (RFC 8936)](https://datatracker.ietf.org/doc/html/rfc8936)
* [JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens (RFC 9068)](https://datatracker.ietf.org/doc/html/rfc9068)
* [The OAuth 2.0 Authorization Framework: JWT-Secured Authorization Request (JAR) (RFC 9101)](https://datatracker.ietf.org/doc/html/rfc9101)
* [OAuth 2.0 Pushed Authorization Requests (RFC 9126)](https://datatracker.ietf.org/doc/html/rfc9126)
* [OAuth 2.0 Authorization Server Issuer Identification (RFC 9207)](https://datatracker.ietf.org/doc/html/rfc9207)
* [JWK Thumbprint URI (RFC 9278)](https://datatracker.ietf.org/doc/html/rfc9278)
* [OAuth 2.0 Rich Authorization Requests (RFC 9396)](https://datatracker.ietf.org/doc/html/rfc9396)
* [Client-Cert HTTP Header Field (RFC 9440)](https://datatracker.ietf.org/doc/html/rfc9440)
* [OAuth 2.0 Demonstrating Proof of Possession (DPoP) (RFC 9449)](https://datatracker.ietf.org/doc/html/rfc9449)
* [OAuth 2.0 Step Up Authentication Challenge Protocol (RFC 9470)](https://datatracker.ietf.org/doc/html/rfc9470)
* [Subject Identifiers for Security Event Tokens (RFC 9493)](https://datatracker.ietf.org/doc/html/rfc9493)
* [Best Current Practice for OAuth 2.0 Security (RFC 9700)](https://datatracker.ietf.org/doc/html/rfc9700)
* [JSON Web Token (JWT) Response for OAuth Token Introspection (RFC 9701)](https://datatracker.ietf.org/doc/html/rfc9701)
* [OAuth 2.0 Protected Resource Metadata (RFC 9728)](https://datatracker.ietf.org/doc/html/rfc9728)
* [Fully-Specified Algorithms for JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE) (RFC 9864)](https://datatracker.ietf.org/doc/html/rfc9864)
* [Selective Disclosure for JSON Web Tokens (SD-JWT) (RFC 9901)](https://datatracker.ietf.org/doc/html/rfc9901)
* [ML-DSA for JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE) (RFC 9964)](https://datatracker.ietf.org/doc/html/rfc9964)
* [System for Cross-Domain Identity Management (SCIM) Profile for Security Event Tokens (SETs) (RFC 9967)](https://datatracker.ietf.org/doc/html/rfc9967)
* [OAuth 2.0 for Browser-Based Applications (RFC 10017)](https://datatracker.ietf.org/doc/html/rfc10017)
* [Best Current Practice for Security of Cross-Device Flows (RFC 10027)](https://datatracker.ietf.org/doc/html/rfc10027)
* [Updates to OAuth 2.0 JSON Web Token (JWT) Client Authentication and Assertion-Based Authorization Grants (RFC 10070)](https://datatracker.ietf.org/doc/html/rfc10070)
* [OAuth Identity and Authorization Chaining Across Domains (RFC 10092)](https://datatracker.ietf.org/doc/html/rfc10092)
* [Token Status List (TSL) (RFC 10100)](https://datatracker.ietf.org/doc/html/rfc10100)

### IETF Draft
#### Active
* [Identity Assertion JWT Authorization Grant (draft-ietf-oauth-identity-assertion-authz-grant-06)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06)
* [OAuth 2.0 Attestation-Based Client Authentication (draft-ietf-oauth-attestation-based-client-auth-12)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-attestation-based-client-auth-12)
* [OAuth 2.0 for First-Party Applications (draft-ietf-oauth-first-party-apps-04)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-first-party-apps-04)
* [The OAuth 2.1 Authorization Framework (draft-ietf-oauth-v2-1-18)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-18)
* [OAuth Client ID Metadata Document (draft-ietf-oauth-client-id-metadata-document-03)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-03)
* [SD-JWT-based Verifiable Digital Credentials (draft-ietf-oauth-sd-jwt-vc-28)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-sd-jwt-vc-28)
* [Transaction Tokens (draft-ietf-oauth-transaction-tokens-11)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-transaction-tokens-11)
* [Updates to OAuth 2.0 Security Best Current Practice (draft-ietf-oauth-security-topics-update-03)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics-update-03)

#### Expired & archived
* [Reciprocal OAuth (draft-ietf-oauth-reciprocal-04)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-reciprocal-04)
* [OAuth 2.0 Token Binding (draft-ietf-oauth-token-binding-08)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-token-binding-08)
* [OAuth 2.0 Incremental Authorization (draft-ietf-oauth-incremental-authz-04)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-incremental-authz-04)

### OpenID Connect
* [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
* [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
* [OpenID Connect Dynamic Client Registration 1.0](https://openid.net/specs/openid-connect-registration-1_0.html)
* [OAuth 2.0 Multiple Response Types](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html)
* [OAuth 2.0 Form Post Response Mode](https://openid.net/specs/oauth-v2-form-post-response-mode-1_0.html)
* [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
* [OpenID Connect Session Management 1.0](https://openid.net/specs/openid-connect-session-1_0.html)
* [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html)
* [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html)
* [OpenID Connect Federation 1.0](https://openid.net/specs/openid-connect-federation-1_0.html)
* [OpenID Connect for Identity Assurance 1.0](https://openid.net/specs/openid-connect-4-identity-assurance-1_0.html)

### CIBA
* [OpenID Connect CIBA Flow - Core 1.0](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html)

### FAPI
* [FAPI 2.0 Security Profile](https://openid.net/specs/fapi-security-profile-2_0.html)
* [FAPI 2.0 Message Signing](https://openid.net/specs/fapi-2_0-message-signing.html)
* [FAPI 2.0 Attacker Model](https://openid.net/specs/fapi-2_0-attacker-model.html)
* [JWT Secured Authorization Response Mode (JARM)](https://openid.net/specs/oauth-v2-jarm.html)
* [Grant Management for OAuth 2.0](https://openid.net/specs/fapi-grant-management.html)

### Shared Signals
* [Shared Signals Framework 1.0](https://openid.net/specs/openid-sharedsignals-framework-1_0.html)
* [RISC Profile 1.0](https://openid.net/specs/openid-risc-profile-specification-1_0.html)
* [CAEP Specification 1.0](https://openid.net/specs/openid-caep-specification-1_0.html)

### Verifiable Credentials
* [OpenID for Verifiable Credential Issuance (OID4VCI)](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html)
* [OpenID for Verifiable Presentations (OID4VP)](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html)
* [Self-Issued OpenID Provider v2 (SIOPv2)](https://openid.net/specs/openid-connect-self-issued-v2-1_0.html)

## Article
* OAuth 2.0 系列文 by [Yucheng Chuang](https://x.com/yorkxin)
    * [(1) 世界觀](https://blog.yorkxin.org/posts/oauth2-1-introduction/)
    * [(2) Client 的註冊與認證](https://blog.yorkxin.org/posts/oauth2-2-cilent-registration/)
    * [(3) Endpoints 的規格](https://blog.yorkxin.org/posts/oauth2-3-endpoints/)
    * [(4.1) Authorization Code Grant Flow 細節](https://blog.yorkxin.org/posts/oauth2-4-1-auth-code-grant-flow)
    * [(4.2) Implicit Grant Flow 細節](https://blog.yorkxin.org/posts/oauth2-4-2-implicit-grant-flow)
    * [(4.3) Resource Owner Credentials Grant Flow 細節](https://blog.yorkxin.org/posts/oauth2-4-3-resource-owner-credentials-grant-flow)
    * [(4.4) Client Credentials Grant Flow 細節](https://blog.yorkxin.org/posts/oauth2-4-4-client-credentials-grant-flow)
    * [(5) 核發與換發 Access Token](https://blog.yorkxin.org/posts/oauth2-5-issuing-tokens)
    * [(6) Bearer Token 的使用方法](https://blog.yorkxin.org/posts/oauth2-6-bearer-token)
    * [(7) 安全性問題](https://blog.yorkxin.org/posts/oauth2-7-security-considerations)
    * [各大網站 OAuth 2.0 實作差異](https://blog.yorkxin.org/posts/oauth2-implementation-differences-among-famous-sites)
* [OAuth 2 Simplified by Aaron Parecki](https://aaronparecki.com/oauth-2-simplified/)
* [理解OAuth 2.0 by 阮一峰](https://www.ruanyifeng.com/blog/2014/05/oauth_2_0.html)
* [帮你深入理解OAuth2.0协议](https://blog.csdn.net/seccloud/article/details/8192707)
* [What's OAuth2 Anyway? by Roman Glushko](https://www.romaglushko.com/blog/whats-aouth2/)
* [How OpenID Connect Works by OpenID Foundation](https://openid.net/developers/how-connect-works/)
* [OpenID Connect (OAuth.com) by Aaron Parecki](https://www.oauth.com/oauth2-servers/openid-connect/)
* [GitHub Actions OIDC – Non-Human Identities and Secretless Authentication](https://eparon.me/posts/2026-02-28-oidc-gh-actions-p1/)
* [Secret-less authentication towards APIs with GitHub Actions OIDC and Envoy Proxy](https://eparon.me/posts/2026-03-24-oidc-gh-actions-p2/)

## Book
* [OAuth 2 in Action](https://www.manning.com/books/oauth-2-in-action)
* [Getting Started with OAuth 2.0 - Programming Clients for Secure Web API Authorization and Authentication](https://www.oreilly.com/library/view/~/9781449317843/)
* [Identity and Data Security for Web Development - Best Practices](https://www.oreilly.com/library/view/~/9781491937006/)
* [OAuth 2.0 – Getting Started in Web-API Security](https://api-university.com/books/oauth-2-0-book/)
* [OpenID Connect入門 ―アプリケーション開発者のための実践技術解説](https://gihyo.jp/book/2026/978-4-297-15456-1)

## Server Implementation
* [Keycloak](https://www.keycloak.org/) - Open-source IAM by Red Hat, supports OAuth 2.0, OIDC, and SAML 2.0 (Java)
* [Ory Hydra](https://github.com/ory/hydra) - Headless, cloud-native OAuth 2.0 and OIDC server, OpenID Certified (Go)
* [Dex](https://github.com/dexidp/dex) - Federated OIDC provider by CNCF, widely used in the Kubernetes ecosystem (Go)
* [Authentik](https://goauthentik.io/) - Self-hosted identity provider supporting OAuth 2.0, OIDC, SAML, SCIM, and LDAP (Python/Go)
* [Authelia](https://www.authelia.com/) - Authentication and SSO server with OIDC Identity Provider support (Go)
* [node-oidc-provider](https://github.com/panva/node-oidc-provider) - Certified OpenID Connect provider for Node.js (JavaScript)
* [Spring Security Authorization Server](https://docs.spring.io/spring-security/reference/servlet/oauth2/authorization-server/index.html) - OAuth 2.0 and OIDC Authorization Server support, merged into Spring Security 7.0 from the former [Spring Authorization Server](https://spring.io/blog/2025/09/11/spring-authorization-server-moving-to-spring-security-7-0) project (Java)
* [OpenIddict](https://github.com/openiddict/openiddict-core) - Flexible open-source OIDC server for ASP.NET Core (.NET)
* [ZITADEL](https://zitadel.com/) - Cloud-native identity management with OAuth 2.0 and OIDC (Go)
* [Logto](https://logto.io/) - Developer-friendly, open-source Auth0 alternative with OIDC support (TypeScript)
* [Casdoor](https://casdoor.ai/) - UI-first IAM platform supporting OAuth 2.0, OIDC, SAML, CAS, and more (Go)
* [Authagonal](https://github.com/authagonal/authagonal) - Self-hosted OAuth 2.0, OIDC, and SAML 2.0 authentication server, deployable as a Docker image or embedded as an ASP.NET Core library (.NET)
* [Abblix OIDC Server](https://github.com/Abblix/Oidc.Server) - OpenID Certified OAuth 2.0 and OpenID Connect server library for ASP.NET Core (.NET)
* [Pocket ID](https://github.com/pocket-id/pocket-id) - Simple, passkey-only OpenID Connect provider, OpenID Certified (Go)
* [OpenAuth](https://github.com/anomalyco/openauth) - Universal, standards-based OAuth 2.0 auth provider by the OpenCode (SST) team, deployable standalone or embedded on Node.js, Bun, AWS Lambda, or Cloudflare Workers; in beta (TypeScript)
* [Forseti](https://github.com/franzos/forseti) - Self-hosted OAuth 2.0 and OIDC server with MFA, passkeys and an admin console, standalone or in front of Ory Kratos and Hydra; multiple organizations and SAML SSO require a commercial license (Rust)

## Client Library

### Go
* [golang.org/x/oauth2](https://github.com/golang/oauth2) - Official Go OAuth 2.0 client library
* [go-oidc](https://github.com/coreos/go-oidc) - OpenID Connect support for Go, built on golang.org/x/oauth2

### JavaScript / TypeScript
* [openid-client](https://github.com/panva/openid-client) - Certified OpenID Connect Relying Party for Node.js
* [jose](https://github.com/panva/jose) - Universal JavaScript module for JWS, JWE, JWT, JWK, and JWKS
* [passport](https://github.com/jaredhanson/passport) - Authentication middleware for Node.js with OAuth 2.0 / OIDC strategies
* [arctic](https://github.com/pilcrowonpaper/arctic) - OAuth 2.0 provider helpers for 50+ providers with minimal abstraction
* [Better Auth](https://github.com/better-auth/better-auth) - Framework-agnostic authentication framework with social OAuth sign-in and an OAuth 2.1 provider plugin
* [Auth.js (NextAuth.js)](https://github.com/nextauthjs/next-auth) - Authentication library for Next.js and other frameworks with built-in OAuth / OIDC providers, now part of [Better Auth](https://better-auth.com/blog/authjs-joins-better-auth)

### Python
* [Authlib](https://github.com/authlib/authlib) - OAuth and OIDC client/server library for Flask, Django, FastAPI, and more
* [OAuthLib](https://github.com/oauthlib/oauthlib) - Generic, spec-compliant OAuth request-signing logic
* [requests-oauthlib](https://github.com/requests/requests-oauthlib) - OAuth support for Python `requests`, built on OAuthLib
* [PyJWT](https://github.com/jpadilla/pyjwt) - JSON Web Token encoding and decoding
* [polaris-oid4vp](https://github.com/EgorKhaklin/polaris-id/tree/main/packages/polaris-oid4vp) - OpenID4VP 1.0 + HAIP 1.0 verifier (SD-JWT VC), on the [OpenID Foundation's certified list](https://openid.net/certification/certified-oid4vp-haip-final/)

### Java
* [Nimbus JOSE + JWT](https://connect2id.com/products/nimbus-jose-jwt) - Popular Java library for JOSE and JWT
* [Nimbus OAuth 2.0 SDK](https://connect2id.com/products/nimbus-oauth-openid-connect-sdk) - Comprehensive OAuth 2.0 and OpenID Connect SDK
* [ScribeJava](https://github.com/scribejava/scribejava) - Simple OAuth 1.0 / 2.0 client library

### Rust
* [oauth2-rs](https://github.com/ramosbugs/oauth2-rs) - Extensible, strongly-typed OAuth 2.0 client
* [openidconnect-rs](https://github.com/ramosbugs/openidconnect-rs) - OpenID Connect library built on oauth2-rs

### .NET
* [Duende IdentityServer](https://github.com/DuendeSoftware/products) - OAuth 2.0 and OIDC framework for ASP.NET Core (free for dev/OSS)
* [Microsoft.Identity.Web](https://github.com/AzureAD/microsoft-identity-web) - Microsoft Identity integration for ASP.NET Core

### PHP
* [league/oauth2-server](https://github.com/thephpleague/oauth2-server) - Standards-compliant OAuth 2.0 authorization server
* [league/oauth2-client](https://github.com/thephpleague/oauth2-client) - OAuth 2.0 client library

### Ruby
* [Doorkeeper](https://github.com/doorkeeper-gem/doorkeeper) - OAuth 2.0 provider for Ruby on Rails
* [OmniAuth](https://github.com/omniauth/omniauth) - Multi-provider authentication framework

### Mobile
* [AppAuth (iOS)](https://github.com/openid/AppAuth-iOS) - OpenID Certified OIDC/OAuth 2.0 SDK for iOS, following RFC 8252 best practices
* [AppAuth (Android)](https://github.com/openid/AppAuth-Android) - OpenID Certified OIDC/OAuth 2.0 SDK for Android, following RFC 8252 best practices

### Other
* [mod_auth_openidc](https://github.com/OpenIDC/mod_auth_openidc) - OpenID Certified OIDC Relying Party module for Apache HTTP Server

## Tool

### Playground
* [OAUTH.TOOLS](https://oauth.tools/) - Interactive OAuth/OIDC playground by Curity
* [Google OAuth 2.0 Playground](https://developers.google.com/oauthplayground/)
* [OIDC Playground](https://oidc-playground.compile7.org/)
* [OIDC Debugger](https://oidcdebugger.com/) - Web-based tool for testing OIDC authorization requests
* [OpenID Connect Conformance Suite](https://openid.net/certification/about-conformance-suite/) - Official OIDC provider conformance test suite
* [IAMDevBox PKCE Generator](https://www.iamdevbox.com/tools/pkce-generator/) - Online PKCE code_verifier and code_challenge generator with S256/plain support
* [Mockatoo](https://mockatoo.globalunderdog.com/) - Hosted mock OAuth 2.0 / OIDC provider that imitates Google, Microsoft, GitHub, Apple and four other providers, for testing sign-in locally and in CI

### JWT
* [jwt.io](https://jwt.io/) - JWT debugger and library directory by Auth0
* [jwt.ms](https://jwt.ms/) - JWT decoder by Microsoft
* [token.dev](https://token.dev/) - Modern JWT debugger with a clean interface
* [mkjwk.org](https://mkjwk.org/) - JSON Web Key (JWK) generator
* [jwt-cli](https://github.com/mike-engel/jwt-cli) - Command-line JWT decoder/encoder (Rust)
* [IAMDevBox JWT Decoder](https://www.iamdevbox.com/tools/jwt-decode/) - Browser-based JWT decoder with header/payload/signature analysis
* [Stackiox JWKS Decoder](https://stackiox.com/jwks-decoder/) - Browser-based JWK/JWKS inspector showing kid, alg, curve, RSA key size and RFC 7638 thumbprint, with public key to PEM conversion

### CLI
* [oauth2c](https://github.com/SecureAuthCorp/oauth2c) - Command-line OAuth 2.0 client supporting all grant types, PKCE, DPoP, mTLS
* [step-cli](https://github.com/smallstep/cli) - CLI for certificates, tokens, and OIDC flows

## Video
* [OAuth 2.0 and OpenID Connect (in plain English) by Nate Barbettini](https://www.youtube.com/watch?v=996OiexHze0)
* [An Illustrated Guide to OAuth and OpenID Connect by OktaDev](https://www.youtube.com/watch?v=t18YB3xDfXI)
* [The Nuts and Bolts of OAuth 2.0 by Aaron Parecki](https://www.youtube.com/watch?v=CPbvxxslDTU)
* [Identity, Authentication + OAuth = OpenID Connect by Dominick Baier](https://www.youtube.com/watch?v=Kb56GzQ2pSk)

## Social Media
* [OAuth 2.0 Explained by Alex Xu (ByteByteGo)](https://x.com/alexxubyte/status/1696180531266715815)

## Community
* [IETF OAuth Working Group Mailing List](https://mailarchive.ietf.org/arch/browse/oauth/) - Where OAuth specifications are discussed and developed
* [OpenID Foundation](https://openid.net/foundation/) - Organization behind OpenID Connect standards and certification
* [Identiverse](https://identiverse.com/) - Premier annual conference on digital identity
