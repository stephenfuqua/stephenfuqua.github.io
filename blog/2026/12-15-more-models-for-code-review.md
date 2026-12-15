---
title: "Code Review Model Comparison, Part Two: Gemini, MAI, Terra, and the Copilot Review Agent"
tags:
- programming
- technology
- ai
---

## Question

Last month I [compared Claude and GPT models for code review](./11-29-comparing-claude-and-gpt-for-code-reviews.md)
in GitHub Copilot. Claude came out well ahead, and the GPT-6 models did poorly enough that I stopped using them
for reviews. But that left an obvious gap: GitHub Copilot offers more than two model families. So, the follow-up
question:

How do Microsoft's MAI Code 2, Google's Gemini 4 Hydrogen and Gemini 4 Neon, GPT-6.1 Terra, and the GitHub
Copilot Code Review Agent compare to the models I tested last time?

:::tip

TL;DR: Gemini 4 Neon was the strongest of the new runs, landing just ahead of Claude Sonnet 5.5 but well behind
Opus. MAI Code 2 and Gemini 4 Hydrogen were respectable and inexpensive. GPT-6.1 Terra continued the GPT-6
pattern of thin reviews. And the Copilot Code Review Agent reported exactly one finding &mdash; the same lone
finding that GPT-6.1 Sol reported last time, at nearly the same cost.

![Cost versus effectiveness](/img/2026-12-15-cost-vs-effectiveness.svg)

:::

<!-- truncate -->

## Approach

I kept the experiment as close to the original as I could. Each model ran the same `/team-pr-review` prompt
against PR 1420, pinned to commit `01222687f0acc7be5bff159867aae1b956d4208a`, from GitHub Copilot CLI running in
a Docker Sandbox, at medium effort:

> /team-pr-review — PR 1420 checked out at commit `01222687f0acc7be5bff159867aae1b956d4208a`. The PR
> description describes the task; no need to read Jira or a GitHub Issue. Save this prompt and your final
> review as ./round-\{n}-\{model}.md. Do not post to GitHub.

New models:

- MAI Code 2
- Gemini 4 Hydrogen
- Gemini 4 Neon
- GPT-6.1 Terra, which I overlooked in the first round

The Copilot Code Review Agent is the odd one out. It is an agent, not a model, and it runs on GitHub.com rather
than in my terminal. It also cannot be pointed at an arbitrary commit, so I recreated the PR in my own fork at the
same commit and assigned Copilot as the reviewer. I used the "balanced" setting rather than "maximum".

As before, I merged and deduplicated the findings from all runs, then had Claude score each run against a
baseline severity for each finding. The new runs surfaced ten findings that no prior run had reported, so the
pool grew from 57 to 67 findings. Claude Sonnet 5.5 rated those ten new findings against the code at the pinned
commit, using the same scale and the same habits as the original baseline. That growth changes the denominator:
every run's coverage percentage dropped a bit, even when its findings did not change. The composite scores
(weighted coverage points minus two points per false positive) are unchanged for the older runs.

## Results

| Rank | Model                | Effort | Findings | Precision | Severity[^1] | Bias  | Unique | False + | Composite |
| ---- | -------------------- | ------ | -------- | --------- | ------------ | ----- | ------ | ------- | --------- |
| 1    | Opus (CC[^2])        | medium | 35       | 97.1%     | 13/34, 30/34 | +0.65 | 6      | 1       | 55.0      |
| 2    | Opus                 | medium | 32       | 93.8%     | 23/30, 30/30 | +0.20 | 4      | 2       | 49.0      |
| 3    | Haiku + Sonnet[^3]   | medium | 28       | 89.3%     | 8/25, 23/25  | +0.72 | 7      | 3       | 35.0      |
| 4    | **Gemini 4 Neon**    | medium | 17       | 94.1%     | 4/16, 15/16  | +0.66 | 3      | 1       | 27.5      |
| 5    | Sonnet               | medium | 21       | 90.5%     | 5/19, 18/19  | +0.74 | 5      | 2       | 26.0      |
| 6    | Haiku                | medium | 15       | 93.3%     | 5/14, 13/14  | +0.68 | 2      | 1       | 23.5      |
| 7    | **MAI Code 2**       | medium | 11       | 100%      | 1/11, 10/11  | +0.95 | 2      | 0       | 22.5      |
| 7    | **Gemini 4 Hydrogen**| medium | 14       | 100%      | 5/14, 13/14  | +0.61 | 2      | 0       | 22.5      |
| 9    | Astra (best run)     | high   | 7        | 100%      | 2/7, 6/7     | -0.36 | 0      | 0       | 13.5      |
| 10   | **GPT-6.1 Terra**    | medium | 3        | 100%      | 0/3, 2/3     | +1.33 | 1      | 0       | 6.0       |
| 11   | Luna                 | medium | 3        | 100%      | 2/3, 3/3     | +0.33 | 0      | 0       | 5.0       |
| 12   | Sol                  | medium | 1        | 100%      | 1/1, 1/1     | 0.00  | 0      | 0       | 2.0       |
| 12   | **Copilot agent**[^4]| balanced | 1      | 100%      | 0/1, 1/1     | +1.00 | 0      | 0       | 2.0       |

