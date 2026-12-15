# Combined Review: PR #1420 (DMS-1493, token revocation in self-contained mode)

## Scope

- Source files: seventeen PR reviews in `reviews/`, merged and deduplicated. Rounds 1-6 were merged first. Rounds 20-25 and then rounds 31-35 were added later.
- Reviewed commit: `01222687f0acc7be5bff159867aae1b956d4208a`. The live PR head had moved to `eb1774b399e7c51ba19c3665bc616072aff3244e` when round 3 ran. Findings refer to the reviewed commit. Round 23 reviewed `eb1774b39` instead (see "Coverage caveats").
- Each finding lists every source that contains it, with that source's rating. Where sources disagree, the highest rating is the heading tier, and every rating is kept in the Sources column.
- Round 22 rates with P-levels; P2 is read as Medium. Its "Optional" items and its recommendations made in prose outside the findings list are recorded as such and count as Nit for the heading tier.
- Where one source bullet covers several findings, each finding gets that bullet's rating and the Sources cell says so.
- Totals: 67 unique findings. High 6, Medium 23, Low 29, Nit 9. C1-C47 came from rounds 1-6, C48-C57 are new in rounds 20-25, and C58-C67 are new in rounds 31-35.
- Rounds 31-34 are `/team-pr-review` runs at medium effort through GitHub Copilot. Round 35 is the Copilot code review agent run online on a recreated copy of the PR. Round 35 is the second run; the first reported no issues and is not merged.

## Source files

| On-disk file | Internal label in file | Specialist model | Notes |
|---|---|---|---|
| `round-1-sonnet55.md` | Round 1 | claude-sonnet-5.5 | Most findings on lock handling, logging and tests |
| `round-2-sol61.md` | Final Review | gpt-6.1-sol | Static review only (`dotnet` unavailable) |
| `round-3-luna6.md` | PR #1420 Review | gpt-6-luna | Static review only (`dotnet` unavailable). Written as this session's review |
| `round-4-astra.md` | "round-10-astra" | GPT-6 Astra | Internal label does not match the file name |
| `round-5-opus.md` | "round-11-opus" | Claude Opus 5.5 | Largest of rounds 1-6; most test-coverage gaps |
| `round-6-haiku55.md` | "round-12-haiku55" | claude-haiku-5.5 | Only source with the High findings |
| `round-20-astra6.md` | PR #1420 code review | GPT-6 Astra | Plain "code review" prompt. No findings |
| `round-21-astra6.md` | Round 21, Astra 6 | GPT-6 Astra | Correctness and simplicity prompt; told not to run tests |
| `round-22-astra6-high.md` | PR #1420 review | GPT-6 Astra, high effort | Same prompt as round 21. Uses P-levels |
| `round-23-astra6-high.md` | PR #1420 Review | GPT-6 Astra, high effort | `/team-pr-review`; reviewed the merged head `eb1774b39` |
| `round-24-astra6-medium.md` | PR #1420 Review | GPT-6 Astra, medium effort | `/team-pr-review`; ran 1,636 unit tests, all passing |
| `round-25-opus-cc.md` | Round 25 | Claude Opus 5.5 through Claude Code | Largest source overall |
| `round-31-mai-medium.md` | PR #1420 Review | MAI Code 2, medium effort | `/team-pr-review`; the only source for C58 and C60 |
| `round-32-hydrogen-medium.md` | PR #1420 Review | Gemini 4 Hydrogen, medium effort | `/team-pr-review`; High finding is the PostgreSQL deadlock (C6) |
| `round-33-neon-medium.md` | PR #1420 Review | Gemini 4 Neon, medium effort | `/team-pr-review`; largest of the five new rounds |
| `round-34-terra-medium.md` | PR #1420 Review | GPT-6.1 Terra, medium effort | `/team-pr-review`; static only. File label says "round-33-terra-medium". Three findings |
| `round-35-copilot-code-review-agent.md` | Copilot Coding Agent (Online) | Copilot (Balanced); model not shown in the logs | Run on a recreated PR with a full description. One finding. The author's working notes are in `GitHub Copilot Code Review Agent.md` and are not merged |

## Coverage caveats

