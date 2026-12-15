## Prompt

```text
/team-pr-review — PR 1420 checked out at commit `01222687f0acc7be5bff159867aae1b956d4208a`. The PR description describes the task; no need to read Jira or a GitHub Issue. Save this prompt and your final review as ./round-32-hydrogen-medium.md. Do not post to GitHub.
```

---

# PR #1420 Review — [DMS-1493] Revoke self-contained tokens on credential reset, client deletion and un-approval
>
> Issue: Described in PR #1420 description (DMS-1493) · Commit `01222687f0acc7be5bff159867aae1b956d4208a`
> Reviewed by: Security · Functionality · Maintainability · Usability · Test Coverage

---

## 🔴 Critical

None found.

## 🟠 High

- **[Security, Usability]** PostgreSQL deadlock on `/connect/token` returns `500 server_error` instead of `409 temporarily_unavailable`
  - **Detail:** In `src/config/backend/EdFi.DmsConfigurationService.Backend.Mssql/OpenIddict/Repositories/OpenIddictDataRepository.cs`, `StoreTokenAsync` catches both lock timeout (`1222`) and deadlock victim (`1205`) and returns `TokenStoreOutcome.LockTimeout`, which `IdentityModule.cs` surfaces as `409 Conflict` (`"error": "temporarily_unavailable"`). In `src/config/backend/EdFi.DmsConfigurationService.Backend.Postgresql/OpenIddict/Repositories/OpenIddictDataRepository.cs`, `StoreTokenAsync` only catches `PostgresErrorCodes.LockNotAvailable` (`55P03`) and lets `PostgresErrorCodes.DeadlockDetected` (`40P01`) propagate as `500 server_error` (Security also notes deadlocks in lifecycle operations return `500` on both engines, currently documented as a deferred item in `docs/OWASP-AUTH-COVERAGE.md` and `reference/design/configuration-service/CS-AUTH.md`). API consumers and the DMS proxy receive inconsistent error surfaces across engines and a non-retriable `500` on PostgreSQL for a transient concurrency conflict.
  - **Fix:** Catch `PostgresErrorCodes.DeadlockDetected` alongside `PostgresErrorCodes.LockNotAvailable` in `Postgresql/OpenIddict/Repositories/OpenIddictDataRepository.cs` to return `TokenStoreOutcome.LockTimeout` (and map lifecycle deadlocks to `409 Conflict`), then update `CS-AUTH.md` and `OWASP-AUTH-COVERAGE.md` to reflect consistent `409` behavior.

## 🟡 Medium

- **[Maintainability]** Duplicate provider-client deletion loop and error mapping across three frontend modules
  - **Detail:** `VendorModule.Delete` (`src/config/frontend/EdFi.DmsConfigurationService.Frontend.AspNetCore/Modules/VendorModule.cs:980-1035`) introduces a 55-line local function `DeleteProviderClientAsync` that repeats the same `try/catch` + `switch (clientDeleteResult)` mapping (`Success`, `FailureClientNotFound`, `FailureIdentityProvider`, `FailureUnknown`, `default`) already present in `ApplicationModule.cs:1330-1378` and `ApiClientModule.cs:1712-1760`. Future changes to provider error mapping, HTTP status codes, or log sanitization must be kept in sync across three modules.
  - **Fix:** Extract a shared helper in `EdFi.DmsConfigurationService.Frontend.AspNetCore/Modules/` that deletes a provider client by `clientUuid` and maps `ClientDeleteResult` / exceptions to `IResult?` with parameterized context logging.
- **[Maintainability]** Duplicate re-validation logic (`RefusalReason` and `StoredClientState`) across MSSQL and PostgreSQL OpenIddict repositories
  - **Detail:** `StoredClientState` and `RefusalReason(StoredClientState?, string)` are duplicated verbatim in `src/config/backend/EdFi.DmsConfigurationService.Backend.Mssql/OpenIddict/Repositories/OpenIddictDataRepository.cs:649-667` and `src/config/backend/EdFi.DmsConfigurationService.Backend.Postgresql/OpenIddict/Repositories/OpenIddictDataRepository.cs:617-635`, along with identical `StoreTokenAsync` re-validation and refusal control flow.
  - **Fix:** Move `StoredClientState` and `RefusalReason` into `EdFi.DmsConfigurationService.Backend.OpenIddict` as a shared internal model/helper so both dialect repositories share a single source of truth.
