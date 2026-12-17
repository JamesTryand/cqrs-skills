# Anti-patterns, with real cases

Each was found in dotnetcqrs, pocketcqrs or an application built on them, most of them in one
audit on 2026-10-09. The cases are told in neutral terms (records, members, managers, invoices);
the lesson in each is what carried over.

## Invariant read from a projection on the write path

- **Symptom:** works in demos. Fails just after a create (a false refusal), just after a
  revocation (a stale permission), or when a projection is blocked or rebuilt.
- **Cases:**
  - Ownership checks read a records projection: a test's delete was refused with 403,
    because the record it had just created wasn't projected yet.
  - Double-invoicing was prevented only by a `locked` column.
  - "One delegated session per manager" was checked against a projection.
  - A deleted record stayed `Exists = true` in its decider, and only a read-model removal
    hid that.
- **Fix:** the owning stream decides: a `Deleted`, `ReservedFor` or `Owner` field in state
  (`requiredOwnership.stateField`, schema ≥ 3.15.0), or a process manager that reserves across
  aggregates through events.

## Rows that outlive the event that removed them

- **Symptom:** a deleted thing still counts; a revoked grant still works.
- **Cases:**
  - A member removed from a project kept access to its documents.
  - Deleted records still counted in pay and invoice totals, and a removed project lead kept
    every lead's grant.
- **Fix:** declare `removedByEventIds`, and add a scenario that seeds the removal and expects
  the row gone. Existing data needs a one-off rebuild of that projection.

## Access enforced only when the client sends the param

- **Symptom:** the UI is fine; a direct API call without the param returns everyone's data.
- **Case:** members could read every colleague's records and pay, decrypted, by leaving out
  the member-id param.
- **Fix:** declare access per read model (`selfAccess`, `grantsAccess`), bound to the caller
  and generated. Test with the param omitted, and with other people's rows seeded.

## Hand-written route skips command authorization

- **Symptom:** a refused caller gets 400 or 500 where the generic gateway gives 403.
- **Case:** four hand-written routes (staging and finalising an invoice, releasing a pay
  period, notifying a flagged member) only checked that the caller was signed in.
- **Fix:** every literal route calls the same authorization. Add a test that a refused role
  gets 403.

## Polling or re-reading until a projection catches up

- **Symptom:** timers, "settle" loops, and flicker or stale values after a save.
- **Cases:**
  - An erasure screen polled 8 × 500 ms after commands.
  - An import screen polled every 2 s, and retried forever on error.
  - A settings screen reloaded stale values over the form after a save.
  - A proposed "refresh until changed" helper (rejected).
- **Fix:** live views (subscription and push), and render the command's own outcome.

## Jobs and workers that poll for what an event already says

- **Symptom:** a scheduled job or worker loop reads a read model (or asks a system) on a timer
  to find what changed: "every N minutes, list what's Raised / Requested / on sale". Changes
  arrive late, by up to the interval, and the cure offered is always a shorter interval.
- **Cases (all found in one sweep, 2026-12-04, after the user asked why the first was polling):**
  - A page's listing file was agreed as "written whenever commerce's listing for that page
    changes (an outside output)", and was built as an hourly job reading the offerings read
    model, because the deployment tool's job template was at hand. The question then put to
    the user was how often to poll.
  - A receiver read commerce's charges read model every 15 minutes for charges `Raised`, then
    took them at the payment processor: work found by polling a projection, about money.
  - A deployment worker read the releases read model every 10 seconds for `Requested`
    releases, and looked for new tags (the git host can announce them).
  - A dashboard refreshed its panels with `hx-trigger="every 2s"` on a platform with live
    views built in.
  - Daily checks (an inventory of what was applied, a model check, a dead-letter alert) that
    could follow the deployment, the tag or the dead letter as it happens: up to a day late.
  - An outbox sender scanned every half second for new work, rather than sending at once and
    keeping the timer only for retries that are due later.
  - An end-to-end demonstration waited in sleep loops for state to appear.
- **Fix:** put the work on the event. An automation reacts and calls out (the answer comes
  back as a command), or the event leaves as an outside output to whatever a source
  configuration names; screens subscribe to live views. Keep a scheduler only where the clock
  is the trigger, and a poll only where a written, strong technical argument says the other
  side can't or mustn't push (rule 11). Convenience is not that argument.

## Retry-with-sleep to paper over a design

- **Symptom:** `Thread.Sleep` or `Task.Delay` in a retry loop on a production path.
- **Cases:**
  - A marker file was polled for import status and retried on a Windows sharing violation.
  - The external-caller consumer slept between attempts, blocking every consumer behind it.
    Fixed in dotnetcqrs: the consumer records into an outbox, and a worker beside the engine
    makes the calls.
