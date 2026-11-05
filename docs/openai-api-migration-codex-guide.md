# OpenAI API migration — Codex implementation brief

**Repository:** `Da6ka/ai-in-ta-telegram-bot`  
**Status:** implementation specification only; no migration work is authorized by this document.  
**Last updated:** 2026-11-05

## 0. Mission and non-negotiable constraints

Migrate all production LLM workloads from Anthropic (Anthropic Messages SDK and Claude Code CLI) to OpenAI API. The owner has no active Claude subscription and does not intend to restore it.

- **Never call Anthropic or Claude Code**, including benchmarks, tests, verification, rollbacks, or fallback paths. Do not require or spend Anthropic credits.
- Historical Claude output, committed code, logs, cost records, prompts, and saved Firecrawl fixtures **may be read offline**.
- Do not deploy, merge, modify production secrets, message real subscribers, or mutate Cloudflare production state without explicit approval.
- First audit the actual current repository; this document records known paths but the repository might have changed.
- Work in a feature branch, produce a draft PR, and preserve production operation until approval.
- Do not rebuild the bot from scratch. Maintain existing contract, commands, scheduling, idempotency, rate limits, privacy, and delivery behavior.

**Important rollback distinction:** Anthropic is unavailable. Rollback means reverting to a *previous verified OpenAI implementation* once one exists, disabling paid generation, and serving a cached valid briefing. The old Anthropic code is not a functional rollback target.

## 1. Codex model, effort, and subagent policy

These are **models used by the coding agent**, distinct from the OpenAI models the production Telegram bot will use.

| Engineering activity | Codex model | Reasoning effort |
| --- | --- | --- |
| Repository-wide architecture and dependency audit | GPT-6 or strongest coding model available in Codex | High |
| Migration/security architecture | Same primary model | High |
| SDK adapter and workflow implementation | Primary coding model | Medium |
| Routine isolated tests, docs, mechanical refactoring | GPT-5.4 mini if available to agents; otherwise an available economical coding model | Medium |
| Complex debugging and integration | Primary coding model | High |
| Final independent security/reliability review | Primary coding model | High |
| Exceptionally difficult unresolved issues | Primary coding model | Extra High / xhigh, if available |

Codex model IDs and effort levels are environment-dependent: verify the actual available options and substitute the closest supported ones rather than assuming these exact labels are selectable. Do not reduce model strength for critical security review just to save tokens.

**Subagents: useful but optional.** At most two concurrent **read-only** subagents for the initial audit:

- **Infrastructure reviewer:** GitHub Actions, Cloudflare Worker/KV, schedules, watchdogs, webhook, Telegram delivery, state and secrets, idempotency.
- **LLM/quality reviewer:** Anthropic SDK/CLI, model calls, prompts, source grounding, wiki ingestion, /ask, cost accounting, tests and historical fixtures.

The primary agent consolidates their findings, owns architecture, makes coordinated code changes, runs integration tests, and prepares the PR. Never have agents simultaneously edit the same files. Do not add a multi-agent runtime to the bot.

## 2. Initial model choice for the production bot

Use the official OpenAI Node.js SDK and **Responses API**, with independently configurable model and reasoning effort per workload.

| Bot workload | Initial model | Reasoning effort | Rationale |
| --- | --- | --- | --- |
| Daily briefing | `gpt-5.4-mini` | `medium` | Main editorial synthesis and source relevance |
| `/newbriefing` | `gpt-5.4-mini` | `medium` | Same quality bar as daily edition |
| `/ask` | `gpt-5.4-mini` | `medium` | Grounded answer synthesis across existing archive |
| Weekly wiki ingestion | `gpt-5.4-mini` | `low` | Structured maintenance of already published material |
| Optional narrow classification/extraction | `gpt-5.4-nano` | `low` | Only if quality tests support using a cheaper model |
| Escalation benchmark | `gpt-5.4` | `medium` | Only where mini demonstrably fails important criteria |

