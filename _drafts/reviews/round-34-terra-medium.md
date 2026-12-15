# Prompt

> — PR 1420 checked out at commit `01222687f0acc7be5bff159867aae1b956d4208a`. The PR
> description describes the task; no need to read Jira or a GitHub Issue. Save this prompt and your final
> review as ./round-33-terra-medium.md. Do not post to GitHub.

# PR #1420 Review — Revoke self-contained tokens on credential reset, client deletion and un-approval

> Reviewed commit `01222687f0acc7be5bff159867aae1b956d4208a` against its merged main parent. The PR description is from the newer current head; no issue was consulted. The current head was not reviewed.
>
> Reviewed by: Security · Functionality · Maintainability · Usability · Test Coverage
>
> Database tests were not run; `dotnet` is unavailable in this environment.

## 🔴 Critical

None found.

## 🟠 High

- **[Functionality] A grant can cross an un-approval and re-approval without being refused.** In `src/config/backend/EdFi.DmsConfigurationService.Backend.Postgresql/OpenIddict/Repositories/OpenIddictDataRepository.cs:572-579` and the SQL Server counterpart at `src/config/backend/EdFi.DmsConfigurationService.Backend.Mssql/OpenIddict/Repositories/OpenIddictDataRepository.cs:603-610`, revalidation compares only the current secret and approval state. A grant authenticated while approved can pause before storage; an un-approval then revokes existing tokens, and a re-approval restores the same approval and secret. The paused grant subsequently stores and returns a valid token, contrary to the promised revoke-or-refuse guarantee. **Fix:** Track an approval generation across authentication and compare it under the application lock, incrementing it on un-approval; add a deterministic un-approve/re-approve concurrency test on both engines.

## 🟡 Medium

- **[Usability, Test Coverage] SQL Server vendor-delete deadlocks return an unhelpful 500 after provider deletions.** `src/config/backend/EdFi.DmsConfigurationService.Backend.Mssql/Repositories/VendorRepository.cs:491-495` maps deadlock error 1205 to `FailureUnknown`, which the endpoint returns as 500. The identity-provider clients may already have been deleted, while the vendor and API client rows survive. The concurrency fixture at `src/config/backend/EdFi.DmsConfigurationService.Backend.Mssql.Tests.Integration/VendorTests.cs:1115-1117` forces the creator, not the delete, to be the victim. **Fix:** Map a delete-victim deadlock to a retriable conflict and add a deterministic delete-victim test covering rollback and the endpoint response.

- **[Maintainability, Usability] Conflict diagnostics incorrectly say nothing was deleted.** `src/config/frontend/EdFi.DmsConfigurationService.Frontend.AspNetCore/Modules/VendorModule.cs:947-964` deletes provider clients before detecting a concurrent-client conflict, but the warning says “nothing was deleted”; `docs/OWASP-AUTH-COVERAGE.md:219-225` makes the same claim. Operators may wrongly assume surviving API clients still have usable provider credentials. **Fix:** Clarify that the vendor database deletion was rolled back but earlier provider deletions remain committed, and direct operators to retry.

## 🔵 Low

None found.

## ⚪ Nit

None found.

## Specialist Verdicts

| Reviewer | Verdict |
| ---------- | --------- |
| Security | No independent actionable findings; the functionality review identified an approval-state race. |
| Functionality | **PARTIAL** — Revalidation does not detect an intervening un-approval followed by re-approval. |
| Maintainability | Conflict logging obscures partial provider deletion. |
| Usability | Deadlock handling and conflict recovery guidance need correction. |
| Test Coverage | **ADEQUATE** — Lifecycle coverage is substantial, but the delete-victim deadlock path is untested. |

## Summary

Address the approval-state race before merging: an in-flight grant can survive a revocation boundary. Also make SQL Server vendor-delete deadlocks retriable and correct the partial-deletion diagnostics.

## Usage

AI Credits 102.53 (4m 21s)
Tokens     ↑ 4.9m (4.4m cached, 525.7k written) • ↓ 40.5k (7.9k reasoning)
  GitHub Copilot • GPT-6.1 Terra ↑ 4.7m (4.2m cached, 492.5k written) • ↓ 38.1k (7.7k reasoning) • 101.88 AIC
  GitHub Copilot • GPT-6 Luna    ↑ 146.1k (112.9k cached, 33.2k written) • ↓ 2.4k (198 reasoning) • 0.65 AIC

It autorouted something to Luna?

Extra skills: none
