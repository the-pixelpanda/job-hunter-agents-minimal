# Search (Scout / Campaign) — finding jobs without duplicates

Runs in **Scout** (search only) or **Campaign** (search + apply). Never applies in Scout mode. Jobs are stored in the **JHS job store** (JHS MCP tools — in this harness `mcp__jhs__*`; see `playbook/memory.md`).

## 1. Build queries

- Source of truth: `state/candidate/target-jobs.md` (titles, seniority, geo, salary, proven queries) + `criteria.md`.
- No target jobs recorded → run discovery first (or the minimum: ask for target titles + location before searching).
- Compose a query set: title variants × location/remote × seniority; prefer queries previously marked proven; mark dead queries.

## 2. Search with whatever tools exist

Use the harness's search/browser tools across job boards and aggregators (LinkedIn, Indeed, Glassdoor, Otta/Welcome to the Jungle, Wellfound, Xing, Greenhouse/Lever/Ashby/Workday portals, company career pages, Google/ Bing site queries, etc.). Platform list is not fixed — use what the tools allow.

Tips:

- Prefer board-native filters (date posted, remote, seniority) to keep result quality high.
- Record the source query for every hit — pass it as the ingest `query` (and filters in `params`).

## 3. Harvest loop (per result / per batch)

1. Extract: title, company, location, URL, platform, **external id** (from the URL / ATS req), employment type, salary (if shown), remote type, posted_at, description (if available).
2. Send the batch to the store with `ingest_jobs`:
   - `source` = platform (e.g. `linkedin`), `query` = the search query, `params` = the search filters,
   - `items` (up to 500; `title` + `company_name` required; always include `platform`, `external_id`, `url`/`apply_url`).
   The store performs source, exact and possible duplicate detection without auto-merging and returns per-item `outcome` + `job_id`:
   - `duplicate` → known job; count as duplicate, do not act on it again.
   - possible → a possible-duplicate pair was created. Do not dump pairs with `list_duplicates` (it returns full records, 50 KB+): note both job ids, exclude them from the pool, and resolve in a batch (see `playbook/memory.md`) only when a pair blocks a target or the user asks.
   - `new` → stored; keep the `job_id` if you will act on it later.
3. Apply quick criteria from `criteria.md`: obviously-off-target hits → `update_job(id, status: "skipped", status_reason: "BLACKLISTED: <reason>")` (the store has no `blacklisted` status — use `skipped` + reason) so they are never surfaced or applied later; otherwise keep `new` (optionally set `score` / `score_reason`).

Checkpoint: the JHS store is the checkpoint (every `ingest_jobs` outcome is stored server-side). At the end of the run put a few lines in `state/CURRENT.md` (new stored, dupes, queue total) — no per-job narration.

## 4. Close out the run

1. Read the queue view from the store with one filtered call: `list_jobs(status=["new","queued"], fields="id,title,company_name,platform,remote_type,location,apply_url,posted_at", limit=200, sort="posted_at desc")`; `dashboard` gives totals. The old `queue.md` is a legacy archive (moved to `state/archive/`) — never read or rebuild it.
2. One short line in `state/CURRENT.md` (queries used, hits, new stored, dupes skipped). No `log.md` essay.
3. Report to the user in one short block (counts from the ingest responses):

```
search report — YYYY-MM-DD
new: N   duplicates: D   queue total: Q
top matches: <3–5 title @ company>
next: say "apply" (advance) or "campaign" to search+apply
```

## Rules

- Never store the same job twice — always pass `platform`, `external_id`, `url` to `ingest_jobs` and read the returned outcomes.
- Never write job rows to any file; the JHS store is the only job store (legacy ledgers live in `state/archive/`, read-only).
- Never apply in Scout mode.
- Re-running the same queries must produce 0 `new` outcomes (all `duplicate` / possible) — if it produces new ones, the dedup fields were wrong; fix before continuing.
- All state writes (JHS + files) happen before the report is spoken.
