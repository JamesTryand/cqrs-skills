---
name: pocketcqrs-domain
description: "Build and change domains in a PocketCQRS project: JS deciders, projections, reactors and effect functions, plus Go aggregates. Use when writing or editing files in pb_functions/, working with //@trigger or //@schema directives, adding an aggregate/command/event/read model, hot-reloading functions, dry-running candidate code, importing an event-model schema, starting or upgrading a Go program of your own (`init go`, `go generate`), or debugging why a function did not load, a projection wrote nothing, or a reload was refused."
---

# Building a domain with PocketCQRS

PocketCQRS is event sourcing + CQRS on PocketBase. Commands go to a **decider**, which
returns **events**; events are the only source of truth; **projections** fold them into
read-only collections; **reactors** turn them into further commands. Domains are written in
hot-reloadable JS (`pb_functions/*.js`) or compiled Go.

This skill is the workflow and the traps. The reference material lives in the repo and is
authoritative — read it rather than trusting a summary here:

| you need | read |
| --- | --- |
| tiers, bindings, worked examples | `docs/js-guide.md` |
| every directive, exactly | `docs/reference/directives.md` |
| Go aggregates, JS→Go graduation, your own program | `docs/go-guide.md` |
| commands, flags | `docs/reference/cli.md` |
| HTTP surface, dry-run modes | `docs/reference/gateway.md` |
| empty dir → running slice | `docs/tutorial.md`, `docs/getting-started.md` |
| a design document → generated code | `docs/schema.md` |
| personal data, erasure, retention | `docs/personal-data.md` |

## The invariant

**A decider must never reach outside itself.** No `pb`, no `Date`, no `Math.random`, no
network. It sees only the command and the folded state, and returns events. This is what makes
replay reproducible, and everything else rests on it. The runtime enforces it — a decider VM
has those bindings removed — so if a design seems to need decide-time external state, the
design is wrong, not the restriction.

The same rule in one line: **state changes become events by going through a command.** There
is deliberately no write binding in any tier. Projection-owned collections reject direct
writes (`403`, naming the command API).

## The wider rules (read `cqrs-patterns`)

The paradigm both runtimes follow (one-way flow, invariants in streams, eventual consistency
accepted, no polling, no locks, no retry-with-sleep) is in the `cqrs-patterns` skill, along
with its anti-pattern catalogue and a catalogue of patterns by situation. In PocketCQRS terms:

- **Live views are built in.** Projection-owned collections are served by PocketBase's REST
  and **realtime subscriptions** (SSE) (`docs/consuming.md`). A screen subscribes to the
  collection, and gets pushed changes as the projection writes them. Don't poll a
  collection, and don't re-read after a command expecting it to be current: show the
  command's outcome and let the subscription update the view.
- **Access is the collection's auth rules.** It is enforced on the server, for REST and
  realtime alike. Hiding UI is cosmetic.
- **Invariants belong to the decider's own stream.** A reactor or effect function reads
  read models only for context. If a rule must hold, model it in a stream or a process
  manager, not as a lookup.
- **Removal:** a projection that lists something must drop its row on the event that
  removes it (unassign, delete, revoke), or the stale row keeps counting and keeps granting.

## The four tiers

| tier | trigger | writes | may call out |
| --- | --- | --- | --- |
| 1 effect | `event`, `http`, `cron` | nothing | `$http` on `event`/`cron` only |
| 2 projection | `projection` | its own collections, via returned row ops | no |
| 3 decider | `decider` | nothing (returns events) | **never** |
| 4 reactor | `reactor` | nothing (returns commands) | `$http` |

## The loop

1. **Design the slice**: what command, what events, what read model answers what question.
2. **Write the file(s)** into `--functionsDir` (default `pb_functions/`). One purpose per file.
3. **Dry-run before activating** — `pocketcqrs dryrun decider|decide|projection <file>`, or
   `POST /api/cqrs/admin/dryrun`, or the dashboard's Functions page. This runs candidate code
   against real history without appending anything.
4. **Reload.** Schema-bearing files (anything with `//@schema`) need the maintenance barrier:
   ```sh
   pocketcqrs system maintenance on
   curl -X POST .../api/cqrs/admin/reload -H "Authorization: Bearer $TOKEN"
   pocketcqrs system maintenance off
   ```
   Effects, HTTP, cron and reactors reload in **running** mode — no barrier for an ordinary
   saga or effect edit.
5. **Read the reload report.** It names what reloaded and what was *refused*, per tier. A
   refusal here is the system telling you something; do not skip past it.
