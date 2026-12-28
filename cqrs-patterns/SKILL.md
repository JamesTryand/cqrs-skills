---
name: cqrs-patterns
description: "The architectural rules for event-sourced CQRS systems (dotnetcqrs, pocketcqrs, and the applications built on them): the one-way data flow, where invariants live, what read models may and may not be used for, projections, automations/process managers, eventual consistency, live views, access rules, removal, rebuilds, model-first testing, and personal data (GDPR: PII fields, erasure, the key service). With a pattern catalogue by situation: unique names, reservations, limits, numbering, dated values, corrections, closing a period, long streams, repeats and late messages, failing calls, suspending. Use BEFORE designing or changing any decider, projection, reactor/automation, query route, read model, command authorization, or a UI that shows read models; whenever tempted to poll (screens or jobs), retry with a sleep, wait for a projection to catch up, read a projection on the write path, or add a lock; whenever modelling a timer, schedule, webhook, ingress or call to an outside system (the boundary: messages enter and leave, sources are not in the model); and when reviewing or auditing such code. Runtime-specific workflow is in dotnetcqrs-domain and pocketcqrs-domain; this skill is the paradigm both follow."
---

# CQRS patterns: follow the data flow

These systems are event-sourced CQRS. The rules below come from their designer (James Tryand),
and from real bugs found when code drifted from them. Each anti-pattern in
`references/anti-patterns.md` happened.

> Eventual consistency is okay, and intentional. There is an order to the data flow, and it's
> not just okay, but by design to only follow the flow of the data. There will inherently be
> latency in a given update. Rather than polling, this method calls into callbacks that can
> update state. Trying to scatter locks and updates everywhere causes a fundamentally broken
> system that's difficult to predict.

## The flow

```
  sources (people, schedulers, webhooks, outside systems): NOT in the model
     │ messages enter as commands                          ▲ messages leave
─────┼─────────────────────────── the domain graph ────────┼──────────────────────
     ▼                                                     │
command ─▶ decider (pure: own stream only) ─▶ events (the only truth)
                                                  │
                     ┌────────────────────────────┼─────────────────────────────┐
                     ▼                            ▼                             ▼
          projections (own tables)    automations / process managers    calls out (ext-caller);
                     │                    react ─▶ dispatch commands    the answer comes back
                     ▼                                                  in as a command
              read models ─▶ queries, and LIVE views (pushed to whoever is showing them)
```

Every arrow is one-way. **Latency between any two stages is expected and by design.** Nothing
downstream reaches back upstream to force a stage to be "done".

## The boundary: messages enter and leave; sources are not in the model

The domain model is a directed graph. Messages cross its boundary in **three shapes only**:

| shape | what it is | in the model |
|---|---|---|
| input → output | a call out and its answer | an automation's call (ext-caller); the answer and the give-up both come back in as **commands** |
| input → unit | an outside input: a message enters, nothing goes back | a command the outside sends ("a period has ended", "payment arrived") |
| unit → output | an outside output: a message leaves, nothing comes back | a publish or notification after an event |

- **The model names the message and its meaning, never its source.** A scheduler, webhook, queue,
  person or provider is a *source*. A schedule is modelled as the domain idea ("renewal is due")
  and the command it sends, never as a cron job, timer service, URL, signature scheme or credential.
- **The test:** does it say where a message comes from, or how it is carried? Then it is **not** in
  the model and not in a generator. Sources are configured by surface tooling (`sctl`,
  `lab/surface-tooling`). Does it say that a message enters or leaves, and what it means? Then it is.
- **Never change a generator's or the schema's syntax or meaning to carry a source.** If something
  seems to need it, stop and ask the user. (Done wrongly several times; the user's decision is
  `0033` in the venture-overview hub.)
- **Time arrives on the command.** A decider can't read the clock, so a scheduled check carries
  "today" (and any outside answer) as command fields; the stream records deadlines it needs to
  compare (for example, when grace ends), so the guard compares two values it already has.