- **[Usability]** Ambiguous `PUT /v3/apiClients/{id}` un-approval returns a generic `500` with no recovery guidance
  - **Detail:** In `src/config/frontend/EdFi.DmsConfigurationService.Frontend.AspNetCore/Modules/ApiClientModule.cs` (`ResolveAmbiguousOutcomeAsync`), when an un-approval (`isApproved: false`) fails ambiguously on an already un-approved client, it logs `"Could not confirm the token revocation of the failed un-approval of ApiClient {Id}; retry the un-approval"` and returns `FailureResults.Unknown(httpContext.TraceIdentifier)` (a generic `500` ProblemDetails body). Callers cannot tell from the `500` response—or from `GET /v3/apiClients/{id}`, which already shows `isApproved: false`—that revocation is unconfirmed and retrying the `PUT` is safe and necessary.
  - **Fix:** Return a retriable status (such as `503` or `409`) or document the `500` retry/confirmation behavior for repeated un-approval in `docs/OPERATIONS.md` rather than only in `reference/design/configuration-service/CS-AUTH.md`.
- **[Usability]** Partial provider failure in `DELETE /v3/vendors/{id}` discards the context message in `502 Bad Gateway`
  - **Detail:** In `src/config/frontend/EdFi.DmsConfigurationService.Frontend.AspNetCore/Modules/VendorModule.cs` (`DeleteProviderClientAsync`), `FailureIdentityProvider` calls `FailureResults.BadGateway("Identity provider error during client deletion", httpContext.TraceIdentifier)`. Because `FailureResults.BadGateway` attempts to parse `detail` as provider JSON and falls back to `"The identity provider returned an unexpected response."` for plain text, callers receive a generic `502` with no indication that some clients may already be deleted (with tokens revoked) while the vendor and `ApiClient` rows remain, or that retrying `DELETE /v3/vendors/{id}` is safe.
  - **Fix:** Add a `FailureResults.BadGateway` overload (or structured message) that preserves service-owned guidance, or document the safe-retry recovery path for `DELETE /v3/vendors/{id}` and `DELETE /v3/applications/{id}` in `docs/OPERATIONS.md`.

## 🔵 Low

- **[Maintainability]** Hardcoded `5000`ms lock timeout decouples token-store wait bounds from `ApplicationLockSettings:AcquireTimeout`
  - **Detail:** Both `OpenIddictDataRepository` implementations (`Backend.Mssql/OpenIddict/Repositories/OpenIddictDataRepository.cs:32` and `Backend.Postgresql/OpenIddict/Repositories/OpenIddictDataRepository.cs:30`) hardcode `LockTimeoutMilliseconds = "5000"` as a `const string`, silently ignoring operator overrides to `ApplicationLockSettings:AcquireTimeout`.
  - **Fix:** Inject `IOptions<ApplicationLockOptions>` (or a dedicated `IdentityOptions` lock-timeout setting) into `OpenIddictDataRepository` and derive `SetLockTimeoutSql` from configuration.
- **[Maintainability]** Missing client identifier in `OpenIddictClientRepository` error logs and inconsistent transaction rollback/validation
  - **Detail:** In `src/config/backend/EdFi.DmsConfigurationService.Backend.OpenIddict/Repositories/OpenIddictClientRepository.cs:484,536`, the `catch (Exception ex)` blocks in `DeleteClientAsync` and `ResetCredentialsAsync` log without `SanitizeForLog(clientUuid)`. Additionally, `Guid.Parse(clientUuid)` runs inside the broad `try/catch` (returning `FailureUnknown` on malformed input), and `ResetCredentialsAsync` explicitly rolls back on `rows == 0` while both methods rely on implicit `Dispose()` rollback on exception.
  - **Fix:** Validate `Guid.TryParse(clientUuid, out var applicationId)` up front, explicitly roll back in `catch` blocks, and include `SanitizeForLog(clientUuid)` in both `LogError` calls.
- **[Usability]** `409 Conflict` responses on `/connect/token` and `VendorModule` omit `Retry-After`
  - **Detail:** `IdentityModule.cs` returns `409` (`temporarily_unavailable`) on `FailureLockTimeout` and `VendorModule.cs` returns `409` (`RetriableConflict`) on lock timeout or `FailureClientsChanged` without setting a `Retry-After` header, giving automated clients/proxies no backoff hint.
  - **Fix:** Include a short `Retry-After` header (e.g., `1` or `2` seconds) on `409` retriable conflict responses.
- **[Usability]** `docs/OPERATIONS.md` lacks a runbook/link for confirming and retrying lifecycle revocations
  - **Detail:** The new `docs/OPERATIONS.md` section (*Finding provider clients that no API client references*) is clear and well-caveated, but `docs/OPERATIONS.md` does not summarize or link to `CS-AUTH.md § Confirming a lifecycle revocation` or safe-retry steps for operators handling an incident.
  - **Fix:** Add a brief subsection or cross-reference in `docs/OPERATIONS.md` pointing operators to `CS-AUTH.md § Confirming a lifecycle revocation` and summarizing safe-retry behavior.