**Do not silently choose a different model.** Before writing code, verify current model availability, API model identifiers, reasoning effort support, token limits, SDK request shape, and prices against official docs. If an initial model is unavailable, document the substitution. Estimate cost from actual usage, cached-input pricing when applicable, and current rates; do not claim cost savings without measurements.

Why not nano by default: briefing production requires filtering stale/low-quality material, identifying TA-specific importance, maintaining sourcing/citations, and following detailed editorial constraints. Why not the strongest model for every run: this is a repeatable task fed with preselected Firecrawl stories; use higher-cost models only if measured editorial improvements justify them.

Suggested configuration names (confirm naming against current code conventions):
```env
LLM_PROVIDER=openai
OPENAI_MODEL_BRIEFING=gpt-5.4-mini
OPENAI_REASONING_BRIEFING=medium
OPENAI_MODEL_ASK=gpt-5.4-mini
OPENAI_REASONING_ASK=medium
OPENAI_MODEL_WIKI=gpt-5.4-mini
OPENAI_REASONING_WIKI=low
```

OpenAI Platform billing is separate from any ChatGPT subscription. The owner will set up the API project/key and production secret; Codex must not attempt to do so without approval.

## 3. Audit existing implementation first

Locate all Anthropic dependencies (SDK imports, CLI commands, credit probes, models, budget logic, outputs/citations, tests, docs). Inspect particularly:

- `scripts/generate-briefing.mjs`
- `scripts/check-credit-balance.mjs`
- `shared/anthropic-cost.mjs`
- `.github/workflows/daily-briefing.yml`
- `.github/workflows/on-demand-briefing.yml`
- `.github/workflows/ask.yml`
- `.github/workflows/compare-generators.yml`
- `scripts/fetch-news.mjs`
- `wiki-ingest-prompt.md`, `wiki/CLAUDE.md`
- `briefing-prompt-curated.md`, `briefing-prompt-ondemand-curated.md`, `ask-prompt.md`
- `shared/briefing-citations.mjs`, `shared/telegram.mjs`, `shared/telegram-markdown.mjs`
- `scripts/update-usage-stats.mjs`, `state/`, `wiki/`, `package.json`, tests, `README.md`

Find other references with full-text search. Produce a concise dependency inventory, implementation plan, and test plan before editing.

## 4. Preserve production architecture

Maintain:

`Firecrawl news retrieval → curated stories → LLM briefing composition → editorial validation → GitHub Actions → Cloudflare KV → Telegram`

Keep the existing Telegram identity and subscribers, Cloudflare Worker/KV, webhook, scheduling/backup Cron/watchdog/heartbeat, GitHub repository_dispatch, locks and duplicate suppression, cached `/briefing`, on-demand `/newbriefing`, `/ask`, admin pause/resume, privacy commands, rate limits, access control, notifications, and existing history.

**Do not replace Firecrawl with OpenAI web search.** The existing independent search + model composition is a proven low-cost path. Never enable an OpenAI search tool merely because the previous Anthropic generator offered one.

## 5. Daily and on-demand briefing migration

Translate the direct Anthropic Messages API generation in `scripts/generate-briefing.mjs` to OpenAI Responses API. Preserve its external contract: prompt-file argument, optional note, Markdown on stdout, diagnostics on stderr, output and citation validations, date forcing/post-processing, and cost log record.

Handle actual OpenAI SDK response shape, `output_text` semantics, refusal, incomplete/truncated outputs, token usage (including reasoning/output), timeouts, retries and rate limits. Do not assume Anthropic stop reasons, pause-turn continuation, tool blocks, or citation blocks exist in OpenAI responses.

Use no model web-search tool for production Firecrawl-fed briefings. Never invent citations from model memory: links must trace to actual candidate sources. Use bounded retries, maximum output tokens, wall-clock timeout, and a pre-emptive application-level cost budget. A final post-hoc cost check is a warning, not a hard guarantee against charges already incurred.