6. **Verify with real traffic**, not by reading. Send the command, check the events, check the
   read model.

## A Go domain lives in its own repository (v0.20.0)

An application's Go domain never goes into pocketcqrs's source (its tutorial `task`/`order` are
the only domains there). It lives in the application's own repository, which depends on
pocketcqrs as a **module version**, never a copy, a checkout or a `replace`, so an upgrade is a
version bump. It still ships as one binary: all of pocketcqrs with the domains compiled in.
`docs/go-guide.md`, "Your own program", is the full workflow.

- **Start:** `pocketcqrs init go <module> --model <document.json>` into an empty directory. It
  writes `go.mod` (pocketcqrs required **and** as a Go `tool`, so one version pins the generator
  and the library), `generate.go`, `model/`, `main.go`, a `Dockerfile`, and the generated
  `domain/`.
- **Change the model:** edit the document, `go generate ./...`, commit `domain/`.
- **Upgrade:** `go get -tool github.com/jamestryand/pocketcqrs@vX.Y.Z`, then `go generate ./...`.
- **The generated `domain/register.go` is the wiring:** `New()`, `Register(h)` (command
  permissions, the read models' collections, deciders (protected where they carry personal
  data), projections, reactors, searches) and `Serve` (the read routes). `main.go` is
  `host.Run(host.Options{Register: d.Register, Serve: d.Serve})`, plus the program's own rules
  (for example `AuthorizeSubjectCommand`) in a `Register` that calls `d.Register` first.
- **Never edit generated files.** A rule the document leaves to you comes as a `.go.example`:
  copy it to a file of your own. A read model removed from the document leaves its old
  generated files behind: delete them.
- `--pocketcqrs <checkout>` (on `init go`, and `schema verify --lang go`) is only for trying an
  unreleased version; a released binary needs neither.
- **JS-only domains need no Go program:** they run on the stock binary, fetched by version
  (`go install github.com/jamestryand/pocketcqrs@vX.Y.Z` or a release), never built from a
  checkout. Until one must publish to another system: then the shell below.

## The maturity path: how a system grows

**Between systems, publish and subscribe; never read the other system's views** (`cqrs-patterns` rule 14, the designer, 2026-12-15). A system needing another's data subscribes to its public events over the carrier and keeps its own view; a GET on another system's read route, a query into its store, or a command whose answer is awaited is an anti-pattern here, even with a contract file between them. A message from outside enters through a doorway that turns it into a command for the system owning the fact and decides nothing else; a call out is made by the owner's ext-caller from the owner's own event (rule 14, the three rules, 2026-12-17).

A system moves along one path, a step at a time, and only when a step is worth it:

1. **JavaScript functions on the stock server.** The model is imported into `pb_functions/`, plus any
   hand-written parts, and the stock `pocketcqrs` binary runs them. The fastest way to prove a domain.
2. **A Go program around the stock server.** `host.Run`, as the stock `main.go` does, plus what is this
   program's own; the JavaScript runs unchanged (below).
3. **Its JavaScript ported to Go.** The aggregates, projections and hand-written parts move from `pb_functions/`
   to generated and hand-written Go, one at a time (`docs/go-guide.md`, "Converting a domain from JS to Go"),
   until the program is a Go domain like any other (`init go`'s shape: `domain/`, generated from the document,
   and its edge tables generated too, so the hand-written publishing table below goes).
4. **dotnetcqrs**, when the system needs what it brings (its own skill, `dotnetcqrs-domain`).

**Step 2 is a shell around the stock server.** `host.Run` still loads `--functionsDir`, so a
program that is only `host.Run` plus its own wiring runs the same JavaScript, unchanged. Take this step when a
system needs something the stock server cannot do, most often **publishing its public events to another system**
over pocketcqrs-extensions' `federation` (the stock server cannot). Do this rather than building a relay beside the
server: a second program reading the server's events is another messaging layer to run and reason about.

- `main.go`: `host.Run(host.Options{Serve: ...})`, with the publisher registered in `Serve` (only the server
  publishes, never a one-shot command of the same binary). No domain package is compiled in: a Go decider may not
  take a name a JavaScript one has.
- **The publishing table is hand-written** while the rules are JavaScript: the generator writes `edges.go` only
  into a Go wiring package. Keep it to what the document says (`[]edges.Out`: the stored event type, the document
  id, the event, its public version and its listed fields), and **test it against the document**:
  `emschema.PublishedEdges(doc)` must equal the table, and each `EventType` must be a type a JavaScript decider
  stores (`type: 'HealthCheckPassed'`), so a model change not made in the table fails the build.
