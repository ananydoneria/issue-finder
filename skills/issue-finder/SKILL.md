---
name: issue-finder
description: >-
  Use when the user wants to source or find a GitHub issue to turn into a
  Project Olympus / Castor agent-benchmark challenge — invoked as /issue-finder,
  or phrased as "find an Olympus issue", "source a challenge issue", "pick a
  feature request for a challenge", "find a big issue for an AI agent to
  implement". Given a repository (or the user asking it to find one), this skill
  identifies one open feature-request or enhancement issue with enough scope,
  ambiguity, and cross-cutting implementation depth to keep an autonomous AI
  coding agent busy for a long time — and that will survive the downstream
  feasibility gates of project-olympus-challenge-author (≥800-LOC evidence-backed
  estimate, ≥5 files, ≥3 difficulty amplifiers, eligible repo/license). Trigger
  it whenever the intent is "find me a suitably large, implementation-heavy issue
  to build a challenge from", even if the user does not say "Project Olympus".
  Optimize for implementation depth and autonomous-planning burden, never for
  issue popularity alone.
---

# issue-finder

Find one open GitHub issue — a feature request or enhancement — that is a strong
seed for a Project Olympus challenge: broad, ambiguous, cross-cutting, and heavy
enough to keep an autonomous AI coding agent meaningfully busy. The output is a
single issue URL plus the reasoning that justifies it.

## Why this skill is scoped the way it is

This skill is the **front door** to [`project-olympus-challenge-author`](../project-olympus-challenge-author/SKILL.md).
That skill's entry point is *one GitHub issue link* — it derives the repo, clones
it, and runs feasibility. So the single deliverable here is **the best issue
URL**, and the bar for "best" is not "most upvoted" — it is **"will still be
standing after challenge-author's feasibility gates"**:

- ≥ **800-LOC** evidence-backed solution estimate (600 floor × 1.3 safety margin)
- ≥ **5** files meaningfully modified
- ≥ **3** distinct difficulty amplifiers, targeting **Very Hard / Extreme**
- eligible repo + license, no PR already solving it

An issue that is wildly popular but implementable in 80 lines is a **bad** pick:
it burns a whole authoring cycle and gets rejected at the LOC gate. Optimize for
issues that *imply substantial implementation work, cross-cutting code changes,
and autonomous planning burden* — popularity is at most a weak tie-breaker.

The companion gate values live in
[`../project-olympus-challenge-author/reference.md`](../project-olympus-challenge-author/reference.md);
this skill embeds the ones you need so it works even if that file is not
co-located. If it *is* present, read it — it is the source of truth.

## Deliverable — output to chat, not to disk

At this stage no challenge workspace exists yet (`repo/`, `deliverables/`,
`handoff.md` are created *later* by challenge-author). **Do not write files.**
Return the report in chat, in this exact order:

1. **Best issue** — `owner/repo#NNN` and the full URL.
2. **Why it is the best fit** — implementation depth, not popularity.
3. **What parts of the codebase it will likely touch** — named subsystems/files.
4. **Why it has substantial room for expansion** — natural, ticket-realistic
   scope amplifications (map them to the 13 amplifiers below).
5. **Key implementation risks and unknowns** — what could sink feasibility.
6. **Rough execution plan** an AI agent would follow (multi-phase).
7. **Two backup issues** — one-paragraph justification each, with URLs.
8. **Evidence** — labels, comment/reaction counts, linked PRs/issues,
   maintainer comments, analogous merged PRs, and predicted amplifiers +
   LOC ballpark for the winner.

## Preconditions (check once, up front)

- **`gh` authenticated.** Run `gh auth status`. If not logged in, stop and tell
  the user to run `gh auth login` — every search below depends on it.
- **Repo source.** If the user named a repo, use it. If they did not, you must
  first *pick* an eligible repo — run the repo hard gates below **before** any
  issue search, because an ineligible repo makes every candidate moot.
- **Rate limits.** `gh api rate_limit` if searches start failing. The Search API
  is limited (~30 req/min); batch qualifiers into fewer queries, paginate with
  `--limit`, and prefer `gh search issues` over scraping.

## Repo hard gates (a candidate in an ineligible repo is disqualified)

Verify the owning repo passes **all** of these — mirror of challenge-author's
repo requirements:

