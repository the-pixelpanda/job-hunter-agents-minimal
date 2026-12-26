# Memory & State — persistence, dedup, resume

Everything you know lives in the **JHS job store** (jobs, statuses, applications, duplicate pairs) and the gitignored `state/` folder (everything else). `state/` is gitignored: never staged, never committed, never pushed, never copied into `playbook/` or any tracked file. If conversation context is lost, the JHS store + `state/` are the only survivors — write accordingly.

## Job store — JHS MCP (source of truth)

The live store for jobs, statuses, applications and duplicate pairs is the **JHS MCP server** — a hosted, Postgres-backed state service. Its tools are `dashboard`, `ingest_jobs`, `list_jobs`, `get_job`, `update_job`, `mark_applied`, `list_applications`, `list_duplicates`, `resolve_duplicate`. In this harness they are exposed as `mcp__jhs__<tool>`; other harnesses may expose `jhs_<tool>`. If the JHS tools are missing or unreachable, stop and tell the user — never fall back to the legacy file ledgers.

| Tool | Use |
|---|---|
| `dashboard` | counts by status, applications total, pending duplicate pairs |
| `ingest_jobs` | store one search-run batch: `source`, `query`, `params`, `items` (≤500). Item fields: `title`, `company_name` (required), `platform`, `external_id`, `url` / `apply_url`, `location`, `remote_type` (`onsite`/`hybrid`/`remote`/`unknown`), `employment_type`, `salary_text`, `posted_at`, `description`, `is_easy_apply` (`true`/`false`, omit if unknown), `country_code`. Always send `platform` + `external_id` + full `description` + `is_easy_apply` + `remote_type` + `apply_url` on first ingest. Missing fields can be repaired later with `update_job` (`is_easy_apply: null` clears it). Detects source/exact/possible duplicates without auto-merging; returns per-item `outcome` + `job_id` — keep the `job_id`. |
| `list_jobs` | read the worklist / status view: `status` (string or array), `q`, `ids` (batch lookup), `platform`, `company`, `location`, `remote_type`, `posted_since`, `applied_since`, `external_id`, `fields` (select fields, e.g. `id,title,company_name,apply_url,platform,external_id,location`), `sort`/`order`, `limit` ≤200, `offset`. Default returns metadata incl. `url`/`apply_url`/`platform`/`external_id` **without** `description`. Returns `{jobs,total,limit,offset,has_more}`. Use ONE call with `ids=[...]` + `fields=id,description` instead of `get_job` per candidate. |
| `get_job` | one job with `sources`, `history`, `application`, `possible_duplicates` — only when you need the full record |
| `update_job` | set `status`, `priority`, `score`, `status_reason`, `score_reason` |
| `mark_applied` | record an application and move the job to `applied`; refuses a second application for the same job. Fields: `applied_at` (RFC 3339 **with** timezone), `apply_mode` (`autopilot` / `copilot` / `manual`), `platform`, `account_ref`, `resume_ref`, `confirmation_ref`, `notes`, `assumptions` (object) |
| `list_applications` | list recorded applications (`limit` ≤200, `offset`; filters where available: `applied_since`, `company`, `job_id`) — for caps use `applied_since=<today>T00:00:00+03:00` |
| `list_duplicates` / `resolve_duplicate` | review / resolve possible duplicate pairs (`same` / `different` / `unsure`). **Do not call `list_duplicates` during an apply run** — it embeds full job records (large). Exclude job ids that appear in pending pairs instead; resolve in a batch when asked or when a pair blocks a target. |

Job statuses: `new` → `queued` → `applying` → `applied`; also `blocked` (needs the user), `skipped` (fit / dedup / policy — encode `BLACKLISTED:` or `DUPLICATE GUARD:` in `status_reason`), `expired` (posting dead).

## State tree (create lazily, on first need)