- Build the image's importer and program from the version `go.mod` pins (`go tool pocketcqrs` / `go build
  github.com/jamestryand/pocketcqrs`), not a checkout, so the code that writes `pb_functions` and the code that runs
  them are one release.
- **What crosses from JavaScript:** a field a JavaScript decider leaves unset is left out, stored and published, from v0.54.0 (`null` before).
  `null` clears the field where it arrives, so send it only to say that (schema 6.9.0). A receiver treats a `null` target field as no target and drops the message, which is usually what you want.
- On first start the publisher sends the whole history of each published event (its checkpoint starts at zero),
  so check what a receiver does with the old ones before deploying.

This shell is pocketcqrs mechanics only. dotnetcqrs hosts are their own programs from the start.

## Traps that have actually cost time

Each of these produced a real defect in this project.

- **`schema verify --functions <dir>` passes a slice whose file is missing.** A scenario whose decider or
  projection file does not exist yet is shown `–` ("the host has no decider") and verify still exits 0
  (v0.29.0). So "write the scenario and watch it fail" does not happen before `schema import`: import, then
  break the generated rule (drop the refusal, drop a projected field) and see verify exit 1, then restore it.
  Read the summary line: `0 skipped` is the pass you want.
- **`schema verify` checks event data from v0.38.0.** Before, a scenario whose event had the right type but a wrong
  field passed, with "would append X — but the example data differs: ..." under its ✓ (v0.29.0 to v0.37.0). Two
  real defects passed that way: an automation copying its trigger's `status` into the event it started, and events
  missing fields the command never carried (the generated decider copies only what the command names, and, from
  schema 6.4.0, what an outcome's `set` copies from the state or the command, or, 6.8.0 and v0.53.0, counts from a
  number in the state). From v0.38.0 such a
  line is a failure (a field named `null` must be unset; a field not named is not compared); on an older release,
  grep for it in your build. From v0.39.0 verify also warns for each event a command's declared outcomes never
  name: the generated code never records it. And an automation copies every same-named
  trigger field into its command, `status` too: give the automation slice an `outcomes` entry that sets its event's
  `status`.
- **A projection returning plain objects writes nothing, forever.** `project()` must return
  **row ops** — `{ upsert: { key, fields } }` or `{ delete: <keyval> }` — not the row. Anything
  else is counted and logged as discarded, but the collection just stays empty. If a projection
  "runs fine" and the table is empty, this is why.
- **One purpose per file.** Projection, decider and reactor files must be single-purpose; a
  file mixing tiers is **refused at load** with `must be single-purpose`. (It used to load
  happily and silently discard the extra trigger — the refusal exists because that left a cron
  job that simply never ran.) Split them.
- **Reactor target ids come from the source event.** Delivery is at-least-once, so a
  redelivery must dispatch the *same* command to the *same* id, where the runtime skips a
  reaction already applied. A generated reactor sends to `event.data[<field>]`, the field the
  model names (`targetIdField`, v0.23.0 and eventmodelschema 5.0.0), and declares it with
  `//@target <field>`; the event must carry the value, or the reaction is dropped, said. Never
  a random or time-based id.
- **A reaction that fails for any reason but a refusal is retried** (use v0.42.0 or later: v0.40.0
  refused sealed personal data, and before v0.42.0 a later reaction could overtake an earlier one). Only the target's own verdict
  (`decider.IsRejection`: a refusal, "already exists" on a redelivery, "does not exist") is logged and
  passed. A stream that fails to load or fold, a decide that reaches no verdict or a failed append warns
  and is retried with growing gaps for an hour by default (`--cqrsReactionRetryFor`), then kept as a dead
  letter, said at WARN; an erased subject is kept at once. The reactor goes on from the first failure: reactions
  to one stream run in the order of their events, whichever reactor makes them, and only later reactions to
  that stream wait behind a retry or a dead letter. The retry is kept in the event store, across a restart,
  and shown only in the log (`deadletter list` does not list it, the consumer reads `current`). Replay letters
  in order from the running server (the dashboard, or the admin API's retry, all by event position):
  the `deadletter` command, run outside the server, leaves a reactor's letter as it was. A JS decider that fails
  (a TypeError) still counts as its refusal (GM2). A `Dispatcher` of your own marks its refusals
  with `decider.RejectionError`.
- **`//@trigger reactor`, not `react`.** And the function is `reactTo(event)`.
- **A JS decider cannot take a name a Go decider already has.** The reload refuses it and says
  so. Under `--tutorial`, `task` and `order` are taken.
- **Events are append-only and additive.** Add properties, never remove or retype. A shape
  change is a *new event type* plus an upcast transform. Collections are create/extend-only
  too: never drop, retype or rename.
- **`//@handles` must cover what the decider actually folds**, or the dry run and reload fail
  the decider. That is the gate working.
- **Nothing is registered by default.** PocketCQRS ships empty; `--tutorial` opts into the
  example `task`/`order` domains and their collections. Do not assume they exist.
- **A command with no permission is open to every signed-in caller.** Since v0.18.0 the stock
  server enforces a decider's `//@authorize <Command> <policy JSON>` lines (written by
  `schema import` from the model's `requiredRole`/`fieldGatedRole`/`requiredOwnership.via`/
  `scope`); a command without one is not checked, and `users` allows self-registration. Declare
  who may send a command in the model; a superuser passes every policy.

