# decision-commits

> Commit history as institutional memory. Capture judgment, not just changes.

A skill for writing commit messages that record **why** a change happened — the decisions, trade-offs, and alternatives considered — so future readers understand reasoning without re-litigating it.

## Purpose

Most commit logs describe *what* changed. This skill elevates them to a record of **judgment**:

- What problem was being solved?
- Why this solution over alternatives?
- What trade-offs were accepted, deferred, or avoided?
- Who benefited and how was it verified?

Result: onboarding is faster, post-mortems trace assumptions, architecture evolution stays legible, and bus factor drops.

## When to Use

- Commit messages feel like trivia (`update stuff`, `fix thing`)
- You want commit/PR templates or `commitlint` rules for a team
- Reviewing or rewriting history for clarity
- Building a culture where history explains decisions

## Core Principles

### 1. Commit = Decision Record
Every non-trivial commit answers: problem, chosen solution, rejected alternatives, trade-offs.

### 2. Three-Part Structure

```
<type>(<scope>): <summary>   // ≤50 chars, imperative mood

<body>    // why & how: context, alternatives, rationale, consultation
<footer>  // refs, BREAKING CHANGE, Co-authored-by
```

### 3. DARE Methodology

| Letter | Prompt |
|--------|--------|
| **D** — Describe | What problem/symptom/metric triggered this? |
| **A** — Alternatives | What else was evaluated? Why rejected? |
| **R** — Reasoning | Why this choice? What cost now vs later? |
| **E** — Evidence | How verified? Who benefits? What measured? |

## Templates

The skill ships 4 decision-capture templates:

- **Feature** — `PROBLEM / ALTERNATIVES / DECISION / TRADE-OFFS / IMPACT`
- **Refactor** — `WHY / SCOPE / RISK MITIGATION`
- **Bug Fix** — `SYMPTOM / ROOT CAUSE / FIX / VERIFICATION / PREVENTION`
- **Research/Spike** — `QUESTION / APPROACH / FINDINGS / DECISION / EVIDENCE`

See [`skills/decision-commits/SKILL.md`](skills/decision-commits/SKILL.md) for full templates and examples.

## Example

❌ Weak:
```
feat: update auth endpoints
```

✅ Decision-focused:
```
feat(auth): switch from API keys to JWTs for user auth

PROBLEM: API keys long-lived (90d), no per-session revocation.
Incident 2026-03-15 required immediate revocation.

ALTERNATIVES:
1. Short-lived API keys — REJECTED: client refetch complexity
2. OAuth2 + refresh tokens — REJECTED: too heavy for mobile
3. JWT (15m) + refresh endpoint — CHOSEN

TRADE-OFFS:
- Accept: Redis blacklist lookup (+2ms)
- Defer: key rotation UI (#456)
- Avoid: full OAuth2 complexity

IMPACT: per-session revocation, transparent refresh, <1% latency @ 1000 RPS (#789)
```

## Integration

**Commit template** (`.gitmessage`) and **commitlint** rules included in skill — enforces body for `feat`/`fix`/`refactor`/`spike`, bans vague words (`stuff`, `things`, `various`), checks for `PROBLEM:`/`WHY:` sections.

Pairs well with `git-workflow` (branching/PRs) and architecture-decision records.

## Quick Checklist

```
□ WHY not just what?
□ Alternatives considered + rejected?
□ Trade-offs explicit (accept/defer/avoid)?
□ Evidence/verification described?
□ Useful 6 months from now?
```

Types that **must** capture decisions: `feat`, `fix`, `refactor`, `spike`.
Usually not needed: `docs`, `chore`, `test` (unless architectural).

## Skill

- **Location:** `skills/decision-commits/SKILL.md`
- **Source:** [`SKILL.md`](skills/decision-commits/SKILL.md) is the canonical reference — templates, examples, git workflow wiring, and review lens.

## License

Apache-2.0 — see [LICENSE](LICENSE).
