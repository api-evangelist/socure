# Socure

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

Socure is the leading vertically-integrated digital identity verification and fraud-prevention platform, used by 3,000+ banks, fintechs, crypto exchanges, marketplaces, gaming operators, and public-sector agencies. The ID+ API exposes Socure's KYC, document verification (DocV), Sigma fraud models, RiskScore (email / phone / address), Global Watchlist screening, Deceased Check, eCBSV, Digital Intelligence (SigmaDevice), Graph Intelligence, Account Intelligence, Prefill, and Decision modules through a single multi-module REST call, complemented by the RiskOS orchestration platform, native mobile SDKs, and webhook event streams. Socure is headquartered in Incline Village, Nevada with origins in New York City.

**Areas:** Orchestration · Workflows · Identity Verification · Fraud Prevention · Alerts · Monitoring · KYC

## Socure on APIs.io

Everything profiled for Socure is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/socure/](https://apis.io/providers/socure/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [Socure RiskOS API](https://apis.io/apis/socure/socure-riskos-api/) — RiskOS is Socure's identity and fraud orchestration platform that combines ID+ modules, customer-configured workflows, case management, and a no-code rules…
- [socure Alerts API](https://apis.io/apis/socure/socure-alerts-api/) — The Alerts API from socure — 2 operation(s) for alerts.
- [socure Monitoring API](https://apis.io/apis/socure/socure-monitoring-api/) — The Monitoring API from socure — 2 operation(s) for monitoring.
- [socure Transactions API](https://apis.io/apis/socure/socure-transactions-api/) — DocV session orchestration
- [socure Uploads API](https://apis.io/apis/socure/socure-uploads-api/) — Document and selfie upload management

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (9)

Multi-step workflows that chain operations into a business task.

- [Socure Bank Account Onboarding](https://apis.io/arazzos/socure/socure-bank-account-onboarding-workflow/)
- [Socure Contact Risk Then Decision](https://apis.io/arazzos/socure/socure-contact-risk-then-decision-workflow/)
- [Socure DocV Then Identity](https://apis.io/arazzos/socure/socure-docv-then-identity-workflow/)
- [Socure DocV Verify And Poll](https://apis.io/arazzos/socure/socure-docv-verify-and-poll-workflow/)
- [Socure Fraud And Device Risk Screen](https://apis.io/arazzos/socure/socure-fraud-device-risk-screen-workflow/)
- [Socure Identity Decision Branch](https://apis.io/arazzos/socure/socure-identity-decision-branch-workflow/)
- [Socure KYC Watchlist Enroll](https://apis.io/arazzos/socure/socure-kyc-watchlist-enroll-workflow/)
- [Socure Monitoring Offboard](https://apis.io/arazzos/socure/socure-monitoring-offboard-workflow/)
- [Socure Watchlist Alert Triage](https://apis.io/arazzos/socure/socure-watchlist-alert-triage-workflow/)

#### AsyncAPI (3)

Event-driven and webhook contracts.

- [Socure DocV Webhooks](https://apis.io/asyncapis/socure/socure-docv-asyncapi/)
- [Socure Global Watchlist Monitoring Webhooks](https://apis.io/asyncapis/socure/socure-watchlist-asyncapi/)
- [Socure Webhooks](https://apis.io/asyncapis/socure/socure-webhooks/)

#### Event channels (2)

Individual events and webhooks the provider emits.

- [docv/events](https://apis.io/channels/socure/docv-events/)
- [watchlist/alerts](https://apis.io/channels/socure/watchlist-alerts/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Socure Agentic Access](https://apis.io/agentic-access/socure/socure-agentic-access/)

#### JSON Schema (2)

The data models the API reads and writes.

- [Socure ID+ Request](https://apis.io/schemas/socure/socure-idplus-request/)
- [Socure ID+ Response](https://apis.io/schemas/socure/socure-idplus-response/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [Socure Idplus Structure](https://apis.io/json-structure/socure/socure-idplus-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Socure Context](https://apis.io/jsonld/socure/socure-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Socure Vocabulary](https://apis.io/vocabularies/socure/socure-vocabulary/)

#### Examples (3)

Example requests and responses.

- [Socure Docv Create Transaction Example](https://apis.io/examples/socure/socure-docv-create-transaction-example/)
- [Socure Docv Webhook Example](https://apis.io/examples/socure/socure-docv-webhook-example/)
- [Socure Idplus Kyc Example](https://apis.io/examples/socure/socure-idplus-kyc-example/)

#### Collections (15)

Postman and Open Collection request collections.

- [Socure Account Intelligence API](https://apis.io/collections/socure/open-socure-account-intelligence-api/)
- [Socure Account Intelligence Alerts API](https://apis.io/collections/socure/open-socure-alerts-api/)
- [Socure Account Intelligence Decision API](https://apis.io/collections/socure/open-socure-decision-api/)
- [Socure Predictive DocV API](https://apis.io/collections/socure/open-socure-docv-api/)
- [Socure Account Intelligence ID+ API](https://apis.io/collections/socure/open-socure-id-api/)
- [Socure ID+ API](https://apis.io/collections/socure/open-socure-idplus-api/)
- [Socure Account Intelligence Monitoring API](https://apis.io/collections/socure/open-socure-monitoring-api/)
- [Socure Account Intelligence Transactions API](https://apis.io/collections/socure/open-socure-transactions-api/)
- [Socure Account Intelligence Uploads API](https://apis.io/collections/socure/open-socure-uploads-api/)
- [Socure Global Watchlist Monitoring API](https://apis.io/collections/socure/open-socure-watchlist-monitoring-api/)
- [Socure Account Intelligence API](https://apis.io/collections/socure/postman-socure-account-intelligence-api/)
- [Socure Decision API](https://apis.io/collections/socure/postman-socure-decision-api/)
- [Socure Predictive DocV API](https://apis.io/collections/socure/postman-socure-docv-api/)
- [Socure ID+ API](https://apis.io/collections/socure/postman-socure-idplus-api/)
- [Socure Global Watchlist Monitoring API](https://apis.io/collections/socure/postman-socure-watchlist-monitoring-api/)

#### Overlays (4)

OpenAPI overlays, including conversational phrasing for each operation.

- [Socure Alerts Api Phrasing Overlay](https://apis.io/overlays/socure/socure-alerts-api-phrasing-overlay/)
- [Socure Monitoring Api Phrasing Overlay](https://apis.io/overlays/socure/socure-monitoring-api-phrasing-overlay/)
- [Socure Transactions Api Phrasing Overlay](https://apis.io/overlays/socure/socure-transactions-api-phrasing-overlay/)
- [Socure Uploads Api Phrasing Overlay](https://apis.io/overlays/socure/socure-uploads-api-phrasing-overlay/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [Socure — asyncapi rules](https://apis.io/rules/socure/socure-asyncapi-spectral-rules/)
- [Socure — jsonschema rules](https://apis.io/rules/socure/socure-jsonschema-spectral-rules/)
- [Socure API Rules](https://apis.io/rules/socure/socure-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Socure Authentication](https://apis.io/security/socure/socure-authentication/)
- [Socure Domain Security](https://apis.io/security/socure/socure-domain-security/)
- [Socure Trust Center](https://apis.io/security/socure/socure-trust-center/)
- [Socure Vulnerability Disclosure](https://apis.io/security/socure/socure-vulnerability-disclosure/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Socure Plans Pricing](https://apis.io/plans/socure/socure-plans-pricing/)
- [Socure Price Estimates](https://apis.io/plans/socure/socure-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Socure Rate Limits](https://apis.io/rate-limits/socure/socure-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Socure Finops](https://apis.io/finops/socure/socure-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.socure.com/)
- [Documentation](https://developer.socure.com/docs)
- [Getting started](https://developer.socure.com/docs/id-plus/getting-started)
- [API reference](https://help.socure.com/riskos/reference)
- [Pricing](https://www.socure.com/pricing)
- [Support](https://help.socure.com)
- [Changelog](https://help.socure.com/riskos/page/release-notes)
- [Blog](https://www.socure.com/blog)
- [Security](https://www.socure.com/security)
- [Compliance](https://trust.socure.com/)
- [Trust centre](https://trust.socure.com)
- [Terms of service](https://www.socure.com/legal/terms)
- [Privacy policy](https://www.socure.com/legal/privacy-policy)
- [GitHub](https://github.com/socure-inc)
- [Status](https://status.socure.com)

## API Evangelist rating

**Kin Score 60.4** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 69.6 |
| Contract quality | 63.6 |
| Contract governance | 27.3 |
| Operational transparency | 42.9 |
| Developer ergonomics | 67.9 |
| Access clarity | 63.8 |

**Agent readiness 19.6** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 35.3** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/socure/](https://apis.io/providers/socure/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Socure: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/socure/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