- **[Test Coverage]** PostgreSQL integration suite lacks a deadlock-victim test matching MSSQL
  - **Detail:** `EdFi.DmsConfigurationService.Backend.Mssql.Tests.Integration/OpenIddictDataRepositoryTests.cs` includes `Given_A_Grant_Chosen_As_A_Deadlock_Victim`, whereas the PostgreSQL counterpart has no equivalent test verifying that a PostgreSQL deadlock (`40P01`) propagates without being swallowed or misreported as `LimitExceeded`.
  - **Fix:** Add a `Given_A_Grant_Chosen_As_A_Deadlock_Victim` fixture to `EdFi.DmsConfigurationService.Backend.Postgresql.Tests.Integration/OpenIddictDataRepositoryTests.cs`.
- **[Test Coverage]** `VendorModule.Delete` lock-acquisition conflict (`409`) is only covered via `Update`
  - **Detail:** `VendorModule.Delete` now calls `AcquireVendorLocksAsync` before deleting provider clients or the vendor row, but `VendorModuleTests.cs` has no `Delete`-specific fixture verifying that `ApplicationLockResult.Conflict` aborts `DELETE /v3/vendors/{id}` with `409` before any `DeleteClientAsync` call.
  - **Fix:** Add a `VendorDeleteTestBase` fixture in `VendorModuleTests.cs` where `AcquireApplicationLocksAsync` returns a lock conflict and assert `409` with zero `DeleteClientAsync` or `DeleteVendor` calls.

## ⚪ Nit

- **[Security]** `ApiClientRepository.UpdateApiClient` reads `ClientUuid` before acquiring the `ApiClient` row lock (`Mssql` and `Postgresql` `ApiClientRepository.cs`), which is intentional for deadlock freedom and safe today under the application lock and immutable `ClientUuid` in `self-contained` mode; re-verify `ClientUuid` after the row lock if future changes allow concurrent `ClientUuid` mutation.
- **[Maintainability]** `ClientChanged` token-store refusals in `OpenIddictDataRepository.StoreTokenAsync` (`Mssql:613`, `Postgresql:582`) only log at `LogDebug`, leaving no record at default `Information` levels when a concurrent lifecycle change causes `invalid_client`.
- **[Test Coverage]** `TokenRevocationStartupTests` only exercises `TokenStoreOutcome.Stored` in its HTTP `/connect/token` wiring tests (though `ClientChanged` -> `400 invalid_client` is covered in `OpenIddictTokenManagerTests` and E2E `ClientLifecycleRevocation.feature`).

---

## Specialist Verdicts

| Reviewer | Verdict |
| ---------- | --------- |
| Security | Approved — PR #1420 soundly closes the token-revocation lifecycle gap in `self-contained` mode with strong concurrency, transaction-boundary, input-validation, and log-sanitization controls, leaving only minor deferred `500`-vs-`409` deadlock-mapping improvements. |
| Functionality | COMPLETE — PR #1420 accurately and completely implements transactional token revocation and locked grant re-validation across credential reset, client deletion, vendor deletion, and client un-approval on both PostgreSQL and SQL Server, with Keycloak safely no-oped. |
| Maintainability | Well-structured, thoroughly documented, and adherent to .NET 10 and repository conventions, with only minor duplication and logging/configuration polish needed. |
| Usability | Good — lifecycle revocation and its edge cases are well-reasoned and thoroughly documented, with the main usability gaps being inconsistent PostgreSQL deadlock error mapping (`500` vs `409`) and opaque `500`/`502` recovery surfaces for callers on partial or ambiguous failures. |
| Test Coverage | STRONG — Every lifecycle revocation path (reset, delete, un-approval/re-approval, application and vendor delete), rollback/failure path, DI wiring across all four provider/datastore combinations, and deterministic concurrency interleaving (C-1/C-2/C-3 and orphaned tokens) is verified with strong, non-flaky assertions across unit, mirrored MSSQL/PostgreSQL integration, and E2E suites. |

---

## Summary

PR #1420 is functionally complete, security-approved, and backed by strong unit, mirrored MSSQL/PostgreSQL integration, and E2E test coverage. Before or shortly after merging, the highest-value improvements are aligning PostgreSQL `/connect/token` deadlock handling (`40P01`) with SQL Server's `409` response, clarifying the `500`/`502` recovery surfaces (and `docs/OPERATIONS.md` cross-references) for ambiguous un-approvals and partial vendor deletions, and deduplicating the repeated `DeleteProviderClientAsync` and `StoredClientState`/`RefusalReason` helpers.

## Usage

AI Credits 173.45 (13m 13s)
Tokens     ↑ 5.9m (5.3m cached) • ↓ 68.2k (43.0k reasoning)
  GitHub Copilot • Gemini 4 Hydrogen ↑ 5.9m (5.3m cached) • ↓ 68.2k (43.0k reasoning) • 173.45 AIC

extra skills: none
