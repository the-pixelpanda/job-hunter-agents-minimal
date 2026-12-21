# Memory & State — persistence, dedup, resume

Everything you know lives in the **JHS job store** (jobs, statuses, applications, duplicate pairs) and the gitignored `state/` folder (everything else). `state/` is gitignored: never staged, never committed, never pushed, never copied into `playbook/` or any tracked file. If conversation context is lost, the JHS store + `state/` are the only survivors — write accordingly.

## Job store — JHS MCP (source of truth)

The live store for jobs, statuses, applications and duplicate pairs is the **JHS MCP server** — a hosted, Postgres-backed state service. Its tools are `dashboard`, `ingest_jobs`, `list_jobs`, `get_job`, `update_job`, `mark_applied`, `list_applications`, `list_duplicates`, `resolve_duplicate`. In this harness they are exposed as `mcp__jhs__<tool>` (e.g. `mcp__jhs__ingest_jobs`); other harnesses may expose `jhs_<tool>`. If the JHS tools are missing or unreachable, stop and tell the user — never fall back to the legacy file ledgers.

| Tool | Use |
|---|---|
| `dashboard` | counts by status, applications total, pending duplicate pairs |
| `ingest_jobs` | store one search-run batch: `source`, `query`, `params`, `items` (≤500). Item fields: `title`, `company_name` (required), `platform`, `external_id`, `url` / `apply_url`, `location`, `remote_type` (`onsite`/`hybrid`/`remote`/`unknown`), `employment_type`, `salary_text`, `posted_at`, `description`. Detects source/exact/possible duplicates without auto-merging; returns per-item `outcome` + `job_id` — keep the `job_id` whenever you may act on the job later. |
| `list_jobs` | read the queue / status view: `status`, `q`, `limit` ≤200, `offset` |
| `get_job` | one job with `sources`, `history`, `application`, `possible_duplicates` |
| `update_job` | set `status`, `priority`, `score`, `status_reason`, `score_reason` |
| `mark_applied` | record an application and move the job to `applied`; refuses a second application for the same job. Fields: `applied_at` (RFC 3339 **with** timezone), `apply_mode` (`autopilot` / `copilot` / `manual`), `platform`, `account_ref`, `resume_ref`, `confirmation_ref`, `notes`, `assumptions` (object) |
| `list_applications` | list recorded applications (`limit` ≤200, `offset`) |
| `list_duplicates` / `resolve_duplicate` | review / resolve possible duplicate pairs (`same` / `different` / `unsure`); never auto-merges |

Job statuses: `new` → `queued` → `applying` → `applied`; also `blocked` (needs the user), `skipped` (fit / dedup / policy — encode `BLACKLISTED:` or `DUPLICATE GUARD:` in `status_reason`), `expired` (posting dead).

## State tree (create lazily, on first need)

```
state/
  progress.md              # session checkpoint: active modes, current step, last action, resume notes
  log.md                   # append-only activity log: "YYYY-MM-DD HH:MM | action | detail"
  decisions.md             # durable user rules, corrections, standing instructions (never overwritten)
  assumptions.md           # open assumptions awaiting user confirmation (cleared when resolved)
  candidate/
    profile.md             # identity, contact details, links, work authorization, notice period, location
    cv/                    # original CV files + cv-readable extracted text (pdf/cv.md/html as given)
    experience.md          # roles, employers, dates, responsibilities, achievements with metrics
    projects.md            # projects, portfolio, links
    skills.md              # hard skills, tools, transferable skills, skill→evidence map
    preferences.md         # preferences, dealbreakers, salary expectations, remote/on-site, industries
    criteria.md            # inclusion/exclusion criteria for a job being worth applying to
    target-jobs.md         # target titles, seniorities, search queries, geo, salary band
    qa.md                  # every discovery question asked and the user's answer (dedup Q&A here)
  accounts/
    index.md               # platform → accounts: email used, status (existing/created/verified), auth mode, credential reference
    <platform>.md          # per-platform playbook: apply flow, form-field map, quirks, workarounds, selectors, lesson learned
  answers/
    forms.md               # reusable application answers (salary, notice period, visa, refs, EEO, "why us"…) keyed by question
  reports/
    <YYYY-MM-DD>-apply.md  # end-of-run reports shown to the user
  jobs/                    # LEGACY archive + discovery working files — NOT the live store
    ledger.jsonl           # legacy job ledger (read-only archive, pre-2026-12-21)
    queue.md               # legacy derived queue view (read-only archive)
    raw*/ , harvest pools, batch files, harvest scripts  # fine as working input / scratch
  applications/
    ledger.jsonl           # legacy application ledger (read-only archive, pre-2026-12-21)
```

## Write rules