[^1]: count of exact matches, followed by count within one step
[^2]: via Claude Code, in Docker Sandbox, instead of using GitHub Copilot
[^3]: combined findings from the Haiku and Sonnet runs
[^4]: second run, after restoring the full PR description; the first run reported no issues

The other Astra runs from the first post are omitted here; they all scored between 0.0 and 9.0.

Costs, in GitHub Copilot AI credits:

| Model                | AI Credits | Input Tokens | Output Tokens | Composite per 100 credits |
| -------------------- | ---------- | ------------ | ------------- | ------------------------- |
| Haiku                | 7.26       | 1.7m         | 51.4k         | 323.7                     |
| Luna                 | 14.63      | 5.9m         | 77.4k         | 34.2                      |
| GPT-6.1 Terra        | 102.53     | 4.9m         | 40.5k         | 5.9                       |
| MAI Code 2[^5]       | 105.76     | 7.7m         | 53.0k         | 21.3                      |
| Gemini 4 Hydrogen    | 173.45     | 5.9m         | 68.2k         | 13.0                      |
| Sonnet               | 173.72     | 3.6m         | 37.3k         | 15.0                      |
| Haiku + Sonnet       | 180.98     | 5.3m         | 88.7k         | 19.3                      |
| Sol                  | 280.92     | 8.4m         | 38.1k         | 0.7                       |
| Copilot agent        | 325.9      | not reported | not reported  | 0.6                       |
| Gemini 4 Neon        | 428.6      | 7.7m         | 88.4k         | 6.4                       |
| Astra (best run)     | 471.93     | 2.3m         | 11.4k         | 2.9                       |
| Opus                 | 848.05     | 13.7m        | 105.3k        | 5.8                       |
| Opus (CC)            | ~4,300[^6] | 22.8m        | 129.6k        | 1.3                       |

[^5]: MAI Code 2 is discounted 50% until May 17, 2027, so expect roughly double this cost at list price.
[^6]: Claude Code reported an estimated $11.18. I converted that at my Enterprise rate of $0.0026 / AI credit,
    but Claude Code's figure is an API list-price estimate, not a bill, so treat it as approximate.

![Cost versus effectiveness](/img/2026-12-15-cost-vs-effectiveness.svg)

As in the first post, the chart plots effectiveness (composite score) against the log of cost in AI credits. It
shows two Astra runs, the same ones as in the first chart: the best run (high effort) and the most expensive
(medium effort). The Claude Code run is left off because its cost is not directly comparable.

## Discussion

### Gemini and MAI: credible middle tier

Gemini 4 Neon produced the broadest review of the new group: 17 findings, only one of which the baseline treated
as a false positive. That one &mdash; the ~3,000 lines of duplicated integration test fixtures across database
engines &mdash; was also raised by both Opus runs, and it matches the existing pattern in the repository. Neon
edged out Sonnet on the composite score (27.5 versus 26.0), but at about two and a half times the credits.

MAI Code 2 and Gemini 4 Hydrogen tied at 22.5, just below Haiku. Neither reported a single false positive. MAI
Code 2 is the value pick of the new group at 105.76 credits &mdash; but only while the 50% discount lasts. At
list price it would cost more than Hydrogen for the same score.

None of these displaced Claude. All three new models found mostly the same core issues that earlier runs had
found, and their eight unique findings were all rated Low or Nit in the baseline. Useful, not decisive.

### The High severity problem

The new models had a strong tendency to over-rate severity, with bias between +0.61 and +1.33, compared to +0.20
for Opus in GitHub Copilot. Three of them gave a High rating to a finding that the baseline rates Low or lower:

- MAI Code 2: reset of a client whose application row is missing skips token revocation. Real, but it requires
  a database row to be removed outside the normal lifecycle paths.
- Gemini 4 Hydrogen: PostgreSQL deadlocks return a 500 where SQL Server returns a 409. The PR description calls
  this asymmetry deliberate.
- GPT-6.1 Terra: a token grant can pause across an un-approval and re-approval, then store a token. Technically
  correct, but the token goes to a client that is approved, with the same secret, at the moment it is stored.

Terra is the most interesting case. It reported only three findings, but it labeled that race condition as High
and recommended against merging until it was fixed. No other run raised it. If Terra had been my only reviewer, a
single confident High on a narrow edge case could have held up the PR. This is precisely why I want the reviewing
agent to confirm and grade findings, and why I still read the findings myself before accepting them.

