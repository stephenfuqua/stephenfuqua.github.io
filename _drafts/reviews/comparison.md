# Model Comparison: Round Reviews vs Meta-Review Baseline

## Scope and method

- Sources: all twelve rounds in `reviews/` (rounds 1-6 and 20-25), plus a hypothetical merged report of the Haiku and Sonnet runs.
- Findings: `reviews/combined-reviews.md`, now 57 findings (C1-C57). C1-C47 came from rounds 1-6. C48-C57 are new in rounds 20-25.
- Data: per-finding ratings from the "Sources (rating)" column of `combined-reviews.md`. For rounds 20-25, that column was filled by reading each round file and mapping its findings by hand.
- Baseline:
  - C1-C47: the "Reassessed" severity in `reviews/meta-review.md`.
  - C48-C57: a baseline extension rated for this comparison and checked against `01222687f` (see "Baseline extension" below). `meta-review.md` itself is unchanged.
- Baseline scale: No-action/Invalid = 0, Nit = 1, Nit-Low = 1.5, Low = 2, Low-Medium = 2.5, Medium = 3. Source ratings: Nit = 1, Low = 2, Medium = 3, High = 4.
- Rating rules for rounds 20-25:
  - Round 22's P2 counts as Medium.
  - Its "Optional" items and its prose recommendations count as Nit.
  - Where one bullet covers several C-IDs, each gets that bullet's rating.
- Weighting: each finding is weighted by its baseline value, so Medium counts 3, Low 2 and Nit 1. Findings the baseline rates No-action or Invalid carry no coverage weight and count as false positives when reported.
- Actionable baseline findings: 52 of 57, total weight 86.0. The five excluded are C5, C20, C33, C41 and C46. Before the extension it was 42 findings and 71.5 points, so every coverage percentage below is lower than in the earlier version of this file.

## Baseline extension (C48-C57)

`meta-review.md` predates rounds 20-25, so it has no rating for their new findings. Each one was checked against `git show 01222687f:<path>` in the Data-Management-Service repository and rated using the meta-review's own habits: docs and design gaps are Low, cosmetic items are Nit, and test-coverage gaps are Low.

| ID  | Reassessed | Verified | Rationale |
| --- | ---------- | -------- | --------- |
| C48 | Low        | Yes      | The admin guide says to "disable it … or delete it" and that a reset makes "the old one stop working", with no DMS acceptance window. CS-AUTH has the facts; operators read the guide. Same class as C43. |
| C49 | Low        | Yes      | `COALESCE(..., true)` is inherited from `GetClientCredentialAsync` and documented in the XML doc. Not reachable through current flows. Speculative, like C36. |
| C50 | Nit        | Yes      | "Below 1 disables enforcement" omits the lock wait. A description gap, like C19. |
| C51 | Nit        | Yes      | Keycloak's Error-level 404 log is pre-existing code that vendor-delete retries now reach. Cosmetic logging. |
| C52 | Nit        | Yes      | One extra indexed read per update, plus a repeated not-found check. Simplicity, not a defect. |
| C53 | Low-Medium | Yes      | The catch-all turns 1205 into a 500, against the documented retriable 409, and the only fixture forces the other side to lose. It fails closed and is retriable, like C9. It is rated higher because an existing fixture builds the interleaving, the documented response is wrong, and the author fixed it before merge (`403e4f4d4`). |
| C54 | Low        | Yes      | The guard compares `(Id, ClientUuid)`, but no test replaces a UUID while keeping the row ID. A mutation-test gap, like C26. |
| C55 | Nit        | Yes      | Documentation suggestion. |
| C56 | Nit        | Yes      | Deliberate and commented reflection in a test. |
| C57 | Nit        | Yes      | The catch blocks log without the client id. Cosmetic logging. |

## Summary

