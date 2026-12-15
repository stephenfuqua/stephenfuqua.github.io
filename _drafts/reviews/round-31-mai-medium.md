# PR #1420 Review Artifact

## Review prompt

Run the `/team-pr-review` workflow for PR #1420, checked out at commit
`01222687f0acc7be5bff159867aae1b956d4208a`. Use the PR description as the
requirements specification; do not retrieve or depend on a Jira or GitHub
Issue.

Five independent specialists review the exact same frozen diff and worktree:
security, functionality, maintainability, usability, and test coverage. Each
finding must carry a severity from Critical, High, Medium, Low, or Nit, explain
the concrete impact at a specific code location, and offer a concrete fix. The
final report must group findings by severity and include each specialist's
verdict.

PR title: **[DMS-1493] Revoke self-contained tokens on credential reset, client
deletion and un-approval**

Requirements from the PR description:

- In `self-contained` mode, credential reset, client deletion, and un-approval
  revoke every outstanding client token in the same transaction that makes the
  lifecycle change.
- A concurrent grant stores before the lifecycle operation and is revoked, or
  never stores and is refused with `invalid_client`.
- Token stores lock and re-validate the OpenIddict application under that lock;
  this applies when token limits are disabled and for limit-exempt clients.
- Lock-wait timeout is reported as `409` on both database engines. A SQL Server
  deadlock victim is `409`; a PostgreSQL deadlock victim remains `500`, as
  explicitly described by the PR.
- Reset, deletion, and un-approval are transactionally ordered to preserve the
  revocation guarantee, including rollback and orphan convergence.
- `keycloak` mode is unchanged.
- DMS remains stateless and can accept revoked JWTs until `exp` plus
  `JwtAuthentication:ClockSkewSeconds`; that residual window must be documented.
- Review the implementation, concurrency behavior, engine parity, endpoint
  behavior, tests, and documentation. Do not edit files and do not post the
  review to GitHub.

---

# PR #1420 Review — Revoke self-contained tokens on credential reset, client deletion and un-approval

> Requirements source: PR description (no Jira or GitHub Issue)  
> Reviewed commit: `01222687f0acc7be5bff159867aae1b956d4208a`  
> Note: this is an older frozen commit; the PR head has since advanced.  
> Reviewed by: Security · Functionality · Maintainability · Usability · Test Coverage

## 🔴 Critical

None found.

## 🟠 High

- **[Usability]** Earlier vendor deletions leave permanently reusable orphan
  credentials. `docs/OWASP-AUTH-COVERAGE.md:211-217` documents that provider
  clients left by pre-upgrade vendor deletions remain approved when no
  `dmscs.ApiClient` row exists, so their credentials can obtain new tokens
  indefinitely. Operators have no Configuration Service API or documented
  reconciliation procedure to remove them, making deployment appear to close a
  gap that remains open.  
  **Fix:** add and document an upgrade-time migration or reconciliation command
  that identifies orphan provider clients and safely deletes them.

- **[Test Coverage]** Resetting a client with a missing application row leaves
  outstanding tokens unrevoked. `OpenIddictClientRepository.ResetCredentialsAsync`
  (`src/config/backend/EdFi.DmsConfigurationService.Backend.OpenIddict/Repositories/OpenIddictClientRepository.cs:491-538`)
  rolls back without calling `RevokeTokensForApplicationAsync` when the
  application update affects zero rows. The corresponding unit fixture at
  `OpenIddictClientRepositoryTests.cs:712-741` codifies that behavior, while
  deletion explicitly revokes orphaned tokens and commits. A reset in this
  inconsistent state therefore does not satisfy the stated lifecycle
  revocation guarantee for previously stored tokens.  
  **Fix:** on a zero-row update, revoke and commit orphaned tokens before
  returning not found; add mirrored PostgreSQL and SQL Server integration
  coverage as well as the unit assertion.

## 🟡 Medium

- **[Maintainability]** Token-store coordination is duplicated across database
  engines. The locking, re-validation, transaction control, and insert selection
  in the MSSQL and PostgreSQL `OpenIddictDataRepository.StoreTokenAsync`
  implementations are nearly identical. Future lifecycle policy changes can
  easily diverge between engines.  
  **Fix:** extract a shared coordinator or template that leaves only
  dialect-specific SQL and exception classification in each backend.

- **[Maintainability]** The revocation participant exposes unrestricted
  transaction internals. `IUnapprovalTokenRevocation` accepts the raw
  `IDbConnection` and `IDbTransaction`, allowing an implementation to commit,
  roll back, or use an unrelated transaction; the Keycloak implementation
  receives handles it does not use.  
  **Fix:** introduce an opaque, capability-limited unit-of-work context, or keep
  all transaction completion under `ApiClientRepository`.