The existing markdown link checks, minimum article count, freshness rules, deduping and Telegram rendering must still work.

Illustrative minimal SDK request (not a drop-in replacement for the full script):
```js
import OpenAI from 'openai'
const client = new OpenAI()
const response = await client.responses.create({
  model: process.env.OPENAI_MODEL_BRIEFING,
  input: userPrompt,
  reasoning: { effort: process.env.OPENAI_REASONING_BRIEFING || 'medium' },
  max_output_tokens: 8000,
  store: false
})
const markdown = response.output_text
```
Validate supported request parameters for the actual selected model.

## 6. Replace Claude Code for `/ask`

The existing `ask.yml` uses `claude -p` with read-only access to `wiki/`. OpenAI API does **not** automatically provide equivalent filesystem tools.

Build a purpose-built Node.js pipeline:
1. Read the question securely from the GitHub event payload; never interpolate untrusted text into shell or print the question to runner logs.
2. Read/select relevant wiki pages with deterministic code and enforce context limits.
3. Send only allowed archive snippets and the question to OpenAI.
4. Cite dated, verifiable wiki sources and decline unsupported claims.
5. Do not web-search, modify wiki files, or access unrelated repository files.
6. Preserve current Telegram response path, retries, response validation, dispatch deduplication and privacy rules.

Begin with local retrieval over the existing wiki, not a hosted vector database. Introduce more sophisticated indexing only when measurements demonstrate a need. Treat archived web-derived text and user questions as untrusted.

## 7. Replace Claude Code for weekly wiki ingestion

The daily workflow currently runs `claude -p` against a scratch copy of the wiki, allowing restricted Read/Glob/Grep/Write/Edit, then copies markdown back. Replace this with:

`pending published records → OpenAI structured response → schema validation → deterministic restricted Markdown updates`.

The model must not receive unrestricted shell/filesystem privileges. Preserve `wiki/CLAUDE.md` schema and `wiki-ingest-prompt.md` editorial business rules:
- Existing vendor/theme thresholds and page structure.
- Source attribution and dated timeline records.
- No fabricated information or duplicated events.
- Writes restricted to authorized wiki Markdown paths.
- Never modify source JSONL, ingest-state, scripts, workflows, secrets, `state/`, or config.
- A failed or partial ingest must leave records pending.
- Repeated processing must be idempotent.
- Only validated outputs may update files.

Test ingestion against a scratch copy and inspect diffs before deployment.

## 8. Costs, quotas, errors, and observability

Replace Anthropic-only cost and credit handling with OpenAI-aware logic:
- Actual API usage counters, estimated model-specific USD cost, cached-token prices if relevant.
- Backward-compatible `state/cost_log.jsonl` and historical Anthropic records.
- Owner-facing usage statistics and alerts.
- Explicit per-run cost/token/attempt ceilings; bounded retry/backoff.
- Appropriate authentication, rate-limit, insufficient-quota, billing and transient-error handling.
- No assumption that OpenAI has an Anthropic-compatible balance probe.
- Automated tests mocked by default, never accidentally spending API credits.

API project budget notifications and application safeguards are complementary. Do not imply project budgets always enforce an immediate hard stop.

## 9. Offline evaluation: absolutely no Claude calls

Use existing published briefings, saved candidate-list artifacts (where accessible), historical Firecrawl data, prior benchmark records, tests, and wiki corpus as fixtures. The historical Claude output is a **reference sample, not ground truth**.

Build a deterministic evaluation harness that feeds **the same frozen stories and date context** to OpenAI and checks:
- Factual grounding to provided sources.
- Freshness and no invented publication dates.
- Editorial relevance specifically to recruiting/TA.
- Minimum useful linked items and diversity of sources.
- No promotional, stale, or evergreen filler.
- Correct clickable links and Telegram formatting.
- Latency, failure rate and measured token/USD cost.

Evaluate `gpt-5.4-mini` first. Try `gpt-5.4` on a limited subset only if mini fails meaningful quality gates. Optional nano trials apply only to narrowly defined classification/extraction tasks.

