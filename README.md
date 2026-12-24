# AI-in-TA Telegram Bot

> **Service temporarily paused (December 24, 2026).** The hosted Telegram bot is on a maintenance break; daily briefings and fresh generation are suspended. The source code remains available under the [MIT license](LICENSE) — feel free to use, fork, and self-host it. See [Quickstart](#quickstart) to run your own instance.

[![CI](https://github.com/Da6ka/ai-in-ta-telegram-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/Da6ka/ai-in-ta-telegram-bot/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Da6ka/ai-in-ta-telegram-bot)](https://github.com/Da6ka/ai-in-ta-telegram-bot/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Telegram bot that sends a **daily briefing on AI in recruitment** — the latest news, tools, and research from the past day or two, researched and written by Claude Code and delivered straight to your chat.

Subscribers tap `/subscribe` and get the briefing every weekday morning at **09:05 UTC / 12:05 MSK** (Mon-Fri; Monday's edition widens its freshness window to cover the weekend). No app to install, no laptop to keep awake — everything runs on GitHub Actions and a Cloudflare Worker.

When the hosted service resumes, you can try the bot in Telegram: @AIinTANewsBot (access requires my approval; for questions, DM me on Telegram: @Da6ka).

---

## Contents

**For subscribers — what the bot does**

- [What it does](#what-it-does)
- [Example briefing](#example-briefing)
- [Using the bot (subscribers)](#using-the-bot-subscribers)
- [Commands](#commands)

**Technical documentation**

- [Live spec & demo site](#technical-documentation)
- [How it works](#how-it-works)
- [Quickstart](#quickstart)
- [Cloudflare Worker (on-demand commands)](#cloudflare-worker-on-demand-commands)
- [Staging environment](#staging-environment-optional)
- [Secrets, scopes & rotation](#secrets-scopes--rotation)
- [Releasing](#releasing)

- [License](#license)

---

## What it does

- 📰 **Daily briefing** — every weekday morning, Claude searches the web for what's new in AI-for-recruitment, writes a concise briefing, and sends it to every subscriber.
- 🤖 **On-demand** — subscribers can pull a fresh or cached briefing any time with a command, no waiting for the morning run.
- 💬 **Ask the archive** — `/ask` answers questions across every briefing ever sent ("what have we seen about AI interview cheating?"), citing dates and sources. It reads only what the bot has published, so it will tell you the archive is thin on something rather than invent an answer.
- 📣 **Owner tools** — broadcast a message to everyone, manage the subscriber list, check who's on it.
- 🔒 **Runs itself** — a Cloudflare Worker kicks off the daily run (Cron Trigger) and handles live commands; GitHub Actions does the heavy lifting (research, generation, delivery) and doubles as a scheduling backup. Nothing depends on a personal machine being online.

This is a **private, allowlist-gated bot** (single operator, capped at 50 users). New people tap `/start` to request access; the owner approves them. There's **no hand-maintained recipient list** — once in, whoever taps `/subscribe` gets the daily briefing and `/unsubscribe` stops it. The subscriber list lives in Durable Object storage, mirrored to Cloudflare KV and read fresh at send time.

## Example briefing

A real edition, sent via `/briefing`:

> **Daily AI Recruitment Briefing — 3 July 2026**
>
> **Claude & Anthropic in TA**
> Anthropic shipped Claude Sonnet 5, now the default model on Free and Pro plans — pitched as its "most agentic Sonnet yet" for coding and professional work. For TA teams running Claude-based sourcing, screening, or analytics workflows, this is a capability (and cost/latency) shift worth re-benchmarking your prompts against. _([Introducing Claude Sonnet 5 — Anthropic](https://www.anthropic.com/news/claude-sonnet-5))_ (30 June)
>
> **AI in Recruitment — What's New**
> Colorado's landmark AI Act reached its effective date but in narrowed form: the original Act was set to take effect 30 June 2026, after Colorado signed a replacement bill in May to scale back the broader framework governing high-risk automated employment decisions. Employers using AI hiring tools with Colorado applicants should confirm which obligations (notice, human review, bias auditing) actually survived. _([National Law Review](https://natlawreview.com/article/federal-government-quietly-removed-its-ai-hiring-guidance-four-states-are-writing))_ (took effect 30 June)
>
> **Worth Reading**
> "AI Didn't Break Hiring. It Scaled the Bias We Already Chose." — Forbes argues the problem isn't that algorithms invented bias but that they industrialize the flawed proxies organizations already encoded, making visible human oversight and audited criteria non-negotiable. _([Forbes](https://www.forbes.com/sites/aparnarae/2026/06/29/ai-didnt-break-hiring-it-scaled-the-bias-we-already-chose/))_ (29 June)
>
> **Bottom line:** More capable models are arriving faster than the compliance and fairness guardrails around them — pair any new AI hiring capability with documented human review and a live read on your states' shifting rules before you scale it.

Every item is sourced (clickable, dated, no bare URLs), never repeats a domain, and skips evergreen "guide"/"trends" content in favor of recent news — freshest first, nothing older than a week — see `briefing-prompt-curated.md` for the exact editorial rules.

## Using the bot (subscribers)

If someone's already running the bot and you just want the briefing, the whole flow is four taps:

1. **`/start`** — requests access. Access is allowlist-gated, so this puts you in a queue rather than letting you straight in. The reply tells you the bot stores your Telegram ID for the allowlist and points to `/privacy`.
2. **Wait for approval** — the owner gets your request and approves it. You'll be able to use the commands below once they do.
3. **`/subscribe`** — now the briefing lands in your chat every weekday morning at 09:05 UTC. That's the only step you need for the daily send.
4. **`/briefing`** any time for today's edition (instant, cached), or **`/newbriefing`** to generate a fresh one on the spot.

To stop: **`/unsubscribe`** ends the daily send but keeps your access; **`/forgetme`** erases everything the bot stores about you. Curious what that is? **`/mydata`** shows it and **`/privacy`** explains how it's handled.

## Commands

**Everyday**

| Command        | What it does                                |
| -------------- | ------------------------------------------- |
| `/start`       | Request access / see what the bot is        |
| `/briefing`    | Get today's briefing (cached copy, instant) |
| `/newbriefing` | Generate a fresh briefing right now         |
| `/ask`         | Ask a question, answered from past briefings |
| `/subscribe`   | Get the briefing every weekday morning      |
| `/unsubscribe` | Stop the daily briefing                     |
| `/status`      | Check your access status                    |
| `/help`        | List available commands                     |

> **`/ask` has its own, looser limits** — 10 questions per person per day, 40 across everyone, and 30 seconds between them. Separate counters from the briefing ones on purpose: answering a question is a search over files the bot already wrote, not a paid web-research run, so questions never eat into your `/newbriefing` allowance.

> **`/newbriefing` is rate-limited.** A fresh briefing is delivered only to you, but each run is a paid generation that overwrites the one shared cached edition `/briefing` serves everyone — so three limits apply: a 60-minute cooldown between runs (5 minutes for the owner), global because the cache and the cost are shared (back-to-back regenerations would just re-spend to overwrite the same copy); a cap of 1 per person per day, so no single user can take the shared allowance (the owner is exempt from this one); and 2 across all users per day, the actual cost ceiling. Hit any of them and you get today's cached copy instead of an error — and the morning briefing is never affected by these limits.

**Privacy**

| Command     | What it does                     |
| ----------- | -------------------------------- |
| `/privacy`  | How your data is handled         |
| `/mydata`   | See everything stored about you  |
| `/forgetme` | Erase all your data from the bot |

> **What's kept:** your Telegram ID, your @username, and the date you last used the bot. The @username is stored so the owner can tell whose ID is whose — Telegram's Bot API has no ID-to-handle lookup, so if the bot doesn't capture it on use, it's gone. Your username and last-active date are auto-deleted after 90 days of inactivity, and everything goes immediately on `/forgetme`. Full detail lives in `/privacy`.

**Owner and delegated admins**

| Command                    | What it does                               |
| -------------------------- | ------------------------------------------ |
| `/admin`                   | Admin panel / usage stats                  |
| `/pending`                 | Review and approve access requests         |
| `/adduser` · `/removeuser` | Add or remove someone directly             |
| `/listusers`               | List everyone the bot knows, with @handles |
| `/broadcast`               | Send a one-off message to every subscriber |
| `/pause`                   | Pause the bot until the next release; stops all paid generation |
| `/resume`                  | Lift the pause                             |

> **`/pause [message]` freezes the bot and stops it spending on Claude API.** While it's on, non-admin users get a short "paused for a short update" notice for every command except `/briefing` (which serves the last saved edition, without generating) and the privacy commands (`/privacy`, `/mydata`, `/forgetme`, `/unsubscribe`) — those stay reachable so a pause can never trap someone's data. Every paid path is withheld: `/newbriefing`, `/ask`, and `/briefing`'s generate-fallback all return the notice, for admins too, so a pause means zero spend. `scheduled()` also stops dispatching the daily digest and skips the heartbeat. Owner and delegated admins bypass the user-facing notice, so `/resume` always works. An optional message is fanned out to subscribers as the pause announcement, over the same runner path as `/broadcast` — `/resume [message]` does the same for the all-clear.
>
> **One caveat for the daily digest.** GitHub's own backup schedule (`daily-briefing.yml`) and watchdog (`daily-briefing-watchdog.yml`) run independently of the Worker. To stop automated generation and fallback attempts fully, disable both workflows while paused: `gh workflow disable daily-briefing.yml` and `gh workflow disable daily-briefing-watchdog.yml`. Re-enable both when resuming with `gh workflow enable` and the corresponding filenames. The production Cloudflare heartbeat can also be temporarily removed in the dashboard if its scheduled invocation is unnecessary during maintenance; the next Worker deployment restores it from `worker/wrangler.toml`.

**Owner-only**

| Command             | What it does                                                |
| ------------------- | ----------------------------------------------------------- |
| `/addadmin <id>`    | Delegate admin (target must already be allowlisted)         |
| `/removeadmin <id>` | Revoke a user's admin status (keeps their allowlist access) |

> Free-form chat with Claude and group chats are **not** supported — this bot is briefing delivery only.

---

## Technical documentation

The interactive one-pager below is the fastest way in — architecture, command contract, limits, and reliability at a glance. The sections after it are the same system in depth.

<p align="center">
  <a href="https://ai-in-ta-bot-spec.vercel.app/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Da6ka/ai-in-ta-telegram-bot/raw/main/docs/assets/spec-preview-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://github.com/Da6ka/ai-in-ta-telegram-bot/raw/main/docs/assets/spec-preview-light.png">
      <img src="https://github.com/Da6ka/ai-in-ta-telegram-bot/raw/main/docs/assets/spec-preview-light.png" alt="Live technical specification — architecture, command contract, limits, reliability" width="820">
    </picture>
  </a>
</p>

> 📡 **[Live Technical Specification](https://ai-in-ta-bot-spec.vercel.app/)** — the interactive demo site shown above, hosted on Vercel. Also available as Markdown ([`docs/technical-spec.md`](docs/technical-spec.md), [`docs/design.md`](docs/design.md)).

## How it works

```
Cloudflare Worker                            GitHub Actions
   │                                             │
   │ Cron Trigger (09:05 UTC, Mon-Fri) ─dispatch▶│ 1. fetch-news.mjs pulls
   │                                             │    the day's stories, the
   │ webhook: receives Telegram commands         │    model composes them into
   │ 24/7, independent of any local machine      │    state/today_briefing.md
   │                                             │
   │ /newbriefing, /broadcast ───dispatch───────▶│ 2. send-briefing.mjs sends
   │                                             │    to every subscriber
   │ /briefing → serves cached                   │
   │   copy straight from KV                     │ 3. commits state/ back to repo
   ▼                                             ▼
        Telegram subscribers  ◀──────────────────
```

**The daily run:**

`daily-briefing.yml` is defended in depth rather than by a single trigger: the Cloudflare Worker's Cron Trigger (09:05 UTC Mon-Fri — `worker/wrangler.toml` + the `scheduled` handler in `worker/src/index.js`) fires a `repository_dispatch` (the handler also skips Saturday and Sunday itself; the cron uses `MON-FRI` because Cloudflare numbers weekdays from Sunday=1); GitHub Actions' own `schedule` trigger (09:00 UTC, same days) fires independently as a backup — on its own it has proven to run 1-4h late or skip a day entirely; and `daily-briefing-watchdog.yml` kicks off a fallback run if neither has advanced `state/usage_stats.json`'s `last_briefing_at` by 10:30 UTC. All three are safe to land on the same day — the workflow's own idempotency check means only the first one to actually run does the work.

The redundancy is real but not absolute: all three ride GitHub's scheduler, and the Worker cron and GitHub schedule missed the *same* morning on 2026-07-16 (#61). A separate **Cloudflare heartbeat** (12:00 UTC — the Worker's second cron in `worker/wrangler.toml`) closes that gap: it doesn't generate anything, but it alerts the owner if KV's `last_delivered_date` isn't today, and as the only check running outside GitHub it catches an account-wide Actions failure the other layers would miss.

1. `scripts/fetch-news.mjs` runs the day's news search through Firecrawl, and hands the candidate stories to `scripts/generate-briefing.mjs`, which composes the edition against `briefing-prompt-curated.md` and writes it to `state/today_briefing.md` (plus `state/usage_stats.json` for the idempotency check above). The model gets no search tool of its own — running the search outside it, against a source with a real recency filter, is what took an edition from about $2.55 to about $0.09. Before the list reaches the model, `fetch-news.mjs` drops denylisted domains and any story whose URL carries a date (`/2025/08/22/`) outside the search window. One further fetch, a scrape of the archive page of the newsletter [The Hero](https://thehero.beehiiv.com/) (published by Super Recruiter), contributes at most three issue links published inside the search window (the date comes from the archive listing; Firecrawl's search carries none for this domain), marked `[newsletter issue]` in the list; the prompts let the model use at most one per edition, and only an issue about a specific AI tool, agent pack, feature or workflow for recruiters. It is an optional source, not news, and a failed or unparseable archive fetch costs nothing but that source. Every run, daily or `/newbriefing`, uploads the list as a `candidate-list-*` artifact kept 30 days, so a thin summary can be checked against what the model was actually given.
2. `scripts/send-briefing.mjs` sends the result to every subscriber in the bot's live list (the `subscribers` KV key).
3. The workflow commits the updated `state/` files back to the repo.

**The self-filling wiki:**

Every edition that reaches a subscriber is appended to an append-only corpus under `wiki/sources/` by `scripts/append-wiki-sources.mjs` (both the daily and on-demand flows). Once a week, on Friday, a Haiku `claude -p` pass folds the pending records into per-vendor and per-theme pages under `wiki/vendors/` and `wiki/themes/`. It ran after every edition until 2 September 2026, which cost more per month than the briefings themselves; a week's records fold in one pass for a fraction of that. The ingest is `continue-on-error`, gated behind the send checks, and capped at 40 records per run, so it can never delay or block a briefing.

**Asking the archive (`/ask`):**

`/ask <question>` answers from that corpus. The Worker validates and rate-limits the question, then `repository_dispatch`es it to `ask.yml`, where a read-only Sonnet `claude -p` reads `wiki/` and answers with dated, linked citations — no web access, so an answer can only contain what the bot has published. The question is never stored: the Worker logs a hash and length only, and the copy in the dispatch payload ages out on GitHub's Actions retention. See [`docs/ask-design.md`](docs/ask-design.md) for the full design and the privacy model.

Trigger a run manually any time from the **Actions** tab ("Run workflow"), or:

```bash
gh workflow run daily-briefing.yml --repo <owner>/ai-in-ta-telegram-bot
```

## Quickstart

Want the daily briefing running under your own bot? Three things to set up:

1. **A Telegram bot** — create one with [@BotFather](https://t.me/BotFather) and grab its token.
2. **Repo secrets & variables** — the credentials the workflows need (below).
3. **A Cloudflare Worker** — for on-demand commands ([full setup here](#cloudflare-worker-on-demand-commands)).

### Repo secrets

| Secret               | What it is                                                                          |
| -------------------- | ----------------------------------------------------------------------------------- |
| `ANTHROPIC_API_KEY`  | Anthropic Console API key (pay-as-you-go, separate from any claude.ai subscription) |
| `FIRECRAWL_API_KEY`  | Firecrawl key — the news search that feeds every briefing prompt                    |
| `TELEGRAM_BOT_TOKEN` | The bot's token from @BotFather                                                     |
| `CF_ACCOUNT_ID`      | Cloudflare account id                                                               |
| `CF_API_TOKEN`       | Cloudflare token — **Workers KV Storage: Edit** only                                |
| `CF_KV_NAMESPACE_ID` | The `BOT_STATE` KV namespace id                                                     |

Plus one repo **variable** (not a secret — it's the owner's own Telegram id, which isn't sensitive):

| Variable        | What it is                                                       |
| --------------- | ---------------------------------------------------------------- |
| `OWNER_CHAT_ID` | Where the daily workflow sends failure / stale-generation alerts |

Set them with:

```bash
gh secret set ANTHROPIC_API_KEY --repo <owner>/ai-in-ta-telegram-bot
gh secret set FIRECRAWL_API_KEY --repo <owner>/ai-in-ta-telegram-bot
gh secret set TELEGRAM_BOT_TOKEN --repo <owner>/ai-in-ta-telegram-bot
gh variable set OWNER_CHAT_ID --repo <owner>/ai-in-ta-telegram-bot   # your numeric Telegram id
```

> **Firecrawl has a monthly quota, and both briefing paths now depend on it.** A sweep is ten news queries (about 20 credits) plus one archive scrape (about 1), so about 21 credits and a month of weekday editions is roughly 460 of the free plan's 1,000; each `/newbriefing` adds about 21, and about 20 more when the story count is thin enough to widen the window (the archive is not fetched twice). Running out fails the search, which fails the run and alerts the owner rather than quietly composing from nothing — but check the balance before raising the send cadence or the per-user `/newbriefing` cap.

> **Finding your Telegram id:** message [@userinfobot](https://t.me/userinfobot) (or [@getmyid_bot](https://t.me/getmyid_bot)) — it replies with your numeric id. Alternatively, `/start` your own bot and read the id it logs. It's just a number like `123456789`, not sensitive, which is why `OWNER_CHAT_ID` is a repo _variable_ rather than a secret.

> See [Secrets, scopes & rotation](#secrets-scopes--rotation) for the least-privilege scope each token needs and a rotation checklist.

## Cloudflare Worker (on-demand commands)

Live commands like `/newbriefing`, `/briefing`, `/admin`, and `/subscribe` are handled by a **Cloudflare Worker** (`worker/`) that receives Telegram's webhook directly — so they work 24/7, independent of any local Mac or Claude Code session.

State (`access`, `subscribers`, `usage_stats`, `today_briefing_md`, `today_briefing_date`, `last_delivered_date`) lives in a Cloudflare KV namespace bound as `BOT_STATE`. Briefing _generation_ is still delegated to GitHub Actions (`on-demand-briefing.yml`, triggered via `repository_dispatch`), which writes the result back into KV via `scripts/sync-kv.mjs` so `/briefing` can serve a cached copy without re-generating.

`/broadcast` delivery is likewise delegated to Actions (`broadcast.yml`, also triggered via `repository_dispatch`): the Worker validates the owner + message and dispatches it, then `scripts/broadcast.mjs` fans the message out to every subscriber (paced + retried) and sends the owner a delivery report. Running the fan-out on the runner instead of in the Worker avoids the Worker's per-invocation subrequest cap, which silently dropped recipients past ~45.

### One-time setup

1. **Cloudflare account** — free tier, no credit card needed.
2. Install and log in:
   ```bash
   npm install -g wrangler
   wrangler login   # opens a browser to authorize
   ```
3. Create the KV namespace and paste the returned id into `worker/wrangler.toml`:
   ```bash
   cd worker
   npx wrangler kv namespace create BOT_STATE
   ```
4. **Seed KV** with the current allowlist / subscribers / usage so existing users aren't dropped. Ask Claude to do this — it can read the local `~/.claude/channels/telegram/*.json` files and write the equivalent `wrangler kv key put` commands without ever printing the bot token.
5. Set the Worker secrets:
   ```bash
   npx wrangler secret put TELEGRAM_BOT_TOKEN
   npx wrangler secret put TELEGRAM_WEBHOOK_SECRET   # any random string you generate
   npx wrangler secret put GITHUB_TOKEN              # fine-grained PAT, see below
   ```
   Use a **fine-grained** GitHub PAT scoped to _only_ this repo with **Contents: write** — that's all `repository_dispatch` needs. Avoid a classic `repo`-scope token, which grants access to every repo you own.
6. **Deploy:**
   ```bash
   npx wrangler deploy   # from worker/ — note the *.workers.dev URL it prints
   ```
7. Add the **repo secrets** for `scripts/sync-kv.mjs` (run from GitHub Actions):
   ```bash
   gh secret set CF_ACCOUNT_ID --repo <owner>/ai-in-ta-telegram-bot
   gh secret set CF_API_TOKEN --repo <owner>/ai-in-ta-telegram-bot       # needs Workers KV Storage: Edit
   gh secret set CF_KV_NAMESPACE_ID --repo <owner>/ai-in-ta-telegram-bot # same id as step 3
   ```
8. **Test before cutover** ⚠️ — send fake Telegram updates straight to the deployed Worker URL with curl (including the `X-Telegram-Bot-Api-Secret-Token` header) and confirm the replies and KV state look right. Do this **before** pointing the live webhook at it — `setWebhook` is all-or-nothing: once set, every command routes to this Worker, so a broken deploy takes down the whole bot, not just `/newbriefing`.
9. **Cutover** (only once step 8 checks out):
   ```bash
   curl "https://api.telegram.org/bot<TOKEN>/setWebhook" \
     -d "url=https://<your-worker>.workers.dev" \
     -d "secret_token=<same value as TELEGRAM_WEBHOOK_SECRET>"
   ```
   To roll back, clear the webhook: `curl "https://api.telegram.org/bot<TOKEN>/deleteWebhook"`. Note there's no local poller to fall back to anymore — live commands stay offline until you re-point the webhook at a working Worker.

## Staging environment (optional)

A misconfigured live webhook is a silent full outage, so `wrangler.toml` defines a `staging` environment — a separate Worker (`ai-in-ta-telegram-bot-staging`) backed by its own bot and its own KV namespace, so you can exercise command changes end-to-end without touching production. One-time setup is documented inline in `worker/wrangler.toml`; once done:

```bash
cd worker
npx wrangler deploy --env staging
# point the staging bot's webhook at the *-staging.workers.dev URL, then message that bot
```

The default `npx wrangler deploy` continues to target production and ignores the staging block.

## Secrets, scopes & rotation

Least-privilege scope for each credential:

| Credential                             | Where                       | Scope it actually needs                                       |
| -------------------------------------- | --------------------------- | ------------------------------------------------------------- |
| `ANTHROPIC_API_KEY`                    | repo secret                 | a workspace/key you can cap with a monthly spend limit        |
| `TELEGRAM_BOT_TOKEN`                   | repo secret + Worker secret | n/a (full bot control — rotate via @BotFather if leaked)      |
| `TELEGRAM_WEBHOOK_SECRET`              | Worker secret               | any random string; must match the `setWebhook` `secret_token` |
| `GITHUB_TOKEN`                         | Worker secret               | fine-grained PAT, **this repo only**, `Contents: write`       |
| `CF_API_TOKEN`                         | repo secret                 | Cloudflare API token, **Workers KV Storage: Edit** only       |
| `CF_ACCOUNT_ID` / `CF_KV_NAMESPACE_ID` | repo secret                 | identifiers, not secrets — kept as secrets for convenience    |
| `OWNER_CHAT_ID`                        | repo **variable**           | not sensitive (owner's own Telegram id)                       |

> **Status (2026-07-03):** the `GITHUB_TOKEN` migration off a classic full-`repo`
> PAT to a fine-grained, this-repo-only `Contents: write` token is complete — the
> classic token has been deleted.

**Rotation checklist** (do this on any suspected leak, and at least once a year):

1. **Telegram bot token** — `/revoke` in @BotFather, then update both the `TELEGRAM_BOT_TOKEN` repo secret and the Worker secret, and re-run `setWebhook` with the new token.
2. **Anthropic key** — roll in the Anthropic Console, update the repo secret.
3. **GitHub PAT** — regenerate the fine-grained token, `npx wrangler secret put GITHUB_TOKEN`.
4. **Cloudflare API token** — roll in the Cloudflare dashboard, update the `CF_API_TOKEN` repo secret.
5. Trigger `daily-briefing.yml` manually afterward to confirm generation, send, and KV sync all still pass with the rotated credentials.

## Releasing

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/) + [SemVer](https://semver.org/). Every merged change gets an entry under `[Unreleased]` right away — documenting the change and deciding when to release it are separate steps.

**When to cut a version bump:**

- **Patch (x.y.Z)** — a single bug fix or hardening change with no behavior change for users.
- **Minor (x.Y.0)** — a batch of related fixes/features, or a new user-facing capability (new command, new workflow) that doesn't break existing usage.
- **Major (X.0.0)** — a breaking change: an existing command's behavior changes incompatibly, a secret/config gets renamed, or something an operator or subscriber depends on now works differently.

**When to actually release:**

- Release per batch, not per PR. Let entries accumulate under `[Unreleased]` and cut a version once a cluster of related work is stable and complete, not after every individual merge.
- To cut a release:
  1. Rename `[Unreleased]` to `[x.y.z] - YYYY-MM-DD`, open a fresh empty `[Unreleased]` above it, and bump `version` in `package.json`.
  2. Bump the version + date in [`docs/technical-spec.md`](docs/technical-spec.md)'s header (`Version: x.y.z · Status: describes the deployed system as of YYYY-MM-DD`). Nothing automates this and nothing fails when it's missed, so it silently goes stale — it sat at 1.4.0 through three releases until v1.6.0. It's the line that tells a reader whether the spec they're about to trust describes what's actually deployed.
  3. Tag it: `git tag vX.Y.Z && git push origin vX.Y.Z`, then `gh release create vX.Y.Z` (the README Release badge reads the latest **GitHub Release**, not the tag, so publishing the release is what updates it).
  4. **The Worker is already deployed** — no step here. Since 2026-08-28 [`deploy-worker.yml`](.github/workflows/deploy-worker.yml) ships it on every push to `main` touching `worker/**` or `shared/**`, so the code went live when the PR merged, not when the release is cut. Tagging and publishing a release do not deploy anything and do not need to: the release marks a version, the merge shipped the code.

     Confirm what is live at any time:

     ```
     node scripts/check-deployed.mjs
     ```

     It reads `GET /status` on the Worker — public, no credentials — and compares the deployed commit against the last one that could have triggered a deploy. Do not compare `gitSha` against `origin/main` by eye: the workflow is path-scoped, so a docs or `state/` commit leaves `gitSha` legitimately behind main, and the daily briefing pushes `state/` every weekday. `gitSha: "unknown"` means the Worker was last deployed by hand rather than from CI.

     Staging still deploys manually (`cd worker && npx wrangler deploy --env staging`), and a local `cd worker && npx wrangler deploy` remains the fallback for prod if CI is unavailable.

---

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, run your own briefing bot; just keep the copyright notice. The bot's own output (briefings assembled from third-party news) is not covered by this license — those stories belong to their original publishers.