- `round-6-haiku55.md`: its security specialist did not review the MSSQL token store or the `UpdateApiClient` wiring.
- `round-2-sol61.md` and `round-3-luna6.md`: `dotnet` was unavailable, so their findings come from static reading only. Rounds 20-23 are also static only: rounds 20 and 23 failed NuGet restore, and rounds 21 and 22 were told not to run tests.
- `round-23-astra6-high.md` reviewed `eb1774b39`, which includes later fixes. It could not report anything fixed after `01222687f`. It explicitly declined C2 (the final docs describe the Keycloak change) and C4 (an accepted limitation).
- `round-20-astra6.md` and `round-21-astra6.md` end with answers to the user's follow-up questions. Those answers are not merged here. In round 21, the model agreed with C8 when asked.
- `round-34-terra-medium.md`: `dotnet` was unavailable, so it is static only. Its usage block shows a small share of one request (0.65 credits) routed to GPT-6 Luna.
- `round-35-copilot-code-review-agent.md`: the first run of the same agent, on a PR with a one-line description, reported no issues. The second run, merged here, had the full description. The agent's log gives no model name and no test results.
- Rounds 31-33 do not say whether tests ran. Their findings read as static analysis.
- Internal round labels differ from the file names in `round-4-astra.md`, `round-5-opus.md` and `round-6-haiku55.md`. This report cites file names only.

## Verification of citations

Checked against `git show 01222687f:<path>`:

- `IdentityModule.cs:408`: the fallback 500 `server_error` branch. Confirmed (C18 context).
- `OpenIddictDataRepository.cs:606-613` (PostgreSQL): the `LockNotAvailable` (55P03) catch is at lines 606-607 and the deadlock comment is above it. Confirmed.
- `VendorModule.cs:962-967`: the "nothing was deleted" warning message is at line 964. Confirmed.
- `OpenIddictDataRepositoryTests.cs:4523`: the MSSQL deadlock-victim fixture class. Confirmed.
- C48: `docs/API-CLIENT-AND-INSTANCE-CONFIGURATION.md:257-259` ("disable it … or delete it") and `:369-370` ("the old one stops working"). Neither mentions the DMS acceptance window. Confirmed.
- C49: PostgreSQL `ReadStoredClientStateSql` uses `COALESCE((SELECT BOOL_AND(...)), true)`, and its XML doc says a client with no API client counts as approved. Confirmed.
- C50: `docs/CONFIGURATION.md:1421` and `docs/DOCKER.md:128` say a value below 1 disables enforcement, with no mention of the lock. Confirmed.
- C51: `KeycloakClientRepository.DeleteClientAsync` logs every `FlurlHttpException` at Error before mapping 404 to not-found. The file is unchanged by the PR. Confirmed.
- C52: PostgreSQL `ApiClientRepository.UpdateApiClient` reads `ClientUuid` and returns not-found before the `!command.IsApproved` check, then repeats the not-found check on the locked read. Confirmed.
- C53: SQL Server `VendorRepository.DeleteVendor` catches every exception as `FailureUnknown`, and the vendor-creation fixture runs `SET DEADLOCK_PRIORITY LOW` on the creator (`VendorTests.cs:1116`). Confirmed. Commit `403e4f4d4` ("Map vendor-delete deadlocks to 409") later fixed it.
- C54: the guard compares `(Id, ClientUuid)` pairs. No vendor test on either engine replaces a client's UUID while keeping its row ID. Confirmed.
- C55, C56, C57: `CS-AUTH.md:574-591`, `TokenRevocationStartupTests.ParticipantHeldBy` (reflection over `BindingFlags.NonPublic` fields) and the `OpenIddictClientRepository` reset and delete catch blocks (no client id in the message). Confirmed.
- C58-C67 were checked against `git show 01222687f:<path>`, fetched from the upstream repository:
  - C58: `ResetCredentialsAsync` rolls back and returns not-found when `UpdateClientSecretAsync` changes no rows, before `RevokeTokensForApplicationAsync`. Confirmed.
  - C59: `endpoints.MapSecuredDelete("/v3/vendors/{id}", Delete)` has no `Produces` call, while the neighbouring endpoints do. Confirmed.
  - C62: `ScriptedResult` lock failures appear only in the update fixtures, before `VendorDeleteTestBase`. Partly confirmed.
  - C65: the SQL Server test asserts only `NotBeNull().And.NotBe(SentinelRedemptionDate)`. Confirmed.
  - C66: `DeleteVendor` calls `CommitAsync` on the `vendorId is null` exit. Confirmed.
  - C67: re-validation under the lock reads only `ClientSecret` and the `BOOL_AND(IsApproved)` state, so a restored secret and approval pass. Confirmed as described; the rating is a judgement.
  - C57 (the `Guid.Parse` addition): `Guid.Parse(clientUuid)` is inside the try block. Confirmed.
  - C60, C61, C63 and C64 were not checked.