| Rank     | Model (round)                  | Findings reported | Weighted coverage | Precision      | Severity[^1]        | Bias  | Unique finds  | False positives   | Composite |
| -------- | ------------------------------ | ----------------- | ----------------- | -------------- | ------------------- | ----- | ------------- | ----------------- | --------- |
| 1        | Opus 5.5, Claude Code (25)     | 35                | 57.0 pts (66.3%)  | 97.1% (34/35)  | 13/34 (38%) / 30/34 | +0.65 | 7 (9.0 pts)   | 1 (C41)           | 55.0      |
| 2        | Claude Opus 5.5 (5)            | 32                | 53.0 pts (61.6%)  | 93.8% (30/32)  | 23/30 (77%) / 30/30 | +0.20 | 4 (7.0 pts)   | 2 (C5, C41)       | 49.0      |
| 3        | Haiku 5.5 + Sonnet 5.5 (1 + 6) | 28                | 41.0 pts (47.7%)  | 89.3% (25/28)  | 8/25 (32%) / 23/25  | +0.72 | 8 (12.0 pts)  | 3 (C20, C33, C46) | 35.0      |
| 4        | Claude Sonnet 5.5 (1)          | 21                | 30.0 pts (34.9%)  | 90.5% (19/21)  | 5/19 (26%) / 18/19  | +0.74 | 5 (6.0 pts)   | 2 (C20, C33)      | 26.0      |
| 5        | Claude Haiku 5.5 (6)           | 15                | 25.5 pts (29.7%)  | 93.3% (14/15)  | 5/14 (36%) / 13/14  | +0.68 | 2 (4.0 pts)   | 1 (C46)           | 23.5      |
| 6        | GPT-6 Astra, high (22)         | 7                 | 13.5 pts (15.7%)  | 100% (7/7)     | 2/7 / 6/7           | -0.36 | 0             | 0                 | 13.5      |
| 7        | GPT-6 Astra (21)               | 5                 | 9.0 pts (10.5%)   | 100% (5/5)     | 2/5 / 5/5           | +0.20 | 0             | 0                 | 9.0       |
| 8        | GPT-6 Luna (3)                 | 3                 | 5.0 pts (5.8%)    | 100% (3/3)     | 2/3 / 3/3           | +0.33 | 0             | 0                 | 5.0       |
| 9        | GPT-6 Astra, medium (24)       | 2                 | 4.0 pts (4.7%)    | 100% (2/2)     | 1/2 / 2/2           | +0.50 | 0             | 0                 | 4.0       |
| 10 (tie) | GPT-6 Astra, high (23)[^2]     | 1                 | 2.0 pts (2.3%)    | 100% (1/1)     | 0/1 / 1/1           | +1.00 | 1 (2.0 pts)   | 0                 | 2.0       |
| 10 (tie) | GPT-6.1 Sol (2)                | 1                 | 2.0 pts (2.3%)    | 100% (1/1)     | 1/1 / 1/1           | 0.00  | 0             | 0                 | 2.0       |
| 10 (tie) | GPT-6 Astra (4)                | 1                 | 2.0 pts (2.3%)    | 100% (1/1)     | 1/1 / 1/1           | 0.00  | 0             | 0                 | 2.0       |
| 13       | GPT-6 Astra (20)               | 0                 | 0.0 pts (0%)      | n/a            | n/a                 | n/a   | 0             | 0                 | 0.0       |

[^1]: exact / within one step
[^2]: Reviewed the merged head `eb1774b39`, not `01222687f`. See its profile.

Definitions:

- Precision: share of reported findings whose baseline is above No-action.
- Bias: mean of (source rating - baseline) over actionable findings. Positive means over-rating.
- Unique finds: actionable C-IDs that no other round reported. Each round is its own source, so an Astra-only finding reported by two Astra rounds is unique to neither. For the combined row, unique means found by round 1 or 6 and by no other round.
- Composite: weighted coverage points minus 2 points per false positive. It is a judgment call, not a validated measure.

The combined row is a hypothetical merged report from the Haiku and Sonnet runs, scored in "Combined Haiku + Sonnet scoring" below. Its figures are not the sum of the two rows below it, because overlapping findings count once and the higher rating is kept.

What changed from the earlier version of this file:

- Round 25 moves from second to first. Its eight previously unscored findings, plus one sub-point of its deadlock bullet, now have C-IDs (C48-C53, C55-C57), worth 12.5 points.
- Unique finds fell for every round in rounds 1-6, because round 25 re-found many of them: Opus (round 5) from 16 to 4, Sonnet from 7 to 5, Haiku from 3 to 2, and the combined entry from 11 to 8.
- Rounds 20-24 are new. Round 23 is the only one with a unique find (C54).

## Cost

Lowest to highest:

| Model (round)                            | AI Credits | Input Tokens | Output Tokens |
| ---------------------------------------- | ---------- | ------------ | ------------- |
| Claude Haiku 5.5 (6)                     | 7.26       | 1.7m         | 51.4k         |
| GPT-6 Luna (3)                           | 14.63      | 5.9m         | 77.4k         |
| Claude Sonnet 5.5 (1)                    | 173.72     | 3.6m         | 37.3k         |
| Claude Haiku 5.5 + Sonnet 5.5 (combined) | 180.98     | 5.3m         | 88.7k         |
| GPT-6.1 Sol (2)                          | 280.92     | 8.4m         | 38.1k         |
| GPT-6 Astra (21)                         | 409.54     | 1.8m         | 10.7k         |
| GPT-6 Astra (20)                         | 432.84[^3] | 2.1m         | 10.4k         |
| GPT-6 Astra, high (22)                   | 471.93     | 2.3m         | 11.4k         |
| Claude Opus 5.5 (5)                      | 848.05     | 13.7m        | 105.3k        |
| GPT-6 Astra (4)                          | 1,126.19   | 5.4m         | 24.8k         |
| GPT-6 Astra, high (23)                   | 2,240.67   | 10.8m        | 64.5k         |
| GPT-6 Astra, medium (24)                 | 2,532.66   | 12.6m        | 60.0k         |
| Claude Opus 5.5, Claude Code (25)        | ~4,300[^4] | 22.8m        | 129.6k        |

[^3]: Includes 10.33 credits of Claude Sonnet 5.5 from context that was not cleared before the review.
[^4]: Claude Code reported $11.18, not AI Credits. The credit figure converts it at $0.0026 per AI credit, the Copilot Enterprise rate quoted in the blog post. Claude Code's figure is an API list-price estimate, so the conversion is approximate. Input is 103.3k uncached + 22.0m cache read + 710.8k cache write.

### Cost versus effectiveness

Mermaid has no true scatter plot, so this is a quadrant chart. Both axes are scaled to 0-1:

