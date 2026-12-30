---
name: eventmodeling
description: "Event Modeling as a method, done with the user, ending in an EventModel document (eventmodelschema 6.10.0) that pocketcqrs or dotnetcqrs generates and verifies: brainstorm the events, plot them as a story, storyboard the screens, find the commands and views, swimlanes, a states-by-commands table per aggregate, Given/When/Then scenarios, the completeness check, the boundary check, then the JSON. Also when one model becomes several systems: public events and commands, and a coordinating document checked across them. Use when designing or changing a domain, running an event-modelling workshop, writing or reviewing an EventModel document, slices, scenarios or swimlanes, or splitting a model into systems. Architecture rules are in cqrs-patterns; generating and running code is in pocketcqrs-domain and dotnetcqrs-domain."
---

# Event Modeling, with the user

Event Modeling describes a system by an example of how its information changes over time: a story
told in events, with the commands that cause them and the views that read them. It was developed
by Adam Dymitruk (eventmodeling.org). It has three moving pieces (commands, events, views) and four
patterns (command, view, automation, translation).

**The user decides; Claude proposes.** The method is a conversation. The EventModel document is its
record, and it comes **last**: nothing becomes JSON until the user has seen the story in plain form
and corrected it.

## The workflow

Each step ends by showing the user something and waiting for a yes. One decision at a time, in the
user's words.