- **Decided by the user (2026-11-14):** a delay's length ("grace lasts 7 days") is in the model;
  firing it is a source's job. Delays are not cancelled by events: the decider's guards make a late
  message harmless. Scenarios have no "time passes" step: send a command with a later date. A
  message that leaves with no answer is a shape of its own, not an effect with an optional answer.
  Built in eventmodelschema 6.0.0 (2026-11-18): those two are gone, as are `schedule` and an
  ingress's `verification`/`deliveryIdField`; a message that leaves is an `outputs` entry. Something
  started by time is an outside input whose command carries today's date.
- **Two documents, joined by message ids (the user, 2026-11-15).** The event model holds only
  model parts. Surface tooling's own description holds the sources (schedule, webhook adapter,
  signature check, host, secrets) and names the model's messages by id, never the reverse.

## The shape, before any code

- **A slice is one command or one view.** A step that needs more is two slices.
- **A workflow across systems is written as a flow first**, in the systems document (`eventmodeling`
  `references/systems.md`): each hop a link, a step inside one model, or an outside crossing. A hop that is none of
  these is a gap to model, never code to write around it.
- **Every field says where it comes from**: a command's from the screen, the trigger event or the clock; an event's
  from its command or its stream's state; a view's from events.
- **Ids are opaque** (rule 12): a fact travels in its own field and is never read back out of an id.
- **When a step does not fit, re-slice first.** A hand-written hook is the last resort, and named as one.

## The rules

1. **Deciders are pure.** Decide and evolve see only the command and their own stream's
   folded state. No I/O, read models, clock or randomness: time and actor arrive on the
   command.
2. **Invariants live in the stream that owns them.** If a rule must hold, the aggregate
   whose events establish it decides it. "Has this entry been deleted", "is it already on
   an invoice", "who owns it" and "one session per manager" all belong in streams. **Never
   enforce an invariant by reading a projection on the write path.** It lags, so it is
   wrong just after a create, wrong just after a revocation, and wrong whenever a projection
   is blocked or being rebuilt.
3. **A read model may be consulted for context, never as authority.** Looking up another
   aggregate's current rate to stamp onto an event is context. Stamp the value on the event
   so it never needs looking up again. If the answer must be exact, the design needs a
   stream or a process manager, not a read.
4. **Projections write only their own tables and are deterministic under replay.** No
   reading other projections' tables, the clock, or external services while applying. They
   must be idempotent under at-least-once delivery, and rebuildable by resetting their
   checkpoint and replaying. **Each projection has exactly one writer.** The core flow is single
   and provably correct; a second runner added for convenience (a rebuild tool with its own
   engine, say) can apply the same events twice. A rebuild goes through the one writer.
   Peripheral consumers that write no projection (an external caller) may run separately,
   even as a pool, as long as each request is handled by exactly one of them.
5. **An event that removes something must remove it from every read model that lists it.**
   Declare it (`removedByEventIds` in schema ≥ 3.9.0), don't hand-write it, and give it a
   scenario. Deleting an entry, unassigning someone or revoking a grant is a removal. A row
   left behind is a stale grant or a deleted thing that still counts.
6. **Automations react to events and dispatch commands.** They are idempotent. Their
   target is the stream a field of the triggering event names, and the model says which
   field (`targetIdField`, eventmodelschema 5.0.0 on; the command declares it as its identity):
   the same stream a command sent directly with that id reaches, never a random id or one
   made up from the event's own id. They never write read models. When an automation needs state (running totals, thresholds,
   recipients), it **folds its own state from the events, in order** (a process manager).
   It never queries a projection, because a projection may already be ahead of or behind
   the event being handled.
7. **Eventual consistency is accepted, not fought.** Never poll until a projection catches
   up. Never retry with a sleep. Never add a read-your-own-writes wait, or locks or
   semaphores to force write/read ordering. Optimistic concurrency on a stream is the only
   write-side concurrency control.
