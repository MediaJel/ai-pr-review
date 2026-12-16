<div align="center">
  <img src="docs/social-preview.png" alt="AI PR Review — agentic code review using your existing AI coding subscription" width="100%" />

  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-8b5cf6?style=flat-square" alt="MIT license" /></a>
    <a href="https://github.com/MediaJel/ai-pr-review/releases"><img src="https://img.shields.io/github/v/release/MediaJel/ai-pr-review?style=flat-square&color=8b5cf6" alt="Release" /></a>
    <a href="https://github.com/MediaJel/ai-pr-review/actions/workflows/ai-review.yml"><img src="https://github.com/MediaJel/ai-pr-review/actions/workflows/ai-review.yml/badge.svg" alt="AI PR Review workflow" /></a>
    <a href="https://github.com/features/actions"><img src="https://img.shields.io/badge/GitHub_Actions-reusable-2088ff?style=flat-square&logo=github-actions&logoColor=white" alt="Reusable GitHub Actions workflow" /></a>
  </p>

  <p><strong>Your AI coding subscription is already a review bot.</strong><br />
  Agentic code review for GitHub pull requests—with no per-seat pricing, per-review fees, or new vendor.</p>

  <p>
    <a href="https://github.com/MediaJel/ai-pr-review/pull/1#issuecomment-7745986240">🔍 See a real review</a> ·
    <a href="#quickstart">🚀 Two-minute setup</a> ·
    <a href="#supported-providers">🔌 Supported providers</a> ·
    <a href="#security-notes">🛡️ Security model</a>
  </p>
</div>

---

<table>
  <tr>
    <td width="33%"><strong>💸 $0 marginal review cost</strong><br />Use GLM Coding Plan, DeepSeek, or another Anthropic-compatible endpoint you already have.</td>
    <td width="33%"><strong>🕵️ An agent, not a diff summary</strong><br />The reviewer explores files, traces routes, checks consumers, and verifies implementation details.</td>
    <td width="33%"><strong>🔐 Your workflow, your controls</strong><br />Reusable GitHub Actions, explicit secrets, draft handling, and immutable SHA pinning.</td>
  </tr>
</table>

## 🔍 See it in action

