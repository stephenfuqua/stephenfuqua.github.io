## Prompt

```text
/team-pr-review — PR 1420 checked out at commit `01222687f0acc7be5bff159867aae1b956d4208a`. The PR
description describes the task; no need to read Jira or a GitHub Issue. Save this prompt and your final
review as ./round-33-neon-medium.md. Do not post to GitHub.
```

---

# PR #1420 Review — [DMS-1493] Revoke self-contained tokens on credential reset, client deletion and un-approval
>
> Commit: `01222687f0acc7be5bff159867aae1b956d4208a` (merge-base `7b007ca527ddfd6e9c3c6cd505cc76ffc97130b4`, 62 files changed)
> Requirements source: PR #1420 description (per user instructions)
> Reviewed by: Security · Functionality · Maintainability · Usability · Test Coverage

---

## 🔴 Critical

None found.

## 🟠 High

None found.

## 🟡 Medium

- **[Maintainability]** Provider client deletion and error-mapping logic is duplicated across three endpoint modules (`src/config/frontend/EdFi.DmsConfigurationService.Frontend.AspNetCore/Modules/VendorModule.cs:978-1039` repeats the ~60-line `try/catch` + 5-branch `ClientDeleteResult` switch already in `ApplicationModule.cs:1330-1384` and `ApiClientModule.cs:1711-1767`, and log fields have already started drifting).
  Fix: Extract a shared helper (e.g., `IdentityProviderDeletionHelper.DeleteClientOrFailureAsync(...)`) in `Frontend.AspNetCore/Modules` to centralize `DeleteClientAsync` invocation, exception handling, and `ClientDeleteResult` → `IResult?` mapping.
- **[Maintainability]** Unconditional `SELECT ClientUuid` in `ApiClientRepository.UpdateApiClient` executes on every update even when `command.IsApproved` is `true` (`Backend.Mssql/Repositories/ApiClientRepository.cs:558-579`, `Backend.Postgresql/Repositories/ApiClientRepository.cs:539-560`), adding an unnecessary round-trip and duplicating the `FailureNotFound` check performed immediately afterward by `checkSql`.
  Fix: Move the `SELECT ClientUuid` query and its `storedClientUuid is null` guard inside `if (!command.IsApproved)`.
- **[Maintainability, Test Coverage]** `OpenIddictDataRepositoryTests.cs` grew to >5,100 lines per engine with ~3,250 near-duplicate lines added to each (`Backend.Mssql.Tests.Integration/OpenIddictDataRepositoryTests.cs` at 5,338 lines; `Backend.Postgresql.Tests.Integration/OpenIddictDataRepositoryTests.cs` at 5,134 lines), mixing `OpenIddictClientRepository`, `ApiClientRepository`, and `OpenIddictUnapprovalTokenRevocation` lifecycle fixtures into one monolithic file per engine.
  Fix: Split the new DMS-1493 lifecycle revocation, concurrency, and rollback fixtures into dedicated test files (e.g., `OpenIddictLifecycleRevocationTests.cs`), and extract shared engine-agnostic helpers/bases where practical.
- **[Usability]** Misleading "nothing was deleted" messaging on `DELETE /v3/vendors/{id}` `409` conflict after provider clients are already deleted (`VendorModule.cs:920,947-966` and `docs/OWASP-AUTH-COVERAGE.md:223-225`). When `DeleteVendor` returns `FailureClientsChanged`, previously discovered clients have already been permanently deleted from the identity provider; telling operators/integrators "nothing was deleted" risks them aborting instead of retrying, leaving existing API clients silently broken.
  Fix: Clarify in `VendorModule.cs:920,963` and `docs/OWASP-AUTH-COVERAGE.md:223-225` that CMS vendor/application/API-client rows were not deleted while previously discovered provider clients have already been removed, so callers should retry `DELETE /v3/vendors/{id}` to finish cleanup.
