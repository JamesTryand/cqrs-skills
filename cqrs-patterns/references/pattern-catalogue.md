# Pattern catalogue: find your situation

Shapes this project found while building real systems. The rules (`SKILL.md`) say what must always hold; an entry here is a
shape to use **when its situation is yours**. Look the situation up below, read the entry, then draw it with the user.

**How to use one**

1. Say the situation in one plain sentence. If no entry fits it, don't bend one to fit: model it from the rules.
2. Read "Not when" and "Limits" before the shape. Name to the user which pattern you chose, and what it costs.
3. Write the scenario under "Prove it" first, and see it fail.
4. Names in `code` with a system beside them are from real models, to show the shape. Use your own domain's words.

**Status**, the least that could be shown on 2026-12-28. **Running**: in the model of a system that is deployed (not that each path has
been seen used). **Checked**: a model has scenarios for it, or a test; not claimed to be running. **Decided** or **open**: not built.

| the situation | entry |
|---|---|
| a rule seems to need a lookup before it can decide | 1, 3 |
| one stream's rules have become a tangle | 2 |
| people's entries share a view, or an entry's stream changes | 4 |
| a name, address, number or time slot may belong to one thing only | 5 |
| the last step costs money, or can't be undone | 6 |
| one document gathers many items, each allowed on one document; one booking needs several things at once | 7 |
| numbers must run in order | 8 |
| a plan allows so many, or so many a month | 9 |
| the same thing is asked for while the first ask is under way | 10 |
| a price, rate or setting changes, and past work keeps the old one | 11 |
| a day, month or year is closed | 12 |
| a stream never ends, and gets slower | 13 |
| something must happen when a day comes | 14 |
| people can put right, withdraw or say again what they entered | 15 |
| a forecast, a score, a total: record it, or work it out? | 16 |
| money or a sent document was wrong | 17 |
| a message can arrive twice, late, or mean nothing here | 18 |
| an outside system is asked, and may fail | 19 |
| what is needed doesn't exist yet | 20 |
| a message arrives before the one it follows | 21 |
| something is stopped, and later brought back | 22 |
| one event must start many things | 23 |
| a decision needs facts another system owns | 24 |
| a program states its settings every time it starts | 25 |
| several inner reasons lead to one outcome others care about | 26 |
| a new subscriber, automation or call out meets old history | 27 |
| any field is about a person | `personal-data.md`, first |

## Choosing the stream

### 1. Send the command to the stream that already knows
- **Shape:** before adding a lookup, ask which stream already holds the fact, and send the command there. An entry goes to its
  journal's stream, which knows its owner (`requiredOwnership.stateField`, schema 3.15.0), not to a stream of its own that must ask.
- **Not when** the shared stream would be busy with unrelated writers: they would conflict with each other.
- **Limits:** moving entries into a shared stream changes what their ids guarantee. Go through every view again (4).
- **Prove it:** the same command from someone who isn't the owner is refused, with no view in the scenario.
- **Status:** checked (the Journal).

### 2. One record for each thing with a life of its own
- **Tell:** a list inside a stream's state whose items each have a status; a hand-written decider that keeps growing.
- **Shape:** a stream for each thing, each with its own states-by-commands table, joined by automations. Payments keeps the
  payment, the checkout and the buyer's offering apart; that removed 452 hand-written lines.
- **Not when** the order between the steps matters. Order is kept **within** a stream, never between two: a refund once
  overtook the step that opened what it refunded. The mend was to send everything about one purchase to the stream named by it.
- **Prove it:** for each pair of records, the later message arriving first (21).
- **Status:** running (payments, tenancy).

### 3. Ask the record that knows, then follow its answer
- **Shape:** the first stream records the ask (`purchase-asked`). An automation takes it to the stream that knows, which answers with
  one of two events (`purchase-allowed`, `purchase-refused` with its reason). A second automation takes the answer to whoever goes on from it.
- **Say which ask an answer is for:** the answer carries the ask's id or attempt, and the first stream ignores one that isn't its latest.
- **Every way it can end gives an answer,** or a recorded wait that something will end (20). If something waits (a page, another stream),
  an outcome that records nothing leaves it waiting for ever. Show "being checked" at the ask, and the result at the answer.
