# Apply (Advance / Campaign) — browser-automation applications

Runs in **Advance** (apply to the saved queue only, no searching) or **Campaign** (search, then apply). Applies jobs from the **JHS job store** through its MCP tools — read their metadata/schemas for exact tool names, filters and fields (see `playbook/memory.md`) — via the harness's browser automation tools.

## Apply modes

| Mode | Key | Behavior |
|---|---|---|
| **Autopilot** (default) | `autopilot` | Never asks mid-run. Fills forms from state; where data is missing, makes the most reasonable assumption, records it in the recorded application's assumptions field, continues. Reports all assumptions at the end. |
| **Copilot** (first-session default) | `copilot` | Works autonomously on everything known; asks the user only when genuinely stuck (unknown field with no reasonable default, captcha, payment, destructive/irreversible step, account creation needing phone/email validation not available). Every answer is recorded immediately and reused forever. |

Choose the mode from `state/CURRENT.md`; user can switch at any time. Persist the switch in `state/CURRENT.md`.

## Setup (once per session — read little)

1. Read **only** `state/CURRENT.md`, `state/decisions.md`, `state/answers/forms.md`, `state/accounts/index.md`, and `state/accounts/<platform>.md` for the platforms in the batch. Do **not** read old reports, kits, logs or archives. `state/CURRENT-KIT.md` is the one fact book for applying.
2. Build the worklist from the store with **one filtered list call** using the filters and selectable fields its schema exposes (don't request fields the tool doesn't offer; don't fetch everything and filter locally). The worklist is the **active queue**: if the user names a queue, use only that queue; otherwise use the queue recorded in `state/CURRENT.md` (or the default queue if none is recorded). No active queue → fall back to the open/actionable jobs and confirm the scope of the batch. See "Queues — the saved worklist" in `playbook/memory.md`. Fetch full records (including descriptions) only for the chosen targets, using the batch get/list tool the schema provides — not one get-call per candidate.
3. If the worklist is empty → report "nothing to apply to" (and why: all applied / queue empty) and stop. Never dump duplicate pairs or open archives to diagnose it.
4. Accounts: check `state/accounts/index.md` for the platforms needed — pre-authenticated session → use it; stored credentials → log in; none → create with `badr.alashqar.apply@gmail.com` (Google sign-in first). Never invent a personal identity. Record any new account immediately.
5. Caps: per-employer **max 2 per cycle (day), max 5 lifetime**; frozen employers listed in `state/CURRENT.md`. Check today's applications for that company from the store (use the applications/jobs filter tool with its schema's company + applied-date filters).

## Per-job loop (checkpoint after each job)

1. **Dedup re-check** — the batch row is from the store list; if its status is not actionable → skip, count as dedup. Fetch the full record only when you need sources/history/application details.
2. Open the posting; verify it is live. Dead → mark it expired in JHS with a clear reason, next.
3. Fill the application using, in order of authority:
   1. `state/answers/forms.md` (exact remembered answers)
   2. `profile.md` / `experience.md` / `skills.md` / `preferences.md` + `state/CURRENT-KIT.md`
   3. the CV in `candidate/cv/`
   4. `decisions.md` standing rules
   5. otherwise → **Autopilot**: best-effort assumption, recorded in the application's assumptions object (and `state/assumptions.md` only if still open at the end); **Copilot**: ask the user, then append the answer to `state/answers/forms.md` (or `state/candidate/qa.md` if one-off).
4. Attach the CV from `C:\Users\Badr\Downloads\resume+09+2026.pdf` (the only path the file chooser accepts; record the resume reference on the application).
5. Review the final page. Submit only applications — never confirm irreversible side effects (payments, unsanctioned terms) without user go-ahead.
6. Capture proof: confirmation text / reference / URL → **record the application in JHS** with its record-application tool (follow the live schema for fields: applied timestamp with timezone, apply mode, platform, account reference, resume reference, confirmation reference, notes, assumptions). That records the application and moves the job to applied. Do **not** mark the job applied via the generic update tool as the record. Failed/blocked → mark it blocked via the JHS update tool with the reason; fit/policy skip → mark it not-to-pursue with the status and reason the schema provides.
7. **Close the tab immediately** (tab hygiene) — apply-then-close or decide-then-close. Never leave a tab open; never close a page you did not open.
8. Platform insight → append ONE concise line to `state/accounts/<platform>.md`.
9. Checkpoint: the JHS row is the checkpoint. At the end of the batch update `state/CURRENT.md` with a few lines (counts, last applied id, next pointer). No per-job narration in state files.

## Interruptions & errors

- Session dies / browser breaks → read `state/CURRENT.md` + JHS (overview + re-check the last job ids): a recorded application = done; still open = redo. Never resubmit a job that has an application (the record tool refuses a second one).
- Form rejects input → log the error in the job's status reason, apply the fix, note the workaround in the platform playbook, retry once; second failure → blocked, move on.
- Never lose track of position: `state/CURRENT.md` always holds the worklist pointer.

## Finish — report (always, Autopilot especially)

Write `state/archive/reports/<YYYY-MM-DD>-apply.md` (archive, not auto-read), then show it in chat (counts from this run: recorded applications, blocked/skipped updates, JHS overview totals):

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

- **Zero duplicate applications.** Check the job's status in JHS before acting; the record-application tool refuses a second application per job.
- Work through the active queue; a job that can't be completed goes to needs-user/blocked, a job the user drops is abandoned with a reason, and a job already applied is never touched again (see "Status policy" in `playbook/memory.md`).
- Every submission, skip, account, and assumption is persisted to JHS / `state/` before moving on.
- Copilot asks sparingly and batches questions; Autopilot never asks mid-run and never stops until the worklist is done or blocked by something only the user can resolve.
- The user may stop, redirect, or veto at any moment — immediately checkpoint and comply.
- JHS tool names, filter/field names, status values and required fields come from the live MCP tool metadata — never from this file or memory.