- X (cost) is log10(AI Credits), rescaled so 6.3 credits maps to 0 and 6,300 credits maps to 1. A log scale is needed because costs span 7 to about 4,300 credits.
- Y (effectiveness) is the composite score divided by the best score (round 25, 55.0). The best score changed from 49.0, so every y value changed from the earlier version of this chart.

```mermaid
quadrantChart
    title Cost (AI Credits, log scale) vs effectiveness (Composite)
    x-axis Lower cost --> Higher cost
    y-axis Lower composite --> Higher composite
    quadrant-1 Costly, effective
    quadrant-2 Cheap, effective
    quadrant-3 Cheap, ineffective
    quadrant-4 Costly, ineffective
    "Haiku 5.5 (7.26, 23.5)": [0.02, 0.43]
    "GPT-6 Luna (14.63, 5.0)": [0.12, 0.09]
    "Sonnet 5.5 (173.72, 26.0)": [0.48, 0.47]
    "Haiku + Sonnet (180.98, 35.0)": [0.49, 0.64]
    "GPT-6.1 Sol (280.92, 2.0)": [0.55, 0.04]
    "Astra R21 (409.54, 9.0)": [0.60, 0.16]
    "Astra R20 (432.84, 0.0)": [0.61, 0.00]
    "Astra R22 high (471.93, 13.5)": [0.62, 0.25]
    "Opus 5.5 (848.05, 49.0)": [0.71, 0.89]
    "Astra R4 (1,126.19, 2.0)": [0.75, 0.04]
    "Astra R23 high (2,240.67, 2.0)": [0.85, 0.04]
    "Astra R24 medium (2,532.66, 4.0)": [0.87, 0.07]
    "Opus 5.5 CC (~4,300, 55.0)": [0.94, 0.999]
```

| Model (round)                            | AI Credits | Composite | Composite per 100 credits |
| ---------------------------------------- | ---------- | --------- | ------------------------- |
| Claude Haiku 5.5 (6)                     | 7.26       | 23.5      | 323.7                     |
| GPT-6 Luna (3)                           | 14.63      | 5.0       | 34.2                      |
| Claude Haiku 5.5 + Sonnet 5.5 (combined) | 180.98     | 35.0      | 19.3                      |
| Claude Sonnet 5.5 (1)                    | 173.72     | 26.0      | 15.0                      |
| Claude Opus 5.5 (5)                      | 848.05     | 49.0      | 5.8                       |
| GPT-6 Astra, high (22)                   | 471.93     | 13.5      | 2.9                       |
| GPT-6 Astra (21)                         | 409.54     | 9.0       | 2.2                       |
| Claude Opus 5.5, Claude Code (25)        | ~4,300     | 55.0      | 1.3                       |
| GPT-6.1 Sol (2)                          | 280.92     | 2.0       | 0.7                       |
| GPT-6 Astra (4)                          | 1,126.19   | 2.0       | 0.2                       |
| GPT-6 Astra, medium (24)                 | 2,532.66   | 4.0       | 0.2                       |
| GPT-6 Astra, high (23)                   | 2,240.67   | 2.0       | 0.1                       |
| GPT-6 Astra (20)                         | 432.84     | 0.0       | 0.0                       |

Reading the chart:

- Haiku is still the clear value pick: 43% of the best composite for under 1% of Opus's Copilot cost.
- Round 25 is now the most effective, but it is only 12% ahead of round 5 (55.0 versus 49.0) at about 5x the cost ($11.18 versus $2.20). The two Opus runs share 22 actionable C-IDs, so a second run of the same model mostly repeats the first. Round 25's lead comes almost entirely from the baseline extension (see "Sensitivity").
- Combining Haiku and Sonnet reaches 71% of round 5's composite (35.0 versus 49.0) for about 21% of its cost. The pair misses 17 of round 5's actionable findings (30.5 pts), including the test-coverage gaps C25-C31. It finds 12 that round 5 does not (18.5 pts), so the two approaches are partly complementary.
- The six Astra runs all sit in the bottom half. The best one (round 22) reaches 25% of the best composite. Across all six, Astra found nine distinct C-IDs worth 17.5 points for 7,213.83 credits. Haiku alone scored 23.5 for 7.26.
- Sol and the expensive Astra runs (4, 23, 24) sit at the bottom right.
- Composite is a single-run measure, and the review prompts and scope differed across rounds, so treat the cost comparison as indicative only.

## Per-model profiles

### Claude Opus 5.5 through Claude Code (`round-25-opus-cc.md`): first, broadest and most precise

- 35 findings, 34 actionable, 66% weighted coverage (57.0 of 86.0 points). The only false positive is C41 (duplicated fixtures), which the round itself called "not blocking".
- Highest precision of any source with more than ten findings (97.1%).
- Found 9 of the 10 new C-IDs, and 7 of them only it found: C48 (admin guide), C49 (fail-open `COALESCE`), C50, C51, C55, C56 and C57. It shares C52 and C53 with Astra.
- Rates high: 38% exact and bias +0.65. Four ratings are more than one step off: C3 (bundled into the Medium vendor-delete item), C21 (logging, Medium versus Nit-Low), and C51 and C52 (Medium versus Nit).
- Against round 5, it adds C10, C24, C45 and the new findings. It misses C1, C5, C12, C14, C22, C31, C37, C43 and C47. It finds both Medium baseline findings (C2, C4) and C42.
- Cost is $11.18 (about 4,300 credits at the Copilot rate), roughly 5x round 5.