- **Not when** the two facts could live in one stream (1): that is simpler. Between systems the same shape works by public events (rule 14).
- **Prove it:** a late answer to an earlier ask changes nothing, unless it reports something real (19).
- **Status:** running (commerce, control-plane, page-maker). Two answers in the page maker don't yet say which ask they are for.

### 4. Name a view's row by everything that makes it unique
- **Ask of every view:** who else can write this row? If an id chosen by one person can be sent by another, the row needs the stream too.
- **Shape:** `rowKeyField` with one field (3.14.0) when only its owner can send that id; a list such as journal and entry (6.7.0;
  pocketcqrs v0.45.0, dotnetcqrs 0.61.0) otherwise. The view's `idAttribute` field holds them joined, and nothing parses it (rule 12).
- **Limits:** the parts must be text (`string` or `uuid`; schema 6.7.1). A list can't stand beside `count`, `sum` or `groupBy`. In pocketcqrs before
  v0.52.0 a `match` search on an ordinary field beside any `rowKeyField` misses rows (on personal data it is refused). The key of a view that has rows can't be changed (refused at the start from
  pocketcqrs v0.52.0, dotnetcqrs 0.67.0): give the view a new name.
- **When one row is meant for two streams** (an entry carried into the next year), or no two can carry the same id, the view says so in
  `rowsSharedBecause` (schema 6.10.0; pocketcqrs v0.55.0, dotnetcqrs 0.70.0). Without it both refuse the document.
- **Prove it:** somebody else sends the same id in their own stream, and mine stays. Example: eventmodelschema's `several-key-fields.json`.
- **Status:** checked (the Journal). Found when entries moved to another stream: the lists were keyed by the entry's id alone.

## Something scarce

### 5. A unique name is a stream
- **Shape:** the name itself is the stream's id. The first to take it gets it (`take-slug`); anyone else is answered `slug-not-given`. Giving
  it up is an event (`slug-freed`), after which it can be taken again. The same owner asking twice changes nothing.
- **Uniqueness can also come from an existing id:** a thing that may be opened only once uses its first stream's id as its own. Two ids
  for one thing lose that rule.