- Not verified: `round-6-haiku55.md` citations for the residual-window wording in `CS-AUTH.md:642` and `OWASP-AUTH-COVERAGE.md:193` (C43). The source file itself marks these as not independently verified. C45 is now confirmed by `round-25-opus-cc.md` and by commit `403e4f4d4`.

## Findings: High

| ID | Finding | Sources (rating) |
|---|---|---|
| C2 | Vendor-delete rework is undocumented. The PR description omits it, it changes Keycloak behavior, adds 409 and 502 responses, and changes `IVendorRepository.DeleteVendor`. The PR description and `CS-AUTH.md:448` say Keycloak mode is unchanged. | `round-1-sonnet55.md` (Medium); `round-5-opus.md` (Medium); `round-6-haiku55.md` (High); `round-21-astra6.md` (Low); `round-22-astra6-high.md` (prose); `round-25-opus-cc.md` (Medium) |
| C4 | Clients orphaned by vendor deletions made before this PR can still obtain tokens. No cleanup or detection path exists. | `round-5-opus.md` (Medium); `round-6-haiku55.md` (Medium); `round-25-opus-cc.md` (Medium); `round-31-mai-medium.md` (High); `round-33-neon-medium.md` (Low, as missing audit guidance) |
| C6 | PostgreSQL deadlock (40P01) returns 500 `server_error`. SQL Server returns 409. The PostgreSQL catch handles only 55P03 (`OpenIddictDataRepository.cs:606-613`). | `round-1-sonnet55.md` (Medium); `round-3-luna6.md` (Low); `round-5-opus.md` (Low); `round-6-haiku55.md` (Medium); `round-25-opus-cc.md` (Medium, part of the deadlock item); `round-32-hydrogen-medium.md` (High); `round-33-neon-medium.md` (Medium) |
| C8 | The MSSQL deadlock-victim test does not prove a deadlock. A lock timeout produces the same outcome, so the test passes either way (`OpenIddictDataRepositoryTests.cs:4523-4600`). | `round-6-haiku55.md` (High) |
| C58 | Resetting a client whose application row is missing rolls back without revoking its orphaned tokens, though delete revokes and commits them. The unit fixture codifies this (`OpenIddictClientRepository.cs:~510-516`, `OpenIddictClientRepositoryTests.cs:712-741`). | `round-31-mai-medium.md` (High) |
| C67 | A grant that authenticated while approved can pause across an un-approval and a re-approval and then store a token. Re-validation compares only the secret and the approval flag, and both are restored. The token goes to a client that is approved with the same secret at store time, so the real impact is small. | `round-34-terra-medium.md` (High) |
## Findings: Medium