Build additional fixtures for `/ask`, including unanswerable questions that should produce an evidence-limited answer, and for wiki ingestion including duplicate inputs and write restrictions.

No API calls in ordinary CI. Paid evaluation requires an explicitly configured test budget; do not launch unbounded batch runs. Never send evaluation outputs to actual subscribers or overwrite the production cache.

## 10. GitHub Actions, dependencies, and docs

Update all affected workflows, particularly:
- `daily-briefing.yml`
- `on-demand-briefing.yml`
- `ask.yml`
- `compare-generators.yml`
- `ci.yml` as needed

Remove runtime reliance on `ANTHROPIC_API_KEY`, `@anthropic-ai/sdk`, `@anthropic-ai/claude-code`, Claude model IDs, and Anthropic-specific quota probes. Retain historical files/data where needed for reproducibility.

Repurpose the comparison workflow for **OpenAI candidate configurations against frozen fixtures and prior published reference**, not live Anthropic. Keep existing dispatch/schedule/concurrency/idempotency behavior. Update README and operational instructions.

## 11. Security/reliability review

Preserve privacy/deletion commands, prompt injection isolation, source allowlisting, Telegram rate limits, pause/resume (pausing should also block scheduled paid generation where applicable), duplicate delivery protection, and watchdogs.

No API keys or sensitive environment variables in prompts, logs, diagnostics, artifacts, commits, or generated content. Never expose plaintext /ask questions in GitHub logs. Treat model output as data, not executable instructions. Prevent path traversal, unauthorized wiki writes, arbitrary shell execution, and user-payload injection.

## 12. Acceptance tests

Run the existing tests and add focused automated tests verifying:
- Daily and on-demand briefing generation and editorial gates.
- Telegram Markdown and validated citations.
- `/ask` source-grounded responses and insufficient-evidence behavior.
- Wiki ingestion schema, source traceability, idempotency and write restrictions.
- Empty, partial, refused, timeout and quota error paths.
- Cost and usage aggregation, retries and billing alerts.
- No duplicate or unintended subscriber deliveries.
- No production-state writes during tests.
- No Anthropic calls anywhere in production execution paths.
- Existing cached `/briefing` remains usable if generation is paused.

## 13. Release plan and rollback

Create a draft PR; **do not merge or deploy**.

Provide an explicit cutover checklist for the owner:
1. Create and fund an OpenAI Platform API project, set project spending notifications.
2. Create an API key and set `OPENAI_API_KEY` in GitHub Actions Secrets (owner-managed).
3. Confirm model availability, billing and limits.
4. Run isolated test generation and single-owner test delivery.
5. Review security/quality gates and cost log.
6. Approve production cutover.
7. Observe first scheduled live briefing plus `/ask` and Friday wiki ingestion.
8. Remove obsolete Anthropic secrets **after** the OpenAI flow has been validated.

Rollback must **not call Anthropic**. If the new generation fails, pause paid paths, serve last valid cached briefing, preserve subscribers/KV/history, repair or revert to a *verified OpenAI-compatible* release and resume only after validation. Clearly document that before a verified OpenAI release exists, safe pause/cached delivery is the available contingency.

## 14. Deliverables to report to the owner

- Architecture and Anthropic dependency inventory.
- Proposed migration design and explicit assumptions.
- Complete list of changed files and draft PR URL.
- Selected bot models and reasoning efforts, and Codex model/effort substitutions if needed.
- Offline fixture inventory and evaluation results.
- Measured OpenAI API costs for approved test runs.
- Test results, security findings and remaining risks.
- Manual OpenAI API key/billing/secrets checklist.
- Production switch and Anthropic-free rollback procedure.

**Definition of done:** all four production LLM workloads can run through OpenAI without Anthropic; outputs are grounded and validated; existing users, persistent data, schedules, rate limits, privacy and delivery guarantees remain intact; no deployment occurs without explicit approval.