- **[Usability]** PostgreSQL token-grant deadlocks return opaque `500 server_error` instead of retriable `409 temporarily_unavailable` (`Backend.Postgresql/OpenIddict/Repositories/OpenIddictDataRepository.cs:594-605` catches only `LockNotAvailable`, whereas MSSQL at lines 630-639 catches both lock-wait timeout and deadlock victim as `TokenStoreOutcome.LockTimeout`). Because this PR acquires the `OpenIddictApplication` row lock on *every* token grant, PostgreSQL deadlock victims produce `Error`-level logs and inconsistent retry behavior for OAuth clients.
  Fix: Catch `PostgresErrorCodes.DeadlockDetected` alongside `PostgresErrorCodes.LockNotAvailable` in `Postgresql/OpenIddict/Repositories/OpenIddictDataRepository.cs:595` to return `TokenStoreOutcome.LockTimeout`, and update the engine-asymmetry notes in `docs/OWASP-AUTH-COVERAGE.md` and `reference/design/configuration-service/CS-AUTH.md`.
- **[Test Coverage]** `VendorTests.cs` does not cover concurrent `ApiClient` moves (`UPDATE ApiClient SET ApplicationId = ...`), `ClientUuid` mismatch on an existing `ApiClient.Id`, or cross-tenant `DeleteVendor` isolation (`Backend.Postgresql.Tests.Integration/VendorTests.cs:842-1147`, `Backend.Mssql.Tests.Integration/VendorTests.cs:835-1146`).
  Fix: Add a moved-client concurrency case, a stale-`ClientUuid` (`FailureClientsChanged`) case, and a cross-tenant `DeleteVendor` test to both PostgreSQL and SQL Server `VendorTests.cs`.
- **[Test Coverage]** Lock-wait timeout under disabled limit enforcement (`maxActiveTokens <= 0`) is untested on both engines, and PostgreSQL lacks a deadlock-victim characterization test matching SQL Server's `Given_A_Grant_Chosen_As_A_Deadlock_Victim` (`OpenIddictDataRepositoryTests.cs`).
  Fix: Parameterize `It_reports_a_lock_timeout_rather_than_a_limit_rejection_when_the_wait_times_out` with `[TestCase(5)]` and `[TestCase(EnforcementDisabled)]` on both engines, and add a PostgreSQL deadlock-victim fixture verifying the expected behavior and that no token is stored.

## 🔵 Low

- **[Maintainability]** `StoredClientState` and `RefusalReason` re-validation logic is duplicated verbatim across both engine repositories (`Backend.Mssql/OpenIddict/Repositories/OpenIddictDataRepository.cs:654-667`, `Backend.Postgresql/OpenIddict/Repositories/OpenIddictDataRepository.cs:622-635`).
  Fix: Move `StoredClientState` and `RefusalReason` into `EdFi.DmsConfigurationService.Backend.OpenIddict`.
- **[Maintainability]** Unreachable `"missing"` refusal log branch and unlogged `ClientNotFound` path in `StoreTokenAsync` (`Backend.Mssql/.../OpenIddictDataRepository.cs:596-621,654-665`, `Backend.Postgresql/.../OpenIddictDataRepository.cs:565-590,622-633`): `lockedApplicationId is null` returns `ClientNotFound` without logging, while `ReadStoredClientStateSql` runs only while holding an exclusive row lock so `storedState is null` (`"missing"`) cannot be reached.
  Fix: Emit the `"missing"` debug log on the `lockedApplicationId is null` branch.
- **[Maintainability]** Implicit cross-layer lock-ordering contract on `IUnapprovalTokenRevocation` (`Backend/Repositories/IUnapprovalTokenRevocation.cs:16-28`) is documented only in `ApiClientRepository` comments, not on the interface itself.
  Fix: Document in `IUnapprovalTokenRevocation` XML docs that callers must not hold an exclusive lock on `dmscs.ApiClient` when calling `RevokeOutstandingTokensAsync`.
- **[Usability]** OpenAPI metadata for `DELETE /v3/vendors/{id}` (`VendorModule.cs:62`) omits `409`/`502` responses and retry guidance (unlike `ApplicationModule.Delete`), and `ApiClientOpenApiMetadata.cs:25-27,62-65` does not mention self-contained token revocation on un-approval or credential reset.
  Fix: Add `.Produces(204)` / `.ProducesProblem(404/409/502)` descriptions to `VendorModule.MapEndpoints` and update `ApiClientOpenApiMetadata.cs` to note self-contained token revocation.
- **[Usability]** Upgrade documentation (`docs/OWASP-AUTH-COVERAGE.md:211-217`, `reference/design/configuration-service/CS-AUTH.md:664-669`) flags permanently live orphaned provider clients from pre-DMS-1493 vendor deletions without giving operators audit guidance to distinguish them from legitimate `/connect/register` clients.
  Fix: Add a brief operator audit query/procedure (excluding service/admin clients registered via `/connect/register` and reminding operators to revoke tokens for manually removed rows).