1. **Persist before replying.** Learned a fact → write it to the right place immediately, then talk. Jobs, statuses, applications and duplicate decisions → JHS tool; everything else → `state/` file.
2. **Append, don't rewrite.** `decisions.md`, `log.md`, `qa.md`, ledgers: append-only. Correction of a past item = append a new line noting the correction, or edit that one item in place — never bulk-rewrite.
3. **Checkpoint after every unit.** Update `progress.md` after each ingest batch, each application (`mark_applied`), each status change, each user answer, each new assumption. `progress.md` must always answer: what mode, what step, what's next, what was the last completed action.
4. **Read before ask.** Before asking the user anything, check `qa.md`, `answers/forms.md`, `decisions.md`, `profile.md`, and the JHS store. Never ask what is recorded.
5. **One fact, one home.** A piece of knowledge goes in its designated place; other places reference it. Don't scatter duplicates.

## Deduplication algorithm (applies to search AND apply, everywhere)

The JHS store is the dedup authority. On ingest it matches a posting in priority order:

1. **`platform:external-id`** — always send both `platform` and `external_id` (the id in the job URL / ATS req).
2. **Canonical URL** — host + path, lowercase, no `www.`, no trailing slash, no tracking params.
3. **Fuzzy key** — normalized `title|company|location`.

Rules:

- **Storing**: always through `ingest_jobs`; never write job rows to files. Read the per-item `outcome`:
  - `new` → stored.
  - `duplicate` → known; count as duplicate, never act on it again.
  - possible → the store created a duplicate pair; review `list_duplicates(status="pending")` and resolve `same` / `different` / `unsure` via `resolve_duplicate` before acting on either job.
- **Applying**: before touching a job, `get_job(id)` — skip if `status` is `applied` or the job has an `application`; also check `list_applications`. `mark_applied` refuses a second application for the same job.
- **Cross-platform**: the same opening on two platforms is ingested twice; if the store links the two as a possible duplicate, resolve it.
- **Applied jobs are never applied again.** `blocked` / `skipped` / `expired` jobs are not re-queued; reopen only on an explicit owner order (`update_job` back to `queued`/`new` with a reason).
- Legacy LinkedIn ids: old ledger rows stored the bare numeric id while newer rows used `linkedin:<id>`; the store matches both. Keep sending the bare numeric id as `external_id` with `platform: linkedin`.

### Legacy file ledgers (archive, read-only)

`state/jobs/ledger.jsonl` (208 rows) and `state/applications/ledger.jsonl` (754 rows) were migrated to JHS on 2026-12-21 (868 jobs, 285 applications). Keep them as read-only evidence; never append to them and never use them for dedup or status. Migration mapping used: `submitted`/`sent`/`pre_existing` → application (`mark_applied`); jobs-ledger `applied` without an application row → `mark_applied` with date approximated from `first_seen`; `blacklisted` → `skipped` + `BLACKLISTED:`; `duplicate` → `skipped` + `DUPLICATE GUARD:`; `blocked`/`skipped`/`expired` → same status + `status_reason`; `new` → `new` (discovery notes in `status_reason` prefixed `notes:`).

Old row shapes, for reading the archive:

```json
{"id":"platform:external-id","title":"","company":"","location":"","url":"","platform":"","type":"","salary":"","first_seen":"","last_seen":"","query":"","status":"","notes":""}
```

```json
{"external_id":"","platform":"","title":"","company":"","location":"","url":"","status":"submitted|blocked|skipped|expired","submitted_at":"","notes":"","confirm_ref":"","assumptions":[],"mode":"","batch":""}
```

## Resume & recovery

- **Normal**: session start → read `progress.md` → check the store (`dashboard`) → announce the last action → continue.
- **Crash mid-run**: `progress.md` + per-unit checkpoints mean at most one unit is lost. Re-verify the last unit in JHS (`list_jobs` / `get_job` / `list_applications`) — an application row means it was submitted; if absent, redo it.
- **`state/` damaged/missing**: rebuild from `log.md`, `qa.md`, and the JHS store; tell the user what could not be recovered and what needs re-entering.
- **Ambiguity**: when unsure whether something completed, check JHS first — a job's `status` / `application` is the source of truth, not memory of the conversation.

## Learning loop (getting better over time)

- New platform insight (form layout, field meaning, workaround, selector, quirks) → append to `accounts/<platform>.md` immediately after use.
- New reusable form answer → `answers/forms.md`.
- User correction → `decisions.md`; confirmed assumption → move it from `assumptions.md` into the proper file and delete it from `assumptions.md`.
- Search that produced good hits → record the query in `target-jobs.md` as a proven query; dead queries → mark `# dead` next to them.
- Before each apply run, skim `accounts/<platform>.md` for the target platform — reuse past lessons.
- End of a run → write the report and a `log.md` line so the next session can resume from the files.
- At the end of each run, propose any improvement to this repo as an owner-mode change — never edit framework files silently mid-run (except a truly urgent fix, which you flag).