## Who may send a command (v0.18.0)

- The policy travels with the decider file as `//@authorize` lines, so a reload changes it (the
  report counts `commandPolicies`). A hand-written decider may declare one too; a malformed line or
  a command not in that file's `//@commands` is a load error.
- The caller's role is the auth record's `--cqrsRoleField` (default `role`), the same field read
  models' rules read; the server stops a user setting it on themselves. Refused → `403` with the
  policy's message.
- **Who the caller is:** with `--cqrsSubjectField`, the id in that field, for read rules, ownership of both kinds and the
  command's `actor` alike (v0.48.0; before it, the actor was the record's id, so `requiredOwnership.stateField` refused an
  owner another program had named). A caller whose record has none owns nothing and is recorded as
  `<collection>:<record id>`. A generated first command takes its owner from what the caller sends: put the caller in, in a
  step in front, or only let an operator send it.
- Commands a reactor dispatches are not checked: the check is on the gateway.
- **The gateway also refuses a request its document does not describe** (`400`, from v0.51.0): a field
  neither `optional` nor left out by an accepted scenario is absent or `null`, or the `idAttribute` field is not the id
  in the address. `schema import` writes it as `//@request` lines (import again to get them); a Go program has it from
  `h.DeclareCommands`. It holds for a superuser too. Not checked: reactors, links, in-process call outs, and HTTP callers
  in `--cqrsExternalCallerCollection`; a `cmd/extcaller` signed in any other way is checked.
- **A machine caller** (a scheduled job, an intake) is a `users` account holding its own role, not a
  superuser: a superuser token lasts 24 hours. Mint a long-lived token with
  `POST /api/collections/users/impersonate/<id>` `{"duration": <seconds>}` as a superuser; resetting
  the account's password kills every token it had (that is the rotation).
- **People signed in by a frontend** (use v0.48.0 or later), when the screens are a program of their own: the frontend signs them in at the
  installation's identity provider and sends its access token as the bearer token. The program takes it with
  `--cqrsSignInIssuer`, `--cqrsSignInAudience`, `--cqrsSignInRole` and `--cqrsSubjectField=subject`: everyone gets that one
  role, and is known by the provider's own id for them, as in every other program it signs them in to. (Without the last flag
  the id is made here from issuer and subject, and no other program knows it.) That id is in the events for good, and a
  provider that names its people afresh makes everyone somebody else, so settle it before real people sign in. These are the deployment's flags, never the model's.