### Claude Opus 5.5 (`round-5-opus.md`): second, most accurate on severity

- Reported 30 of 52 actionable findings, 62% of the baseline weight.
- Most accurate on severity: 77% exact, every rating within one step of the baseline, and the smallest positive bias (+0.20). Its five over-ratings are the Mediums it gave to C13, C14 and C25 (baseline Low) and the Lows it gave to C16 and C27 (baseline Nit).
- Unique finds dropped from 16 to 4 (C12, C14, C31, C47), because round 25 re-found most of them. C42 (no changelog entry) is now shared with round 25.
- Two weaker items: C5 (Keycloak revokes nothing) is by design, and C41 (duplicated fixtures) matches the existing pattern and was marked "no action" in its own text.
- Missed, among others: C8, C10, C11, C15, C23, C24, C44, C45 and every new C-ID (C48-C57).
- About 5x cheaper than round 25 for 89% of its composite.

### Claude Haiku 5.5 + Sonnet 5.5, combined (`combined-haiku-sonnet.md`): third, cheap and broad

- 28 findings after de-duplication, 25 actionable, 48% weighted coverage (41.0 of 86.0 points). Cost is 180.98 credits, about 4% more than Sonnet alone.
- Eight findings were reported by both models (C2, C3, C6, C7, C11, C13, C19, C21). Haiku adds C4, C8, C22, C43, C44 and C45 to Sonnet's set.
- Severity sits between the two models: 32% exact and 23 of 25 within one step. Keeping the higher rating pushes ratings up, so bias is +0.72. C8 (High, baseline Low) and C15 (Medium, baseline Nit) are two steps over.
- 8 unique actionable finds (12.0 pts), down from 11, because round 25 also found C10, C24 and C45.
- Three false positives (C20, C33, C46). Precision is 89.3%.
- Neither model found any of C48-C57.

### claude-sonnet-5.5 (`round-1-sonnet55.md`): fourth, a good-faith over-rater

- 19 actionable findings, 35% weighted coverage, and the strongest signal on lock handling and logging.
- Systematic over-rating: 12 of 19 findings were rated above the baseline, giving a +0.74 bias. Most were Medium ratings (C6, C7, C9, C13, C15) that the baseline lowered to Low or Nit.
- Five unique actionable finds (C15, C17, C23, C38, C39), all Low or Nit. C10 (no lock timeout on lifecycle paths), its most important unique find in the earlier version, is now shared with round 25.
- Reported C20 (database error text leaks) and C33, which the baseline calls Invalid and No-action. C33 was labelled "no action" by the source itself, so only C20 is a real false claim.

### claude-haiku-5.5 (`round-6-haiku55.md`): fifth, high variance

- 14 actionable findings, 30% weighted coverage, and 93% precision.
- Source of both High ratings. The baseline downgraded C2 to Medium and C8 to Low, so the model over-rated by one and two steps (+0.68 bias overall).
- Two unique finds: C8 (the deadlock test cannot tell a deadlock from a timeout) and C44. C45 is now shared with round 25, which confirmed it.
- One false positive: C46 (injection through `TenantWhereClause`), which the source itself noted is not exploitable.
- Coverage caveat: its security specialist did not review the MSSQL token store or the `UpdateApiClient` wiring.

### GPT-6 Astra (rounds 4 and 20-24): precise, thin and costly

Six runs with different prompts, effort levels and, in one case, a different commit:

| Round | Effort  | Prompt                                    | C-IDs                                  | Composite | Credits  |
| ----- | ------- | ----------------------------------------- | -------------------------------------- | --------- | -------- |
| 4     | default | `/team-pr-review`                         | C1                                     | 2.0       | 1,126.19 |
| 20    | default | "code review PR 1420"                     | none                                   | 0.0       | 432.84   |
| 21    | default | Correctness, simplicity, duplication, dead code, scope creep | C1, C2, C35, C37, C52 | 9.0       | 409.54   |
| 22    | high    | Same as round 21                          | C1, C2, C13, C35, C37, C52, C53        | 13.5      | 471.93   |
| 23    | high    | `/team-pr-review`, merged head `eb1774b39` | C54                                   | 2.0       | 2,240.67 |
| 24    | medium  | `/team-pr-review`, outside the sandbox    | C1, C25                                | 4.0       | 2,532.66 |

- No false positives in any run. Precision is 100% wherever there is something to measure.
- C1 is the one reliable find: four of the six runs report it.
- Round 22 is the best Astra run. It is the only one besides round 25 to find C53 (vendor-delete deadlock victim returns 500), the highest-rated new finding, which the author fixed in `403e4f4d4`. It turned what round 21 noted as an "evidence limitation" (the `DEADLOCK_PRIORITY LOW` fixture) into a finding.
- Round 22 has the only negative bias of any source (-0.36). It put C2 in prose, so C2 scores as Nit against a Medium baseline. It did the same with C13 and C35.
- Round 23 has one unique find (C54, a test gap at the vendor-delete guard). It reviewed a later commit, and it explicitly declined C2 and C4.
- Round 24 matched C25 more closely than round 25 did, and it is the only Astra run that ran tests (1,636 unit tests, all passing).
- Round 20 found nothing. Asked why, it said its review "leaned too heavily on the implementation's explanations and matching tests".

### gpt-6-luna (`round-3-luna6.md`): narrow but accurate

