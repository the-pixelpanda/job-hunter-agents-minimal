# Search (Scout / Campaign) — finding jobs without duplicates

Runs in **Scout** (search only) or **Campaign** (search + apply). Never applies in Scout mode. Jobs are stored in the **JHS job store** through its MCP tools — read their metadata/schemas for exact tool names and fields (see `playbook/memory.md`).

## 1. Build queries

- Source of truth: `state/candidate/target-jobs.md` (titles, seniority, geo, salary, proven queries) + `criteria.md`.
- No target jobs recorded → run discovery first (or the minimum: ask for target titles + location before searching).
- Compose a query set: title variants × location/remote × seniority; prefer queries previously marked proven; mark dead queries.

## 2. Search with whatever tools exist

Use the harness's search/browser tools across job boards and aggregators (LinkedIn, Indeed, Glassdoor, Otta/Welcome to the Jungle, Wellfound, Xing, Greenhouse/Lever/Ashby/Workday portals, company career pages, Google/ Bing site queries, etc.). Platform list is not fixed — use what the tools allow.

Tips:

- Prefer board-native filters (date posted, remote, seniority) to keep result quality high.
- Record the source query for every hit and pass it (plus filters) to the ingest tool as its schema allows.

## 3. Harvest loop (per result / per batch)

1. **Harvest the full job record for every hit — never ingest bare title/company/location stubs.** Open the job detail page when the search card is thin. Collect:
   - identity & links: title, company, location, country when known, platform, external id from the URL / ATS req, listing URL and the direct apply link;
   - **full job description / JD text** (responsibilities, requirements, skills, seniority). If the JD genuinely cannot be retrieved, record that explicitly and re-fetch before applying; never invent one;
   - **Easy Apply**: `true` for board-native Easy Apply (e.g. LinkedIn Easy Apply button/badge), `false` for offsite/ATS redirect (Workday, Greenhouse, Lever, Workable, company site…); unknown only if the page truly doesn't say;
   - **work mode**: remote / hybrid / onsite (from the job page, location or work-mode text);
   - employment type, salary if shown, posted date, and any other structured detail on the page (seniority, benefits, language, experience years).
   Map these to the exact field names in the JHS ingest tool's schema (read the schema from MCP; don't guess field names).
2. **Send the batch to the store with the ingest tool**, following its live schema: source platform, the search query and filters, and the batch items with every field the schema accepts. The store performs duplicate detection without auto-merging and returns a per-item outcome + job id:
   - duplicate → known job; count as duplicate, do not act on it again.
   - possible → a possible-duplicate pair was created. Do not dump pairs with the duplicate-list tool (it returns full records): note both job ids, exclude them from the pool, and resolve in a batch (see `playbook/memory.md`) only when a pair blocks a target or the user asks.
   - new → stored; keep the job id if you will act on it later.
3. Apply quick criteria from `criteria.md`: obviously-off-target hits → mark them with the JHS update tool as not-to-pursue using the status/reason values its metadata provides (encode `BLACKLISTED: <reason>` in the reason) so they are never surfaced or applied later; otherwise leave them actionable (optionally set score/score reason if the schema offers them).
4. **Queue on user selection** — search itself never queues jobs. When the user picks targets to save or work through later ("queue these", "apply the Jordan ones tomorrow"), enqueue them into a named queue reflecting the batch/purpose (see "Queues — the saved worklist" in `playbook/memory.md`), and note the active queue in `state/CURRENT.md`.

Checkpoint: the JHS store is the checkpoint (every ingest outcome is stored server-side). At the end of the run put a few lines in `state/CURRENT.md` (new stored, dupes, queue total) — no per-job narration.

## 4. Close out the run

1. Read the open-work view from the store with one filtered list call using the filters/fields the tool schema actually exposes; the JHS overview/dashboard tool gives totals. Legacy local queue files are archives (moved to `state/archive/`) — never read or rebuild them.
2. One short line in `state/CURRENT.md` (queries used, hits, new stored, dupes skipped). No `log.md` essay.
3. Report to the user in one short block (counts from the ingest responses):

```
search report — YYYY-MM-DD
new: N   duplicates: D   queue total: Q
top matches: <3–5 title @ company>
next: say "apply" (advance) or "campaign" to search+apply
```

## Rules

- Never store the same job twice — always pass the identity fields the ingest schema asks for (platform, external id, URL…) and read the returned outcomes.
- **Every ingested job carries its important info**: full JD, Easy Apply flag, remote/onsite/hybrid, apply link and listing URL, plus location, employment type, salary and posted date when shown. A search run that stores jobs without these is incomplete — backfill with the JHS update tool when a field is discovered later.
- JHS field names, required fields, allowed values, batch limits and tool names come from the live MCP tool metadata — never from this file or memory.
- Never write job rows to any file; the JHS store is the only job store (legacy ledgers live in `state/archive/`, read-only).
- Never apply in Scout mode.
- Re-running the same queries must produce 0 `new` outcomes (all `duplicate` / possible) — if it produces new ones, the dedup fields were wrong; fix before continuing.
- All state writes (JHS + files) happen before the report is spoken.