- **Limits:** say what a name may be (`is: notWebName`, 6.5.0, for web names), and decide on purpose whether a retired thing keeps its name.
- **Not when** the name is personal data (an email address): stream ids are not encrypted (`personal-data.md`).
- **A place at a time is a name too:** one stream for each slot, or for each room and night (`eventmodeling`'s hotel example), so its existing is the
  guard. This needs fixed slots; lengths that overlap freely are not solved here.
- **Prove it:** a second owner is refused; a freed name can be taken again.
- **Status:** running (page-maker).

### 6. Reserve first, then take the step that can't be undone
- **Shape:** the stream that owns the limit accepts and **reserves** in one decision (`purchase-asked` sets `Reserved`). Payment is asked for only
  after that. What was paid is then recorded, never refused (rule 13). A failure releases the reservation, only if it is
  still the one reserved (compare the id).
- **Release the next step from the record that will judge it:** the address to pay at goes out only from the record that will match the
  payment (payments' `processor-checkout-recorded`), or a real payment can arrive before that record knows of it.
- **Decide on purpose** what ends a reservation nobody finishes. Commerce has no such end yet: a buyer can't drop an unpaid purchase.
- **Prove it:** pressing Buy twice; a late word about an earlier purchase doesn't free the one reserved now.
- **Status:** running (commerce; the address, payments). One hole is known: commerce asks payments before the purchase has its own record, so a very
  fast answer would be lost.

### 7. Claim many items for one document
- **Shape:** drafting the document asks each item to be claimed; **each item's own stream** says yes or no, since it knows whether it is taken.
  The document counts the answers and can't be finalised while claims are open. Discarding the draft releases them; finalising locks them.
- **Make the "no" an event of the item,** not only a refusal: the document must hear it. In the model this comes from, code outside the model carries it, and a
  lost answer leaves a draft that can be neither finalised nor discarded.
- **Prove it:** an item already on another draft is refused; a discarded draft frees its items.
- **Status:** checked (a timesheets application).

### 8. Numbers in order come from one series
- **Shape:** the series is one stream. Make **every check that could stop the document before a number is taken**, there; then give the number, or
  a refusal that uses none. The answer goes back to the document (3), and the series remembers which asks it answered.
- **Limits:** every document waits its turn on one stream. Use it only where order is really required.
- **Prove it:** a refused document leaves no gap; the same ask twice gets one number.
- **Status:** checked (the business system).

### 9. Count and limit on the same stream
- **Shape:** the stream that says yes also counts, and compares with its limit (`formsOpened` `atLeast` `formCeiling`). The limit arrives as an event
  when a plan changes. For so many a month, the command carries the month: a later one starts the count again, an earlier one is refused.
- **Who suffers at the limit?** Where it would be an outsider (a visitor answering a form), keep what they sent, count it and tell the
  owner; refuse only at a far higher ceiling. (There the owner can see the count; being told is not built.)
- **Limits:** an outcome's `set` counts (schema 6.8.0): `{"state": "left", "plus": 1}` or `"minus": 1`; before it, by hand. A count does not know *what* it
  counted. Where the same thing may be told twice, or given back, give each thing a record of its own (2) that says so once, and count from its
  events: the page allowance, as drawn on 2026-12-30 and not yet live, keeps one for each purchase and each page, so a page refused and
  then cancelled gives nothing back. Every event that carries the counted number must give it: the frameworks read one left out differently.
- **Prove it:** the last one allowed, the first one refused, and a new month.
- **Status:** checked (the feedback application).

### 10. A second ask joins the one under way
- **Shape:** a stream for what is being asked about (this buyer, this offering) knows an ask is under way. The same ask again is answered
  `checkout-request-joined`, naming the one it waits on; a different one (another price) is turned away or replaces it, by name.
- **Not when** refusing is clear enough ("you have a purchase to pay for already"): that is simpler, and names the way out.
- **Prove it:** two asks, one outside call, and both askers get an answer.
- **Status:** running (payments).

## Time

### 11. A value counts from a day
- **Tell:** a price, tax rate, pay rate or setting changes, and someone will ask what it was then.
- **Shape:** the event says the value **and the day it counts from**, which may be past or future. Work uses the value of its own day, until
  a later day has its own. Never keep only "the current value".
- **Choose, with the user, what the same day twice means:** the last word counts (a person's own setting), or it is refused (a tax rate
  others already rely on).
- **How another stream gets it:** ask the one that holds the values (3), or keep a copy from its events (24).
- **For one transaction at one moment,** stamp the value on its event instead (rules 3 and 12). Something that spans several days, such as a late
  fee, needs each day's own value.
- **Rules with a start and an end, several at once** (the designer, 2026-12-27: "since their existence is part of the eventstream they're
  part of the model"): **open**. The schema has no general form; ask before building one.
- **Prove it:** a value set for later changes nothing before its day; one set for an earlier day does.
- **Status:** checked (the business system, timesheets, the Journal).

### 12. Close a period
- **Shape:** closing is a command that carries its day. It records what the period came to, and what is still open **carried forward whole**, so the
  next closing needs only the last one. It refuses a period already closed, and one closing catches up missed days.
- **Afterwards** nothing changes inside a closed period: a late change is an adjustment in an open one (17).
- **Prove it:** a missed day is caught up; a day is closed once; a change to a closed period lands in the next.
- **Status:** checked (daily income in the business system, pay periods in timesheets).

### 13. A stream that never ends: a stream a year
- **Tell:** a command replays its whole stream (about 100 ms at 5,500 events, measured once in pocketcqrs) and this one grows for ever.
- **Shape** (6.6.0; pocketcqrs v0.44.0, dotnetcqrs 0.60.0): the new year's first event points to the year before (`continues`), for good. Until the old
  year is closed, a decision reads both. Closing (`carriesTo`) writes the state into **version zero** of the new stream, which
  nothing else may write; from then on only the new year is read. The old year refuses everything, and is kept.
- **Choose:** when a year starts (from the day the person started, for the Journal) and how long the old one stays open (three months there).
  Keep one lasting id beside the year's id; views go by the lasting one.
- **Not when** the thing ends by itself (an order, a visit), or to speed up views: they read every year as before.
- **Limits:** version zero holds the whole state, notes and personal fields included. If the code that builds the state changes, earlier
  years are replayed until the next closing: the same answer, slower. **The time saved has not been measured.**
- **Prove it:** a late entry still goes to last year; once closed, the new year still knows whose it is. Example: `brought-forward.json`.
- **Status:** frameworks released; checked (the Journal). Hub decision `0047`.

### 14. Something happens when a day comes
- **Shape:** the command carries "today"; the stream compares it with a date it already holds, so a late or repeated message is harmless.
- **One message reaches one stream.** Keep all that is open in that stream (12), or send to every open one and let each decide (23). Never match
  on the day itself: a day whose message was missed is then lost.
- **Then choose who sends it.** If nothing needs it until the person is next here, their next use sends it: no scheduler (the Journal's years,
  `domslog/step/years.go`). If it must happen without them (income, a lapse), one daily "today is this day" does, and the stream decides what is due.
- **Prove it:** too early records nothing (a refusal, or as 18 says); days late still works; twice changes nothing.
- **Status:** checked (too early: the Journal's years; late and twice: closing a day in the business system).

## Entries and corrections

### 15. The last word counts
- **Shape:** nothing is edited. A second entry for the same day and thing takes the place of the first (the designer, 2026-12-28: "simply ... add a new
  event with that day and muscle group and then that will take the place of the previous one"). A correction says the whole entry again; a withdrawal
  removes it from views (`removedByEventIds`). All stay in the stream, so if the second is withdrawn, the first counts again.
- **Before any code, list every way a thing can be said:** first, again for the same day, corrected, withdrawn, corrected after withdrawal, about an
  earlier day, about a day to come, about a day that doesn't exist. Each is a scenario. Most of the Journal's faults were cases missing from this list.
- **Left out is no change, `null` clears** (schema 6.9.0; pocketcqrs v0.54.0, dotnetcqrs 0.69.0), in the state and in every list. Clearing is
  something that happened, so it is said.
- **Only what changed is said anew:** correcting one part of an entry must not make its other parts newer than what was said since.
- **Not when** others rely on it already (17), or ending is final: then the event ends the stream, and says so.
- **Prove it:** withdraw the second and the first is back; a fact dated later changes nothing before its day.
- **Status:** checked (the Journal).

### 16. Record what was done; work out what it means
- **Shape:** events hold what people did, and **what they were shown** when they did it, since that is a fact too. Forecasts, scores and
  lessons are worked out by a view, so a correction flows through everything after it.
- **Not when** someone acted on the conclusion or was owed it (an invoice total, a grade given): then it is a fact; record it.
- **Limits:** a better calculation also changes what it says about the past. A row that works itself out from all its entries slows as they grow.
- **Prove it:** correct an old entry, and see the later forecast change. Work out expected answers without the code under test.
- **Status:** checked (the Journal; chosen while modelling).

### 17. Money and sent documents are corrected by a new entry
- **Shape:** a draft may change freely; once issued it refuses every change. A refund, chargeback or credit is an event of its own, whose lines
  balance the first. Refuse to credit more than is left. A thing already paid for and then changed gives an adjustment in the next period.
- **Prove it:** the books balance after each; an issued invoice never changes.
- **Status:** checked (the business system, timesheets).

## Repeats, order and failure

### 18. Say what a repeat means
- **Every pair of state and command has a stated answer** (`eventmodeling`, states-by-commands table). For a repeat or a message that means nothing here:

| who sent it | answer |
|---|---|
| a person, or a caller who should learn of it | a refusal, by name: "this guest has already checked out" |
| an automation or another system, whose message is harmless here | accepted, nothing recorded: an outcome with `eventIds: []`, a `description` saying why, and a scenario with `then: {"events": []}` (6.2.0) |
| anyone waiting for the answer | an event that answers: never nothing (3) |

- **A repeat is known by what happened, not by what it says.** Name a message by the event or notification that caused it. Named by its content and
  day, an address changed from A to B and back to A on one day lost its last change.
- **A late statement from another system** should not undo a newer one: let it carry the sender's stream position, and pass over an older one
  (coordinating document 0.4.0; `eventmodeling` `references/systems.md`). In the frameworks; no system uses it yet.
  A sender outside our systems has no such position: use its own version number or time.
- **One fact on a stream has one writer.** Two automations recording the same answer can swap order on a replay.
- **Prove it:** send each message twice, and an old one after a new one.
- **Status:** the refusals and "nothing recorded" are running (commerce, tenancy, control-plane). Tenancy's automations and payments still refuse some repeats by name.

### 19. Ask outside, and always hear back
- **Shape:** the owner records the ask as an event; its call out follows; the answer **or the giving up** comes back as a command to the same stream
  (an automation's `effect` with its `gaveUp`). The stream then says where that leaves things: tried again on request, or back to how it was.
- **The answer names what was asked,** so one for an earlier attempt can be told apart. The generators don't do this for you.
- **But a late answer that reports something real is always recorded.** Money taken on an attempt already given up is still money taken (rule 13): record
  it, and say what follows. Pass over only an answer that changed nothing outside.
- **Prove it:** it answers, it gives up, an old answer comes after a new ask, and a success comes after giving up.
- **Status:** running (payments, page-maker, control-plane); some answers there don't yet name their attempt.

### 20. Wait, and be asked again
- **Shape:** what is needed isn't there yet, so the stream records that it is waiting, and for what. When the missing fact arrives, an automation asks
  again for **everything waiting for it** (23). Nothing looks on a timer (rule 11).
- **Not** by leaving it to retries: retrying is for failures, and ends in a letter for a person.
- **Prove it:** the fact arrives second and it goes on by itself; one no longer waiting is left alone.
- **Status:** running (page-maker, control-plane).

### 21. Hold what arrives early
- **Shape:** messages for different streams can overtake each other. The stream the early one reaches **records it as held** (`reinstatement-held`), and
  applies it with the one it follows. A message that matches no record is held with its reason, never dropped.
- **Never to refuse late what was sold:** holding a payment because of a rule that could have been checked before it is the wrong order (rule 13).
- **Limits:** someone must hear of what stays held. In payments that is half open: commerce hears of a held payment, and the operator has a list of them
  and says when each was refunded; its buyer reads a sentence on the purchase, is not asked to pay
  again, and can buy again once it is given back (both built, not yet running).
- **Not when** both can go to one stream (2), which removes the problem.
- **Prove it:** both orders end in the same state.
- **Status:** checked (the business system); holding a payment that fits nothing is running (payments).

**What the frameworks do for you:** reactions to one stream run in the order of their events; a failure (not a refusal) is retried for about an hour,
then kept for a person (at once, for an erased person), and later reactions to that stream wait behind it (pocketcqrs v0.42.0, dotnetcqrs 0.58.0). A refused automation leaves
no trace but a log line, so model a refusal that matters as an event. For an automation, "does not exist" counts as a refusal. Between systems,
both carriers try it again, then keep it for a person (dotnetcqrs from 0.64.0; before, it was logged and dropped). "For a person" means with the
program's own dead letters, where they are counted, listed and sent again (pocketcqrs-extensions from v0.16.0; before, in a file nobody read).

### 22. Stop, and go back to the right place
- **Shape:** if reasons for being stopped can overlap, keep **each in its own field** (unpaid, set aside by a person, its host stopped). Bringing back
  removes one reason, and the stream works out the rest: still stopped for another, waiting as it was, or running.
- **With one reason only,** one status is enough, if the stream works out where to go back to from what it already knows (tenancy does).
- **Never** a status that "resume" always sets to running.
- **Prove it:** set aside, then unpaid, then paid: still set aside. Stopped before it ever started, then paid: it starts from there.
- **Status:** running (page-maker: separate fields; tenancy: one status; control-plane: both). Nothing sends "unpaid" there yet.

### 23. One event starts many things
- **Shape:** `forEach` (6.5.0) sends the command once for each matching row (every account of a removed tenant). The rows follow a view's rules, but are
  made from the log as they stood just before the event, so a lagging view does no harm. Each target still decides for itself whether it applies. If one decision already knows them all, it records one event for each instead (`repeated`).
- **Limits:** the match is by equality only. One added after the event is missed: have it checked when it is added, too.
- **Prove it:** every one of theirs, and nobody else's.
- **Status:** running (tenancy, control-plane, page-maker).

## Between systems

### 24. Keep your own copy of another's facts
- **Shape:** rule 14, in practice: a command here for each public event you need (`record-account-owner`), sent only by the sending system's own role (and the operator); `expects` (6.2.0)
  names the events and fields relied on. Subscribe from the first event that could matter, not when the need arises.
- **Facts from two systems come in either order.** Accept each alone, and go on when both are there (20).
- **A public event changes only by a new version.** A receiver is not given it until it names the new version, and skips the old one once it does: release the
  sender first, then every receiver.
- **Things sold or allowed cross as one typed list,** never as text each receiver reads its own way.
- **Prove it:** both orders; an older statement after a newer one.
- **Status:** running (page-maker, control-plane, tenancy; `expects` in the last two). Not yet shown there: an older statement after a newer one.

### 25. State the whole set, and record it only when it changed
- **Tell:** a program declares its settings, prices or inventory at every start.
- **Shape:** it sends the whole set each time; the stream compares it with the last and records only a difference. A program
  repeating itself does no harm, so accept it with nothing recorded (18).
- **Prove it:** a restart records nothing; one changed line records the new set.
- **Status:** running (tenancy, which refuses the repeat by name: "dimensions unchanged", and compares the set as one text).

### 26. One public event for each outcome
- **Shape:** inner reasons stay private events. An automation records one public event of the outcome (`payment-held`, with its reason), so a subscriber
  can't miss a kind added later.
- **Prove it:** every private reason leads to the public event.
- **Status:** running (payments publishes it; nothing listens yet).

### 27. Decide whether old history may act
- **Tell:** a new view, automation or call out is added to a system that has been running.
- **Shape:** views fill from the first event. **Decide for each new automation or call out whether the past should set it off**, and say so. Twice, a release
  sent old, settled asks to the outside again.
- **Prove it:** start the new version over the previous version's data, and look at what leaves.
- **What happens if you do nothing:** a new automation reads the log from the beginning and acts on all of it, in both frameworks, unless its target refuses.
  A call out does not: in both frameworks (dotnetcqrs from 0.62.0), a rule on a caller that has never run starts at the end of the log; one added to a
  running caller, where that caller is. `Backfill`, on a new caller, takes the past on purpose, and is refused on a rule that already has a start
  (pocketcqrs v0.52.0, dotnetcqrs 0.62.0). A new publisher sends its whole history, so check what each receiver does with old messages. A link
  made later on a publisher that has run does not carry what happened before; nor does a program that starts to listen later hear it: both say so when it is made (pocketcqrs v0.52.1, dotnetcqrs 0.67.1).
- **Status:** as the frameworks work today.

## No pattern yet

Met, and not solved in a real model here. Say so to the user, and model it from the rules:

- a queue for something scarce, whose offer lapses to the next in line;
- undoing an event that has already set off others in other streams (15 and 17 each cover a part);
- a deposit held, and given back;
- a result corrected after somebody acted on it (17 is the shape for money);
- lengths of time that may overlap freely (5 needs fixed slots);
- working out a date from another ("three days later"): whoever sends the command works it out; no declared rule can.

## The systems named here

The **Journal** is a diary kept a year at a time. **Commerce** sells, **payments** deals with the payment processor, **tenancy** knows whose an account is and what
it holds, **page-maker** and **page-allowance** make landing pages and count them, **control-plane** runs what was made. The **business system** keeps the
books; **feedback** collects answers to forms; **timesheets** records hours and pay. The **designer** is the user these skills are written with. Hub
decisions are in the venture-overview hub; the entries stand without them.

## Before you call a design done

Questions that found real faults here. The first two are still theories about why faults happen, so ask them; they are not rules.

- Have you listed every way each thing can be said (15)?
- After any change of stream: who else can write each view's row (4)?
- What if the second message comes first (21)? What if either comes twice (18)?
- Who is waiting, and does every ending answer them (3, 19)?
- Which step can't be undone, and is everything that can refuse decided before it (6)?
- Does a request overwrite the very value a later rule compares? Keep what is wanted apart from what is.
- Does each scenario fail when its rule is taken out?
