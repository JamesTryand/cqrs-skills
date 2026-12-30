# The method in the schema (eventmodelschema 6.10.0)

## Concept to schema

| method | schema | note |
|---|---|---|
| event (fact) | `events.<id>`: `name`, `swimlaneId`, `aggregate`, `fields` | `aggregate` is optional in the schema, required by pocketcqrs |
| command (intention) | `commands.<id>`: `reason`, `aggregate`, `fields`, `refuseWhen`, who may send it | `reason` is optional so a draft still saves |
| view | `readModels.<id>`: `question`, `builtFromEventIds`, `fields` (derivations), `removedByEventIds` | `question` optional, as above |
| screen | `screens.<id>`: a name (and `actorLaneId`) | no fields: the storyboard's field lists live in the conversation |
| processor | `automations.<id>` (a name) and an `automation` slice | |
| command pattern | slice `pattern: "stateChange"`: `screenId` (or `ingressId`, or neither), `commandId`, `eventIds`, `outcomes` | neither (6.1.0): another system sends it over an internal edge; the command must be `public` |
| outside input | `ingresses.<id>`: a name, description, swimlane; a `stateChange` slice's `ingressId` | no source details (6.0.0); something started by time is one too, its command carrying the date |
| outside output | `outputs.<id>`: `swimlaneId`, `triggerEventIds`, `fields` (what leaves) | 6.0.0; nothing is generated |
| call out | an automation's `effect` (`swimlaneId`, `gaveUp`): its answer is the slice's command | the call is a source's; the commands are generated |
| view pattern | slice `pattern: "stateView"`: `screenId`, `readModelId` | |
| automation pattern | slice `pattern: "automation"`: `automationId`, `triggerEventIds`, `targetIdField` (5.0.0), `commandId`, `resultEventIds`; optionally `delay` (its length) or `effect` | `readModelId` optional; generators don't read it |
| translation | an automation whose trigger events are in another lane | removed as a pattern in schema 2.0 |
| swimlanes | `swimlanes[]`, `kind: "team"` or `"system"` | who owns the events |
| people on the storyboard | `actorLanes` | notation only |
| timeline order | the order of `slices[]` | left to right |
| chapters | `chapters`, a slice's `chapterId` | |
| Given/When/Then | a slice's `scenarios`: `stateChange`, `error`, `stateView` | one command or one view each |
| accepted, nothing recorded | a `stateChange` scenario with `then: {"events": []}` (6.2.0) | the scenario of an outcome with no events; passes only when the command is accepted and records nothing. A refusal stays an `error` scenario |
| a message not worked out yet | `questions.<id>`: `name`, `note`, `after` (the events it follows) (6.5.0) | its id stands for an event in an automation's `triggerEventIds` or a read model's `builtFromEventIds`, never in a command's events. Answered: `replacedBy` names the events, and nothing names the question any more |
| any other unknown | `hotspots.<id>`: `note`, `target` (an element, a slice, an ordering of two slices; 6.5.0: a field, a scenario, a refusal, an expected event) | free text; no tool acts on what it says |
| a decision | a hotspot with `resolved: true`, `settles` (kinds of finding) and `decided` (the date) (6.5.0) | a different finding about the same part is still reported |
| board state | a slice's `status` | not carried into code |
| part of a system's contract | `public: {"version": n}` on an event or command (4.2.0); on an event, `fields` lists what it publishes (6.2.0) | see `systems.md` |
| what this system relies on from others | `expects.<their document id>`: `writtenAgainst` (their release tag), `events` (each with its version and only the fields used) (6.2.0) | generates nothing; see `systems.md` |

## Shapes worth knowing

- **The event that starts a stream** has a field with `idAttribute: true`. A command whose event
  starts a stream is refused with "<aggregate> already exists" if the stream exists; any other
  command is refused with "<aggregate> does not exist" if it doesn't. Both are generated.
- **A status** is a field on the events, given its value by the slice's `outcomes` (`set`), and
  checked by `refuseWhen` (`{"state": "status", "equals": "CheckedOut"}`). A `set` value is a literal,
  or (6.4.0) a copy: `{"state": "room"}` the stream's value as folded before the command,
  `{"command": "carrier"}` a command field under the event's own name for it.
