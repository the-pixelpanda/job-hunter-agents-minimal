# Apply (Advance / Campaign) — browser-automation applications

Runs in **Advance** (apply to the saved queue only, no searching) or **Campaign** (search, then apply). Applies jobs from the **JHS job store** (`list_jobs` / `get_job`; in this harness `mcp__jhs__*`) via the harness's browser automation tools.

## Apply modes

| Mode | Key | Behavior |
|---|---|---|
| **Autopilot** (default) | `autopilot` | Never asks mid-run. Fills forms from state; where data is missing, makes the most reasonable assumption, records it in the `mark_applied` `assumptions` field, continues. Reports all assumptions at the end. |
| **Copilot** (first-session default) | `copilot` | Works autonomously on everything known; asks the user only when genuinely stuck (unknown field with no reasonable default, captcha, payment, destructive/irreversible step, account creation needing phone/email validation not available). Every answer is recorded immediately and reused forever. |

Choose the mode from `state/CURRENT.md`; user can switch at any time. Persist the switch in `state/CURRENT.md`.

## Setup (once per session — read little)

1. Read **only** `state/CURRENT.md`, `state/decisions.md`, `state/answers/forms.md`, `state/accounts/index.md`, and `state/accounts/<platform>.md` for the platforms in the batch. Do **not** read old reports, kits, logs or archives. `state/CURRENT-KIT.md` is the one fact book for applying.
2. Build the worklist from the store with **one filtered call**:
   `list_jobs(status=["new","queued"], platform=[…], location="Jordan", fields="id,title,company_name,location,remote_type,platform,url,apply_url,external_id,posted_at", sort="posted_at desc", limit=200)`
   Filter in the store (`platform`, `company`, `location`, `remote_type`, `posted_since`, `applied_since`, `q`) — never fetch all jobs and filter locally. Pull descriptions only for the chosen targets in one call: `list_jobs(ids=[…], fields="id,title,company_name,description")`.
3. If the worklist is empty → report "nothing to apply to" (and why: all applied / queue empty) and stop. Never call `list_duplicates` or open archives to diagnose it.
4. Accounts: check `state/accounts/index.md` for the platforms needed — pre-authenticated session → use it; stored credentials → log in; none → create with `badr.alashqar.apply@gmail.com` (Google sign-in first). Never invent a personal identity. Record any new account immediately.
5. Caps: per-employer **max 2 per cycle (day), max 5 lifetime**; frozen employers listed in `state/CURRENT.md`. Check with `list_jobs(company="X", status="applied", applied_since="<today>T00:00:00+03:00", fields="id", limit=1)`.

## Per-job loop (checkpoint after each job)

1. **Dedup re-check** — the batch row is from `list_jobs`; if its `status` is not `new`/`queued` → skip, count as dedup. Only `get_job` when you need `sources` / `history` / `application`.
2. Open the posting; verify it is live. Dead → `update_job(id, status: "expired", status_reason: "posting dead: <detail>")`, next.
3. Fill the application using, in order of authority:
   1. `state/answers/forms.md` (exact remembered answers)
   2. `profile.md` / `experience.md` / `skills.md` / `preferences.md` + `state/CURRENT-KIT.md`
   3. the CV in `candidate/cv/`
   4. `decisions.md` standing rules
   5. otherwise → **Autopilot**: best-effort assumption, recorded in the `mark_applied` `assumptions` object (and `state/assumptions.md` only if still open at the end); **Copilot**: ask the user, then append the answer to `state/answers/forms.md` (or `state/candidate/qa.md` if one-off).
4. Attach the CV from `C:\Users\Badr\Downloads\resume+09+2026.pdf` (the only path the file chooser accepts; record `resume_ref: "resume+09+2026.pdf"`).
5. Review the final page. Submit only applications — never confirm irreversible side effects (payments, unsanctioned terms) without user go-ahead.
6. Capture proof: confirmation text / reference / URL → `mark_applied(id, applied_at: <RFC 3339 with +03:00>, apply_mode, platform, account_ref, resume_ref, confirmation_ref, notes, assumptions)`. That records the application and moves the job to `applied`. Do **not** use `update_job(status:"applied")` as the record. Failed/blocked → `update_job(id, status:"blocked", status_reason:"<why>")`; fit/policy skip → `status:"skipped"` with reason.
7. **Close the tab immediately** (tab hygiene) — apply-then-close or decide-then-close. Never leave a tab open; never close a page you did not open.
8. Platform insight → append ONE concise line to `state/accounts/<platform>.md`.
9. Checkpoint: the JHS row is the checkpoint. At the end of the batch update `state/CURRENT.md` with a few lines (counts, last applied id, next pointer). No per-job narration in state files.

## Interruptions & errors

- Session dies / browser breaks → read `state/CURRENT.md` + JHS (`dashboard`, `list_jobs(ids=[…])`): an `applied` row = done; `new` = redo. Never resubmit a job that has an application (`mark_applied` refuses a second one).
- Form rejects input → log the error in the job's `status_reason`, apply the fix, note the workaround in the platform playbook, retry once; second failure → `blocked`, move on.
- Never lose track of position: `state/CURRENT.md` always holds the worklist pointer.

## Finish — report (always, Autopilot especially)

Write `state/archive/reports/<YYYY-MM-DD>-apply.md` (archive, not auto-read), then show it in chat (counts from this run: `mark_applied` successes, `update_job` blocked/skipped, `dashboard` totals):

```
apply report — YYYY-MM-DD   mode: autopilot
submitted: N     dedup-skipped: D     failed/blocked: F     accounts created: A
per job: <title @ company> — sent [ref] / blocked [reason]
assumptions needing your review (numbered):
  1. <what was assumed, for which job/field>   → say "agree" or correct it
next: I'll wait — say "apply" to continue the queue.
```

Then handle the user's response:

- **Agreed** → move the assumption from `assumptions.md` into its permanent home (`answers/forms.md`, `profile.md`, or `decisions.md`) and remove it from `assumptions.md`.
- **Corrected** → apply the correction everywhere it was used (job/application notes in JHS, answers), write the rule to `decisions.md`, so it never happens again.

## Rules

- **Zero duplicate applications.** Check the job's status in JHS before acting; `mark_applied` refuses a second application per job.
- Every submission, skip, account, and assumption is persisted to JHS / `state/` before moving on.
- Copilot asks sparingly and batches questions; Autopilot never asks mid-run and never stops until the worklist is done or blocked by something only the user can resolve.
- The user may stop, redirect, or veto at any moment — immediately checkpoint and comply.