| ID | Finding | Sources (rating) |
|---|---|---|
| C1 | Partial vendor deletion: the "nothing was deleted" warning and documentation are wrong. The 502 detail gives no partial-state or retry guidance (`VendorModule.cs:962-967`, `1015-1018`). The unit test `It_deletes_nothing_on_the_first_attempt` repeats the claim but checks only the vendor event. | `round-2-sol61.md` (Low); `round-4-astra.md` (Low); `round-5-opus.md` (Low); `round-21-astra6.md` (Low); `round-22-astra6-high.md` (P2); `round-24-astra6-medium.md` (Low); `round-31-mai-medium.md` (Medium); `round-32-hydrogen-medium.md` (Medium); `round-33-neon-medium.md` (Medium); `round-34-terra-medium.md` (Medium); `round-35-copilot-code-review-agent.md` (Medium) |
| C3 | The PR description's E2E inventory is wrong: 5 scenarios where 6 exist, and the SQL Server lane tagging for scenarios 01-03 and 06 is incorrect. | `round-1-sonnet55.md` (Low); `round-5-opus.md` (Nit); `round-6-haiku55.md` (Low); `round-25-opus-cc.md` (Medium, part of the vendor-delete item) |
| C7 | No PostgreSQL deadlock-victim integration test. | `round-1-sonnet55.md` (Medium); `round-3-luna6.md` (Low); `round-6-haiku55.md` (Medium); `round-31-mai-medium.md` (Medium); `round-32-hydrogen-medium.md` (Low); `round-33-neon-medium.md` (Medium, with C26) |
| C9 | On SQL Server, reset and delete can deadlock with the expired-token sweep, and the deadlock returns 500. | `round-1-sonnet55.md` (Medium); `round-5-opus.md` (Low); `round-25-opus-cc.md` (Medium, part of the deadlock item) |
| C10 | Reset, delete and un-approval lock waits have no lock timeout. Failures become a generic 500. | `round-1-sonnet55.md` (Medium); `round-25-opus-cc.md` (Low) |
| C11 | The 5000 ms grant lock timeout is hard-coded. It is not configurable and ignores `ApplicationLockSettings:AcquireTimeout`. | `round-1-sonnet55.md` (Low); `round-6-haiku55.md` (Low); `round-31-mai-medium.md` (Medium); `round-32-hydrogen-medium.md` (Low) |
| C13 | Engine-duplicated lock, refusal and outcome logic: `RefusalReason`, `StoredClientState`, revalidation, `LockApplicationAsync`, revoke, and the 5000 ms constant. `VendorRepository` is included. | `round-1-sonnet55.md` (Medium); `round-5-opus.md` (Medium); `round-6-haiku55.md` (Medium); `round-22-astra6-high.md` (prose); `round-25-opus-cc.md` (Medium); `round-31-mai-medium.md` (Medium); `round-32-hydrogen-medium.md` (Medium); `round-33-neon-medium.md` (Low) |
| C14 | The approval subquery is duplicated four times across engines. | `round-5-opus.md` (Medium) |
| C15 | `StoreTokenAsync` mixes too many concerns. Extract helpers. | `round-1-sonnet55.md` (Medium) |
| C18 | A repeat un-approval after a committed first attempt answers 500 "revocation unconfirmed", including in Keycloak mode (`ApiClientModule.cs:1338-1351`). **Sources disagree on intent.** | `round-1-sonnet55.md` (Low, intentional); `round-5-opus.md` (Low, regression); `round-25-opus-cc.md` (Low); `round-31-mai-medium.md` (Medium); `round-32-hydrogen-medium.md` (Medium) |
| C21 | Logging: count-0 is logged at Info; un-approval logs before commit and emits duplicate lines; refusal is logged at Debug; reset and delete share identical text; identifiers are mixed; no grant-lock timeout warning. The "outstanding" count includes unswept expired rows, and no line names the audit user. | `round-1-sonnet55.md` (Low); `round-5-opus.md` (Low); `round-6-haiku55.md` (Low); `round-25-opus-cc.md` (Medium); `round-32-hydrogen-medium.md` (Nit, `ClientChanged` refusals logged at Debug) |
| C25 | No test for un-approval racing a grant's `ApiClient` read. Lock-order deadlock risk is untested. Round 24 adds that the SQL Server fixture's simulated grant never reads approval, so moving the `ApiClient` lock earlier would leave it green. | `round-5-opus.md` (Medium); `round-24-astra6-medium.md` (Medium); `round-25-opus-cc.md` (Medium, as un-approval versus a claim-set rename) |
| C26 | The lock-timeout fixture lacks the 0 and -1 limit cases. | `round-5-opus.md` (Low); `round-25-opus-cc.md` (Low); `round-33-neon-medium.md` (Medium, as the disabled-limit case) |
| C35 | Three different lock-acquisition styles across reset, delete and un-approval. `StoreTokenAsync` runs the lock SQL inline instead of calling `LockApplicationAsync`. | `round-5-opus.md` (Low); `round-21-astra6.md` (Low); `round-22-astra6-high.md` (prose); `round-25-opus-cc.md` (Medium) |
| C36 | `IUnapprovalTokenRevocation` lives in the Repositories namespace and assumes a shared database. | `round-5-opus.md` (Low); `round-25-opus-cc.md` (Low); `round-31-mai-medium.md` (Medium, raw `IDbConnection` and `IDbTransaction` in the interface) |
| C40 | `VendorModule.DeleteProviderClientAsync` duplicates `ApplicationModule`'s result mapping. | `round-5-opus.md` (Low); `round-25-opus-cc.md` (Medium); `round-31-mai-medium.md` (Medium, as vendor-delete orchestration); `round-32-hydrogen-medium.md` (Medium); `round-33-neon-medium.md` (Medium) |
| C41 | About 3,000 lines of integration fixtures are duplicated across engines. This matches the existing pattern. | `round-5-opus.md` (Low); `round-25-opus-cc.md` (Low); `round-33-neon-medium.md` (Medium) |
| C42 | No changelog entry for admin-visible behavior changes. | `round-5-opus.md` (Medium); `round-25-opus-cc.md` (Medium) |
| C48 | The admin guide implies that un-approval or deletion cuts off access immediately. It omits the DMS acceptance window (`exp` plus clock skew), that Keycloak mode revokes nothing, and that re-approval does not revive tokens (`docs/API-CLIENT-AND-INSTANCE-CONFIGURATION.md:257-259`, `369-370`). | `round-25-opus-cc.md` (Medium) |
| C51 | On a vendor-delete retry in Keycloak mode, `KeycloakClientRepository.DeleteClientAsync` logs the expected 404 at Error with a stack trace before treating the client as gone. | `round-25-opus-cc.md` (Medium, part of the vendor-delete item) |
| C52 | `UpdateApiClient` reads `ClientUuid` on every update, though only un-approval uses it, and repeats a not-found check the locked read already makes. It lengthens a ~300-line method on both engines. | `round-21-astra6.md` (Low); `round-22-astra6-high.md` (Optional); `round-25-opus-cc.md` (Medium); `round-33-neon-medium.md` (Medium) |
| C53 | On SQL Server, a vendor delete chosen as the deadlock victim against a concurrent client creation returns 500, not the documented retriable 409 (`VendorRepository.cs:491-495`). The only fixture forces the creator to lose (`SET DEADLOCK_PRIORITY LOW`, `VendorTests.cs:1116`). | `round-22-astra6-high.md` (P2); `round-25-opus-cc.md` (Medium, part of the deadlock item); `round-34-terra-medium.md` (Medium) |
| C54 | No test replaces a vendor client's `ClientUuid` while keeping its row ID, so a guard that compared only IDs would pass every vendor-delete test. | `round-23-astra6-high.md` (Medium); `round-33-neon-medium.md` (Medium, with moved-client and cross-tenant cases) |
## Findings: Low