```
state/
  CURRENT.md               # THE live state: modes, baseline, caps, last action, pointer (≤ ~3 KB). Read this first; nothing else by default.
  decisions.md             # durable user rules, corrections, standing instructions (append-only, one line each)
  assumptions.md           # only OPEN assumptions awaiting confirmation
  answers/forms.md         # reusable application answers keyed by question
  accounts/
    index.md               # platform → accounts: email, status, auth mode, credential reference
    credentials.md         # local secrets (never print)
    <platform>.md          # per-platform playbook: only read the platform(s) in the current batch
  candidate/
    profile.md preferences.md criteria.md target-jobs.md qa.md experience.md projects.md skills.md cv/
  CURRENT-KIT.md           # one live fact book for applying (identity, years bank, work history, constraints)
  _upload/                 # working files you are about to upload (resume copy)
  archive/                 # HISTORY — never auto-read: progress/log/assumptions snapshots, reports/, legacy ledgers, old kits & batch lists
```

## Write rules (keep it small)

1. **Persist before replying.** Learned a fact → write it to the right place immediately, then talk. Jobs, statuses, applications, duplicate decisions → JHS tool; everything else → `state/` file.
2. **One fact, one home.** A piece of knowledge goes in its designated place; other places reference it.
3. **Checkpoint = the JHS row.** After each `mark_applied` / `update_job`, that row IS the checkpoint. Update `state/CURRENT.md` with a few lines only (counts + next pointer) at the end of a batch — no per-job narration. `state/log.md` is optional and gets ONE short line per run at most.
4. **Never bulk-append run history to state files.** Run detail belongs in the JHS `mark_applied` notes, the final report, or nothing. If a state file grows past a few KB, compact it to its live section and move the rest to `state/archive/`.
5. **Read before ask.** Before asking the user anything, check `state/answers/forms.md`, `state/decisions.md`, `state/candidate/profile.md` and the JHS store.
6. **Do not read archives/reports/kits at session start.** Read `state/CURRENT.md`, then only the playbook and the platform note(s) for the job at hand. History is for when the user asks about it.

## Deduplication algorithm (applies to search AND apply, everywhere)

The JHS store is the dedup authority. On ingest it matches a posting in priority order:

1. **`platform:external-id`** — always send both `platform` and `external_id` (the id in the job URL / ATS req).
2. **Canonical URL** — host + path, lowercase, no `www.`, no trailing slash, no tracking params.
3. **Fuzzy key** — normalized `title|company|location`.

Rules:

- **Storing**: always through `ingest_jobs`; never write job rows to files. Read the per-item `outcome`: `new` → stored; `duplicate` → known, never act on it again; possible → the store created a duplicate pair. Do not chase pairs during an apply run — just exclude both job ids from the pool.
- **Before touching a job**: its `status` from `list_jobs` must be `new`/`queued` (not `applied`, `blocked`, `skipped`, `expired`). `mark_applied` refuses a second application for the same job — trust it.
- **Cross-platform**: the same opening on two platforms is ingested twice; the store may link the two as a possible duplicate.
- **Applied jobs are never applied again.** `blocked`/`skipped`/`expired` jobs are not re-queued; reopen only on an explicit owner order (`update_job` back to `queued`/`new` with a reason).
- Legacy LinkedIn ids: old rows stored the bare numeric id while newer rows used `linkedin:<id>`; normalise by stripping `linkedin:` when deduping. Send the bare numeric id as `external_id` with `platform: linkedin`.

### Legacy file ledgers (archive, read-only)

The pre-2026-12-21 `ledger.jsonl` files were migrated to JHS and moved to `state/archive/` on 2026-12-22. Never read, append to, or use them for dedup or status.

## Resume & recovery

- **Normal**: session start → read `state/CURRENT.md` → `dashboard` → announce the last action → continue with the task.
- **Crash mid-run**: the JHS store is current per unit (`mark_applied` / `update_job` rows). Re-verify the last unit with `list_jobs(ids=[...])` — an `applied` row means submitted; if `new`, redo it.
- **`state/` damaged/missing**: rebuild from JHS + `state/archive/`; tell the user what could not be recovered.
- **Ambiguity**: when unsure whether something completed, check JHS first.

## Learning loop (getting better over time)

- New platform insight (form layout, workaround, selector, quirk) → append ONE concise line to `accounts/<platform>.md` immediately after use.
- New reusable form answer → `state/answers/forms.md`. User correction → `state/decisions.md` (one line). Confirmed assumption → move to the proper file and delete from `assumptions.md`.
- Before each apply batch, read only `accounts/<platform>.md` for the platforms in that batch — reuse past lessons.
- End of a run → short report to the user + a few lines in `state/CURRENT.md`. Never more.