- **A name and its web address**: the name is free, the slug must be usable in an address. Each command that takes the
  slug refuses it otherwise: `{"command": "slug", "is": "notWebName"}` (6.5.0; 1 to 63 of `a`-`z`, `0`-`9`, `-`, no `-` first
  or last; an unset value is neither `webName` nor `notWebName`). Refuse where a person types it, not in a later step.
- **One stream, many rows**: `rowKeyField` names the field (on every event the view is built from or
  removed by) that picks the row, in place of the stream (3.14.0). It names one field, or (6.7.0) a list of two or more
  that name the row together; the view's own `idAttribute` field then holds their values joined (`%` as `%25`, `:` as
  `%3A`, joined by `:` in the order listed). No event may carry the joined field, and a list is not allowed with
  `count`, `sum` or `groupBy`. Keyed only by the entry's own id (a book, say), one stream's events can change another's
  row: two members listing the same book share it, or one sends another's id. Listing the stream's id with it (member and
  book) prevents that. Both generators' warning about a row under another id suggests the one-field form: add the stream's id.
  The field, or every field of a list, must be text (`string` or `uuid`; 6.7.1), and both generators refuse others. In
  pocketcqrs before v0.52.0 a `match` filter beside `rowKeyField` misses rows. The key of a view that already has rows
  can't be changed (pocketcqrs v0.52.0 and dotnetcqrs 0.67.0 refuse it at the start and touch nothing): give the view a
  new name instead. Rows keyed without the id of the event's own stream say why in `rowsSharedBecause` (6.10.0): both generators refuse a
  document of 6.10.0 or later that doesn't, and one that gives a reason nothing needs.
- **A row that goes away**: `removedByEventIds`, and the event must be in `builtFromEventIds` too
  (3.9.0). An event that removes something must remove it from every view that lists it
  (`cqrs-patterns` rule 5).
- **A stream that would never end** is split into periods, each a stream of its own (6.6.0). The event that opens one says
  `continues: <field>`, naming the stream before it; the event that closes one says `carriesTo: <field>`, naming the one that
  continues it, and the state goes with it. Until then a decision replays both; after, the closed stream refuses every
  command. In a command scenario a given event's `stream` names the stream it was recorded on. What sends the closing
  command when its day comes is a source, never in the model.
- **A setting that changes over time** carries the day it counts from as a field; the latest one from on or before a day
  counts on it. Keep each as its own event, and never apply today's setting to days before it.
- **A field set by which event fired**: derivation `byEvent` with `values` (3.16.0).
- **What a request must carry**: the generated gateway refuses a command without a field that is neither `optional` nor
  left out by an accepted scenario, so mark `optional` what a sender may leave out. What it leaves out stays as it was; sent as
  `null` it is cleared (6.9.0), so say in the command's `reason` when clearing is wanted.
- **Who may send**: `requiredRole` on every command where anyone can sign up; `requiredOwnership`,
  `scope` for finer rules. **Who may read**: `requiredRole`, `selfAccess`, `grantsAccess` on a view; `public: true` (6.3.0) for a
  view anyone may read, said rather than left to a generator's default (never with personal data).
- **Personal data**: `pii` on a field, `piiSubject`, and `dataSubjects.erasure` (see `cqrs-patterns`'
  `references/personal-data.md`).

## The method has it, the schema doesn't

- A screen's fields and wireframe: a screen is a name. The completeness check is done in the
  conversation.
- Translation as its own pattern: an automation across lanes.
- The methodology rules (a reason, a question, the anti-patterns): judgement, in `method.md`'s
  checklist. What a generator can check, it checks.
- Starting an automation on a field's value: `triggerEventIds` names events only, and there is no
  filter on purpose (hub L15, 2026-11-18). Split the event into business events, one per meaning,
  each with its own command and automation.

## The schema has it, the method doesn't

Typed fields, `aggregate`, `outcomes`, `refuseWhen`, authorization, derivations (`toggle`, `count`,
`sum`, `groupBy`, `byEvent`, `sumOfItems`), `rowKeyField`, `rowsPerListItem`, `projection: "hand"`,
personal data, partitioning, `public`. These are the developer's detail; add them only after the user
has agreed the story.
