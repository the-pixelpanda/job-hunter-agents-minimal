# Memory & State — persistence, dedup, resume

Everything you know lives in the **JHS job store** (jobs, statuses, applications, duplicate pairs) and the gitignored `state/` folder (everything else). `state/` is gitignored: never staged, never committed, never pushed, never copied into `playbook/` or any tracked file. If conversation context is lost, the JHS store + `state/` are the only survivors — write accordingly.

## Job store — JHS MCP (source of truth)

The live store for jobs, statuses, applications and duplicate pairs is the **JHS MCP server** — a hosted, Postgres-backed state service reached through the harness's MCP connection. If the JHS tools are missing or unreachable, stop and tell the user — never fall back to local files.

**The live MCP tool metadata is the only authoritative JHS API reference.** Tool names, what each tool does, its input schema (required/optional fields, allowed values, batch limits), response shape and status values are all described in the MCP tool definitions. Read them from the MCP metadata before you call a tool:

- **Never trust memory, habits, or any doc in this repo for JHS tool names, parameters, field names, status values or response fields** — JHS changes independently of this repo, and the MCP metadata always reflects the current server.
- Pick the tool whose description matches what you need, then read its schema and pass exactly what it declares. If a call errors on a field/parameter, re-read the schema and adapt — do not guess repeatedly.
- Same for enums (statuses, remote types, apply modes, decisions): take the allowed values from the tool metadata, not from this repo.

Typical capabilities the store exposes (find the actual tool by its description; the list may grow or change):
- **inspect** — counts / overview of jobs and applications;
- **ingest** — store a batch of found jobs with duplicate detection;
- **list / get** — query jobs and applications with structured filters; list or batch-fetch details;
- **update** — change a job's state or repair its metadata;
- **record application** — record an application for a job (this also moves the job to applied);
- **duplicates** — list and resolve possible duplicate pairs;
- **queues** — named queues for jobs to work through (enqueue / dequeue / abandon / list).

Behavioral rules that hold regardless of API shape:
- The store performs deduplication **on ingest** without auto-merging; read each returned item outcome and keep the job id it gives you.
- The store is the **dedup authority**: send the identity fields its ingest schema asks for (platform, external id, URL, apply link…) so re-runs produce no new duplicates.
- Before acting on any job, verify its current status from the store; only jobs in the actionable/problem states the workflow expects may be touched. **Applied jobs are never applied again** — the record-application tool refuses a second application; trust it.
- Do not list duplicate pairs during an apply run (it returns full job records and is heavy); exclude involved job ids from your pool instead and resolve pairs separately when asked or when one blocks a target.
- Repair or backfill missing job fields (description, easy-apply flag, remote type, apply link, etc.) with the update tool when discovered later.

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
3. **Checkpoint = the JHS row.** After each recorded application or job update, that row IS the checkpoint. Update `state/CURRENT.md` with a few lines only (counts + next pointer) at the end of a batch — no per-job narration. `state/log.md` is optional and gets ONE short line per run at most.
4. **Never bulk-append run history to state files.** Run detail belongs in the JHS application notes, the final report, or nothing. If a state file grows past a few KB, compact it to its live section and move the rest to `state/archive/`.
5. **Read before ask.** Before asking the user anything, check `state/answers/forms.md`, `state/decisions.md`, `state/candidate/profile.md` and the JHS store.
6. **Do not read archives/reports/kits at session start.** Read `state/CURRENT.md`, then only the playbook and the platform note(s) for the job at hand. History is for when the user asks about it.

## Deduplication (applies to search AND apply, everywhere)

The JHS store is the dedup authority. On ingest it decides whether a posting is new, a known duplicate, or a possible duplicate of an existing job; it never auto-merges and always tells you the outcome.

Rules:

- **Storing**: always through the store's ingest tool; never write job rows to files. Read each returned outcome: new → stored; duplicate → known, never act on it again; possible → a duplicate pair was created for you to resolve. Do not chase pairs during an apply run — just exclude the involved job ids from the pool.
- **Before touching a job**: verify its status from the store; only act on jobs whose status is actionable in the current workflow. Record-application refuses a second application for the same job — trust it.
- **Cross-platform**: the same opening on two platforms may be ingested twice; the store links them as a possible duplicate.
- **Applied jobs are never applied again.** Blocked/closed/rejected jobs are not re-queued; reopen only on an explicit owner order (via the update tool, with a reason).
- Legacy pre-JHS file ledgers live in `state/archive/` — read-only archive, never used for dedup or status.

## Resume & recovery

- **Normal**: session start → read `state/CURRENT.md` → JHS overview tool → announce the last action → continue with the task.
- **Crash mid-run**: the JHS store is current per unit (each record/update is a row). Re-verify the last unit from the store — a recorded application means submitted; if the job is still open, redo it.
- **`state/` damaged/missing**: rebuild from JHS + `state/archive/`; tell the user what could not be recovered.
- **Ambiguity**: when unsure whether something completed, check JHS first.

## Learning loop (getting better over time)

- New platform insight (form layout, workaround, selector, quirk) → append ONE concise line to `accounts/<platform>.md` immediately after use.
- New reusable form answer → `state/answers/forms.md`. User correction → `state/decisions.md` (one line). Confirmed assumption → move to the proper file and delete from `assumptions.md`.
- Before each apply batch, read only `accounts/<platform>.md` for the platforms in that batch — reuse past lessons.
- End of a run → short report to the user + a few lines in `state/CURRENT.md`. Never more.
