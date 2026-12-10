# Data Flow and Classification

This document inventories Comparative data for security review and DPA
discovery. It distinguishes the current pilot from planned controls. The
classification applies to the most sensitive value in a record or flow.

## Classification policy

| Class | Definition | Examples | Handling baseline |
|---|---|---|---|
| Public | Approved for public release | Product documentation, public app assets intentionally published by an owner | Integrity controls; no confidentiality requirement |
| Internal | Operational data whose disclosure is inconvenient but not a user-data breach | Service names, model IDs, aggregate latency, catalog metadata, deployment SHA | Authenticated access where practical; avoid public logs |
| Confidential | User, company, or provider content | Chat text, uploads, artifacts, memory, email/calendar/CRM records, feedback screenshots, tool inputs/results | Owner or explicit-share scope; TLS in transit; redaction in operational logs; approved retention |
| Restricted | Credentials or security material that can grant access | OAuth access/refresh tokens, session and encryption secrets, database credentials, invite/magic-link material | Never send to a model or log; Secrets Manager or application encryption; rotate/revoke on exposure |

Connected provider data and uploaded files are `Confidential` by default. If
they contain regulated data, customer secrets, export-controlled data, or
another higher-impact category, the originating organization's policy governs.
Comparative does not currently claim a regulated-data compliance boundary.

## Current data-flow map

```mermaid
flowchart LR
    U["User browser"] -->|"HTTPS: session, chat, uploads"| ALB["Public ALB"]
    GH["GitHub webhooks"] -->|"HTTPS + HMAC"| ALB
    ALB --> WEB["ECS web service"]
    WEB -->|"TLS required"| DB[("RDS PostgreSQL")]
    WEB -->|"Redacted events and metrics"| CW["CloudWatch logs and alarms"]
    SEC["Secrets Manager"] -->|"Task secret injection"| WEB
    SEC -->|"Task secret injection"| WORKERS["Chat and memory workers"]
    WORKERS -->|"TLS required"| DB
    WEB -->|"ConverseStream over AWS API"| BR["Amazon Bedrock"]
    WORKERS -->|"Invoke runtime"| AC["Bedrock AgentCore"]
    AC -->|"Model inference"| BR
    WEB -->|"HTTPS, delegated user token"| PROVIDERS["GitHub / Google / Notion / Salesforce"]
    WORKERS -->|"HTTPS, delegated user token"| PROVIDERS
    WEB -->|"HTTPS query or public URL fetch"| WEBEG["Brave Search / public web"]
    WEB -->|"HTTPS transactional email"| SES["Amazon SES"]
    U -->|"Sanitized pageviews and product events via /ingest"| PH["PostHog"]
    WEB -->|"Bounded product events"| PH
    WEB -->|"SSE / JSON / file response"| U
```

### Trust boundaries

1. **Internet to ALB/web:** untrusted requests, uploads, OAuth callbacks,
   invite links, and signed webhooks cross into the application.
2. **Application to product store:** authenticated web and worker tasks read
   or write user-scoped product rows in Postgres.
3. **Application to model runtime:** selected context, messages, attachments,
   tool schemas, and tool results are sent to Bedrock or AgentCore.
4. **Application/runtime to providers:** delegated OAuth credentials authorize
   provider-specific reads or writes. Provider responses are untrusted data.
5. **Application to arbitrary public web:** the built-in fetch tool can request
   a public HTTP(S) host after scheme, DNS, redirect, and private-address
   checks. An admin denylist exists; there is no network allowlist.
6. **Operator to cross-owner data:** admins can inspect runs, apps and
   feedback for support, but not threads: their personal surfaces are scoped
   to their own rows like anyone's (WP-18). Opening another user's run content
   needs a reason and writes an `admin.user_data_access` receipt first; admin
   listings, feedback and app governance write `admin_data_access` receipts.