- Three findings (C6, C7, C16), all valid, all within one step. It rated C6 and C7 at Low, which matches the baseline exactly.
- No unique finds and no false positives. Static review only (`dotnet` unavailable).

### gpt-6.1-sol (`round-2-sol61.md`): single finding

- Reported only C1 at Low, an exact match. Static review only.
- Scores on precision but contributes almost nothing to coverage. It ties with Astra rounds 4 and 23.

## Combined Haiku + Sonnet scoring

### Method

- The combined model is the merged report in `combined-haiku-sonnet.md` (H1-H34), built from `round-6-haiku55.md` and `round-1-sonnet55.md` only.
- Each H-ID was mapped to C-IDs using the round-1 and round-6 source entries in `combined-reviews.md`. The finding set is the union of C-IDs credited to either round, so findings are counted by C-ID, not H-ID. The 34 H-IDs collapse to 28 C-IDs.
- Where both sources rated a C-ID, the higher rating is the combined rating. That is what a merged report shows.
- Unique means an actionable C-ID found by Haiku or Sonnet and by no other round, including rounds 20-25.
- Cost is the sum of the two runs: 7.26 + 173.72 = 180.98 AI Credits, input 1.7m + 3.6m = 5.3m, output 51.4k + 37.3k = 88.7k.

### H to C mapping

| H-ID | C-ID      | H-ID | C-ID | H-ID | C-ID      |
| ---- | --------- | ---- | ---- | ---- | --------- |
| H1   | C2        | H13  | C45  | H25  | C38       |
| H2   | C8        | H14  | C43  | H26  | C3 (part) |
| H3   | C6 and C7 | H15  | C43  | H27  | C23       |
| H4   | C13       | H16  | C19  | H28  | C24       |
| H5   | C4        | H17  | C21  | H29  | C33       |
| H6   | C10       | H18  | C17  | H30  | C46       |
| H7   | C9        | H19  | C18  | H31  | C22       |
| H8   | C15       | H20  | C20  | H32  | C39       |
| H9   | C11       | H21  | C19  | H33  | C19       |
| H10  | C3        | H22  | C37  | H34  | C39       |
| H11  | C21       | H23  | C16  |      |           |
| H12  | C44       | H24  | C21  |      |           |

Mapping notes:

- Every H-ID maps to at least one C-ID, and every C-ID credited to round 1 or round 6 has at least one H-ID.
- H3 merges C6 and C7, which the baseline treats as two findings. Both are counted, since both sources reported both.
- H26 (drifted `ApiClientRepository` comment blocks) has no C entry of its own. Round 1 bundled it with the E2E scenario count in C3, so it maps to C3 and adds no weight.
- Several H-IDs are folded into one C-ID: C21 (H11, H17, H24), C19 (H16, H21, H33), C43 (H14, H15) and C39 (H32, H34).
- H21 (Low) and H33 (Nit) both map to C19. The Sonnet rating used is Low, as in `combined-reviews.md`.
- `combined-haiku-sonnet.md` counts 5 findings found by both sources. By C-ID the overlap is 8: C2, C3, C6, C7, C11, C13, C19 and C21.
- H20, H29 and H30 map to C20, C33 and C46, which the baseline rates Invalid or No-action. They are the three false positives.

### Per-finding working

Ratings use the numeric scale (Nit 1, Low 2, Medium 3, High 4). Diff is combined rating minus baseline. S and H are the Sonnet and Haiku ratings.

| C-ID | H-IDs         | Baseline | S   | H   | Combined | Diff | Exact | Within one | Unique         |
| ---- | ------------- | -------- | --- | --- | -------- | ---- | ----- | ---------- | -------------- |
| C2   | H1            | 3        | 3   | 4   | 4        | +1   | no    | yes        | no             |
| C3   | H10, H26      | 1        | 2   | 2   | 2        | +1   | no    | yes        | no             |
| C4   | H5            | 3        |     | 3   | 3        | 0    | yes   | yes        | no             |
| C6   | H3            | 2        | 3   | 3   | 3        | +1   | no    | yes        | no             |
| C7   | H3            | 2        | 3   | 3   | 3        | +1   | no    | yes        | no             |
| C8   | H2            | 2        |     | 4   | 4        | +2   | no    | no         | yes            |
| C9   | H7            | 2        | 3   |     | 3        | +1   | no    | yes        | no             |
| C10  | H6            | 2.5      | 3   |     | 3        | +0.5 | no    | yes        | no (round 25)  |
| C11  | H9            | 2        | 2   | 2   | 2        | 0    | yes   | yes        | yes            |
| C13  | H4            | 2        | 3   | 3   | 3        | +1   | no    | yes        | no             |
| C15  | H8            | 1        | 3   |     | 3        | +2   | no    | no         | yes            |
| C16  | H23           | 1        | 2   |     | 2        | +1   | no    | yes        | no             |
| C17  | H18           | 1        | 2   |     | 2        | +1   | no    | yes        | yes            |
| C18  | H19           | 2        | 2   |     | 2        | 0    | yes   | yes        | no             |
| C19  | H16, H21, H33 | 1        | 2   | 2   | 2        | +1   | no    | yes        | no             |
| C21  | H11, H17, H24 | 1.5      | 2   | 2   | 2        | +0.5 | no    | yes        | no             |
| C22  | H31           | 1        |     | 1   | 1        | 0    | yes   | yes        | no             |
| C23  | H27           | 2        | 2   |     | 2        | 0    | yes   | yes        | yes            |
| C24  | H28           | 1        | 2   |     | 2        | +1   | no    | yes        | no (round 25)  |
| C37  | H22           | 1        | 2   |     | 2        | +1   | no    | yes        | no             |
| C38  | H25           | 1        | 2   |     | 2        | +1   | no    | yes        | yes            |
| C39  | H32, H34      | 1        | 1   |     | 1        | 0    | yes   | yes        | yes            |
| C43  | H14, H15      | 2        |     | 2   | 2        | 0    | yes   | yes        | no             |
| C44  | H12           | 2        |     | 2   | 2        | 0    | yes   | yes        | yes            |
| C45  | H13           | 1        |     | 2   | 2        | +1   | no    | yes        | no (round 25)  |
| C20  | H20           | 0        | 2   |     |          |      |       |            | false positive |
| C33  | H29           | 0        | 2   |     |          |      |       |            | false positive |
| C46  | H30           | 0        |     | 1   |          |      |       |            | false positive |