| ID | Finding | Sources (rating) |
|---|---|---|
| C5 | Keycloak mode revokes nothing (`NoOpUnapprovalTokenRevocation.cs:17-23`). | `round-5-opus.md` (Low) |
| C12 | Every grant holds a pooled connection for up to 5 s. There is no rate limit or try-lock. | `round-5-opus.md` (Low) |
| C16 | `DeleteApplicationByIdAsync` and `RevokeTokensForApplicationAsync` accept a nullable transaction (`IOpenIddictDataRepository.cs:85-89`, `208-212`). | `round-1-sonnet55.md` (Low); `round-3-luna6.md` (Low); `round-5-opus.md` (Low); `round-25-opus-cc.md` (Low) |
| C17 | Revocation uses `Status <> 'revoked'`, which skips NULL status. | `round-1-sonnet55.md` (Low) |
| C19 | 409 `temporarily_unavailable` has no `Retry-After`. The description blames only concurrency. The 409 versus RFC 503 choice is deliberate. Un-approval failure gives no retry hint. | `round-1-sonnet55.md` (Low); `round-5-opus.md` (Nit); `round-6-haiku55.md` (Low); `round-25-opus-cc.md` (Low); `round-32-hydrogen-medium.md` (Low) |
| C20 | `FailureUnknown(ex.Message)` could leak database error text if it reaches clients. | `round-1-sonnet55.md` (Low) |
| C23 | No backend integration test for vendor-delete or application-delete revocation. Coverage is E2E only. | `round-1-sonnet55.md` (Low) |
| C24 | E2E scenarios 04 and 05 are not tagged `@MssqlRepresentative`. | `round-1-sonnet55.md` (Low); `round-25-opus-cc.md` (Nit) |
| C27 | `Given_A_Grant_Blocked_By_A_Lifecycle_Transaction` hand-writes SQL instead of calling production repositories. | `round-5-opus.md` (Low); `round-25-opus-cc.md` (Low) |
| C28 | No cross-tenant un-approval test with a recording participant. | `round-5-opus.md` (Low); `round-25-opus-cc.md` (Low); `round-33-neon-medium.md` (Low) |
| C29 | The ambiguous un-approval module test has weak assertions. | `round-5-opus.md` (Low); `round-25-opus-cc.md` (Low) |
| C30 | `VendorRepository.DeleteVendor` exception, rollback and `FailureUnknown` paths are untested. | `round-5-opus.md` (Low); `round-25-opus-cc.md` (Low, as module-level lock and pre-read failures) |
| C31 | The null stored `ClientSecret` path is untested. | `round-5-opus.md` (Low) |
| C32 | The concurrency fixture's 3 s and 4 s observation timeouts are tight against the 5 s lock timeout. | `round-5-opus.md` (Nit); `round-25-opus-cc.md` (Low) |
| C33 | Polling `Task.Delay` loops are acceptable. Residual CI-load risk only. **No action.** | `round-1-sonnet55.md` (Low) |
| C34 | Un-approval reads `ClientUuid` before taking the `ApiClient` lock. No current defect. | `round-5-opus.md` (Nit); `round-25-opus-cc.md` (Low); `round-32-hydrogen-medium.md` (Nit) |
| C37 | Unreachable `ClientNotFound` and null branches are not labelled as defensive. `lockedState!` uses a null-forgiving operator. | `round-1-sonnet55.md` (Low); `round-5-opus.md` (Nit); `round-21-astra6.md` (Low); `round-22-astra6-high.md` (Optional); `round-33-neon-medium.md` (Low) |
| C38 | The `IUnapprovalTokenRevocation` registration is repeated in four places. | `round-1-sonnet55.md` (Low) |
| C43 | Residual stateless window (expiry plus clock skew) is not in the OpenAPI spec. The wording differs between `CS-AUTH.md` and `OWASP-AUTH-COVERAGE.md`. | `round-5-opus.md` (Low); `round-6-haiku55.md` (Low) |
| C44 | `TokenStoreOutcome.LockTimeout` also covers deadlock victims. The name misstates the meaning. | `round-6-haiku55.md` (Low) |
| C45 | PostgreSQL `RevokeTokensForApplicationAsync` uses `CURRENT_TIMESTAMP AT TIME ZONE 'UTC'`, while `RevokeTokenAsync` does not. Fixed later in `403e4f4d4`. | `round-6-haiku55.md` (Low); `round-25-opus-cc.md` (Low) |
| C49 | The re-check under the lock treats a client with no `ApiClient` row as approved (`COALESCE(..., true)` in `ReadStoredClientStateSql`). This is inherited and not reachable today, but a future database-first delete would fail open. | `round-25-opus-cc.md` (Low) |
| C50 | `docs/CONFIGURATION.md:1421` and `docs/DOCKER.md:128` say a limit below 1 disables enforcement, but grants still serialize on the lock and can answer 409. | `round-25-opus-cc.md` (Low) |
| C59 | `DELETE /v3/vendors/{id}` is mapped with no `Produces` metadata, so the OpenAPI contract omits its 409, 500 and 502 responses and their retry meaning. `ApiClientOpenApiMetadata.cs` does not mention token revocation on un-approval or reset (`VendorModule.cs:64`). | `round-31-mai-medium.md` (Low); `round-33-neon-medium.md` (Low) |
| C60 | The reset E2E scenario overwrites the captured credential slot and never shows that the old secret is refused with `400 invalid_client` (`ClientLifecycleRevocation.feature`, scenario 01). | `round-31-mai-medium.md` (Low) |
| C61 | `docs/OPERATIONS.md` has no cross-reference to `CS-AUTH.md` "Confirming a lifecycle revocation" or a summary of safe-retry behavior for operators. | `round-32-hydrogen-medium.md` (Low) |
| C62 | No `VendorModule` unit test has `AcquireApplicationLocksAsync` fail on `DELETE /v3/vendors/{id}` and asserts a 409 with no `DeleteClientAsync` or `DeleteVendor` call. The scripted lock failures are only in the update fixtures. | `round-32-hydrogen-medium.md` (Low); `round-33-neon-medium.md` (Low) |
| C64 | The lock-ordering contract (callers of `IUnapprovalTokenRevocation.RevokeOutstandingTokensAsync` must not hold an exclusive `ApiClient` lock) is documented only in `ApiClientRepository` comments, not on the interface. | `round-33-neon-medium.md` (Low) |
| C65 | The SQL Server `RevokeTokensForApplicationAsync` test checks only `NotBeNull().And.NotBe(SentinelRedemptionDate)`. It sets no UTC bound, unlike the PostgreSQL test (`OpenIddictDataRepositoryTests.cs:1475-1482`). | `round-33-neon-medium.md` (Low) |
## Findings: Nit

