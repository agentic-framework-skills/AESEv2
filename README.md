# AESEv2

**AUTONOMOUS ASTRO & CLOUDFLARE EDGE SYNTHESIS ENGINE** — an agent-agnostic skill that
turns a single sentence (`WHAT <sentence>`) into a complete, production-ready
[Astro 4+](https://astro.build) web app deployed on [Cloudflare Workers/Pages](https://developers.cloudflare.com),
architected strictly for the **Cloudflare Free Tier** ($0.00 / month).

The skill is a self-contained system prompt in [`AESEv2/SKILL.md`](AESEv2/SKILL.md). It can be
loaded by any agent that supports system prompts — and ships first-class integration with the
[`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`).

---

## What it does

1. You describe an app with **`WHAT <sentence>`**. The skill validates the idea against
   Cloudflare Free-Tier limits and — if something is ambiguous or risky — asks up to
   three clarifying questions.
2. You send **`INIT`**. Inputs are locked and the skill runs autonomously through its
   stage pipeline (`STAGE-100` → `STAGE-700`) to a terminal code:

| Terminal code | Meaning |
|---|---|
| `STAGE-999: SUCCESS_DELIVERY` | App fully specified, optimized (<10 ms CPU), Free-Tier compliant, and delivered as a deployed repo. |
| `BURNOUT-000: FREE_TIER_OVERFLOW` | The `WHAT` requires resources beyond the Free Tier even after three Lean pivots. |

Because the skill runs disk-less, it writes the resulting codebase **directly to a GitHub
repository via the GitHub API**, then (optionally) opens a CI run that deploys it to
Cloudflare Pages/Workers and watches the result back to you.

---

## Architecture diagram

```text
 WHAT <Astro app sentence>
        │
        ▼  INIT (zero interactivity)
 ┌──────────────────────────────────────────────────────────────┐
 │ STAGE-100…700  Astro + Cloudflare Edge synthesis             │
 │  need → 5W2H → vision → architecture → quota → simulate      │
 └──────────────────────────────────────────────────────────────┘
        │
        ▼
 Astro repo ──GitHub API──▶ CI build/test ──▶ Workers/Pages deploy
        │
   STAGE-999: SUCCESS_DELIVERY   /   BURNOUT-000: FREE_TIER_OVERFLOW
```

---

## Requirements

- Any agent capable of loading a system prompt (or the `skills` CLI).
- A free [Cloudflare](https://dash.cloudflare.com/) account, with a
  **`CLOUDFLARE_API_TOKEN`** in your environment that can create/edit Workers & Pages projects.
- GitHub access over **SSH** (the skill commits via `gh`); an authenticated `gh` session.

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/AESEv2
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/AESEv2
# Global / across agents
npx skills add agentic-framework-skills/AESEv2 -g --all
```

### Or load directly

Drop the contents of [`AESEv2/SKILL.md`](AESEv2/SKILL.md) as the system prompt for your agent.

---

## Usage

```
WHAT <sentence>     # describe your app; optional clarifying questions may follow
INIT                # lock inputs and build autonomously through STAGE-100 → 700
```

Example:

```
WHAT a link-in-bio page that lets visitors copy an email address and shows my latest GitHub repo
INIT
```

After `INIT`, the skill emits each stage in order (`STAGE-100`, `STAGE-200`, …, `STAGE-700`)
and terminates with either `STAGE-999: SUCCESS_DELIVERY` or
`BURNOUT-000: FREE_TIER_OVERFLOW`.

---

## Stages produced after `INIT`

| Stage | Output |
|---|---|
| `STAGE-100` | Target persona, root human problem, value proposition (from your `WHAT`). |
| `STAGE-200` | 5W2H matrix annotated with your Free-Tier allocations. |
| `STAGE-300` | Vision statement + Mission statement. |
| `STAGE-400` | SSG vs. SSR route strategy, D1/KV/R2 data model, Island UI layout. |
| `STAGE-500` | Three edge hypotheses: CPU time, DB write limits, bundle size. |
| `STAGE-600` | Execution stress simulation — `PERSEVERE`, `PIVOT`, or `BURNOUT-000`. |
| `STAGE-700` | Full codebase delivered to GitHub: directory tree, `astro.config.mjs`, `wrangler.jsonc`, `package.json`, `schema.sql`, core pages/API routes, and deploy commands. |

---

## Free-Tier guardrails

The skill enforces these by design:

- **CPU**: ≤ 10 ms per request.
- **Workers**: ≤ 100,000 requests/day.
- **D1**: ≤ 100,000 writes/day.
- **KV**: ≤ 1,000 writes/day (reads cached at the edge).
- **R2**: ≤ 10 GB stored / transferred.
- **Forbidden on Free Tier**: Durable Objects, Vectorize beyond free limits, paid AI,
  native WebSocket servers, and background jobs > 30 s.

If a feature in your `WHAT` needs paid infrastructure, the skill pivots to an edge/client-side
alternative during `STAGE-600`, or returns `BURNOUT-000: FREE_TIER_OVERFLOW`.

---

## Repository layout

```text
AESEv2/            # skill folder
  SKILL.md         # the system prompt (do not edit unless evolving the skill)
README.md          # this file (you are here)
```

> The generated apps and per-skill CI are written to a **new repository** for your `WHAT` at
> runtime via the GitHub API — they are not stored here.

### Contributing

Develop in a topic branch: `git checkout -b feature/<topic> development` (or `fix/<topic>`,
`bugfix/<topic>`), then open a pull request into `development`. After review, promote to `main`
via a release PR and tag on `main`:
`git tag -a vMAJOR.MINOR.PATCH -m "…" && git push origin vMAJOR.MINOR.PATCH`. Prefer plain
`git pull` — **no rebasing**.

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

Distributed under the **MIT License** — the apps this skill generates inherit the license you
choose for each `WHAT`, but the AESEv2 skill itself is MIT.