- **People signing in to a Go program's own pages** (pocketcqrs-extensions `staffsignin`, v0.9.0 on): OpenID
  Connect with PKCE against the installation's identity provider (`staffsignin.FromEnv(prefix, defaultRole,
  basePath)`, `Register(se, c, Hooks{SignedIn, Refused})`). The role comes from the person's groups,
  `<party>:<role>`, only the program's own party counting (`<prefix>COMPANY`, `ParseRoles` for
  `owner=manager,support`-style mapping), and is written to the auth record's role field, so `requiredRole`
  applies to people as to machines. Keep the program's own session cookie **`SameSite=Lax`**, never Strict:
  the sign-in ends in a redirect chain begun at the provider, and a browser holds a Strict cookie back from it,
  so the first sign-in shows the sign-in page again until a refresh (cost a release in four systems; test
  the cookie's attribute, since a scripted cookie jar never shows it).

## Personal data and erasure

The model is the same as dotnetcqrs's, with the same command and event names: read the
`dotnetcqrs-domain` skill's "Personal data and erasure" section for the shape, and
`docs/personal-data.md` here for the Go API. In short:

- **`field.pii` is crypto-shredded:** encrypted under the person's own key, and erasing them destroys
  the key. Reads then return `{"$redacted":true}`, and new personal data for that id gets `410`.
- **The core `dataSubject` aggregate** (package `pii`): `RequestErasure` records that someone asked,
  and erases nothing. `EraseSubject` erases. `pii.AcceptedCommands(state)` says what a subject
  would act on, for a screen.
- **Governance is opt-in** (package `retention`, `retention.Wire`): a retention policy holds or approves
  a request, a legal hold blocks it, and reviews are due-dated outbox entries, not a timer.
- **Who may ask can be declared** in the document, `dataSubjects.erasure {self, roles, via}` (v0.17.0):
  `authorize.BuildErasureRequest(doc)` into `Authorizer.ErasureRequest`.
- **It fails closed.** The `Authorizer` refuses every `dataSubject` command except a `RequestErasure`
  the declaration admits. With no `Authorize` hook, the gateway refuses them all, and the stock
  server's own hook (v0.18.0) keeps that refusal. Holding, approving,
  legal holds and erasing directly are the host's own rule, checked in `Config.Authorize` before the
  `Authorizer`. Never return true for a `dataSubject` command you have no rule for.

## Calling a third party

`$http` reaches **event and cron functions, and reactors** — never deciders or projections, and
not `//@trigger http` functions (request-driven concurrency is unbounded). It is off unless the
server was started with `--cqrsAllowOutboundHTTP`, and every destination must be named with a
repeatable `--cqrsOutboundHost`. An empty allow-list permits nothing.

One attempt, no retry: an uncaught failure dead-letters and the checkpoint advances. The 3s
call deadline is **per call, not per function** — two sequential slow calls exhaust the 5s
function budget. Full detail in `docs/js-guide.md`.

**In a Go program, never write the calling, retrying and giving up yourself.** `h.CallOut(name, retry, rules...)` from
`Options.Serve` does all of it, and sends the answer to the program's own deciders. A rule gives a `Call` (any Go function:
git, DNS, a program to run) and a `GiveUp`; you write only what is asked and how the answer is read. In pocketcqrs from
v0.43.0; before it, `extcaller` made web requests only.

**Who calls, and when, is not in the model.** `extcaller`'s rules (which events, which third
party, how the answer maps to a command) and any scheduler that sends a command are *sources*,
configured by surface tooling, never in the EventModel document and never by changing the
generator. The model has only the commands they send. See the boundary section in
`cqrs-patterns`.

## When something does not work

- **Import refused: "not a valid EventModeling document"** → since v0.22.0 import checks the
  document against the schema before anything else, and names each problem by its place in the
  document (in a split document, by file). A key the schema requires and the document leaves out
  (a view scenario's `caller.subjectId`, say) is refused there. Fix the document; never the check.
- **File ignored entirely** → directives must be in the **leading comment lines**; anything
  after the first non-comment line is not parsed. A file with no directives is skipped (logged).
- **Reload refused the decider** → read the report's reason: a name collision with a built-in,
  or `//@handles` not covering what it folds, or a failed contract probe.
- **Collection missing** → `//@schema` only materialises through a reload **in maintenance
  mode**. In running mode the schema tier is skipped, and the report says
  `"skipped: not in maintenance"`.
- **Effect function failed** → it dead-lettered rather than blocking the log.
  `pocketcqrs deadletter list`, fix the code, `pocketcqrs deadletter retry all` re-delivers
  through the *current* code.
- **A projection is stuck** → projections do **not** dead-letter; they block at the failing
  event deliberately. Fix the code and `pocketcqrs projection rebuild <name>`.

## Verifying your work

**Testing a subscriber** (`cqrs-patterns` rule 14): give the system the public events it subscribes to, shaped as their owner publishes them, and assert its own view and the commands it sends. It needs no other system, fake or contract file; fakes are for outside systems behind a call out. When an event it subscribes to changes, its code and tests change with it.

Do not report a domain as working because the code looks right. Send the command, assert the
events came back, and assert the read model reached its **final** state — a row that merely
exists may be half-projected if two events feed it. The project's own smoke suite
(`go test -tags=smoke ./smoke/`) and browser probes (`pocketcqrs-dashboard/probe/`) are worked
examples of doing this properly.