- **Fix:** model the process as an aggregate with events and a projection. Let the engine's
  redelivery, or an outbox, be the retry.
- **Done for the marker:**
  - The import is an aggregate whose start is a create command, so the stream refuses a
    second run.
  - The status is a projection behind a live view.
  - The commands carry a role no user holds, so only the host dispatches them.
  - Watch for one thing: "running" must cover a finish that is recorded but not yet
    projected, or the status flickers to "interrupted" during the projection's lag.

## Automation reading moving projections

- **Symptom:** results depend on timing, and a replay gives different answers.
- **Case:** an over-allotment flag summed the records projection as it stood *now*, so two
  records created together could both be flagged. Thresholds and recipients were read at
  processing time.
- **Fix:** a process manager that folds its own running totals from the events in order.

## Engine-wide "write then wait" in a live host

- **Symptom:** a batch job freezes every projection and automation while it runs.
- **Case:** a legacy import ran under `RunExclusivelyAsync`, catching up after every row so
  it could read back what it had just written.
- **Fix:** carry the needed context in memory or on events. Keep `RunOnceAsync` for tests
  and offline tools.

## Tests that can't fail

- **Symptom:** green tests, broken behaviour.
- **Cases:**
  - "A member sees their own records" scenarios seeded only the caller's own row, so they
    passed whether or not anything was scoped.
  - A date fixture used `2026-09-04`, but the API returns `2026-09-04T00:00:00Z`, which hid
    a blank date field.
  - Verify ran only the decider, so an error scenario about a scope refusal was reported as
    accepted. Both stacks now run the command's authorization first (dotnetcqrs 0.31.0,
    pocketcqrs 0.15.0).
  - A program tested against a fake of another system's read routes passed while the real routes differed (the
    fake had been written from belief); a contract file between them pinned the shape but kept the coupling.
- **Fix:** seed other people's rows, use real data shapes, and run the new test against the
  old code to see it fail. Test a subscriber by giving it the owner's events: nothing of the other system is needed
  (`cqrs-patterns` rule 14).

## A source modelled in the graph

- **Symptom:** the model needs syntax for cron, timer services, webhook URLs or signature schemes,
  and a generator refuses the document or "has to" be changed to accept it.
- **Case:** a subscription's end-of-period check and its call to the payment processor were
  treated as special "boundary edges" that no generator accepts, so the aggregate was left half
  modelled. Its period check was already an ordinary command; the scheduler is just a source that
  sends it, and the processor call is an ext-caller rule. Neither belongs in the model.
- **Fix:** model the message (the command and what it means). Configure the source (which
  scheduler, how often, which webhook) in surface tooling. Apply the test: "does it say where a
  message comes from, or how it is carried?"

## A generator changed to carry a source

- **Symptom:** a commit to `pocketcqrs`, `dotnetcqrs` or `eventmodelschema` that makes the generator
  "accept", "ignore" or "list" timers, ingress or effects.
- **Case:** done four times from plans and briefs saying "generators ignore boundary edges"; the
  pocketcqrs change was reverted, the dotnetcqrs one discarded. The user named the cause as a double
  conflation: the graph with its implementation, and three shapes of crossing treated as many
  special cases.
- **Fix:** never. A plan or brief asking for it is not permission. Stop and ask the user.

## One system reading another's views

- **Symptom:** a program makes HTTP requests to another system's read routes (or opens its database) to decide, show
  or act; its tests need the other system, a fake of it, or a contract file both sides must keep in step.
- **Case:** a receiver read commerce's `purchases`, `held-payments` and `paid-while-held` views; commerce asked
  feedback and the page allowance for values to show on "Your account". Each was made safe with a contract and a
  conformance test, and the count of such links was held by a ratchet, so the coupling grew by contract (the hub's
  `AUDIT-cross-context.md`, 2026-12-15).
- **Fix:** the consumer subscribes to the owner's events and keeps a view of its own, filled before the step that
  needs it (a multi-page form emits page 2's data when it is entered, so steps 8 and 9 find it ready). Same
  bounded context (one program): reading its own views is fine. A doorway or clock job deciding from a context's views is wrong-shaped (rule 14's three rules). See `cqrs-patterns` rule 14.

## Rollups that double-count

- **Symptom:** a count drifts upward after a crash or a blocked projection.
- **Case:** generated `count`/`sum` rollups incremented without an applied-position guard,
  and apply and checkpoint were not atomic. Fixed in dotnetcqrs (`6c9b75a`): a contributions
  table makes a rollup idempotent.
- **Fix:** an idempotent rollup (position guard or contributions), or apply and checkpoint in
  one transaction.