Totals:

- Findings reported: 28 (25 actionable, 3 false positives).
- Weighted coverage: 41.0 points, which is 47.7% of 86.0. Cross-check: Sonnet 30.0 + Haiku 25.5 - 14.5 overlap = 41.0.
- Precision: 25/28 = 89.3%.
- Severity: 8 exact (32%), 23 within one (92%). The two misses are C8 and C15.
- Bias: the sum of the diffs is +18.0, so 18.0 / 25 = +0.72.
- Unique finds: 8 (C8, C11, C15, C17, C23, C38, C39, C44), worth 12.0 points. Cross-check: Sonnet 6.0 + Haiku 4.0 + C11 (2.0, shared by the two) = 12.0.
- Composite: 41.0 - 2 x 3 = 35.0. Per 100 credits: 35.0 / 180.98 x 100 = 19.3.

## Opus 5.5 (Claude Code) scoring

### Method

- Source: `round-25-opus-cc.md`. Each finding was mapped by hand to the C-IDs in `combined-reviews.md`.
- The rating used is the one on the round's own bullet. Where one bullet bundles several C-IDs, each C-ID gets that bullet's rating. This is why C3, C51 and C53 score as Medium.
- Sub-points that repeat another bullet (the Nit on audit users, which repeats the Medium logging item) are not counted again.

### Per-finding working

| Round-25 finding (rating)                                         | C-ID | Baseline | Rating | Diff | Exact | Within one |
| ----------------------------------------------------------------- | ---- | -------- | ------ | ---- | ----- | ---------- |
| Vendor-delete work undescribed; "keycloak mode is unchanged" (M)  | C2   | 3        | 3      | 0    | yes   | yes        |
| Same bullet: PR body says five scenarios, there are six (M)       | C3   | 1        | 3      | +2   | no    | no         |
| Same bullet: Keycloak 404 logged at Error on retry (M)            | C51  | 1        | 3      | +2   | no    | no         |
| Orphaned credentials, no way to find them (M)                     | C4   | 3        | 3      | 0    | yes   | yes        |
| PostgreSQL 40P01 answers 500 (M)                                  | C6   | 2        | 3      | +1   | no    | yes        |
| SQL Server lifecycle vs sweep deadlock answers 500 (M)            | C9   | 2        | 3      | +1   | no    | yes        |
| Same bullet: vendor-delete victim answers 500; fixture forces the other side to lose (M) | C53 | 2.5 | 3 | +0.5 | no | yes |
| Re-validation copied into both engines (M)                        | C13  | 2        | 3      | +1   | no    | yes        |
| Three lifecycle paths take the lock differently (M)               | C35  | 2        | 3      | +1   | no    | yes        |
| Third copy of the `ClientDeleteResult` mapping (M)                | C40  | 2        | 3      | +1   | no    | yes        |
| Un-approval block lengthens `UpdateApiClient`; duplicate not-found check (M) | C52 | 1 | 3   | +2   | no    | no         |
| Revocations and `ClientChanged` refusals hard to trace (M)        | C21  | 1.5      | 3      | +1.5 | no    | no         |
| No changelog entry (M)                                            | C42  | 2.5      | 3      | +0.5 | no    | yes        |
| Admin guide implies immediate cut-off (M)                         | C48  | 2        | 3      | +1   | no    | yes        |
| No test of un-approval lock order vs claim-set rename (M)         | C25  | 2        | 3      | +1   | no    | yes        |
| `COALESCE(..., true)` fails open (L)                              | C49  | 2        | 2      | 0    | yes   | yes        |
| Un-approval reads `ClientUuid` before locking (L)                 | C34  | 1        | 2      | +1   | no    | yes        |
| PostgreSQL `RedemptionDate` local time vs UTC (L)                 | C45  | 1        | 2      | +1   | no    | yes        |
| `CONFIGURATION.md` and `DOCKER.md` say below 1 disables enforcement (L) | C50 | 1 | 2      | +1   | no    | yes        |
| 5 s lock timeout applies only to grants (L)                       | C10  | 2.5      | 2      | -0.5 | no    | yes        |
| Nullable transaction parameter (L)                                | C16  | 1        | 2      | +1   | no    | yes        |
| `IUnapprovalTokenRevocation` in the Repositories namespace (L)    | C36  | 2        | 2      | 0    | yes   | yes        |
| ~3.2k lines of mirrored fixtures (L)                              | C41  | 0        | 2      |      |       |            |
| 409 description blames only concurrency (L)                       | C19  | 1        | 2      | +1   | no    | yes        |
| Ambiguous un-approval returns a generic 500 (L)                   | C18  | 2        | 2      | 0    | yes   | yes        |
| C-2 hand-runs repository statements (L)                           | C27  | 1        | 2      | +1   | no    | yes        |
| Lock-timeout and deadlock tests use limit 5 only (L)              | C26  | 2        | 2      | 0    | yes   | yes        |
| Cross-tenant un-approval test uses the no-op participant (L)      | C28  | 2        | 2      | 0    | yes   | yes        |
| Ambiguous un-approval branch has only a positive test (L)         | C29  | 2        | 2      | 0    | yes   | yes        |
| Vendor-delete failure paths untested (L)                          | C30  | 2        | 2      | 0    | yes   | yes        |
| C-3 probe budget 3 s against a 5 s lock timeout (L)               | C32  | 1        | 2      | +1   | no    | yes        |
| Retried delete answers 404 is undocumented (Nit)                  | C55  | 1        | 1      | 0    | yes   | yes        |
| E2E 04 and 05 not in the SQL Server lane (Nit)                    | C24  | 1        | 1      | 0    | yes   | yes        |
| `ParticipantHeldBy` reads a compiler-generated field (Nit)        | C56  | 1        | 1      | 0    | yes   | yes        |
| Reset and delete catch blocks don't log the client id (Nit)       | C57  | 1        | 1      | 0    | yes   | yes        |