| step | Claude does | show the user |
|---|---|---|
| 0. Goal and scope | ask what the system is for, where it starts and ends; start small | one paragraph |
| 1. Brainstorm | propose events as past-tense business facts ("Room Night Booked") | a plain list |
| 2. Plot | order them into a story | a left-to-right text timeline |
| 3. Storyboard | name the screens, per person, with the fields each shows | screen: fields lists |
| 4-5. Inputs and outputs | a command before each event, a view after; ask "why would anyone send this?" and "what question does this view answer?" | the timeline with commands and views |
| 6. Swimlanes | propose who owns which events (teams or systems: Conway's law) | the timeline grouped by lane |
| 6b. State machines | for **every** aggregate, a states-by-commands table, every pair filled | the table and its four checks |
| 7. Scenarios | one Given/When/Then per rule, refusals included; ask three times "is there a rule we haven't covered?" | scenarios in prose |
| Completeness | trace every field to where it comes from and where it goes; each event field is one fact (no packed values; ids are opaque, never parsed for another fact), and a value from another domain arrives by that domain's event, never a query, and the consumer builds its own view from it as early as the first event that could matter (`cqrs-patterns` rules 12 and 14); a read model or screen field sourced from another system's view is a gap | the gaps; each unknown becomes a hotspot |
| Boundary | apply the boundary test to everything that enters or leaves | which messages cross, with no sources |
| Systems | if lanes are really separate systems, split the model; every program that decides or keeps a store goes in a view, and each workflow across systems is written as a flow before its code (`references/systems.md`, "Every program in a view") | the systems, the links between them, and each workflow's hops that are not links yet |
| JSON | write the document; run the checks below | the generator's report, read out |
| Review | the checklist in `references/method.md` | anything flagged |

The detail of each step, with the questions to ask, is in `references/method.md`. The four patterns
are in `references/patterns.md`. **From step 6b on, look each hard part up by its situation** (a unique name, a limit, a
correction, a period that closes, a message that comes twice) in `cqrs-patterns`' `references/pattern-catalogue.md`.

## Rules for the session

- **Never invent a rule.** A missing answer is written in the document and shown to the user: a **question** when it is
  a message not worked out yet (it holds a place in the flow until events replace it), a **hotspot** (a note) for
  anything else.
- **Write each decision down where it was made.** A finding the user says is on purpose becomes a resolved hotspot on
  that part, with `settles` (the kind of finding) and `decided` (the date), so it isn't asked again, and can be asked
  again on purpose.
- **Show the timeline before any JSON**, and correct it in plain language.
- **Stop and ask before anything outside the document**: a schema or generator change, or any
  repository the user didn't name.
- **Read the generator's report out.** It names every decision taken on the document's behalf.

## Traps (each from a real case)

- **Writing JSON first.** The user can't correct a story they haven't seen.
- **A read model that answers no question, a command with no reason.** Give each its `question` or
  `reason`; if there isn't one, it probably shouldn't exist.
- **Modelling a source.** A scheduler, webhook, queue or provider is where a message comes from, not
  part of the model. Apply the boundary test in `cqrs-patterns` (and `references/boundary.md`).
- **A job that looks for work.** When something outside must learn of a change (a page's file, a
  payment to take, a deployment to make), draw the event leaving: an automation's call out, or an
  outside output. Never a scheduled job that reads a view to see what's new: that is polling
  (`cqrs-patterns` rule 11). A scheduler belongs in the story only where time is the trigger.
- **Changing a generator or the schema to fit the model.** Stop and ask the user.
- **The automation's to-do view.** Draw it with the user, because it is the method. But the generated
  reactor does not read it, and must not: put the facts the next command needs **on the trigger event**,
  under the names the command uses (the reactor copies the event's fields into the command by name),
  and let the target decider refuse what doesn't hold.
- **A decider can't read the clock.** "Today" arrives on the command, as a `yyyymmdd` integer a
  decider can compare; the stream stores the deadlines it compares against.
- **A repeat nobody decided on.** Say what each repeat means. To a person it is a named refusal ("this guest has already checked
  out"). From an automation or another system, where it is harmless, it is accepted with nothing recorded: an outcome with
  `eventIds: []` that says why, and a scenario for it (6.2.0). If something waits for the answer, it gets an event.
- **An untagged command or event.** pocketcqrs refuses it: give every command and event its
  `aggregate`.
- **A scenario that can't fail.** A view scenario with only the caller's own rows proves nothing about
  who sees what; give it someone else's rows too. A view scenario's caller needs a `subjectId`.
- **An invariant in a view.** "Don't overbook" lives in the stream that owns the room's night, never
  in a read model (`cqrs-patterns` rule 2).

## Check the document

Every command below has been run. `<version>` is a released pocketcqrs (v0.21.0 or later).

```sh
# the scenarios, against the code pocketcqrs generates (add --lang go for personal fields)
go run github.com/jamestryand/pocketcqrs@<version> schema verify model.eventmodel.json

# the full report: what was generated and every decision taken on the document's behalf
go run github.com/jamestryand/pocketcqrs@<version> schema import model.eventmodel.json --out <scratch> --force
```

Schema 6.0.0 needs pocketcqrs v0.25.0 or dotnetcqrs 0.42.0 or later (5.0.0's `targetIdField`; 6.0.0's
ingresses with no source details, `outputs`, no `schedule` or `elapsed`). A slice with neither a screen
nor an ingress (6.1.0: another system sends its public command) needs pocketcqrs v0.27.0 or dotnetcqrs 0.44.0.
6.2.0 (a scenario accepted with nothing recorded, `expects`, the fields a public event publishes) needs
pocketcqrs v0.32.0 or dotnetcqrs 0.51.0; older releases refuse the document. A message names its sender by the
sender's document id, and a sender publishes from its own document alone, from pocketcqrs v0.33.0 and dotnetcqrs
0.52.0 (coordinating document 0.3.1). 6.4.0 (an outcome's `set` copies a field of the state or the command,
`{"state": "label"}`, `{"command": "carrier"}`) needs dotnetcqrs 0.55.0 or pocketcqrs v0.38.0; 6.4.1 changes no shape
(a scenario's field named `null` means unset). From pocketcqrs v0.38.0 verify fails a scenario whose event data the
generated code does not write, and puts each view scenario's given event on its own stream, so a read model whose rows
are not one per stream needs its `rowKeyField`; dotnetcqrs from 0.56.0 checks both. 6.4.2 changes the coordinating
document only (0.4.0: a link carries the sender's `sequence`, `derived` maps it or the joined target id into a
command field, and `targetId` may list several fields; `references/systems.md`), which needs pocketcqrs v0.39.0 or
dotnetcqrs 0.56.0. pocketcqrs v0.39.0 also warns for an event a command's declared outcomes never name.
6.5.0 (questions, notes that record a decision, `forEach`, `newId`, `is: webName`) needs pocketcqrs v0.43.0 or dotnetcqrs 0.59.0.
6.6.0 (`continues`, `carriesTo`, a given event's `stream`) needs pocketcqrs v0.44.0 or dotnetcqrs 0.60.0.
6.10.0 (`rowsSharedBecause`; `unset` in a `then`: cleared or leftOut) needs pocketcqrs v0.55.0 or dotnetcqrs 0.70.0.
6.9.0 (a field left out stays as it was; `null` clears it) needs pocketcqrs v0.54.0 or dotnetcqrs 0.69.0. 6.8.0 (an outcome's `set` counts: `{"state": "left", "plus": 1}`) needs pocketcqrs v0.53.0 or dotnetcqrs 0.68.0. 6.7.0 (a `rowKeyField` of several fields) needs pocketcqrs v0.45.0 or dotnetcqrs 0.61.0; 6.7.1 changes no shape (a
`rowKeyField` names text, which pocketcqrs v0.52.0 checks, as dotnetcqrs already did).
Both also warn of two mistakes every scenario can pass with, when they read a document: a row that lands under another id for want of a
`rowKeyField`, and an automation whose command only starts something another command may have started. Settle each before generating.
pocketcqrs from v0.22.0 checks the document against the schema before anything else, as dotnetcqrs
does, and names each problem's place. With an older pocketcqrs, validate first from an
eventmodelschema checkout's `schema/` folder:
`npx ajv validate -s eventmodeling.schema.json -d <document> --spec=draft2020 -c ajv-formats`.
dotnetcqrs: `references/generators.md`.

## References

| file | holds |
|---|---|
| `references/method.md` | each step, the questions to ask, Nebulit's rules, the state-machine step, the review checklist |
| `references/patterns.md` | command, view, automation, translation: shape, Given/When/Then, what the schema calls each |
| `references/schema-mapping.md` | method concept to schema key, and what each has that the other doesn't |
| `references/boundary.md` | what enters and leaves the model (decision 0033), as settled, and what today's schema still lacks |
| `references/systems.md` | one model as several systems: `public`, the coordinating document, its checker |
| `references/generators.md` | what pocketcqrs and dotnetcqrs do with each part, and how scenarios are checked |
| `references/worked-example.md` | the hotel stay, step by step, ending in `examples/hotel-stay.eventmodel.json` |
| `references/lessons.md` | what real models taught, each with its source |

Real cases: landing-pages' two models and their coordinating document (`lab/landing-pages`,
`model/`). Rules this skill relies on but doesn't repeat: `cqrs-patterns`.