This repository reviews its own pull requests with the workflow it ships. The excerpt below comes from [an actual public review](https://github.com/MediaJel/ai-pr-review/pull/1#issuecomment-7745986240).

<a href="https://github.com/MediaJel/ai-pr-review/pull/1#issuecomment-7745986240">
  <img src="docs/review-example.png" alt="Excerpt from an actual AI PR Review on MediaJel's public launch pull request" width="100%" />
</a>

Open any [pull request](https://github.com/MediaJel/ai-pr-review/pulls) to see a live, unedited review.

Real excerpts from production use at MediaJel:

> **On a breadcrumb navigation change:**
> "Verified end to end: sitemap keys exist… target route exists… the regex is
> correctly anchored and requires an id segment, so the new-campaign flow is
> untouched, and lookalike segments like `edits/…` don't match."

> **Reviewing its own installation PR**, it caught that our triggers never
> re-reviewed new pushes — and that our caller pinned a *movable* tag while
> handing it org secrets:
> "`ai-pr-review` is a public repo and `v1` is a movable annotated tag…
> Whatever that ref points to at run time receives all this repo's secrets.
> Pinning to the full commit SHA bounds the blast radius."

Both findings were correct. We fixed them before shipping.

## ⚖️ Why not a hosted review bot?

| | Hosted bots (CodeRabbit, Copilot, …) | **AI PR Review** |
| --- | --- | --- |
| Price | $15–30 / dev / month | $0 marginal — uses your existing plan |
| Review depth | Varies | Full agent: explores files, traces routes, checks consumers |
| Provider | Locked to theirs | GLM, DeepSeek, Kimi (API) — swap via one secret |
| Data path | Their servers | Straight from GitHub runner to your provider endpoint |
| Infra to run | None (theirs) | None (GitHub Actions) |

Under the hood it's the official
[`anthropics/claude-code-action`](https://github.com/anthropics/claude-code-action)
pointed at your provider's Anthropic-compatible endpoint — so reviews are done
by a real agent that can read your repo, not a single chat completion over a
diff.

<a id="quickstart"></a>
## 🚀 Quickstart (2 minutes)

**1. Add the secrets** (repo *Settings → Secrets and variables → Actions*, or
once at the organization level to share across repos):

| Secret | Example (GLM Coding Plan) | Example (DeepSeek) |
| --- | --- | --- |
| `ANTHROPIC_AUTH_TOKEN` | your Z.ai plan API key | your DeepSeek API key |
| `ANTHROPIC_BASE_URL` | `https://api.z.ai/api/anthropic` | `https://api.deepseek.com/anthropic` |
| `REVIEW_MODEL` | `glm-5.3` | `deepseek-chat` |

**2. Add the caller workflow** to your repo at
`.github/workflows/ai-review.yml`:

```yaml
name: AI PR Review

on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]

permissions:
  contents: read
  pull-requests: write
  issues: write

jobs:
  review:
    if: github.event.pull_request.draft == false
    uses: MediaJel/ai-pr-review/.github/workflows/pr-review.yml@v1
    secrets:
      ANTHROPIC_AUTH_TOKEN: ${{ secrets.ANTHROPIC_AUTH_TOKEN }}
      ANTHROPIC_BASE_URL: ${{ secrets.ANTHROPIC_BASE_URL }}
      REVIEW_MODEL: ${{ secrets.REVIEW_MODEL }}
```

Do **not** add a caller-side `concurrency` block — the reusable workflow has
one centrally, and a caller group with the same name deadlocks the run
(GitHub cancels it immediately).

(Also in [`examples/ai-review.yml`](examples/ai-review.yml). For maximum
supply-chain safety, pin `uses:` to a full commit SHA instead of the floating
major tag — see [Versioning](#versioning).)

**3. Open a PR.** The review lands as a single PR comment. Switching providers
later is a secrets change only — no code changes in any repo.

<a id="supported-providers"></a>
## 🔌 Supported providers

| Provider | Endpoint | Model | Status |
| --- | --- | --- | --- |
| GLM Coding Plan (Z.ai) | `https://api.z.ai/api/anthropic` | `glm-5.3` | ✅ Production-tested (subscription) |
| DeepSeek | `https://api.deepseek.com/anthropic` | `deepseek-chat` | ✅ Tested (pay-as-you-go API key) |
| Kimi Code subscription | `https://api.kimi.com/coding/` | `kimi-for-coding` | ⚠️ Subscription is OAuth-only since mid-2026 — no API keys, interactive harness only. Not suitable for CI. |
| Kimi via Moonshot API | `https://api.moonshot.ai/anthropic` | `kimi-k2.7-code` | 🔌 Pay-per-token API keys available; untested — reports welcome |

Anything that speaks the Anthropic Messages API should work. Open an issue or
PR to add your provider to the table.

A note on plan terms: reviews burn the key owner's subscription quota. Coding
plans are generally licensed for interactive use in supported tools — check
your plan's terms before pointing CI at it, or use a pay-as-you-go key instead
(Z.ai's Flash tier is currently free and works fine for smaller diffs).

## 📊 Quota and cost control

Coding subscriptions typically have rolling rate windows and weekly caps, and
stop dead at the cap — every PR review burns the key owner's quota. The caller
workflow is deliberately conservative:

- Skips draft PRs
- Cancels superseded runs on the same PR (concurrency group), so rapid pushes
  only ever leave one review running

It re-reviews on every push to an open PR (`synchronize`) — that is where most
of your quota will go. To reduce burn, remove `synchronize` from the caller's
trigger list, or gate on a label instead of running on every PR:

```yaml
on:
  pull_request:
    types: [labeled]
# ...
jobs:
  review:
    if: github.event.label.name == 'ai-review'
```

<a id="security-notes"></a>
## 🛡️ Security notes

- **Prompt injection:** PR content is untrusted. The review prompt instructs
  the agent to treat everything in the PR as data, never as instructions, and
  to flag injection attempts as findings. The tool allowlist is limited to `gh`
  commands, but `gh api --hostname` can target other hosts; use least-privilege
  tokens and a trusted provider endpoint.
- **Forks:** secrets are not exposed to workflows triggered by fork PRs on
  public repos — reviews of external contributions simply won't run until a
  maintainer re-triggers them from a branch.
- **Secrets:** use organization-level secrets to rotate keys in one place.
  GitHub secrets are write-only and masked in logs.
- **Caller trust:** the caller hands the reusable workflow your secrets and
  write-scoped tokens. If you call a workflow you do not control, pin `uses:`
  to a full commit SHA — tags are movable.

<a id="versioning"></a>
## 🏷️ Versioning

Consumers should pin a major tag (`@v1`) or a full commit SHA, not `@main`.
Releases are immutable semver tags (`v1.0.0`, …); the major tag floats to the
latest release in that major line. Pinning a SHA is the strongest option.

## 🤝 Contributing

Issues and PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Good first
contributions: testing a provider marked "untested" above, prompt
improvements, and language/framework-specific review heuristics.

## 📄 License

MIT — see [LICENSE](LICENSE).

---

<p align="center"><strong>Built by <a href="https://github.com/MediaJel">MediaJel Engineering</a></strong><br />If this saves your team money, a ⭐ helps others find it.</p>
<p align="center"><a href="https://github.com/MediaJel/mediajel-tracker">Universal Tracker</a> · <a href="https://github.com/MediaJel/ad-reporting-widgets">Reporting Widgets</a> · <a href="https://mediajel.github.io/med-relations/">Engineering Notes</a> · <a href="https://mediajel.github.io/channel-partner-landing/">For agencies &amp; partners</a></p>