Mapping notes:

- C25 is a loose match. The baseline item is un-approval racing a grant; round 25 asks for un-approval racing a claim-set rename. Round 24's version is the closer match.
- C30 is a loose match. The baseline item is repository failure paths; round 25 names the module-level lock-failure and pre-read paths of the same vendor delete.
- C18 matches by citation: both cite the ambiguous un-approval branch at `ApiClientModule.cs:1338-1351`.
- The Medium deadlock bullet also asks for fixtures where the lifecycle side loses the deadlock. That is not C7 (the PostgreSQL grant deadlock test), so C7 is not credited.

Totals:

- Findings reported: 35 (34 actionable, 1 false positive).
- Weighted coverage: 57.0 points, which is 66.3% of 86.0.
- Precision: 34/35 = 97.1%.
- Severity: 13 exact (38%), 30 within one (88%). The four misses are C3, C21, C51 and C52.
- Bias: the sum of the diffs is +22.0, so 22.0 / 34 = +0.65.
- Unique finds: 7 (C48, C49, C50, C51, C55, C56, C57), worth 9.0 points.
- Composite: 57.0 - 2 x 1 = 55.0. Per 100 credits: 55.0 / 4,300 x 100 = 1.3.

## Astra rounds 20-24 scoring

### Per-finding working

| Round | Round finding (rating)                                                     | C-ID | Baseline | Rating | Diff | Exact | Within one |
| ----- | -------------------------------------------------------------------------- | ---- | -------- | ------ | ---- | ----- | ---------- |
| 21    | Vendor conflict log says nothing was deleted (Low)                         | C1   | 2        | 2      | 0    | yes   | yes        |
| 21    | Extra `ClientUuid` lookup on approved updates (Low)                        | C52  | 1        | 2      | +1   | no    | yes        |
| 21    | Reuse the lock helper in `StoreTokenAsync` (Low)                           | C35  | 2        | 2      | 0    | yes   | yes        |
| 21    | Same bullet: remove the unreachable missing-client outcome (Low)           | C37  | 1        | 2      | +1   | no    | yes        |
| 21    | Qualify the claim that Keycloak behavior is unchanged (Low)                | C2   | 3        | 2      | -1   | no    | yes        |
| 22    | Vendor delete chosen as SQL Server deadlock victim returns 500 (P2)        | C53  | 2.5      | 3      | +0.5 | no    | yes        |
| 22    | Do not claim a conflicted vendor delete deleted nothing (P2)               | C1   | 2        | 3      | +1   | no    | yes        |
| 22    | Avoid the extra lookup on approved updates (Optional)                      | C52  | 1        | 1      | 0    | yes   | yes        |
| 22    | Remove the unreachable second missing-application path (Optional)         | C37  | 1        | 1      | 0    | yes   | yes        |
| 22    | Engines duplicate `RefusalReason` and `StoredClientState` (prose)          | C13  | 2        | 1      | -1   | no    | yes        |
| 22    | Token storage repeats the query in `LockApplicationAsync` (prose)          | C35  | 2        | 1      | -1   | no    | yes        |
| 22    | "Keycloak mode is unchanged" should be limited to revocation (prose)       | C2   | 3        | 1      | -2   | no    | no         |
| 23    | No test replaces a vendor client's UUID while keeping its row ID (Medium)  | C54  | 2        | 3      | +1   | no    | yes        |
| 24    | SQL Server fixture does not protect the approval-read lock order (Medium)  | C25  | 2        | 3      | +1   | no    | yes        |
| 24    | Partial vendor deletion logged as no deletion (Low)                        | C1   | 2        | 2      | 0    | yes   | yes        |

Round 20 has no rows, because it reported nothing.