7. **CI/CD to production:** CodeBuild, ECR, CloudFormation/CDK, and ECS deploy
   commit-tagged images. Deploy receipts correlate source and task
   definitions. The ECR repositories are `MUTABLE` and the buildspecs also push
   a floating `latest`, so tag uniqueness is a deployment convention, not a
   registry guarantee; only the recorded `sha256:` digest is immutable. See
   [Rollback](../PRODUCTION_DEPLOYMENT.md#rollback) and #449.

## Store and flow inventory

| Data / flow | Class | Current location | In transit | At rest | Retention / deletion | Egress or processor |
|---|---|---|---|---|---|---|
| User identity, email, display name, role, preferences | Confidential | Postgres `users` | HTTPS; DB TLS required | RDS storage encryption is currently disabled | Persists with user; deprovision/purge pending #460 | Browser, SES for sign-in mail |
| Identity-provider group names per user (OIDC sign-in only) | Confidential | Postgres `user_groups` | HTTPS from the issuer; DB TLS required | RDS storage encryption is currently disabled | Replaced at each OIDC sign-in; deleted with the user | Read back on the admin users page only |
| JWT session cookie | Restricted | Browser cookie; signed by NextAuth | HTTPS | Browser cookie; no DB session row | Session lifetime / secret rotation | NextAuth application only |
| Magic-link verification token | Restricted | Hashed token in `verification_tokens` | HTTPS + SES | SHA-256 hash in Postgres; underlying RDS volume encrypted (reading of 2026-11-13) | Single-use, 15-minute expiry; expired rows swept opportunistically | Amazon SES |
| Invitation token and recipient | Restricted token; Confidential email | Postgres `invitations` | HTTPS + SES | Plain random invite token in Postgres; underlying RDS volume encrypted (reading of 2026-11-13) | Expiry/revoke/accept state; row retention pending #460 | Amazon SES |
| Chat threads and messages | Confidential | Postgres `chat_threads`, `chat_messages` | HTTPS/SSE; DB TLS; AWS API TLS | RDS storage encryption disabled | Until lifecycle action; approved window pending #460 | Bedrock/AgentCore; browser |
| Uploaded files and generated artifacts/apps | Confidential unless the content is separately approved for public release | Postgres `workspace_artifacts` and app tables | Base64 in HTTPS request; DB TLS; AWS API TLS | Content stored in Postgres; RDS storage encryption disabled | Version rows persist; hard-delete policy pending #460 | Bedrock/AgentCore; authorized browser viewers |
| Vault memory and capture queue | Confidential | Postgres `user_memory_items`, `memory_capture_queue` | DB TLS; AWS API TLS | RDS storage encryption disabled | User can review/archive; purge window pending #460 | Bedrock memory-capture turn; owner browser |
| Organization standing instructions | Internal (read by every signed-in user) | Postgres `org_instructions` | DB TLS; AWS API TLS | RDS storage encryption disabled | Admin can edit/archive; rows outlive their author (`authored_by` SET NULL) | Bedrock/AgentCore on every turn; every signed-in browser |
| Run inputs, outputs, events, and standard trace snapshots | Confidential | Postgres `runs`, `run_events`, related JSON | DB TLS; AWS API TLS | RDS storage encryption disabled; persisted traces are redacted and byte-bounded | Policy pending #460/#381 | Bedrock/AgentCore; owner/admin browser |
| Tool inputs, results, and receipts | Confidential | Postgres messages/runs/audit rows after redaction | Provider HTTPS; DB TLS | RDS storage encryption disabled | Audit/product windows pending #460 | Connected provider; Bedrock/AgentCore |
| OAuth access and refresh tokens | Restricted | Postgres `oauth_tokens` | Provider HTTPS; DB TLS | AES-256-GCM application ciphertext; RDS storage encryption disabled | Active until owner/admin disconnect; disconnect scrubs the access token, removes the refresh token, and retains revocation metadata. Automated provider-side revocation and rotation remain pending #692 | Connected provider only; neither the model nor the browser receives the raw token (#807) |
| App/runtime secrets | Restricted | Secrets Manager JSON secret; injected into ECS tasks | AWS API/TLS | AWS-managed Secrets Manager key; no automatic rotation | Versioned by Secrets Manager; rotation runbook required | ECS task environment only |
| Feedback text, context, and screenshots | Confidential | Postgres `feedback_reports` | HTTPS; DB TLS | RDS storage encryption disabled | Admin triage state; policy pending #460 | Reporter and authorized admins |
| Audit ledger | Internal metadata plus redacted Confidential payloads | Postgres `audit_log` | DB TLS | RDS storage encryption disabled; append-only by application convention | Window pending #460; DB enforcement pending #457 | Authorized admins; no SIEM export yet |
| Application logs | Internal; may contain redacted Confidential metadata | CloudWatch log groups | AWS logging API/TLS | AWS-managed CloudWatch encryption | 30 days in CDK log groups | AWS CloudWatch; SNS receives alarm state, not transcripts |
| Product analytics | Confidential identity metadata plus Internal product metadata | PostHog Cloud | HTTPS through the first-party `/ingest` proxy or server SDK | PostHog-managed | PostHog project policy | Stable user ID and role, sanitized route template, event name, model ID, resource IDs, and bounded status/boolean properties; no chat, upload, artifact, feedback, or provider content |
| Model prompts and completions | Confidential | Transient Bedrock/AgentCore request/response path; durable source/answer remains in Postgres | AWS API/TLS | Governed by AWS service configuration and contract, not a Comparative product table | Confirm AWS service retention terms during enterprise review | AWS Bedrock/AgentCore; `us.*` profiles may route across US regions |
| Provider requests and responses | Confidential; tokens Restricted | GitHub, Google, Notion, Salesforce APIs | HTTPS | Provider-controlled | Provider policy plus Comparative product/audit copies | Named provider selected by user/tool gate |
| Search query and fetched public page | Internal or Confidential depending on query | Brave Search or requested public host; selected result may enter model context | HTTPS where target supports it; fetch also permits public HTTP | Remote-site controlled; redacted product copies may persist | Product copies follow chat/run policy | Brave Search; arbitrary public host passing SSRF and denylist checks |
| Deploy images and receipts | Internal | ECR, CloudFormation/ECS, CodeBuild logs | AWS API/TLS | AWS-managed service storage | Commit tags (mutable repositories, no lifecycle policy); service-specific log retention | AWS deployment services |

## External processors and egress

| Destination | Purpose | Data sent | Credential model | User control |
|---|---|---|---|---|
| AWS Bedrock / AgentCore | Model inference and durable agent execution | Prompt/context, selected attachments, tool schemas/results | ECS task IAM | User initiates chat/skill/schedule; admin controls model enablement |
| Amazon SES | Magic-link and invitation delivery | Recipient address and transactional content | Web task IAM scoped to verified identity | Admin invite or user sign-in request |
| GitHub | OAuth, source-control tools, webhook events | Scoped tool arguments; repository data returned | Per-user OAuth; webhook HMAC for inbound events | User connects/attests and can disconnect in Settings; provider-side grant revocation remains separate (#692) |
| Google Gmail/Calendar | Mail/calendar read and user-authorized writes | Scoped query/draft/event data | Per-user OAuth; write authorization bound to the turn | User connects, authorizes writes per turn, and can disconnect in Settings; provider-side grant revocation remains separate (#692) |
| Notion | Page/database search and reads | Scoped tool arguments and returned workspace data | Per-user OAuth | User connects/attests and can disconnect in Settings; provider-side grant revocation remains separate (#692) |
| Salesforce | Read-only CRM queries in the current tool surface | SOQL/search arguments and returned records | Per-user OAuth; instance URL validated | User connects and can disconnect in Settings; provider-side grant revocation remains separate (#692) |
| Brave Search | Public web search | Search query and result pagination | Server API key | Model invokes only when web capability is granted |
| Public web host | Read a user-requested public URL | URL, normal HTTP headers; response body enters bounded context | No credentials; credentialed URLs rejected | Admin denylist; private/link-local/metadata addresses blocked |
| PostHog Cloud | Product usage analytics | Stable user ID and role, sanitized route template, event name, model/resource IDs, and bounded status/boolean properties | Public project token; no provider or application credentials | Browser tracking disables autocapture, session replay, and exception capture; custom events contain no user content |

No provider connection grants access to another user's credentials. Shared
skills and apps are re-authorized using the executing/viewing user's own
identity and grants.

### Delegated token path

Provider credentials follow the token-handler (backend-for-frontend) pattern
verified in #807: the browser never holds a provider token, and every provider
call is made by the web or worker task on behalf of the signed-in user.

1. **Grant.** The provider OAuth callback exchanges the authorization code
   server-side and stores the access and refresh tokens as AES-256-GCM
   ciphertext in `oauth_tokens`, writing a `connection.granted` audit row that
   carries ids and scope, never token material.
2. **Resolve.** A request that needs a provider (a chat turn mounting MCP
   tools, the deployed-app data endpoint, the context shelf) looks up the
   *requesting* user's row by session user id, decrypts in process, and uses
   the stored refresh token to mint a new access token when the cached one is
   inside its expiry window (Salesforce is refreshed on a fixed 25-minute
   cadence because its token responses carry no lifetime). The refreshed
   ciphertext replaces the row; the plaintext lives only for the request.
3. **Use.** The plaintext token is placed in an `Authorization` header on the
   server-side provider request, or on the same-origin MCP relay request the
   agent runtime makes back into the web service. It is never written to a
   run, audit, or trace row: persisted tool payloads pass key- and value-based
   redaction that scrubs `authorization`, `*_token`, and bearer-shaped strings.
4. **Serve.** A deployed app receives its document with binding ids only —
   the pinned query and the viewer's token stay server-side — and the
   document's enforcing CSP (`default-src 'none'`, `connect-src` limited to
   `'self'` for live-data apps, `form-action 'none'`) leaves the page no way
   to call a provider directly. Binding data responses carry rows only and
   are served `no-store`.

Stored per-user refresh tokens are the correct architecture for calling
third-party SaaS as the viewer: RFC 8693 token exchange and on-behalf-of flows
require the downstream provider to accept an exchanged token, which
Salesforce, Google, GitHub, and Notion do not offer generically, so there is
nothing to exchange against. The hardening target is therefore token-handler
discipline and its proof, not a re-architecture (#807). Known gaps: token
refreshes are not individually audited, and provider-side revocation on
disconnect remains #692.

## Encryption and residency decisions

- Browser traffic terminates at the ALB over HTTPS; HTTP redirects to HTTPS.
  The ALB is internet-facing with no WAF in front of it (#691). The
  application sends HSTS, `nosniff`, `Referrer-Policy`, and `X-Frame-Options`
  on every response and a report-only CSP (#693); only the deployed-app
  sandbox routes enforce a CSP.
- The production database URL requires TLS. The RDS storage volume is
  encrypted, as read from the live instance on 2026-11-13 (a point-in-time
  reading; it was unencrypted when verified on 2026-07-25, tracked in #689).
  Which KMS key encrypts it is not recorded here, and the instance is not yet
  under IaC.
- The instance is non-public. Postgres ingress is limited to the CDK-owned web,
  worker, and one-off deploy-task security groups. Because the instance
  predates the stack, `infra/scripts/reconcile-rds-perimeter.sh` enforces and
  rechecks that boundary on each production deployment; it fails closed on
  unrecognized port-5432 ingress. Full RDS adoption remains part of #492.
- OAuth tokens receive application-layer AES-256-GCM encryption before
  persistence. Other product content relies on the database storage layer,
  which is presently the gap above.
- Secrets Manager uses its AWS-managed key. A customer-managed key and
  automatic rotation are not configured.
- Bedrock model identifiers use `us.*` cross-region inference profiles.
  Comparative therefore asserts US-region routing, not single-region routing.
  Security/legal must either accept that boundary or require single-region
  model IDs before rollout.

## Retention and data-subject actions

Engineering must not invent policy values. [#460](https://github.com/DadJokez/AI-workspace/issues/460)
owns approved windows, hard deletion, legal hold, and deprovisioning. Until it
lands:

- product records generally persist until an existing user/admin lifecycle
  action removes or archives them;
- CloudWatch ECS log groups retain 30 days;
- active OAuth credentials persist until an owner or admin disconnects them.
  Disconnect immediately scrubs local token material and leaves revocation
  metadata for audit, but does not yet revoke the grant at the provider or
  rotate credentials automatically (#692);
- RDS automated backups retain seven days in the pilot (reading of 2026-11-13);
- a user deletion or legal-hold request requires a documented, reviewed
  operator procedure and privacy/legal approval. The manual procedure is
  written up in
  [`docs/runbooks/DSAR_RIGHT_TO_DELETE.md`](../runbooks/DSAR_RIGHT_TO_DELETE.md);
  it is deliberately explicit about which steps have no product support.

## Review checklist

- Confirm allowed data classes and prohibited data with the customer.
- Confirm US cross-region inference is inside the residency boundary.
- Approve subprocessors and provider-specific scopes.
- Approve retention, deletion, backup, and legal-hold values.
- Require encrypted/private RDS and private task networking before real
  enterprise data.
- Confirm log, trace, audit, and support-admin access are covered by access
  review and incident response.