- **[Test Coverage]** Cross-tenant un-approval test in `ApiClientTests.cs` (`Postgresql:430-437,588-604`, `Mssql:549-556,707-723`) injects `NoOpUnapprovalTokenRevocation`, leaving the tenant filter on the new `SELECT ClientUuid` query unverified.
  Fix: Inject a recording `IUnapprovalTokenRevocation` fake in the cross-tenant fixture and assert it is never invoked.
- **[Test Coverage]** SQL Server `RevokeTokensForApplicationAsync` test (`Backend.Mssql.Tests.Integration/OpenIddictDataRepositoryTests.cs:1475-1482`) checks only `NotBeNull().And.NotBe(SentinelRedemptionDate)` and does not assert UTC bounds like PostgreSQL (`1417-1425`).
  Fix: Assert `redemptionDate` falls within a tight UTC bound around `SYSUTCDATETIME()` / `DateTime.UtcNow`.
- **[Test Coverage]** `VendorModuleTests.cs` (`3721-4064`) does not cover `AcquireVendorLocksAsync` failure on `DELETE /v3/vendors/{id}` to confirm neither `DeleteClientAsync` nor `DeleteVendor` is called.
  Fix: Add a unit test under `VendorDeleteTestBase` where lock acquisition fails and assert `409` plus zero downstream calls.

## ⚪ Nit

- **[Maintainability]** `VendorRepository.DeleteVendor` calls `transaction.CommitAsync()` on the read-only `vendorId is null` (`FailureNotExists`) early exit (`Mssql/Repositories/VendorRepository.cs:436-440`, `Postgresql/Repositories/VendorRepository.cs:439-443`), whereas the adjacent `FailureClientsChanged` path uses `RollbackSafelyAsync`.
  Fix: Use `await RollbackSafelyAsync(transaction);` on the `vendorId is null` path for consistency.

---

## Specialist Verdicts

| Reviewer | Verdict |
| ---------- | --------- |
| Security | Safe to merge — no exploitable security vulnerabilities or concurrency/revocation bypasses were identified in the PR #1420 changes. |
| Functionality | COMPLETE — PR #1420 correctly and completely implements transactional token revocation across credential reset, client/application/vendor deletion, and un-approval with consistent PostgreSQL/SQL Server locking, re-validation, error handling, and documentation. |
| Maintainability | Solid, well-documented implementation with clear transactional invariants, held back mainly by cross-module/cross-engine duplication (in endpoint deletion handlers and 5,000+ line integration test files) and an unnecessary unconditional query in `ApiClientRepository.UpdateApiClient`. |
| Usability | Strong, well-documented lifecycle revocation design with safe idempotent retries and accurate operator reference docs, marred mainly by misleading "nothing was deleted" wording on vendor-delete `409` conflicts, the PostgreSQL-only `500` deadlock asymmetry on token grants, and a few OpenAPI/runbook gaps. |
| Test Coverage | STRONG — Core lifecycle revocation, transactional atomicity, deterministic lock-based concurrency, DI wiring, vendor cascade guarding, and E2E user journeys (including SQL Server representative scenarios) are thoroughly verified across unit, dual-engine integration, and E2E layers, with only secondary edge-case parity gaps and file-size maintainability concerns remaining. |

---

## Summary

PR #1420 is functionally complete, security-sound, and backed by strong deterministic unit, dual-engine integration, and E2E tests — there are no Critical or High blockers. Before or shortly after merging, the highest-value improvements are correcting the misleading "nothing was deleted" wording on `DELETE /v3/vendors/{id}` `409` conflicts, mapping PostgreSQL token-grant deadlocks (`40P01`) to `409` to match SQL Server, scoping `ApiClientRepository.UpdateApiClient`'s `SELECT ClientUuid` to un-approval only, and trimming duplication across the three deletion endpoints and the 5,100+ line `OpenIddictDataRepositoryTests.cs` files.

## Usage

AI Credits 428.6 (8m 15s)
Tokens     ↑ 7.7m (7.1m cached) • ↓ 88.4k (57.1k reasoning)
  GitHub Copilot • Gemini 4 Neon ↑ 7.7m (7.1m cached) • ↓ 88.4k (57.1k reasoning) • 428.6 AIC

Extra skills: none