Mapping notes:

- C2 (rounds 21 and 22) matches on the Keycloak claim and the vendor-delete scope. Neither round says the PR description omits the vendor-delete work, which is the larger half of C2. Full credit is still given, as it was for round 25.
- Round 21 noted the `DEADLOCK_PRIORITY LOW` fixture as an "evidence limitation", not as a finding, so it gets no C53 credit.
- Round 23 also discussed C2 and C4 and explicitly ruled them out, so it gets no credit for either.
- Follow-up answers in rounds 20 and 21 are not scored.

### Totals

| Round | Mapped | Coverage          | Precision | Exact | Within one | Sum of diffs | Bias  | Unique     | Composite |
| ----- | ------ | ----------------- | --------- | ----- | ---------- | ------------ | ----- | ---------- | --------- |
| 20    | 0      | 0.0 pts (0%)      | n/a       | n/a   | n/a        | n/a          | n/a   | 0          | 0.0       |
| 21    | 5      | 9.0 pts (10.5%)   | 5/5       | 2/5   | 5/5        | +1.0         | +0.20 | 0          | 9.0       |
| 22    | 7      | 13.5 pts (15.7%)  | 7/7       | 2/7   | 6/7        | -2.5         | -0.36 | 0          | 13.5      |
| 23    | 1      | 2.0 pts (2.3%)    | 1/1       | 0/1   | 1/1        | +1.0         | +1.00 | 1 (C54)    | 2.0       |
| 24    | 2      | 4.0 pts (4.7%)    | 2/2       | 1/2   | 2/2        | +1.0         | +0.50 | 0          | 4.0       |

## Sensitivity

- **Baseline extension:** round 25 earns 12.5 of its 57.0 points from C48-C57. Without the extension it scores 42.5 and ranks second behind round 5 (49.0). It stays first if the new findings are all rated Nit (51.5). It drops to second only if its seven unique ones (C48-C51, C55-C57) are judged No-action (46.0).
- **Round 22 Nit rule:** if its "Optional" and prose items were not counted, round 22 would keep only C1 and C53 (4.5 points) and fall behind round 21.
- **Round 22's C53:** its Low-Medium baseline was set here. At Low, round 22 scores 13.0 and round 25 scores 54.5. Neither rank changes.
- **False-positive penalty:** at 0 or 4 points per false positive, the top three ranks hold. Sonnet and Haiku are close enough (26.0 versus 23.5) that a 4-point penalty would still keep Sonnet ahead (22.0 versus 21.5).

## Observations across models

- Over-rating is common. Every source except Astra round 22 has a positive bias. Round 22's negative bias comes from findings it left as unrated prose, not from low explicit ratings.
- Severity accuracy and breadth come from different runs. Round 5 is the most accurate on severity (77% exact). Round 25 is the broadest, but only 38% exact.
- Coverage is concentrated in the two Opus runs. Together they found 42 of 52 actionable findings. Of the 19 findings that only one round reported, 11 came from Opus (round 5: 4, round 25: 7).
- A second Opus run adds breadth, not repetition only. Rounds 5 and 25 share 22 actionable C-IDs, but round 25 added 12 more, and 9 of them were new to the whole set.
- Both Medium baseline findings were widely found. C2 was reported by six rounds (1, 5, 6, 21, 22, 25) and C4 by three (5, 6, 25).
- The highest-rated new finding (C53, Low-Medium) was found by Astra round 22 and Opus round 25, and the author fixed it before merge. None of rounds 1-6 found it.
- For Astra, the prompt mattered more than effort. The plain prompt (round 20) found nothing. The correctness and simplicity prompt (rounds 21 and 22) found the most, at the lowest Astra cost. `/team-pr-review` (rounds 4, 23 and 24) cost about 3-6x more and found less.

## Limitations

- The baseline for C1-C47 is an AI re-assessment by Sonnet 5.5, so it may favour its own family's rating habits (round 1 in particular). It also leans toward downgrading. Treat "bias" as relative to the baseline, not as truth.
- The C48-C57 extension was rated by Claude Opus 5.5 in the session that wrote this file. Opus is the model behind rounds 5 and 25, and round 25 found 9 of the 10 extension findings. The ratings follow the meta-review's habits and each was checked against the code, but this is a real risk of self-favouring.
- C28, C29, C30, C35 and C39 were only spot-checked by the baseline's agents, and C15 and C33 were not inspected in detail. Their baseline ratings are less certain.
- Coverage depends on the deduplication in `combined-reviews.md`. A finding merged into another credits only the surviving ID. Rounds 20-25 were mapped by hand; C25 and C30 (round 25), and C2 and C37 (rounds 21 and 22), are partial matches.
- Prompts, scope, effort and commit differed across rounds. Rounds 2, 3 and 20-23 were static-only, round 23 reviewed a later commit, and round 25 ran through a different tool. Findings per model are therefore not a controlled test of model quality.
- C18 is a product decision, not a severity call. It is scored on its Low rating only.
- Round 25's cost is converted from dollars, so its position on the cost axis is approximate.
- The combined entry is a post-hoc merge, not a run. A real merged report would also cost some reviewer time to de-duplicate, which is not in the credit total. Its ratings are the higher of the two sources, so its bias and severity figures depend on that choice.
- The composite weights are arbitrary. See "Sensitivity" for which ranks depend on them.