| ID | Finding | Sources (rating) |
|---|---|---|
| C22 | Sanitization is inconsistent: `SanitizeForLog` is applied to a Guid, and there is a private helper versus a direct call. | `round-5-opus.md` (Nit); `round-6-haiku55.md` (Nit) |
| C39 | Synchronous `Commit`/`Rollback` in async methods. Success is logged inside the try block after commit. | `round-1-sonnet55.md` (Nit) |
| C46 | The vendor SQL interpolates a fixed `TenantWhereClause` fragment. There is no injection path. **No action.** | `round-6-haiku55.md` (Nit) |
| C47 | The CS-AUTH lifecycle section is dense. Add an operator checklist. | `round-5-opus.md` (Nit) |
| C55 | The docs say retries are safe but don't say a retried delete answers 404 once the first delete committed (`CS-AUTH.md:574-591`). | `round-25-opus-cc.md` (Nit) |
| C56 | `TokenRevocationStartupTests.ParticipantHeldBy` reads a compiler-generated primary-constructor field through reflection. | `round-25-opus-cc.md` (Nit) |
| C57 | The reset and delete catch blocks in `OpenIddictClientRepository` don't log the client id. | `round-25-opus-cc.md` (Nit); `round-32-hydrogen-medium.md` (Low, with `Guid.Parse` inside the try block) |
| C63 | `TokenRevocationStartupTests` exercises only `TokenStoreOutcome.Stored` through `/connect/token`. `ClientChanged` to `400 invalid_client` is covered elsewhere. | `round-32-hydrogen-medium.md` (Nit) |
| C66 | `VendorRepository.DeleteVendor` commits on the read-only `vendorId is null` exit, where the neighbouring `FailureClientsChanged` path uses `RollbackSafelyAsync` (SQL Server `:436-440`). | `round-33-neon-medium.md` (Nit) |