8. **Views stay fresh by subscription, not by polling (live views).** A screen showing a
   view holds a short-lived subscription for as long as it's shown. When a projection
   changes that view, the new value is pushed to it, and the screen updates in a callback.
   - After a command, show the **command's own outcome** (its response carries the
     events). The view follows when the push arrives.
   - Don't re-read straight after a command and treat that read as current.
9. **Access is decided per read model, by the backend.** `requiredRole`, `selfAccess` and
   `grantsAccess` scopes (schema ≥ 3.8.0) are bound to the caller, whatever params the
   request sends. Hiding a link in the UI is cosmetic and never replaces the rule. Every
   write route, hand-written ones included, runs command authorization. A command that
   declares no permission is open to every signed-in caller, so where anyone can sign up,
   every command says who may send it (`requiredRole` at least), and each machine sender
   has its own role, not a superuser's. Both platforms enforce the declarations
   (pocketcqrs ≥ 0.18.0, dotnetcqrs generated hosts ≥ 0.36.0). A view meant for anyone,
   signed in or not, says `"public": true` (schema ≥ 6.3.0; pocketcqrs ≥ 0.35.0, dotnetcqrs ≥
   0.54.0): never left to a generator's default, which has changed before, and never with
   personal data or a narrowing rule (both are refused).