| Gate | Requirement | How to check |
| --- | --- | --- |
| Public | Public GitHub repo | `gh repo view owner/repo` |
| Stars | **≥ 500** | `gh repo view owner/repo --json stargazerCount` |
| Activity | ≥ 1 commit in last 12 months (not abandoned) | `gh repo view --json pushedAt` |
| Language | **TypeScript, JavaScript, Python, Go, or Rust** | `--json primaryLanguage` |
| License | **allowlist only** (below) | `--json licenseInfo` |
| Quality | Production-level (judgment) | README, tests, CI presence |

**License allowlist:** MIT, BSD (all variants), Apache-2.0 (and variants incl.
Apache-with-LLVM-Exception / Runtime-Exception), BSL-1.0, CC-BY (1.0–4.0), BLAS,
GNU-All-permissive-Copying-License. **Reject** BSL-1.1 and any non-permissive /
copyleft-restrictive license (e.g. SurrealDB BSL-1.1). When in doubt, reject and
say why.

If the repo fails any gate, **stop and report it** — do not hunt for issues in a
repo that can never ship a challenge.

## Do not choose

Reject outright, and note the reason if the user proposed it:

- Typo, docs-only, wording, comment, or trivial UI-polish issues.
- Dependency bumps, version upgrades, or mechanical refactors with little
  product value.
- Bugfixes that are a one-line / single-function change (too shallow for 600 LOC).
- Issues **blocked on a maintainer product decision** ("should we even do this?")
  — the spec would not be stable enough to author against.
- Very stale issues with no maintainer interest, unless there is strong *recent*
  related activity showing it is still wanted.
- PRs masquerading as issues; issues already effectively solved elsewhere.
- **An open or merged PR already solves it.** This is a hard disqualifier. Check
  the issue's timeline for linked/closing PRs, any `fixes #NNN` / `closes #NNN`
  refs, and search PRs by keyword — do not just eyeball the issue body:

  ```bash
  # NOTE: `gh search prs` accepts only --state open|closed (NOT "all").
  # Omit --state entirely to cover both, which is what you want here.
  gh search prs --repo owner/repo "<keywords>" --limit 6 \
    --json number,title,state
  # also catch in-progress work the keyword search may miss:
  gh pr list --repo owner/repo --state all --search "<keywords>" \
    --json number,title,state
  ```

  An **open** PR that implements the feature disqualifies it just as a merged one
  does — the problem is already being solved elsewhere.
- **The thread reveals it is already implemented.** A PR search is not enough —
  the feature may have shipped without a linked PR, or landed under a different
  name. **Read every comment on the issue** before selecting it. If a maintainer
  or contributor says the feature already exists, was done in a release, or is
  partially present (e.g. "`surge service` exists", "this shipped in v2",
  "we already support this via X"), **reject it** — even if the issue is still
  open. A stale open issue for a done feature is a trap: it looks available but
  produces nothing to implement. When a comment claims partial existence, verify
  what remains is still ≥ 800 LOC of genuine new work before keeping it.

## Research process

Do this deeply — a shallow pass produces a shallow pick that dies at feasibility.

### 1. Understand the repository first
- Read README and CONTRIBUTING to infer purpose, architecture, tech stack.
- Skim the top-level layout to learn the major subsystems and where complexity
  concentrates (parsers, executors, config layers, backends, type systems).
- Review the label taxonomy, issue templates, milestones, and the last 20–30
  merged PRs — this tells you what maintainers accept and how big their real
  changes are (you will reuse those PRs as LOC calibration anchors).

### 2. Search broadly with `gh` (build ≥ 5 candidates before selecting)
Prefer `gh search issues` and repo-scoped searches. Useful qualifier patterns:

```bash
# feature requests / enhancements, most-discussed first
gh search issues --repo owner/repo --state open \
  --label "enhancement,feature,feature request" --sort comments --limit 40

# high-signal: reactions + interactions, exclude noise
gh search issues --repo owner/repo --state open \
  "reactions:>10 comments:>5 -label:duplicate -label:wontfix" --limit 40

# broad text search when labels are inconsistent
gh search issues --repo owner/repo --state open \
  "in:title,body support OR add OR implement OR redesign" --limit 40
```

Search **both** inside the repo and the surrounding context — linked issues,
referenced discussions, and nearby PRs that clarify maintainer intent. Signals of
a *wanted* issue: discussion volume, reactions, maintainer engagement in-thread,
linked issues/PRs, and repeated re-requests over time. **Distinguish popularity
from depth** — a 200-comment issue can still be a small change, and a quiet issue
can be a large one. Weight depth.