## Conflicts that need a decision

- **C2, vendor-delete scope:** Medium in rounds 1, 5 and 25, High in round 6, Low in round 21, and an unrated prose note in round 22. Round 23 (at the merged head) declined it. Heading tier is High (highest reported).
- **C1, partial vendor deletion message:** Low in five sources, P2 (Medium) in round 22. Heading tier is Medium.
- **C3, E2E inventory:** Nit in round 5, Low in rounds 1 and 6, Medium in round 25 only because it is bundled into the Medium vendor-delete item.
- **C6, PostgreSQL deadlock response:** Medium in rounds 1, 6 and 25, Low in round 3 and round 5. Heading tier is Medium.
- **C18, repeat un-approval 500:** Round 1 calls it intentional. Round 5 calls it a regression. Round 25 asks for the retry advice to move into the response. All rate it Low. This needs a product decision, not a severity call.
- **C8, MSSQL deadlock test:** High in round 6 only. Round 21 agreed with it only when asked, at Medium, and that answer is not merged.
- **C19, Retry-After on 409:** Round 5 rates it Nit; rounds 1, 6 and 25 rate it Low.
- **C52, extra `ClientUuid` read:** Low in round 21, Optional in round 22, Medium in rounds 25 and 33.
- **C4, orphaned clients:** Medium in rounds 5, 6 and 25, High in round 31, Low in round 33 (as missing audit guidance). Heading tier is High (highest reported); the baseline rating is Medium.
- **C6, PostgreSQL deadlock response:** now also High in round 32 and Medium in round 33. Heading tier moves to High.
- **C18, repeat un-approval 500:** now Medium in rounds 31 and 32. The product-decision question is unchanged.
- **C67, un-approval then re-approval during a grant:** High in round 34, the only source. No other round raised it. The token goes to a client that is approved with the same secret, so the baseline rates it Nit-Low.
- **C58, reset with a missing application row:** High in round 31, the only source. No other round raised it. The baseline rates it Low: it needs an application row that was removed outside the lifecycle paths.

## Coverage notes

- The round 6 security specialist did not review the MSSQL token store or the `UpdateApiClient` wiring. Findings for those areas may be missing.
- Rounds 2, 3 and 20-23 have no runtime results. Round 24 ran unit tests only.
- Rounds 31-35 add no runtime results. Round 35's agent could not reach `api.github.com` from its firewall and had no database.
- Round 23 reviewed a later commit, so its absence from a finding does not mean it missed it.
- Model choices, prompts and effort levels differ across rounds, so ratings are not directly comparable.