10. **The model comes first, and a test must be able to fail.** Change the event model
    before the code. Write the scenario first and watch it fail. Fixtures must look like
    real data (real date formats, other people's rows present), or the test proves nothing. A system's tests need no
    other system (rule 14, Testing).
    Verify runs a command scenario's authorization before its decider, over read models
    built from its given events, and an error scenario passes only on its own message: give
    a command `scope` its `message` (schema 4.0.0) so a refusal scenario can name it.
11. **Polling is an anti-pattern: follow changes by subscribing to them.** This holds for
    every part of the system, not only screens: jobs, workers, receivers, sidecars, dashboards,
    tests. Something downstream learns of a change because the change is pushed to it: an
    automation reacting to the event, a call out (ext-caller) carrying it, an outside output
    after it, or a subscription to the view. It never learns by asking again on a timer
    ("every 5 minutes, read the read model and see what's new").
    - **A timer that reads a read model to find work is polling,** however long its interval.
      Making it faster only polls more. The work belongs on the event that created it.
    - **The clock is not polling.** When time itself is the trigger (a period ends, a day
      closes, a retention deadline passes, a backup is due), a scheduler is the right source:
      it sends the command that says so, carrying "today" (the boundary, above).
    - **Polling is allowed only with a strong technical argument,** written where it is built
      (the design note or README) and saying why subscribing won't do: the outside system
      can't tell you (no webhook, no feed), or isn't allowed to reach you (a security
      boundary). **Immediate convenience is never that argument:** "a scheduled job was
      quicker to set up", "sctl only had a job template", "it's only hourly". If the means to
      subscribe is missing, build it, or ask.
    - A timer kept as a **fallback** beside a subscription (an engine woken on append that
      also ticks, in case a wake is missed) is fine; a timer that is the only way of learning
      is not.
12. **Events are the backbone: normalised facts, flat views.** (The designer, 2026-12-10:
    "the events are historical facts about the system ... the data is correct as it has
    entered the system"; "everything else feeds from events".)
    - **An event is a historical fact, in third normal form.** One fact, atomic values,
      relationships as ids. A value as it entered the system is a fact of that event, not a
      copy: "the price as it was when bought" belongs on the purchase event.
    - **Ids are opaque.** An id names a thing; it is never parsed for another fact. If a
      receiver needs the site, the buyer or the processor's customer, the event carries each
      in its own field. An id made by joining parts (`site:subject:offering`) may stay as a
      name, but nothing reads the parts back out of it.
    - **Another domain's values arrive as that domain's events.** When the price changes, the
      price's owner publishes the change and every system that needs it is told; each keeps
      its own copy from the events it has seen. It never queries the other domain ad hoc to
      decide or to show something. Within one system, rule 3 stands (a read for context,
      stamped onto the event).
    - **Views are in first normal form, built only from events.** Flat rows that may repeat
      data freely, shaped for the question they answer.
    - **Why:** the events carry the underlying relationships, concrete enough to be used and
      abstract enough to last, so a new scenario needs a new view or a new subscriber, not a
      changed event.
    - **What it does not mean:** events reduced to references only; or an existing event
      rewritten or retyped to conform. Events stay immutable and additive; a new shape is a
      new event type, with an upcast.
    - **The test:** does a field pack several facts into one value (a `name=value,...`
      string), or does a system ask another domain for a value it could have been told? Then
      the model needs a field per fact, or a published event and a subscriber.

13. **Decide before the step that cannot be taken back.** Money taken, a message sent, something removed: every
    rule that can refuse is decided, and its yes recorded in the stream that owns it, before that step is asked for.
    What the outside then reports is a fact: the commands that follow it keep only protection against repeats, and
    never refuse on a rule of the domain. The only refusal after a payment is the payment itself failing. A rule
    that "compensates" afterwards (refund it, hold it, set it aside) means the order is wrong. (The designer,
    2026-12-14, on a second purchase that was charged and then refused "already subscribed".)

14. **Bounded contexts never read each other's views or ask each other questions: they subscribe.** (The
    designer, 2026-12-15: "The correct pattern is to subscribe to the events that have the data that they need and
    populate a view that they control in their own scope. This way systems do not depend upon the views of other
    systems and avoid that coupling. This will simplify the testing since they don't need to reach into other
    systems.") This is a principle of CQRS and event sourcing, not a preference, and it is an **anti-pattern**
    to build the other way.
    - **A bounded context is one deployable program** (one `.exe` or service, with its own event store). Inside one
      context any part may read any of its own views: that is not a problem. **Across** contexts the only
      traffic is events and messages (rule 12's published events, and the commands the carrier delivers). Between
      our systems there is never a GET on another context's read route, a query, or a command whose answer is
      needed to carry on.
    - **The three rules for what sits between contexts and the outside** (the designer, 2026-12-17):
      1. **Our systems tell each other things only by events.**
      2. **A message from outside comes in through a doorway.** The doorway checks the message is genuine and new,
         and turns it into a command for the context that owns that fact. It decides nothing else, and keeps only
         what it needs to check messages and translate outside ids to ours. A doorway serves one owner: a doorway serving
         two of our contexts is a context of its own (the designer, 2026-12-19). Being a context, it keeps its own
         store and reaches the others only by events (rule 1 above).
         A clock is a doorway too: it sends one command ("today is this day") and the owner decides what is due.
      3. **A call out to the outside world is made by the owner.** It records its decision as an event; its own
         ext-caller makes the call from that event; the answer comes back to the same owner as a command.

      A small program beside a context (a receiver, a period check, an intake, a maker) is one of these shapes, or a
      projection writer that follows one context's live views. One that decides from a context's views (which
      command to send, who is due), makes a call out that belongs to the owner, or reads, commands or waits on two
      of our contexts is **wrong-shaped**: move the decision into the owner's decider and the call into the owner's
      ext-caller. Re-classing it is not a fix.
    - **Plain HTTP that is fine:** a doorway's commands to its owner, and HTTP used as a messaging transport (a
      websocket, a callback); REST exposed for outside systems that are not message-driven. A context calling out and
      waiting for the answer does it in its ext-caller. One of our contexts posting to another to have it act moves
      onto the carrier as an event the other subscribes to.
    - **What to do instead.** (1) Find the owner's event that carries the data (or ask for a published event; a
      new fact is a new event type, rule 12). (2) Subscribe to it, and build a view the consumer owns, shaped for
      its own question. (3) Start the subscription at the earliest event that could matter, not when the data is
      needed: the data is already there, ready and waiting, when the step that needs it arrives. (4) Test the
      consumer by giving it those events (see **Testing**, below).
    - **Example (industry).** A multi-page data collection: the data from page 2 was emitted as an event as soon as
      it was entered, so the services behind steps 8 and 9 had already built what they needed from it. When step 8
      arrived there was nothing to fetch and nothing to optimise.
    - **Views are for the context's own parts.** Whatever is displayed on a page may query its own context's views,
      and a page may be assembled from several contexts (a micro-frontend, which plays well with htmx): each part
      asks its own backend. A command sent from the browser reaches the other parts through the backends' event flow.
      (Hypothetical: a navigation bar shows the user's name. The user-admin part is another context, and the user
      changes their name there. The navigation's backend subscribes to the identity context's name-changed event and
      updates its own view; the navigation reads that.)
    - **A command to another context is fine when the carrier delivers it; waiting for its answer is not.** Send it
      on the carrier (not as a plain HTTP post between our systems), and take the outcome as an event that comes back, subscribed to like any other. Blocking on a reply as if it were a function call
      (RPC) is the anti-pattern. RPC is not needed inside a context nor between contexts.
    - **What stays allowed.** The three shapes of crossing the graph's boundary (a call out to an *outside*
      system and its answer; an outside input; an outside output: the payment processor, the identity provider, a
      git host, mail). The ext-caller is the one place RPC lives: a wrapper for calling outside systems. Those are
      not our contexts. The key service (cryptoshredding) also stays a service call, until a way that fits message
      passing is found: it is so low in the stack that its cost is felt everywhere, which is why personal data is kept
      in its own scope (see the personal-data reference). Operator tools that act on the world (`sctl`) have side
      effects by nature; a probe or drill that can work by message passing should.
    - **Testing.** A consumer is tested alone, with no other system running, faked, stubbed or reached through a
      contract file: its test gives it the events it subscribes to (shaped as the owner publishes them) and asserts
      the view it keeps and the commands it sends. What it needs to know about the other system is the public
      event's shape, and the connecting document checks that shape on both sides. When an event changes (a new
      version, or a new type), every system that subscribes to it is changed with it, its code and its tests, and the
      link check fails until it is. Fakes remain only for outside systems behind an ext-caller. A doorway is
      tested by giving it outside messages and asserting the commands it sends; a clock job, by the one command it
      sends. A helper whose tests need a context's views faked is a sign it is wrong-shaped. Smoke tests across
      the running whole are still worth having: a few paths that check the wiring, never the logic.
      A small change runs only the scenarios and tests of what it affects, never a full suite or a running
      application; a link is tested in code only (the sender's event, through the link, into the receiver's
      command, in one process). The full run, smoke tests included, is once per release (the designer, 2026-12-23).
    - **The test:** does program A, to decide, show or act, send an HTTP request to a read route of program B
      (or open B's database, volume or log)? (A projection writer following its own context's live views is not
      deciding.) Then A must subscribe to B's events and keep its own view. A
      contract file plus a conformance test between them makes the coupling safe to change, not absent: it does
      not make it right.
    - **Where it came from:** rule 12 already said "never queries the other domain ad hoc to decide or to show
      something", and was read as covering a domain's values, not a tool that reads another system's views to act
      (a receiver reading commerce's money to return, 2026-12-15). It covers every program across a context
      boundary. Existing breaches are listed in the hub (`AUDIT-cross-context.md`) and are refactored, not copied.

## Which pattern? Look it up by situation

The rules say what must always hold. For **how to shape** a particular thing, `references/pattern-catalogue.md` has 27 patterns found
in real systems here, looked up by situation. Read it when designing a stream, a process or a view, and whenever one of these comes up:

- **something scarce:** a unique name, one at a time, numbers in order, so many a month, one item on one document;
- **time:** a rate that changes, a period that closes, a stream that never ends, a day that comes;
- **people's entries:** put right, withdrawn, said again; a forecast or score worked out from them;
- **repeats, order and failure:** a message twice, late or early; an outside system that may not answer; waiting; stopping and resuming;
- **several streams or systems:** a rule that needs another stream's fact; one event that starts many things; another system's facts.

Each entry gives the scenario that proves it and whether it runs or has only been checked and, where known, when not to use it and what it costs.

## Before you write code that…

| You're about to… | Stop and do instead |
|---|---|
| read a projection inside a command handler, resolver or authorization check, to decide whether the command is allowed | put the fact in the aggregate's state (or a process manager's) and decide it there |
| `Task.Delay`, `Thread.Sleep`, `setTimeout` or a retry loop until data shows up | design for the latency: render the command's outcome, subscribe to the view, or react to the event |
| re-read a list right after a command | show the outcome; let the live view push the change |
| sum or aggregate other rows from a projection inside an automation | fold the running state from the events in the automation itself |
| add a lock, semaphore or "busy" flag to keep write and read in step | don't; if ordering matters, it belongs in one stream |
| leave a row behind on a delete or unassign event | declare the removal, and add a scenario |
| add a hand-written write route | call command authorization in it, and test a refused caller |
| add a command with no `requiredRole` (or other permission) | declare who may send it; test a caller without the role is refused |
| give a scheduled job or intake a superuser token | give it its own account and role, and a long-lived token kept on its host |
| test eventual state with a sleep or polling loop | await the engine's catch-up once (a test-only barrier), or subscribe |
| schedule a job, worker loop or `hx-trigger="every …"` that reads a read model or outside system to see what changed | react to the event (an automation, a call out, an outside output) or subscribe to the view; poll only with a written strong technical argument (rule 11), never for convenience |
| make a poll more frequent so changes show sooner | that's still polling: move the work onto the event |
| put a cron expression, webhook URL, signature scheme or timer service into the model | model the command the source sends; configure the source in surface tooling |
| change a generator or the schema so it can carry a timer, schedule, ingress or effect | stop: apply the boundary test, and ask the user |
| read the clock in a decider to see whether something is due | carry "today" on the command; store the deadline in the stream |
| ask another domain for a value (a price, a limit, a status) to decide or to show it | subscribe to that domain's events and keep your own copy (rule 12) |
| pack several facts into one event field (`a=1,b=2`) | one field per fact; a new event type if the shape changes (rule 12) |
| call another bounded context's read route or view (an HTTP GET, a query, its database), or send it a command and wait for the answer, to decide, show or act | subscribe to its events from the earliest one that could matter and keep your own view; test with those events (rule 14) |
| add a contract file and a conformance test so a cross-context read is "safe" | that only pins the coupling: remove it by subscribing (rule 14) |
| add a helper (a job, a receiver, a maker) that reads a context's views to choose what to do, or calls an outside system for a context | make it a doorway (outside message in, one command to the owner, no decision), and put the decision in the owner's decider and the call in the owner's ext-caller (rule 14) |