### 3. Score every candidate (depth-first rubric)
For each candidate score 1–5 on the axes below. These map directly to
challenge-author's gates — that is the point:

| Axis | What a 5 looks like | Maps to |
| --- | --- | --- |
| **Scope breadth** | touches many subsystems, not one function | ≥5 files |
| **Architectural depth** | needs a new abstraction / protocol / type work | amplifiers 2,3,7 |
| **Cross-cutting impact** | change threads CLI→core→config→output | amplifiers 1,4 |
| **Ambiguity / planning burden** | agent must design, not transcribe | Very Hard/Extreme |
| **Testing complexity** | many success/failure/edge cases to cover | test design |
| **Docs / migration burden** | back-compat, config migration, new surface | amplifiers 5,12 |
| **Maintainer signal** | genuinely wanted, spec is stable | not blocked |
| **Agent feasibility** | solvable offline, no inaccessible external systems | shippable |

Then check the **amplifier count** — how many of these 13 the issue plausibly
activates (target **≥ 3**, prefer **4+**):

1. Cross-cutting features (many subsystems) · 2. New abstraction integration ·
3. Protocol extension (parser/validator/serializer stay aligned) ·
4. Configuration propagation (option threads through layers) ·
5. Backward-compatible migration · 6. Error-handling completeness ·
7. Deep type-level programming · 8. Concurrent/async correctness ·
9. Graph-structured dependencies · 10. Mirror feature with non-trivial
adaptation · 11. Multi-dialect / multi-backend · 12. Observability /
instrumentation · 13. Invariant enforcement across boundaries.

### 4. LOC sanity ballpark (predictive, not committal)
You are not writing solution.patch here, so a full per-file sketch is
challenge-author's job. But do a *quick* anchored estimate for the winner:
identify the code paths the issue touches, find 1–3 analogous merged PRs in the
same repo, measure their diff sizes (`gh pr diff <n> --repo owner/repo | diffstat`
or the PR's "Files changed" stats), and judge whether an *expanded* version of
this issue credibly clears **≥ 800 LOC**. If the closest analog landed at 150
LOC and no natural expansion gets it near 800, say so — that candidate is weak
even if popular.

### 5. Deep-dive the top 3, then pick
Read the full thread — **body and every single comment** — for the top 3. This
is not optional skimming: the comments are where you learn the feature already
shipped, is half-done, was rejected, or morphed into something else. For each,
confirm all of:
- **Not already implemented.** No comment says the feature exists, landed in a
  release, or is partially present (see the "already implemented" disqualifier
  above). If it is even partially done, verify ≥ 800 LOC of real new work
  genuinely remains, or drop it.
- **No solving PR** (search + timeline, per the disqualifier above).
- **Spec is stable** — not stuck on a maintainer product decision.
- **Amplifier/LOC story holds** under natural expansion.

Then pick the highest scorer that **balances large scope with a realistic
offline path to completion by an AI agent** — not the biggest, not the most
popular; the most *implementation-heavy yet still fair and finishable*.

## No good candidate — say so

If the repo fails the hard gates, or fewer than 5 candidates clear the bar, or
the strongest candidate cannot credibly reach ≥ 800 LOC even after natural
expansion — **do not force a weak pick.** Report the shortfall plainly (which
gate failed, how many candidates were found, why the top one is too small) and
suggest next steps (a different repo, or loosening the ask). Forcing a marginal
issue just moves the rejection downstream and wastes a full authoring cycle —
the same "stop and renegotiate" discipline challenge-author applies at
feasibility.

## Evidence requirements

Ground every claim. For the winner and both backups cite the concrete signals:
labels, comment count, reaction/interaction counts, linked PRs/issues, and any
maintainer comment (quote it). For the winner, name the analogous merged PRs you
measured and the amplifiers you predict. Explain **why the issue is large and
implementation-heavy — not merely popular.**

## Tooling

`gh` is the primary tool and is assumed installed and authenticated. If you find
a helper would materially speed the work (e.g. `diffstat` for PR diff sizing, or
`jq` for shaping `gh api` JSON), **name it and say why** rather than silently
depending on it — the user can install it before the skill runs it. Do not
introduce a tool the user has not been told about.
