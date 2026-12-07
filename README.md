# Alchemy

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Alchemy is a Web3 developer platform offering blockchain JSON-RPC, Data APIs (NFT, Token, Transfers, Portfolio, Prices, Webhooks/Notify, Simulation), Smart Wallets / Account Abstraction (Bundler, Gas Manager), and dedicated Rollup infrastructure across 50+ chains including Ethereum, Polygon, Arbitrum, Optimism, Base, and Solana.

**Areas:** Web3 · Blockchain · RPC · NFT · Indexing · Account Abstraction · Real-Time · Ethereum

## Alchemy on APIs.io

Everything profiled for Alchemy is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/alchemy/](https://apis.io/providers/alchemy/)** — or go straight to one of the APIs or properties below.

### APIs (15)

- [Alchemy Node API (JSON-RPC)](https://apis.io/apis/alchemy/node-rpc/) — Multi-chain JSON-RPC over HTTPS and WebSockets covering standard eth_*, solana, and other chain methods, plus Alchemy-enhanced subscriptions…
- [Alchemy NFT API](https://apis.io/apis/alchemy/nft-api/) — REST endpoints for NFT ownership, metadata, floor price, sales, contract metadata, and transfers across EVM chains and Solana.
- [Alchemy Transfers API](https://apis.io/apis/alchemy/transfers-api/) — REST endpoints for paginated address-level transfer history (external, internal, ERC-20, ERC-721, ERC-1155).
- [Alchemy Portfolio API](https://apis.io/apis/alchemy/portfolio-api/) — REST endpoints aggregating multi-chain wallet balances, NFTs, and tokens in a single call.
- [Alchemy Prices API](https://apis.io/apis/alchemy/prices-api/) — REST endpoints for token spot and historical pricing.
- [Alchemy Webhooks (Notify)](https://apis.io/apis/alchemy/webhooks-notify/) — REST API for managing webhook subscriptions (mined / dropped transactions, address activity, NFT activity, custom).
- [Alchemy Bundler API (ERC-4337)](https://apis.io/apis/alchemy/bundler/) — JSON-RPC bundler endpoints for ERC-4337 user operations (eth_sendUserOperation, eth_estimateUserOperationGas, alchemy_*).
- [Alchemy Simulation API](https://apis.io/apis/alchemy/simulation-api/) — REST/JSON-RPC API for simulating transactions and asset changes before broadcasting.
- [Alchemy Paymaster API](https://apis.io/apis/alchemy/alchemy-paymaster-api/) — Sponsor user operations via ERC-4337 paymaster endpoints.
- [Alchemy Policies API](https://apis.io/apis/alchemy/alchemy-policies-api/) — Create and manage gas sponsorship policies.
- [Alchemy Token Balances API](https://apis.io/apis/alchemy/alchemy-token-balances-api/) — Retrieve ERC-20 token balances for wallet addresses.
- [Alchemy Token Metadata API](https://apis.io/apis/alchemy/alchemy-token-metadata-api/) — Retrieve metadata for ERC-20 tokens.
- [Alchemy Content API](https://apis.io/apis/alchemy/alchemy-content-api/) — Markdown twins and machine-readable indexes of the site's content.
- [Alchemy Faucets API](https://apis.io/apis/alchemy/alchemy-faucets-api/) — Testnet faucet: request funds and follow the resulting transaction.
- [Alchemy Site API](https://apis.io/apis/alchemy/alchemy-site-api/) — Endpoints backing the website itself.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Alchemy WebSocket Subscription API](https://apis.io/asyncapis/alchemy/alchemy-asyncapi/)
- [Alchemy Webhooks](https://apis.io/asyncapis/alchemy/alchemy-webhooks/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [/](https://apis.io/channels/alchemy/untitled/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [alchemy](https://apis.io/servers/alchemy/alchemy/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Alchemy Agentic Access](https://apis.io/agentic-access/alchemy/alchemy-agentic-access/)

#### JSON Schema (28)

The data models the API reads and writes.

- [Asset Transfers Response](https://apis.io/schemas/alchemy/alchemy-asset-transfers-response/)
- [Create Policy Request](https://apis.io/schemas/alchemy/alchemy-create-policy-request/)
- [FaucetSendRequest](https://apis.io/schemas/alchemy/alchemy-faucet-send-request/)
- [FaucetSendSuccess](https://apis.io/schemas/alchemy/alchemy-faucet-send-success/)
- [FaucetTransactionStatus](https://apis.io/schemas/alchemy/alchemy-faucet-transaction-status/)
- [Create Policy Request](https://apis.io/schemas/alchemy/alchemy-gas-manager-api-create-policy-request/)
- [Gas Manager Policy](https://apis.io/schemas/alchemy/alchemy-gas-manager-api-policy/)
- [Policy List Response](https://apis.io/schemas/alchemy/alchemy-gas-manager-api-policy-list-response/)
- [Sponsor User Operation Request](https://apis.io/schemas/alchemy/alchemy-gas-manager-api-sponsor-user-operation-request/)
- [Sponsor User Operation Response](https://apis.io/schemas/alchemy/alchemy-gas-manager-api-sponsor-user-operation-response/)
- [Sponsor User Operation Result](https://apis.io/schemas/alchemy/alchemy-gas-manager-api-sponsor-user-operation-result/)
- [JSON-RPC Request](https://apis.io/schemas/alchemy/alchemy-json-rpc-request/)
- [Gas Manager Policy](https://apis.io/schemas/alchemy/alchemy-policy/)
- [Policy List Response](https://apis.io/schemas/alchemy/alchemy-policy-list-response/)
- [SearchGroup](https://apis.io/schemas/alchemy/alchemy-search-group/)
- [Sponsor User Operation Request](https://apis.io/schemas/alchemy/alchemy-sponsor-user-operation-request/)
- [Sponsor User Operation Response](https://apis.io/schemas/alchemy/alchemy-sponsor-user-operation-response/)
- [Token Balance](https://apis.io/schemas/alchemy/alchemy-token-api-token-balance/)
- [Token Balances Response](https://apis.io/schemas/alchemy/alchemy-token-api-token-balances-response/)
- [Token Balances Result](https://apis.io/schemas/alchemy/alchemy-token-api-token-balances-result/)
- [Token Metadata](https://apis.io/schemas/alchemy/alchemy-token-api-token-metadata/)
- [Token Metadata Response](https://apis.io/schemas/alchemy/alchemy-token-api-token-metadata-response/)
- [Token Balances Response](https://apis.io/schemas/alchemy/alchemy-token-balances-response/)
- [Token Metadata Response](https://apis.io/schemas/alchemy/alchemy-token-metadata-response/)
- [Asset Transfer](https://apis.io/schemas/alchemy/alchemy-transfers-api-asset-transfer/)
- …and 3 more published on APIs.io

#### JSON Structure (15)

Data models expressed in JSON Structure.

- [Alchemy Gas Manager Api Create Policy Request Structure](https://apis.io/json-structure/alchemy/alchemy-gas-manager-api-create-policy-request-structure/)
- [Alchemy Gas Manager Api Policy List Response Structure](https://apis.io/json-structure/alchemy/alchemy-gas-manager-api-policy-list-response-structure/)
- [Alchemy Gas Manager Api Policy Structure](https://apis.io/json-structure/alchemy/alchemy-gas-manager-api-policy-structure/)
- [Alchemy Gas Manager Api Sponsor User Operation Request Structure](https://apis.io/json-structure/alchemy/alchemy-gas-manager-api-sponsor-user-operation-request-structure/)
- [Alchemy Gas Manager Api Sponsor User Operation Response Structure](https://apis.io/json-structure/alchemy/alchemy-gas-manager-api-sponsor-user-operation-response-structure/)
- [Alchemy Gas Manager Api Sponsor User Operation Result Structure](https://apis.io/json-structure/alchemy/alchemy-gas-manager-api-sponsor-user-operation-result-structure/)
- [Alchemy Token Api Token Balance Structure](https://apis.io/json-structure/alchemy/alchemy-token-api-token-balance-structure/)
- [Alchemy Token Api Token Balances Response Structure](https://apis.io/json-structure/alchemy/alchemy-token-api-token-balances-response-structure/)
- [Alchemy Token Api Token Balances Result Structure](https://apis.io/json-structure/alchemy/alchemy-token-api-token-balances-result-structure/)
- [Alchemy Token Api Token Metadata Response Structure](https://apis.io/json-structure/alchemy/alchemy-token-api-token-metadata-response-structure/)
- [Alchemy Token Api Token Metadata Structure](https://apis.io/json-structure/alchemy/alchemy-token-api-token-metadata-structure/)
- [Alchemy Transfers Api Asset Transfer Structure](https://apis.io/json-structure/alchemy/alchemy-transfers-api-asset-transfer-structure/)
- [Alchemy Transfers Api Asset Transfers Response Structure](https://apis.io/json-structure/alchemy/alchemy-transfers-api-asset-transfers-response-structure/)
- [Alchemy Transfers Api Asset Transfers Result Structure](https://apis.io/json-structure/alchemy/alchemy-transfers-api-asset-transfers-result-structure/)
- [Alchemy Transfers Api Transfer Metadata Structure](https://apis.io/json-structure/alchemy/alchemy-transfers-api-transfer-metadata-structure/)

#### JSON-LD (4)

Linked-data contexts for the provider's vocabulary.

- [Alchemy Context](https://apis.io/jsonld/alchemy/alchemy-context/)
- [Alchemy Gas Manager Api Context](https://apis.io/jsonld/alchemy/alchemy-gas-manager-api-context/)
- [Alchemy Token Api Context](https://apis.io/jsonld/alchemy/alchemy-token-api-context/)
- [Alchemy Transfers Api Context](https://apis.io/jsonld/alchemy/alchemy-transfers-api-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Alchemy Vocabulary](https://apis.io/vocabularies/alchemy/alchemy-vocabulary/)

#### Examples (15)

Example requests and responses.

- [Alchemy Gas Manager Api Create Policy Request Example](https://apis.io/examples/alchemy/alchemy-gas-manager-api-create-policy-request-example/)
- [Alchemy Gas Manager Api Policy Example](https://apis.io/examples/alchemy/alchemy-gas-manager-api-policy-example/)
- [Alchemy Gas Manager Api Policy List Response Example](https://apis.io/examples/alchemy/alchemy-gas-manager-api-policy-list-response-example/)
- [Alchemy Gas Manager Api Sponsor User Operation Request Example](https://apis.io/examples/alchemy/alchemy-gas-manager-api-sponsor-user-operation-request-example/)
- [Alchemy Gas Manager Api Sponsor User Operation Response Example](https://apis.io/examples/alchemy/alchemy-gas-manager-api-sponsor-user-operation-response-example/)
- [Alchemy Gas Manager Api Sponsor User Operation Result Example](https://apis.io/examples/alchemy/alchemy-gas-manager-api-sponsor-user-operation-result-example/)
- [Alchemy Token Api Token Balance Example](https://apis.io/examples/alchemy/alchemy-token-api-token-balance-example/)
- [Alchemy Token Api Token Balances Response Example](https://apis.io/examples/alchemy/alchemy-token-api-token-balances-response-example/)
- [Alchemy Token Api Token Balances Result Example](https://apis.io/examples/alchemy/alchemy-token-api-token-balances-result-example/)
- [Alchemy Token Api Token Metadata Example](https://apis.io/examples/alchemy/alchemy-token-api-token-metadata-example/)
- [Alchemy Token Api Token Metadata Response Example](https://apis.io/examples/alchemy/alchemy-token-api-token-metadata-response-example/)
- [Alchemy Transfers Api Asset Transfer Example](https://apis.io/examples/alchemy/alchemy-transfers-api-asset-transfer-example/)
- [Alchemy Transfers Api Asset Transfers Response Example](https://apis.io/examples/alchemy/alchemy-transfers-api-asset-transfers-response-example/)
- [Alchemy Transfers Api Asset Transfers Result Example](https://apis.io/examples/alchemy/alchemy-transfers-api-asset-transfers-result-example/)
- [Alchemy Transfers Api Transfer Metadata Example](https://apis.io/examples/alchemy/alchemy-transfers-api-transfer-metadata-example/)

#### Collections (7)

Postman and Open Collection request collections.

- [Alchemy Gas Manager API](https://apis.io/collections/alchemy/open-alchemy-gas-manager-api/)
- [Alchemy Gas Manager Paymaster API](https://apis.io/collections/alchemy/open-alchemy-paymaster-api/)
- [Alchemy Gas Manager Paymaster Policies API](https://apis.io/collections/alchemy/open-alchemy-policies-api/)
- [Alchemy Token API](https://apis.io/collections/alchemy/open-alchemy-token-api/)
- [Alchemy Gas Manager Paymaster Token Balances API](https://apis.io/collections/alchemy/open-alchemy-token-balances-api/)
- [Alchemy Gas Manager Paymaster Token Metadata API](https://apis.io/collections/alchemy/open-alchemy-token-metadata-api/)
- [Alchemy Gas Manager Paymaster Transfers API](https://apis.io/collections/alchemy/open-alchemy-transfers-api/)

#### Overlays (8)

OpenAPI overlays, including conversational phrasing for each operation.

- [Alchemy Content Api Phrasing Overlay](https://apis.io/overlays/alchemy/alchemy-content-api-phrasing-overlay/)
- [Alchemy Faucets Api Phrasing Overlay](https://apis.io/overlays/alchemy/alchemy-faucets-api-phrasing-overlay/)
- [Alchemy Paymaster Api Phrasing Overlay](https://apis.io/overlays/alchemy/alchemy-paymaster-api-phrasing-overlay/)
- [Alchemy Policies Api Phrasing Overlay](https://apis.io/overlays/alchemy/alchemy-policies-api-phrasing-overlay/)
- [Alchemy Site Api Phrasing Overlay](https://apis.io/overlays/alchemy/alchemy-site-api-phrasing-overlay/)
- [Alchemy Token Balances Api Phrasing Overlay](https://apis.io/overlays/alchemy/alchemy-token-balances-api-phrasing-overlay/)
- [Alchemy Token Metadata Api Phrasing Overlay](https://apis.io/overlays/alchemy/alchemy-token-metadata-api-phrasing-overlay/)
- [Alchemy Transfers Api Phrasing Overlay](https://apis.io/overlays/alchemy/alchemy-transfers-api-phrasing-overlay/)

#### Governance rules (4)

Spectral rulesets for the provider's contracts.

- [Alchemy — asyncapi rules](https://apis.io/rules/alchemy/alchemy-asyncapi-spectral-rules/)
- [Alchemy — jsonschema rules](https://apis.io/rules/alchemy/alchemy-jsonschema-spectral-rules/)
- [Alchemy API Rules](https://apis.io/rules/alchemy/alchemy-rules/)
- [Alchemy API Rules](https://apis.io/rules/alchemy/alchemy-spectral-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Alchemy Authentication](https://apis.io/security/alchemy/alchemy-authentication/)
- [Alchemy Domain Security](https://apis.io/security/alchemy/alchemy-domain-security/)
- [Alchemy Trust Center](https://apis.io/security/alchemy/alchemy-trust-center/)
- [Alchemy Vulnerability Disclosure](https://apis.io/security/alchemy/alchemy-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Alchemy Plans Pricing](https://apis.io/plans/alchemy/alchemy-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Alchemy Rate Limits](https://apis.io/rate-limits/alchemy/alchemy-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Alchemy Finops](https://apis.io/finops/alchemy/alchemy-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.alchemy.com)
- [Documentation](https://docs.alchemy.com/)
- [Getting started](https://www.alchemy.com/docs/reference/trace-api-quickstart)
- [API reference](https://www.alchemy.com/llms.txt)
- [Pricing](https://www.alchemy.com/pricing)
- [Support](https://support.alchemy.com/)
- [Changelog](https://www.alchemy.com/docs/changelog)
- [Blog](https://www.alchemy.com/blog)
- [Security](https://www.alchemy.com/security)
- [Compliance](https://www.alchemy.com/security)
- [Terms of service](https://www.alchemy.com/docs/wallets/resources/terms)
- [GitHub](https://github.com/alchemyplatform)
- [Status](https://status.alchemy.com/)

## API Evangelist rating

**Kin Score 30.0** — thin · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 80.0 |
| Contract quality | 34.1 |
| Contract governance | 13.6 |
| Operational transparency | 21.1 |
| Developer ergonomics | 23.8 |
| Access clarity | 15.8 |

**Agent readiness 43.2** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | derived (partial credit) |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |

**Regulatory alignment 27.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/alchemy/](https://apis.io/providers/alchemy/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Alchemy: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/alchemy/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