## Runtime notes

- **pocketcqrs:** the runtime enforces decider purity (bindings removed). Projection-owned
  collections reject direct writes. Live views are built in: PocketBase realtime
  subscriptions (SSE) on projection collections. Access is PocketBase collection rules. See
  `pocketcqrs-domain`.
- **dotnetcqrs:** deciders are pure by construction. Access rules and removals are generated
  from the schema. The engine publishes a read-model change feed (`IReadModelChangeFeed`),
  the basis of generated live routes. See `dotnetcqrs-domain`.

- **Both:** an application's domain lives in the application's own repository, never in the
  platform's source. It depends on the platform as a released version (a Go module and tool;
  NuGet packages and a `dotnet tool`), with one version pinning the generator and the
  libraries. The generated code is committed and never edited. A checkout is only for trying
  an unreleased platform version.

## Reference

- `references/pattern-catalogue.md`: the patterns, by situation (above).
- `references/anti-patterns.md`: each anti-pattern, its symptom, the real case where it
  happened, and the fix. Includes the boundary ones (a source modelled in the graph; a generator
  changed to carry a source).
- `references/personal-data.md`: the GDPR crib sheet. How to classify fields as PII, read
  encrypted and erased data, govern erasure, and run the key service, plus what each application
  still has to decide. Read it before modelling any field about a person, and before shipping
  anything that stores personal data.