Over-rating showed up most clearly on one finding. When a vendor delete fails partway through, the code logs
"nothing was deleted" &mdash; even though identity-provider clients may already be gone. Eleven of the seventeen
runs reported it, which makes it the single most-reported finding. Every one of the five new runs rated it
Medium; the baseline rates it Low.

### The Copilot Code Review Agent

This is where things got strange.

The first run, on a recreated PR with a one-line description ("DMS 1943 replay"), returned "Needs a closer look"
and then reported no open issues, for 326.9 credits. The original PR has a lengthy description, so I copied it
over, pushed and reverted a meaningless commit, and re-assigned Copilot. The second run found one issue: the
misleading "nothing was deleted" log message. It cost 325.9 credits.

The description, not the code, changed the outcome. That is a lesson in its own right: the agent leans heavily
on the PR description, so a terse description gets a terse review.

The bigger surprise is _which_ finding it reported. In the first round, that same log message was:

- the only finding from GPT-6.1 Sol (280.92 credits),
- the only finding from the first GPT-6 Astra run,
- one of two findings from another Astra run, and
- one of four findings from Astra at high effort.

Neither the agent's logs nor the [GitHub
documentation](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#model-usage)
say which model the agent uses. But a single finding, identical to the one Sol produced, at a cost within about
16% of Sol's, points strongly in one direction. My guess is that the "balanced" agent ran GPT-6.1 Sol under the
hood. I cannot prove it, and the agent's own prompt differs from mine, but the fingerprint is hard to ignore.

A few other observations on the agent:

- The log headline reported `Reviewing pull request ✔️ 5m 24s`, followed by `Setting up environment · 8m 25s`.
  The verbose logs show the review job took about 5m 26s, with only a few seconds of setup. The summary
  statistics do not add up.
- It tried to reach `api.github.com` and was blocked by its own firewall rules. It also reported several "Failed
  to fetch Copilot content exclusions" errors.
- It had no database available, so it could not run the integration tests.

Out of curiosity, I then asked GitHub Copilot with Claude Sonnet whether it saw anything concerning in the
logging in `VendorModule.cs`. It mentioned the partial-failure visibility problem, but as the second of three
"minor points". When pressed, it conceded that Medium would be reasonable "if this service has strict audit
requirements for irreversible changes." That squares with the baseline's Low rating.

## Important Considerations

- **Single runs.** Each model ran once (the agent twice). The Opus runs showed that a second run of the same
  model can find quite different things. These are data points, not distributions.
- **Who graded the graders.** Claude produced the baseline, and Claude models occupy four of the top five
  slots. Sonnet rated the ten new findings, and Sonnet is one of the models being compared. I checked most of
  the new findings against the code, but the self-favoring risk is real.
- **Static review only.** As far as I can tell, none of the new runs executed tests. Terra explicitly reported
  that `dotnet` was unavailable.
- **The agent is not a model.** The Copilot Code Review Agent uses its own prompting and tools, and it ran
  against a recreated PR. It is not an apples-to-apples comparison with a `/team-pr-review` run.
- **Pricing changes.** MAI Code 2's discount expires in May 2027, and model pricing in general continues to
  shift.

## Conclusion

My conclusions from the first post hold. Claude Opus 5.5 in Claude Code remains my default for code review, with
Opus in GitHub Copilot as the fallback, and Haiku + Sonnet when I am not the only reviewer.

Gemini 4 Neon is now the strongest non-Claude option I have tested, and I would be comfortable using it in
GitHub Copilot as a second opinion. MAI Code 2 is worth considering while it is discounted. Both over-rate
severity, so the same caution applies: confirm before you act.

GPT-6.1 Terra did not change my mind about the GPT-6 family for code review with my prompts. And the Copilot Code
Review Agent, at least on the "balanced" setting, does not earn its 326 credits for a PR of this size. If my
guess about Sol is correct, its weakness here is the model's, not the agent's.

## Future Questions

- Does the Copilot Code Review Agent's "maximum" setting behave differently &mdash; and does its cost suggest
  Astra?
- How much variance is there between repeated runs of the same model? I have only two Opus runs to go on.
- Would a mixed-model team, such as Neon plus Haiku, match Haiku + Sonnet at a similar cost?

---

_Counter to my normal approach, this blog post_ was _written by Claude Code + Opus 5.5, not by me. The Copilot
Code Review Agent section is based on rough notes of my own observations, and the entire approach is modeled
on the prior blog post, which was written by hand. I have read and stand behind this blog post. This was a
special case - extending an existing analysis - and I do not anticipate letting Claude write future blog posts
for me in this manner._