- **[Maintainability]** Token locking uses a duplicated fixed five-second value
  rather than the configured acquisition timeout. Both
  `OpenIddictDataRepository` implementations set their database lock timeout to
  5000 ms while `ApplicationLockOptions.AcquireTimeout` is configurable. Their
  local comments explicitly acknowledge that operator overrides are ignored.  
  **Fix:** inject and validate the intended timeout option, or define and expose
  a dedicated token-grant lock setting consistently across engines.

- **[Maintainability]** Vendor deletion mixes repository state validation with
  provider side effects and endpoint orchestration. `VendorModule.Delete` owns
  aggregate locking, provider deletion, retries, result mapping, and cleanup,
  while `IVendorRepository.DeleteVendor` trusts a caller-provided list of
  already-cleaned clients. This overlaps with API-client deletion and makes
  future lifecycle changes easy to implement incompletely.  
  **Fix:** introduce an explicit client snapshot and extract provider-client
  deletion orchestration into a shared service.

- **[Usability]** Partial deletion failures return unhelpful, ambiguous errors.
  `VendorModule.Delete` and `ApiClientModule.DeleteApiClient` can delete one or
  more provider clients before a later failure, then return an empty `500` or a
  generic `502`. The response does not explain that state may be partially
  changed or that retrying safely converges.  
  **Fix:** return lifecycle-specific `problem+json` details with the affected
  resource, ambiguity of the outcome, and safe retry guidance.

- **[Usability]** A repeated un-approval with an unconfirmed revocation hides
  the required recovery action. `ApiClientModule.ResolveAmbiguousOutcomeAsync`
  logs that the caller must retry, but returns an opaque `500` without telling
  the caller that revocation is unconfirmed. Automation cannot distinguish this
  from an unrelated server failure.  
  **Fix:** return an actionable conflict/service-unavailable response that says
  the revocation outcome is unconfirmed and the same request should be retried.

- **[Test Coverage]** PostgreSQL deadlock-victim grants lack explicit regression
  coverage. SQL Server classifies deadlock victim `1205` as a lock-timeout outcome
  and has a deterministic test; PostgreSQL's token store catches only
  `LockNotAvailable`, not `DeadlockDetected`. This is asymmetric with SQL Server
  and can surface as a generic 500, although the PR description explicitly
  states that asymmetry as intended.  
  **Fix:** add the equivalent deterministic PostgreSQL deadlock fixture, then
  either protect the documented 500 behavior with a test or map `40P01` to the
  same retriable outcome if product semantics should be engine-neutral.

## 🔵 Low

- **[Usability]** Vendor-delete failure responses are absent from the OpenAPI
  contract. `VendorModule.MapEndpoints` registers DELETE without response
  metadata even though it can return `409`, `500`, and `502` with materially
  different retry implications.  
  **Fix:** document the responses, their schemas, and retry behavior in the same
  manner as the other lifecycle endpoints.

- **[Test Coverage]** Reset E2E coverage does not prove old credentials stop
  working. Scenario 01 in `ClientLifecycleRevocation.feature` overwrites the
  captured credential slot after reset and verifies only that the new secret
  succeeds. This leaves the HTTP-level `400 invalid_client` contract for stale
  credentials covered only by lower-layer tests.  
  **Fix:** retain the old credentials and assert that token issuance with them
  fails after both API-client and application-level reset.

## ⚪ Nit

None found.

## Security summary

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| — | — | — | — | No security vulnerabilities found in the reviewed changes | 10/10 |

## Specialist Verdicts

| Reviewer | Verdict |
| ---------- | --------- |
| Security | No security vulnerabilities found in the reviewed changes. |
| Functionality | COMPLETE — the reviewed locking, lifecycle transactions, races, rollback, convergence, and endpoint mappings implement the PR description. |
| Maintainability | Functionally well documented, but transaction capabilities, duplicated grant logic, and endpoint-owned lifecycle orchestration will make future changes error-prone. |
| Usability | Core success paths are coherent, but failure recovery and historical orphan cleanup are not sufficiently actionable for operators. |
| Test Coverage | ADEQUATE — coverage is broad, but reset of an orphaned application and the client-visible stale-credential contract remain insufficiently protected. |

## Summary

The main merge concern is the reset path's zero-row behavior: unlike deletion,
it can leave stored tokens unreconciled when the provider application is already
missing. Before deploying this broadly, address the historical orphan-cleanup
path and improve lifecycle error responses; the substantial PostgreSQL/SQL
Server unit, integration, concurrency, rollback, and E2E coverage is otherwise a
notable strength.

## Usage

AI Credits 105.76 (11m 43s)
Tokens     ↑ 7.7m (6.2m cached) • ↓ 53.0k (25.9k reasoning)
  GitHub Copilot • MAI Code 2 ↑ 7.7m (6.2m cached) • ↓ 53.0k (25.9k reasoning) • 105.76 AIC

Note: MAI Code 2 has a 50% discount until May 17, 2027.

Extra skills: none
