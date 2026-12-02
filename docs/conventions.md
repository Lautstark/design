# How the Lautstark tools are built

Companion to [design.md](design.md). That document is how the products **look**;
this one is how they are **built** — the data model behind a Sammlung, where a
preference is kept, which library talks to IndexedDB, and which way a dialog
resolves. It exists so that moving between mitreden, bildhaft and vorlaut never
means working out how it is done here.

Three products, one tool with three outputs: [mitreden] gives a sentence a
voice, [bildhaft] gives it symbols, [vorlaut] puts it on a key you can press.
One more consumes the package without being that tool; "There are four products"
below says which rules reach it.

[mitreden]: https://github.com/Lautstark/mitreden
[bildhaft]: https://github.com/Lautstark/bildhaft
[vorlaut]: https://github.com/Lautstark/vorlaut-diy-talker

## How to read this

Every rule is **the decision, the reasoning, and who currently diverges**. A rule
with nobody diverging is a description; a rule with somebody diverging is work
that has not been done, and naming who owes it is the point — an agreement
nobody is behind on is an agreement nobody had to keep.

Section 4 is the opposite list: differences that are **correct** and must not be
tidied up. It is there because the failure this document is written against runs
in both directions. A convention nobody wrote down gets re-invented three times;
a difference nobody justified gets "fixed" once, by somebody being helpful, and
the reason it existed is discovered afterwards.

design.md settles the vocabulary — the word is **Sammlung**, and §3.6 carries
the full glossary. Nothing here re-decides it.

**The Android viewer is out of scope, deliberately.** `Lautstark/vorlaut-app`
renders a package on a tablet and shares nothing here: this document is about
three browser products, and what they share is CSS and a handful of ES modules.
It is named rather than left out so that a reader can tell it was excluded and
not forgotten — and because it is not ungoverned. `exchange/SPEC.md` in vorlaut
holds its side of the contract, and is the one document in the family with real
versioning discipline, for the reason the rule about the rules gives: a package
on somebody's tablet is a file on a device nobody here controls.

### There are four products, and this was written for three

The three above are one tool with three outputs, and most of what follows is
about the thing those three share: a **Sammlung**, and the sidebar shell around
it. One more product consumes the package without being that tool:
**wochenwerk**, a family calendar and a child's symbol board. It has an accent
and generated tokens in `products/` like the rest.

(**druckwerk** was a fifth product and is gone — the repository was deleted on
2026-09-03 and `products/druckwerk.json` with it. Its name survives in §4.10 as
evidence in an argument about duplication, which is a fair use of a dead product
and not a claim that it still exists.)

**Where a rule below says "all three", it stays three.** Those lines are audits
of the three products named at the top, most of them dated, several of them
about what somebody did on an afternoon in August. Rewriting them to five would
turn an audit into a claim about products that were not read — which is the
failure §3.4 already paid for once, and the more expensive kind: a line that was
never true reads as settled and is the last place anybody looks.

**Wochenwerk, read against its source on 2026-09-01.** It takes
`tokens/wochenwerk.css`, `components.css`, and the `dialog`, `menu` and `toast`
modules, keeps its records through `idb`, and holds its folder through
`@lautstark/sicherung/ablage` and `ablage-ui`. So §2.1, §3.4, §3.5, §3.7 and
§3.8 reach it, and it follows them: its settings sheet is a column of
`<details class="panel" name="settings">` with a `.section` and a `.state` in
each heading, which is §3.5 down to the mechanism it names.

§3.6 is the one to read carefully, because half of it reaches and half does not.
Wochenwerk uses the `menu` module — two `⋯` triggers in its settings sheet, on
the rows for a card and for a person — but §3.6 is about what the `⋯` *holds*,
and what it holds there is "everything belonging to the whole Sammlung". Those
are row menus. The machinery is shared; the section's subject is not.

It has **no Sammlung and no sidebar**. Section 1 is about the identity,
ordering, renaming, counting and arity of Sammlungen and §3.1 is about the shell
around them, so neither reaches it — and §4.1 through §4.4 are that same
question asked four ways. That is not a divergence anybody owes. There is
nothing there to diverge from.

The reference already runs one way, which is the reason this section is worth
its space: `src/model.ts` in wochenwerk cites **§1.2 and §1.3 by name** for
where a preference lives. It goes further than they do — one settings record in
IndexedDB and never `localStorage` for anything — and it can, because it has
neither of the two preferences §1.3 exempts. It is German by policy and follows
the operating system's scheme, so there is nothing that has to be readable
before the first paint. Read that as agreement with §1.3's test rather than as a
stricter rule: the test is whether the preference is needed before the store can
answer, and wochenwerk has no such preference.

Its one recorded difference is §4.7.


### The divergence lists go stale in hours, not months

Every "Diverging:" line is an audit, and an audit is a photograph. While the
three products are moving at the rate they are, the shelf life of one is
measured in hours: §1.4 named vorlaut for keeping no `updatedAt`, which was true
when it was written at 12:52 on 2026-08-24 and false by 14:06, when vorlaut
grew a list of Sammlungen and the ordering with it. Nobody was wrong; the
document was 74 minutes old.

So a divergence line is a lead, not a fact. Read it against the code before
acting on it, and when it turns out to be spent, say so on the page rather than
deleting it quietly — a list that is only ever corrected in silence gives no
sign of how much of the rest of it is also a photograph. Three of the entries
below now carry the date they were settled and what settled them, which is what
that looks like.

### One rule about the rules

**Every decision here is made on merits, and nothing is justified by the cost of
moving to it.** These products have one user, who is the person writing them,
and whose own data is disposable. So there are no migrations, no deprecation
paths, and no tolerating an old shape "during a transition": where a design is
right, it is adopted and the old one deleted in the same change. A convention
argued from what it would cost to adopt is not a convention, it is an excuse
with a table around it.

That condition will not hold forever, and this paragraph is what to re-read when
it stops. Two things are already outside it, and they are outside it for the
same reason.

The **`.obz` exchange format** — once a package reaches somebody's tablet it is
a file on a device nobody here controls, so `exchange/SPEC.md` keeps its
versioning discipline and its compatibility rules.

**A person's IndexedDB**, from the day a product is advertised. The sentence
above transfers to it without a word changed: a database in a carer's browser is
on a device nobody here controls, and nobody here can put back what an upgrade
drops from it. The disposable data this rule is written around is the author's
own; a child's communication board is not it, and *"you should have configured a
backup"* is not a sentence that can be said to the person who lost one. So a
schema change carries the data across or refuses to touch it — it does not clear
the stores and start again. vorlaut settled this on 2026-08-27 (ADR 0015: one
step per version, inside the `versionchange` transaction, or abort and leave the
database exactly as it was found), and bildhaft settled it identically the same
day (ADR 0001, with `docs/schema-upgrades.md` weighing the ways out). mitreden
keeps its Sammlungen the same way and has the same premise expiring.

Both are entries on a short list of exceptions, not arguments against the rule,
and the list is short on purpose: the reason either one is on it is a device
nobody here controls, so nothing gets on it by being merely inconvenient to
change. The rest of the paragraph stands. There are still no deprecation paths
and no tolerating an old shape "during a transition", the migration an upgrade
runs is a step that finishes rather than a compatibility mode that lingers, and
everything else internal is fair game.

---

## 1. The Sammlung

### 1.1 Identity is a UUID

`crypto.randomUUID()`, minted once, opaque, never derived from the name and
never re-derived.

**Why.** A key derived from a name has to answer three questions that a UUID
does not have: what happens when the name is edited, what happens when two names
reduce to the same key, and what happens when the reduction truncates mid-word.
mitreden answers all three — `normTag`, `freeKey`, and an idempotence rule
(`normTag(normTag(x)) === normTag(x)`) that every caller storing a key and later
looking it up silently depends on. That is real care spent on a problem that
only exists because the identity was made out of a mutable field. A UUID also
makes renaming free, which matters when the name is a live input (§1.6): a
derived key either goes stale on every keystroke or has to be deliberately
frozen, and both are worse than not deriving it.

**Diverging: nobody**, as of 2026-08-25. mitreden's key was `normTag(name)` and
it is `crypto.randomUUID()` now. The collision this section predicts was not
hypothetical there: `createCollection`, given a name, looked the derived key up
and handed back whatever it found, and an import names the Sammlung after the
file it came from — so two files whose names agreed for 24 characters produced
one Sammlung, and the second import's sentences went silently into the first
one's. That is the argument for this rule, and it is a better one than renaming
being free.

### 1.2 Which Sammlungen are open are persisted, in the app's own settings record

Not in `localStorage`, not in memory: in the same IndexedDB settings record as
every other preference.

**Why.** Coming back to the one you were in is the whole of what "open" means; a
Sammlung that has to be re-found on every visit is a filter, not a place. It
goes with the other preferences because a preference living in two stores is one
that gets restored by one of them and overwritten by the other — and because
`localStorage` is the wrong store for anything the rest of the state is not in:
it is synchronous, it is a different eviction policy, and it survives a database
being cleared, which means "start again from nothing" leaves a pointer to a
Sammlung that no longer exists.

**Diverging: nobody**, as of 2026-08-25. mitreden's `OPEN` was module state, so
every reload landed on whichever Sammlung happened to be first.

**And it is the set, not one of them.** This section was written in the singular
against a family where two products can only have one open, and mitreden can
have several — its rail multi-selects (§4.2, which is about the open set and not
about arity; corrected here 2026-08-25). Restoring one of
two would be worse than restoring none, because a person would read the second
as having been closed rather than as not having been restored.

### 1.3 The sidebar-collapse preference is persisted in the same place

**Why.** It is a choice about the shape of the window, which is not one to
re-make every visit; and having decided §1.2, a second answer for a second
preference is how a settings record stops being the settings.

**Diverging: nobody**, as of 2026-08-25. mitreden kept it in `localStorage`
under `mitreden.rail` and it is in the settings record now.

The language and the colour scheme are still in `localStorage` in all three, and
that is not this rule left half-done. Both have to be readable *before the first
paint* or the page shows the wrong answer and corrects itself, which rules out
the database the sentences live in. A sidebar arriving a frame late costs
nothing. The test is whether the preference is needed before the store can
answer, not which store is nicer.

vorlaut was named here for having no collapse at all. It has one, in the
settings record beside every other preference, and it arrived with the sidebar
this section describes. Another photograph — see the note at the top.

### 1.4 Ordering is last-edited first

`updatedAt` descending, so the Sammlung being worked on rises.

**Why.** Creation order answers a question nobody asks. What a sidebar is for is
getting back to what you were doing, and after a handful of Sammlungen creation
order reliably puts that at the bottom. It also gives `updatedAt` a reader,
which is what stops it being a field that is written and never used.

**Diverging: nobody**, as of 2026-08-25. mitreden ordered by creation and now
keeps an `updatedAt`.

**What moves it is the half worth stating.** A rename is the one edit nobody
actually does; what "last worked on" means is a sentence added, recorded or
corrected. So the stamp moves on those too — mitreden's storage bumps every
Sammlung a written or deleted sentence belongs to, in the same transaction.
Moving it on renames alone would have satisfied the rule as written and answered
nothing, while looking right.

vorlaut was named here too, and the entry was true the moment it was written:
this document audited a vorlaut that had one board, and one board has no order.
It grew a list the same afternoon — `updatedAt`, this rule, and a strictly
increasing stamp so that two writes inside one millisecond still have an order —
about an hour after the audit was filed. Left standing as long as it was because
a divergence list only means anything while somebody re-reads it against the
code.

### 1.5 A new Sammlung is named for the day, and the name is selected

`"Sammlung vom 24.08.2026"`, uniquified with ` (2)`; then focus the title input
**and select it**, so the first keystroke replaces the date.

**Why.** A new notebook gets a date. It is a true answer for the many Sammlungen
nobody will name, and it sorts and reads sensibly when there are several. The
selecting is the half that is easy to leave out and is the whole difference
between a suggestion and a thing that has to be deleted first: an unselected
default name is a small chore charged on every creation.

**Diverging: nobody**, as of 2026-08-25. vorlaut was named here for
`"Board 1"`, focused but not selected; it names for the day and selects, and did
so from the commit that gave it a list of Sammlungen to name at all — the same
one that spent §1.4's entry. It uniquifies by minting a fresh id rather than by
` (2)`, because two of its Sammlungen may genuinely share a name and the
identity is never the name (§1.1); what the rule is about is the suggestion, not
the uniqueness.

**bildhaft was doing neither half, and this line said nobody was.** Its
`handleNewCollection` created the Sammlung, repainted, and stopped — no focus,
and `select()` appeared nowhere in the product. So the invented name was a chore
to delete on every single creation, which is the exact cost the paragraph above
describes. Fixed 2026-08-25.

**And the reason nobody caught it is worth more than the fix.** Both other
products cover this, and both assert `toBeFocused()` and stop — which is the
test that passes against precisely this bug, because focus without selection is
indistinguishable from focus with it until somebody types. A rule with two
halves needs a test with two halves, and the honest one here is behavioural:
type a character and assert what the field ends up holding. bildhaft's new
`e2e/collections.spec.ts` does that; the other two still do not, and would not
notice if either of them lost `select()` tomorrow.

That is the same shape as §3.4's second call site: a check that stops at the
first thing it can see. There, one violation was found and the search ended;
here, one half of a rule is asserted and the other is assumed.

### 1.6 Renaming is typing in the title, never a dialog

The name in the work head **is** the field (`.title-input`): debounced while
typing, flushed on blur, Enter blurs.

**Why.** Renaming a thing you are looking at should be typing over its name. A
dialog for it invents a state nobody needs — the name typed and then abandoned —
and asks for two more decisions (where the entry point goes, what Cancel means)
that the field answers by not having them.

**Diverging: nobody.** All three agree, and arrived here separately.

### 1.7 Deleting asks through a `<dialog>` that names what goes

The question names the Sammlung **and counts what is inside it**; the confirm
button is labelled with the act — `"12 Zeilen löschen"`, not `"OK"`. Every other
way out of the dialog does nothing at all.

**Why.** A row in the sidebar shows a name, so the name alone does not say
whether three evenings' work is behind it — the count is the only thing in the
question that could change somebody's mind. And a button reading "OK" asks the
reader to hold what it refers to in their head; a button reading what it will do
cannot be misread. design.md §3.6 settles the wording; the count and the dialog
are this document's half.

**Diverging: nobody**, as of 2026-08-25 — and it had been true for some time
before anybody wrote it down here. mitreden moved to `confirmDialog` when it
took §5's dialog layer, and this line went on naming it for long enough to be
worth the note: a divergence list is only as good as the last time somebody read
it against the code.

### 1.8 A row in the sidebar carries a count

Name, then how many things are inside.

**Why.** It is the fact that tells two similarly named Sammlungen apart, and it
is what makes §1.7's count credible before the question is asked rather than a
number that appears for the first time at the moment of deletion. The argument
against it — that at the moment of reading a list the question is only *which*
one — is true of the first read and wrong from the second onwards.

**Diverging: nobody**, as of 2026-08-24. vorlaut was named here for drawing the
name alone, which reversed an earlier decision of its own; its rows carry the
count, and the count is what §1.7's question is asked with. All three draw it
through `@lautstark/design/collections` now (§5 5b), so it is one row rather
than three that could drift apart again.

### 1.9 There is always one

A thing being made always belongs to a Sammlung, so one always exists: the first
visit creates it, and deleting the last one creates the next.

**Why.** mitreden's `ensureCollection` puts it best — it removes a whole class
of question the interface would otherwise have to ask. Without it every path
that writes has to answer "where does this go" with no good answer, and the
empty state has to teach two things at once.

**Diverging: nobody.**

### 1.10 Import adds; it never replaces

A Sammlung arriving from a file joins the ones already here, with fresh ids
where the format carries none. Whole-library restore is the exception and is a
different act, behind its own question.

**Why.** The two acts are asked for in different words — "open this" and "put my
machine back" — and only one of them is destructive. Replacing on import makes
the file's contents and the library's contents mutually exclusive for no reason
anybody asked for: the person has both, and wanted both. The argument for
replacing is that merging has to decide what an arriving Sammlung and a stored
one with the same id *are*; that question is answered by not asking it — the
arriving one becomes a new Sammlung, and nothing stored is touched.

**Diverging: nobody**, as of 2026-08-25. vorlaut's `.obz` import replaced the
open Sammlung and now makes a new one, named after the file it came from.

---

## 2. Storage

### 2.1 IndexedDB through `idb`

`idb@^8`, a typed schema, real object stores with indexes — not one JSON array
under a key.

**Why.** Two things, and the second is the one that bites. A store per kind with
indexes is what makes "the sentences in this Sammlung" a query rather than a
filter over everything, and it is what makes a count cheap enough to put in a
row (§1.8); a JSON array under a key means every read is a whole-library read
and every write is a whole-library write. And the raw API has a trap that each
product otherwise learns separately: a transaction stays open only while
requests are outstanding on it, so awaiting anything that is not an IndexedDB
request — a digest, a fetch, a timer — commits it underneath code that believes
it is still inside one. `idb` does not remove the rule, but it is one place
where the rule is understood rather than three.

**Diverging: nobody**, as of 2026-08-24.

vorlaut moved on 2026-08-24, from hand-rolled request callbacks and a single
`content` store holding the registry as one record with every layout beside it
under a `layout:<id>` key. It has a store per Sammlung and a store per layout
now, and the index this rule asks for is on `updatedAt`, with the two readers
that make it worth having: §1.4's order is a walk from one end of it and the
next stamp is one cursor step to the other. The typed schema paid for itself
twice on the way in — a `StoreName` member named a store that was not in the
database, so any call using it would have thrown at run time, and `updatedAt`
was optional while being an index key, which does not mis-sort a record, it
leaves it out of the index. Neither is a thing a hand-rolled store could have
said. There was no migration and no carrying-across: the upgrade drops every
store it finds, which is the rule about the rules above.

mitreden moved the same day, and was the more interesting half: it had used
`idb` since the day its storage was written, so nothing about the library was
missing — the whole library simply sat in a `meta` store as two JSON arrays,
one under `phrases` and one under `collections`. It had the dependency it
declared and none of the indexes, which is the case this rule exists to name.
The membership index is the one that pays here, and it paid twice over at the
time: mitreden's arity was *many*, a sentence was in the morning Sammlung and
the nursery one at once, and that is precisely the shape a multiEntry index is
for and a filter over everything is worst at. **As of 2026-08-25 it is an
ordinary index on one field** — arity went to one (§4.1), and the version 4
upgrade replaced the multiEntry index with a plain one. What this rule is about
survives the change unaltered: the lookup is an index, not a scan of the whole
library. The other
reader is §1.8's count, which had meant loading every sentence to tally.

Its storage layer also carries the answer to a question the rule does not ask
and every adopter will meet: an index key has to be *in* the record, and the
two things mitreden sorts and looks up by — the normalised text, and the order
the Sammlungen were made in — were not fields the program had. They live in the
stored record and are stripped on the way out, so the types above the storage
layer are unchanged and no Sicherung carries them. That last part is worth
copying rather than the mechanism: a bookkeeping field that leaks is a field
nobody meant to publish, sitting in a file somebody keeps for years.

### 2.2 Every write that changes what a Sicherung holds says so, at the write

One `touched()` notifier next to the writes, not at the call sites.

**Why.** The alternative fails silently and identically in all three: somebody
adds the thirteenth mutator next year, having never heard of the backup, nothing
goes red, and a child's talker quietly stops being saved. Putting the notifier
at the writes makes the rule local to the thing it is about — a new mutator is
in the same file as the line that says what a mutator does.

**Diverging: nobody.**

### 2.3 What a Sicherung carries, and what it must not

Everything irreplaceable, and nothing derived, credentialled or licensed: never
an API key, never a path into a licensed collection or a count of what is in it,
never output that a rebuild would reproduce.

**Why.** A chosen folder is very likely inside a sync client, so what goes in it
leaves the machine — to somebody's cloud, then to every device sharing the
folder. A key there is a paid credential handed to whoever has the folder, and
anything derived from a per-person licensed collection is that licence leaving
with it. The list of what counts as derived is per product; the rule is not.

**Diverging: nobody.**

---

## 3. The page, and its plumbing

### 3.1 The page is a sidebar shell

Sammlungen down the side, the open one in the middle. Below roughly 820px the
sidebar becomes a layer over the work with a scrim, rather than a column beside
it; on a desktop it collapses and remembers (§1.3).

**Why.** All three arrived at it independently, which is weak evidence on its
own and strong evidence when the rows, the counts and the button underneath them
match too. What it buys is that the three open looking like one application, and
that the level above the work — which is the level people lose track of — is
always on screen and always in the same place.

design.md §4.4 listed the navigation shell as explicitly *not* shared until
2026-08-24. That line was written when two products had independently invented a
sidebar and it read as a coincidence; three is not a coincidence, and "not
shared" had come to describe three copies rather than a freedom anybody was
using.

**And the narrow screen is part of the rule, not a footnote to it.** This
section said "below roughly 820px" from the day it was written, and the
divergence line under it said *on having one* — a hedge that quietly scoped the
audit to whether a sidebar existed and left the breakpoint, the layer and the
scrim unexamined. Two products broke at 820px into a drawer over a scrim; the
third became a row across the top of the work at 620px, and nothing in this
document said so, because nothing had asked.

The row was not a lapse. It was argued in the stylesheet, and its argument —
that hiding the list would strand somebody on whichever Sammlung they opened on
— is true, and is not an argument for a row: a drawer answers it too. What the
row cost was measurable, and measuring it is what settled this: 234px of an
812px phone was furniture before the work began. A layer costs nothing until it
is asked for.

Three things go with the layer, and the third is the one that is easy to leave
out. The `‹` that collapses a column is hidden, because down there there is no
column. The remembered collapse (§1.3) must be *ignored*, not consulted:
otherwise a sidebar put away on a laptop arrives on the phone as a drawer that
cannot be opened — `display: none` beats the open state, and the `☰` does
nothing. And choosing a Sammlung dismisses the layer, because it is in the way
of the thing that was just asked for.

**Diverging: nobody**, as of 2026-08-25 — on having one, and now on what it does
when the window is narrow.

### 3.2 Einstellungen is at the foot of the sidebar

**Why — and this is the one rule here that is arbitrary.** mitreden's reasoning
for a `⚙` beside the title is good and written down: beside the title is where a
page-wide setting belongs, not down at the list, which would suggest it changes
something about the list. bildhaft's placement is deliberate too. Neither is
wrong; what is wrong is three products with two answers, and a document that
records the better argument and leaves the split standing has done nothing.

The foot wins because a sidebar that ends in the way out of the page reads the
same in all three, and because the objection it has to answer is answered by the
separator and the gap already above it.

**And §3.10 takes the objection away rather than paying for it.** mitreden's
argument was that a settings entry at the foot of the list suggests it changes
something about the list. In vorlaut today it does: that sheet holds the open
Sammlung's voice and the language the built device shows its own menu in, so
somebody who read the entry as belonging to the list would have read it
correctly. That is not a cost of the placement, it is two controls in the wrong
sheet — and §3.10 is what moves them. Once they have moved, nothing behind the
entry answers differently from one Sammlung to the next and the objection has
nothing left to point at. One sentence was carrying two arguments, about where
the entry sits and about what is behind it; separating them is what settles
this section, and it settles it *for* the foot.

**Diverging: nobody**, as of 2026-08-25. mitreden's `⚙` is at the foot of its
rail. Another line that had been spent before it was read — the same lesson as
§1.7.

### 3.3 The work head is one row

`title-input · count · the product's one whole-Sammlung action · ⋯`

bildhaft puts *Drucken* in the third slot, mitreden *Herunterladen*, vorlaut
*Aufs Gerät übertragen*. The slot is shared; the verb is the product's.

**Why.** It puts the name, the size and the acts on the thing next to each
other and next to the thing itself. An action on the whole Sammlung that lives
in the page header instead is one the reader has to connect to its object by
inference — and in a page that can switch Sammlung, that inference is exactly
the one that goes wrong.

**Diverging: nobody**, as of 2026-08-24. vorlaut's transfer button was in the
page header when this was written; it now sits in the work head's third slot,
which is also where its device preview went, and there is no page header left
for it to sit in — §3.1's rule that the topbar is hidden on desktop took the
header away, and the two acts had nowhere else to go.

### 3.4 Dialogs are native `<dialog>` with `showModal()`

No `window.confirm`, no `window.prompt`, no hand-built overlay. The platform
gives the top layer, the focus trap, the inert background and Escape; what a
product adds is dismissal by pressing outside, because `::backdrop` is a
pseudo-element and takes no clicks.

**Why.** The hand-built version traps nothing — Tab walks out of the sheet and
into the list behind it — and a native prompt is drawn in the browser's own
chrome, which no token reaches, so it is the one surface in the product that
cannot follow the scheme. design.md §2 records both.

**What the platform gives, and what a reader would not learn from this page.**
`showModal()` is doing more than centring a box: it puts the dialog in the top
layer, makes everything behind it inert, traps Tab inside it, and closes on
Escape. That is the whole reason the rule is "use the native element" rather
than "trap focus carefully" — none of it has to be remembered, and a hand-built
overlay gets none of it. `@lautstark/design/dialog` adds the two the platform
does not: dismissal by pressing outside, because `::backdrop` is a pseudo-element
and takes no clicks, and focus landing on **cancel** rather than on whatever
`showModal()` would have found first, so that the default target of a confirm is
never the destructive one.

**One rule about the promise, learned the hard way:** a confirm resolves from
the buttons, with a `settled` guard, and uses the `close` event only for the
dismissal paths. Resolving from `close` alone is tidier and hangs forever on any
host that closes the dialog without firing it — the caller waits for the life of
the page, and what the person sees is a button that did nothing.

**Diverging: nobody**, as of 2026-08-25. mitreden had a native `confirm()` for
destructive acts and a native `prompt()` for editing; it has neither now, and
there is no `window.confirm`, `window.prompt` or `window.alert` left in any of
the three.

**Amended 2026-09-17, and it had been false for a while.** The rule about the
promise above — resolve from the buttons with a `settled` guard, use `close`
only for the dismissal paths — was being broken by mitreden's Anybook export,
which settled from `close` alone and carried two comments arguing that one exit
for every way out was the tidier shape. It is the shape this section already
says hangs forever on a host that closes a dialog without firing the event. It
was fixed while the sheet moved to the shared frame; the line is true again, and
it is worth noticing that the divergence arrived *after* this line was written
rather than before it, which is the failure mode the top of this document calls
a line spent before it was read.

vorlaut was recorded here as compliant and was not. Its set delete asked
through `window.confirm` — one call site, in `src/editor-diy/editor.ts`, left
behind when the rest of the product moved to `confirmDialog` — so the one
surface in the family that no token reaches was still being drawn in the
product this line said had nothing to fix. It failed §1.7 twice on the way:
the question named the set and counted nothing inside it, which is the only
fact in it that could change somebody's mind, and the confirming button said
"OK". It is a `<dialog>` now, as of 2026-08-25, counting the keys with
something on them rather than the four slots, which are always four. Left
standing as long as it was for the reason §1.4 gives — a divergence list only
means anything while somebody re-reads it against the code, and a line saying
somebody complies is the one nobody thinks to re-read.

**And there was a second one, which is the more useful half of the story.** A
later sweep found `window.confirm` still on vorlaut's whole-library restore, in
`src/shell/settings.ts` — the act that replaces every Sammlung in the browser,
asked in the browser's own chrome with "Fortfahren?" and naming none of what it
would take. It failed §1.7 the same way the set delete did: a person with one
Sammlung and a person with nine got the same sentence, when the number is the
only thing in the question that could change a mind. It is a `<dialog>` that
counts, as of 2026-08-25.

Two call sites, two audits, and **each audit found one and stopped**. That is
worth naming, because it is not the same mistake as a stale line: finding a
violation feels like the answer to "does this rule hold?", and the sweep ends
there. The first hit is not the last one — grep the whole family, read every
hit, and only then write the line.

The claim that was wrong here was mine to begin with: "there is no
`window.confirm`, `window.prompt` or `window.alert` left in any of the three"
was written after checking *one* of the three, because the divergence line above
it named only that one. A line can be stale, which the top of this document
covers. It can also be **wrong on the day it is written**, which nothing here
covered until now, and it is the more expensive kind: a stale line was true once
and gets re-checked eventually, while a line that was never true reads as
settled and is the last place anybody looks.

### 3.5 One settings panel is open at a time

The settings sheet is a column of folded `<details class="panel">`, each with
its state in its own heading. They are one exclusive group: opening one closes
the rest.

**Why.** The state in the heading is the whole reason the panels are folded —
which voice, whether Azure has a key, which folder is connected — and it is
readable at a glance only while the column is a list of headings. Left
independent, a sheet of nine panels becomes a scroll through everything
anybody has ever opened, and a person looking for one setting reads past four
they are not interested in.

**How.** `name="settings"` on every `<details>` in the sheet. A named group is
the platform's own accordion — it behaves like a radio group — so this is an
attribute rather than a script, in the same spirit as `showModal()` doing the
focus trap. A browser too old for it degrades to independent panels, which is
where all three were anyway.

**Diverging: nobody**, as of 2026-08-24. vorlaut had it; mitreden and bildhaft
adopted it the same day, one attribute each — five characters of markup in
mitreden's `index.html`, one `attrs` entry in the builder bildhaft makes its
panels with. All three carry a test that opens a second panel and asserts the
first closed, because nothing else in a suite references an attribute like this
one and a green suite is what let two of them go without it for so long.

### 3.6 The overflow menu is `⋯`, and it holds what belongs to the whole Sammlung

Anchored to its trigger, `role="menu"`, focus moves into it on open and returns
to the trigger on Escape or on choosing. Contents, in order: export, then
whatever this Sammlung is itself set to, then delete, marked destructive.

**Why.** What applies to a Sammlung as a whole — the acts on it, and what it is
set to — is rare enough that none of it earns a permanent button, and
consequential enough that none of it should be hard to find. A menu beside the
name is where both belong, and for one reason rather than two: each is answered
by *which* Sammlung the menu is beside, which is §3.10's test read off the page
instead of out of a store. design.md §3.6 settles the glyph.

**Amended 2026-08-25: settings as well as acts, and the heading with them.**
This section said *acts* alone from the day it was written, and a settings
surface is not one — read strictly, what is true of one particular Sammlung had
nowhere on the page to be, which is how it ends up in the app's sheet instead
(§3.10). vorlaut's tablet editor has been stretching the sentence for as long
as it has existed and the document never noticed: `collectionMenuExtras()`
hands the shell a *Raster* card from `editor-app/editor.ts` — grid size, the
shared first column, the colour of a word class — and the card's own note says
why it belongs to the Sammlung and not to the page, because a key that lies in
the same place on every page is a fact about the whole layout. That was right,
and it is the shape the rest of it takes. So the menu holds what a Sammlung
*is* as well as what can be done to it, and the ordering above is what keeps
the two legible: the exports first, the settings under them, the delete last
wherever it appears.

**The keyboard contract, which no product implements and all three have.** A
menu is not a `<div>` of buttons that happens to be visible: `@lautstark/design/menu`
moves focus into the list on open, walks it with the arrows and Home/End,
returns focus to the trigger on Escape or on choosing, and claims Escape at
capture — so a menu inside a dialog closes the menu on the first press and the
dialog on the second, rather than both at once. A disabled item is skipped
rather than landed on, which is the difference between "the first item" and
"the first enabled item" in a menu whose export is disabled while the Sammlung
is empty.

It is written here rather than left to the package because the package is what
makes it true today, and a fourth product hand-rolling a menu would pass review
looking correct. The behaviour is the convention; the package is how it is kept.

**Diverging: nobody**, as of 2026-08-27, on the glyph or the contents. vorlaut
kept its export in a settings panel; everything it writes is in the `⋯` now,
above the delete. A talker Sammlung has four entries there — the document, the
app package, the device's own `.obz`, and the build written into a folder — and
a tablet Sammlung has the one act that is its own, the app package. The settings
panel holds only the way *in*: importing is not an act on one particular
Sammlung.

**The third one is closed, and not by anyone arguing it.** This section carried
an open question from 2026-08-25. The sweep for §3.10 had found vorlaut's
*Gerät* panel writing the open Sammlung's build into a folder — an act on one
particular Sammlung, sitting in a sheet — and it was named here rather than
counted as a divergence, because its own note says it exists for the machine
where the cable is not working, and an act whose whole purpose is that the
ordinary route has failed is a poor test of a rule about where the ordinary
route lives.

The panel is gone. `editor-diy/folder_build.ts` registers the folder write
through `collectionMenuExtras()`, so it is an entry in the `⋯` like the three
beside it, and what is still called *Gerät* in vorlaut is a row in the transfer
sheet naming which talker is about to be written to — a summary of what the
press will do, not a thing to press. Nothing that acts on one particular
Sammlung is left in a sheet of the app's own.

The exception was never argued to a conclusion; it stopped existing when the
screen around it was rebuilt for other reasons. That is the ordinary fate of
one, and the reason to write it down rather than resolve it in silence: it had
somewhere to be found when the ground moved under it.

**Amendment, 2026-08-29: the act a setting implies belongs beside the setting,
not in the menu above it.** mitreden's `⋯` carried a fourth item, *Sammlung neu
aufnehmen*, above the export. It was there because a Sammlung's voice can be
changed and its recordings then no longer match it — and the settings sheet
where that change is made ended its own cost line by naming this menu item and
asking you to go and press it. A setting that cannot finish its own job is the
symptom; two trips through the same menu is the cost.

The act moved into the sheet, as a button under the voice list carrying the
count of what it would speak. vorlaut is the precedent and had already argued
it: its Sammlung sheet holds a ▶ that speaks one line, a re-grant for a sleeping
METACOM folder, and the tablet grid's *Verkleinern* — each a button **inside the
panel whose value it acts on**, each **named for what the press does** rather
than saying *Speichern*, and the last two **drawn from state**, present or live
only when the press would do something. A Save on the dialog is what that shape
exists to avoid, because it would make the panels that apply live lie about when
they take effect.

**So the menu is three items in both products**: export, what this Sammlung is
set to, delete. That is the order above, unchanged — what the amendment removes
is the idea that an act *implied by a setting* is a fourth kind of thing
belonging beside them. It belongs where the setting is.

**The test.** If the item's label would have to name a state to be honest —
mitreden's item was permanently present and most often answered *„Alles hier
ist schon in der Stimme der Sammlung aufgenommen"* — it is not a menu item. A
menu is a list of things you can do; an entry whose common outcome is a
sentence explaining that it did nothing is a heading pretending to be a verb.
Whether anything is outstanding is a matter for the place that shows the state,
which in mitreden is the work head: *„3 Sätze, 2 offen"*.

**Diverging: nobody**, as of 2026-08-29. vorlaut has no re-record at all — it
stores no clips and re-speaks everything on export — so the rule reaches it only
through the shape it already had. bildhaft has no recorded audio either.

### 3.7 A folder the browser has taken access to is a warning, not a note

Two different things in this family hand a product a folder: `@lautstark/sicherung`
for the backup, `@lautstark/bildquelle` for a licensed symbol collection. Both
store a handle, and both meet the same state — **the handle is still there and
the browser has withdrawn the permission on it.** Chromium does this between
visits; it is ordinary, and it is not an error.

It is still the state in which *the thing is not working*: nothing is being
backed up, or no symbol resolves. So it is drawn as a warning
(`components.css`'s `.notice.bad`), never as another line of grey prose beside
the descriptive ones, and it says three things in this order:

1. **What is true** — the folder is remembered, nothing has been lost.
2. **What the browser did** — it reset access, and it does that between visits.
   Without this the message reads as the product having mislaid something.
3. **What one press does** — re-confirms the stored handle. No re-picking. The
   button takes `requestPermission()` on what is stored and only falls back to
   a picker when there is nothing stored.

And the heading above it carries a *state* — "Zugriff bestätigen" — not the
instruction. A summary is one line and truncates; design.md §2 settles that a
heading says what a section is set to.

**Diverging: nobody**, as of 2026-08-24. All five surfaces draw it.

**And the rule is not what holds it.** A rule that five surfaces have to
remember is a rule four of them will forget — that is what happened here, and it
is what happened to two of design.md's decisions before that. What holds it is
that the packages answer the question:

- `@lautstark/sicherung/ui` v1.2.0 — `needsAttention(status)`, beside the
  `actionsFor()` that already said *what to offer* in each state. True for
  `needs-permission` and `failed`: the two where nothing is being written and
  nothing resumes by itself. `off` is false, because nobody has chosen a folder
  and nothing is owed.
- `@lautstark/bildquelle` v1.5.0 — the same name over its own status. True for
  `permission-needed` and `error`; false for `no-folder`, which is somebody who
  has not set METACOM up and may never want to, and false for `loading`, which
  ends on its own.

So a product draws the warning by *reading* rather than by *judging*, and a
sixth surface gets it right by construction. What stays with the product is the
words, because two of the three are bilingual and the third is German by
policy — and the sentence has to cover the three things above, in that order.

Both packages carry a test that anything needing attention also offers something
to press. A panel that says something is wrong and hands nobody a button is the
failure the pair exists to make impossible.

**And it is said on the page, not only in settings** (2026-12-02). The warning
above lived inside the settings sheet, beside each folder's panel. After a
reload one household saw an old board and no pictures, reloaded several times,
and never found the sentence that said why: it was behind the gear. So every
product also mounts `@lautstark/sicherung/svelte/FolderAccess` on its main
screen. It reads one *gate* per folder — `ablageGate()` from sicherung for the
data, `metacomGate()` from bildquelle for the symbols — and draws nothing while
none of them waits. While one does, it draws `.notice.bad.access` with the
three sentences above and one button, and that one press asks the browser for
**every** waiting folder at once: the requests are all started inside the
click, because each needs the gesture and a second click is the thing nobody
finds. It also names the browser's own choice to make, „Bei jedem Besuch
zulassen“, because that is what stops the question coming back. After a grant
the product pulls from the folder and redraws, so what is on screen is the
folder's newest state rather than the copy that was showing.

### 3.8 What the page reports, it reports out loud

A live region is `role="status"` — which is `aria-live="polite"` — and it is
**in the tree from the first paint, never hidden and never removed**. What
changes is what is *inside* it.

**One for outcomes, and one more for each context that cannot reach it.** The
outcome region is the page's single answer to "what just happened": what
succeeded, what failed, how many arrived, and every act that reports one writes
there. Two things earn a second region, and both for the same reason — the first
one is unreachable, not merely inconvenient:

- **A condition**, something true for a while and drawn while it lasts, like a
  source that cannot be read. It is not an outcome, and sharing one region means
  each overwrites the other. bildhaft has this: a toast and the host its banners
  are drawn into.
- **A modal.** `showModal()` makes everything behind it inert, so the page's own
  status line is not somewhere a reader can be told anything while a sheet is
  open. A dialog that reports an outcome of its own needs its own region.
  mitreden has this: the Azure probe line, which answers "does this key work?"
  inside the settings sheet.

Beyond those two, no. A region per message is how this goes wrong, and it goes
wrong in the way below rather than by being noisy: three regions that each
arrive with their text announce nothing at all, three times.

**Why.** A live region announces a *change* in something the reader was already
watching. It follows that the two natural ways to write one both produce
silence, and neither of them looks wrong:

- **Setting the text and then inserting the node.** The region arrives already
  carrying its message, so there is no change to notice.
- **Toggling it with `[hidden]`, or removing it between messages.** It leaves
  the accessibility tree and re-enters carrying the next one, which is the first
  case again, once per message.

The words are on screen and correct the whole time. Nothing goes red, no
screenshot differs, and no ordinary test touches it — an assertion on the text
passes identically either way, because the text *is* there. That is why this is
a written rule rather than a thing careful people get right: all three products
built the region, and all three built it one of these two ways.

**How it is held.** Each product carries an `e2e/announce.spec.ts` asserting the
two properties the mechanism actually needs — that the region is present and
empty *before* any message, and that after one it is still **the same element**
rather than a fresh node in its place. A test that only asserts the text is the
test that let this through three times.

For a condition region the second property is about the *contents*: the banner
lands inside the host rather than in place of it, and the host keeps its role.
And the banners themselves carry no role — a region nested inside a region
announces twice, which is the failure on the other side of this one.

**And empty, it has to cost nothing**, or the next person removes it again for
the reason bildhaft had. mitreden's and vorlaut's are inline elements with no
content, so they take no room by construction. A styled container does not:
`components.css` gives `.toast` a fill and a padding, so an empty one is a bare
pill at the foot of the screen. The answer is to strip the paint from the empty
state (`.toast:empty`), never to take the node out.

`components.css` also carries `.toast[hidden] { display: none }`, which is the
second bullet above written into the shared package. It is there for a real
reason — an author `display` rule beats the browser's own `[hidden]`, so the
file that takes the attribute's meaning away has to give it back — but the
attribute must not be used on the region itself.

**Diverging: nobody**, as of 2026-08-25 — after a second pass, and the second
pass is the point. mitreden and vorlaut each met this and each fixed it. bildhaft's toast set its text, appended the node, and removed it
again 3.2 seconds later, so every acknowledgement the product made — an
exported Sammlung, a saved picture, a failed import, "Alle Daten gelöscht" —
was silent until this rule was written. Its banner host had the same defect one
floor down and was found by fixing the toast: the same file, the same shape, and
still not noticed until somebody went looking for the second instance of a bug
they had just fixed. Two regions in one product is what this section allows;
neither of them announcing is what it is against.

mitreden's probe line was the third instance, and it was found the same way as
the second — by re-reading a line that said nobody diverges. It was toggled with
`probe.hidden = !azure`, so with no key stored the region left the tree and came
back carrying its next message. It very nearly did not matter: the answer
arrives from a promise, so by then the region was visible and empty and the
change was noticed, and only the synchronous "asking …" was lost. Being right by
timing rather than by construction is exactly what this rule exists to replace,
and it is why the fix is to empty the text rather than to keep the toggle and
argue that it works. That it survived longest in the product
whose users are the reason the family exists is the argument for the rule
living here rather than in three commit messages.

### 3.9 An import graph is not a dependency graph

A test that reads the imports proves one kind of dependency, and it is not the
kind that usually crosses a boundary. Element ids, text keys and event
subscriptions are dependencies written as strings, and no module graph contains
them. So what holds those is not a test at all, it is lifecycle: **a
component's markup is mounted with the component and lives only while it is on
screen**, so a reference into it from somewhere that has no business holding one
throws the first time it is used instead of quietly resolving forever.

**Why.** vorlaut carries `tests/unit/layers.test.ts`, and it is a good test: it
holds that nothing outside an editor's directory may import out of one, and it
exists because three shell modules — the save loop, the symbol picker and the
voices — had each reached for one editor's renderer, one line each, and each of
those lines made the shell unable to draw anything else. Then a second editor
was written, which is the event the test was put there for, and five couplings
between the shell and the first editor came out of the work. Not one of them was
an import:

- `core/save.ts` reaching for `$("releaseBtn")` inside `load()` — a button only
  the DIY editor mounts, named from a shell module.
- the function that verifies a save, shaped around one editor's layout, so that
  it compared `{"sets":[]}` for every tablet Sammlung and was satisfied.
- the sidebar counting what is inside every Sammlung with whichever editor
  happened to be installed.
- the composition root naming one editor at module level.
- a subscription to a shell notifier that outlived the markup it wrote into —
  found by running the page, not by reading it.

The file was green through all five and would be green through the next five.
That is not a defect in it; it is the distance between what it asserts and what
it gets read as. A test that names a boundary is taken to be holding the
boundary, and that is the specific way this one costs something — the seam
looked watched, so nobody went and looked at it.

**What to do about it is not a cleverer test.** A string coupling can be
approximated by pattern-matching and never decided, and each cleverer version
buys one more pattern at the price of a reader believing the rest are covered.
The answer is the lifecycle above: vorlaut's `core/editor.ts` puts an editor's
markup on the page when a Sammlung that needs it is opened and takes it off
again, so a shell module reaching for another editor's element throws on the
first Sammlung that uses it rather than on some later one, and a listener that
outlives its own markup becomes a teardown the mount can ask for. That turns an
invisible coupling into a loud one, which is the most a structure can do about a
dependency written as a string.

**Diverging: mitreden**, on the mitigation rather than on the test. Its page is
one `index.html` carrying fifty-odd ids, all of them present from the first
paint to the last, and `el()` throws only on an id that was never there — so an
element reached for from the wrong layer resolves every time, for as long as the
markup is one file, and nothing in the product can tell the difference between a
reference that belongs and one that does not. bildhaft's sidebar is the shape
this asks for: props in, node out (§5, #5). Neither of them has a second
implementation of anything for a layers test to guard yet, which is the point —
this is the rule for the day one of them does, and the couplings it is about are
the ones that would be in place before that day arrives.

### 3.10 A setting of the app is not a setting of whatever is open

Three products disagreed about where a setting belongs, one product at a time,
and the disagreement had one shape each time: a control that looks like a
preference but edits the thing you happen to have open.

The worked example is vorlaut's voice. `chooseVoice()` in `src/shell/voices.ts`
is `state.layout.voice = id` and then `await save()`, and what it writes is the
**open Sammlung's** `layout.json` — every recording in that Sammlung is spoken
again on the next release, which the hint under the list says out loud. It sits
in the sheet at the foot of the sidebar (§3.2), between the colour scheme and
the Azure key. Open a different Sammlung, reopen the sheet, and the panel shows
a different answer, because it is reading a different file.

That is the test, and it is worth stating as a test rather than as a list of
which settings go where:

> **Does this setting's answer change when a different thing is selected? If it
> does, it is not a setting of the app.**

From which:

- **The app's settings hold defaults for the next thing made.** They apply
  forward and never reach back. mitreden is still the worked case, one level up
  from where this was written: `settings.voice` is the voice the next
  *Sammlung* is made with — `createCollection` copies it in at creation, and
  `saveVoice` writes the settings record and nothing else — so changing it
  leaves every Sammlung that already exists recording in the voice it was given.
  Only an explicit *record again* moves what has been made, which is somebody
  pressing a button rather than a preference reaching backwards. **Corrected
  2026-08-25:** this said the next *sentence*, and quoted `build()` recording
  each one with `item.voice ?? voiceId`. The voice moved to the Sammlung
  (§4.1, mitreden `e5a6449`) and `build()` now asks a sentence's Sammlung which
  voice it records in. What the bullet claims did not move; the level the
  default lands on did.
- **A thing holds what is true of that thing**, reachable from its own `⋯`
  (§3.6). Which thing that is differs per product, and this rule will not say
  which: naming one would settle another product's model from here.
  **Corrected 2026-08-25.** The reason given used to be §4.1 — "the thing that
  gets recorded carries its own", and naming the Sammlung as owner "would
  settle arity from the wrong end". mitreden then named the Sammlung as the
  owner of the voice, and its arity followed it (§4.1). The caution was right
  and its reason was backwards: ownership is a fact about the model, and arity
  is downstream of it rather than a constraint on it.
- **Within one thing there is one voice and one symbol source** — "one thing"
  being the level that product records at. In vorlaut that is the whole
  Sammlung, because a Sammlung there *is* a layout: a child's device speaking in
  three voices is a defect, and `exchange/SPEC.md` §5.1 lets a package declare
  exactly one symbol collection. **In mitreden it is the Sammlung too, as of
  2026-08-25**, where it used to be the sentence: a Sammlung records in one
  voice, and each sentence keeps a note of the voice it was actually recorded in
  so that staleness stays decidable. That note is a record, not a second answer
  to the same question — `build()` alone writes it.
- **A setting that changes only what you see, and nothing you made, is exempt.**
  bildhaft's active symbol provider is the case. A slot stores a concept key and
  a choice *per provider*, overrides are keyed `${provider}:${token}`, and the
  picture is resolved at render time — so switching source redraws the page and
  disturbs nothing that was made, and switching back finds every manual
  correction still there. A view setting is not a content setting.

**Where the three stand**, in §4's shape. Only one of the three positions is
forced:

- **vorlaut: forced, and it is the one carrying the obligation.** It alone
  *bakes* symbols into a file that leaves the machine. The DIY talker ships no
  symbol library and a tablet package has to open on a device that never heard
  of METACOM, so §5.1 is vorlaut's to keep — and `symbolSource()` in
  `src/data/app_package.ts` keeps it, deriving the source from what the keys
  actually reference and refusing a Sammlung that draws on two rather than
  picking a winner. The voice is the same shape: what leaves is audio, already
  spoken, so the choice has to belong to the thing it will be baked into.
- **bildhaft: not forced, and deliberately the other way.** It references and
  resolves, and its export notice promises what that buys — the file "kann
  unabhängig davon geteilt werden, welche Symbolsammlung die Empfängerin oder
  der Empfänger besitzt". The per-provider choice and the per-provider override
  key are what make that true rather than hopeful: nothing in an exported file
  names one library as *the* answer, so there is nothing for a per-Sammlung
  symbol setting to be.
- **mitreden: already there, and that is a choice too.** Nothing forces
  `settings.voice` to be forward-only. It is forward-only because a recording is
  a thing that was made, and the button that re-speaks the library is where
  changing your mind about the whole of it belongs. A Sammlung's own voice has
  no editing surface yet — `createCollection` takes one and nothing in the
  interface changes it afterwards (read 2026-08-25). When it gets one it belongs
  on the `⋯` beside the name (§3.6) and not in the settings sheet, where a
  control answering differently per Sammlung is exactly the divergence below.

**Diverging: nobody**, as of 2026-08-27. vorlaut was the one, on 2026-08-25, on
two panels of one sheet: the voice (`state.layout.voice`) and the language the
built device shows its own menu in (`state.layout.language`) were both written
from the settings sheet at the foot of the sidebar and both landed in the open
Sammlung's layout — the second under a comment that already said it "is
different from one Sammlung to the next", which is this section's test written
out in the template that failed it.

It is fixed, and not by the move this paragraph prescribed. Both are still
panels rather than menu entries. What changed is the door: they are in a
Sammlung sheet now, opened from the `⋯` beside the name (§3.6), with the tablet
editor's *Raster* card and the per-Sammlung symbol source that has since joined
them. Reading that back as a correction to the rule rather than to the product:
this section's test is about what a control answers to, not about what shape it
takes. A panel whose answer changes when a different row in the sidebar is
selected is not a setting of the app — and it stops being one the moment it is
reached from the row rather than from the app, without having to stop being a
panel.

**Diverging: nobody else**, read against the code the same day rather than
inferred from vorlaut — §3.4's lesson about an audit that stops at its first
hit. mitreden's five panels and bildhaft's five are about the installation
throughout. bildhaft's print settings are the near miss and they pass rather
than escape: they live in `AppSettings`, they are the same for every Sammlung,
and they put nothing on a sentence.

### 3.11 Sprache is the first panel, and the only one open on arrival

Every settings sheet in the family is a column of folded panels (§3.5). One of
them opens with the sheet, and it is always the language.

**Why.** Somebody who cannot read the page is exactly who reaches for this
panel, and every other heading in the sheet is written in the language they
have just told us they cannot read. Its own options are the exception: all
three products name them `Deutsch` and `English` rather than translating them,
so they say the same thing whichever language the rest of the sheet is in. A
folded column with the language third or fifth asks that reader to find the way
out by guessing at headings.

That also settles which panel opens, which the three had answered three ways.
It is a choice about what somebody most needs on arrival, and *the setting you
need in order to use anything at all* beats *the setting you use most often* —
which is what mitreden's open voice panel was, and bildhaft's nothing-open was
the same question left unanswered.

**Only one.** §3.5's whole argument is that the folded headings carry their
state and are read at a glance; a second panel open spends that for a second
time and the column stops being scannable.

**The rest of the order** is what two of the three already had and the third now
does: the panels about this product's own subject, then Erscheinungsbild, then
Daten last. Nothing turns on it beyond the sheet reading the same way in all
three.

**Diverging: nobody**, as of 2026-08-29. vorlaut had it and said why in its
markup; mitreden had written half the argument — its language control carries a
deliberately bilingual accessible name "because somebody who cannot read the
page is exactly who reaches for this" — and then placed the panel third behind
two headings that reader cannot read either. bildhaft was fifth of seven with
nothing open. Both moved the same day. Another line that had been spent before
it was read, which is §1.7 and §3.2's lesson for the third time.

---

### 3.12 Erasing everything is a panel, not a heading inside another one

**The rule.** The control that destroys all of a product's data is a settings
panel of its own, last in the column. It is never a subheading inside the panel
about backups, and the panel about backups is called Sicherung rather than
Daten.

**Why.** „Daten" is a category, not a subject, and a category will take
anything filed under it. Both mitreden and bildhaft ended up with a section
that held two acts with nothing in common but the noun: making a copy of your
work, and destroying it. The reset sat at the bottom of that section under an
`<h3>` — a second heading level doing the job §3.5 gives to a panel, and the
one irreversible control in the sheet reachable only by opening the section
somebody came to for a backup.

The scannability argument in §3.5 settles it. If the folded headings are the
list of what this product can be told to do, then *Alles löschen* belongs in
that list. A person who wants it should not have to guess which other section
it is nested under, and a person who does not want it should not meet it by
opening a section about something else.

**Why last.** For the same reason §3.6 puts a Sammlung's delete at the foot of
its menu: an irreversible act is not reached on the way to anything else.

**What „Sicherung" fixes on the way.** With one subject left in it, the panel
can be named for that subject. Both products opened it with a bold
„Sicherung." in front of the first sentence — a lead that made sense under a
category heading and reads as the same word twice under this one. Both leads
went with the split.

**Diverging: nobody**, as of 2026-08-29. vorlaut never had a reset in its Daten
panel, so this is the other two arriving where it already was — the third time
in this document that vorlaut turns out to have been the model (§3.10, §3.11).

---

## 4. Differences that are correct

Do not converge these. Each follows from what the product holds.

### 4.1 Arity — how many Sammlungen a thing can be in

**Settled: per product, not a house style. All three currently answer one.**

That the three answers agree is not the rule and does not become one. The rule
is that the question was put to three models and answered three times
separately, which is why mitreden could change its answer on 2026-08-25 without
bildhaft or vorlaut being consulted or moved. A fourth product holding something
a sentence could be in two of would say *many* here and be right.

- **mitreden: one. Amended 2026-08-25** (mitreden `e5a6449`, read against
  `src/core/types.ts` and `src/db/repo.ts` the same day). This said *many* — a
  sentence in the morning Sammlung and in the nursery one, with one recording
  behind both — and the recording is what overturned it. The voice moved from
  the sentence to the Sammlung: a Sammlung records in one voice, so a sentence
  in two of them has two answers to which voice records it and no way to choose
  between them. `Phrase.collection` is one id, or none. The morning sentence and
  the nursery one are two sentences now, each with its own recording, which is
  right rather than wasteful — they are two different sounds, and a Sammlung is
  handed to a device as a set of files. The sidebar's multi-select did *not*
  follow the arity down; §4.2 says why it never depended on it.

  What used to be a merge is a second row. Adding a sentence whose text is
  already in another Sammlung mints a row with its own id: a *move* would
  silently empty the Sammlung it came from, and a *refusal* would leave a
  Sammlung unable to hold a sentence that belongs in it. Where the twin was
  recorded in the very voice the new Sammlung records in, the clip is copied
  rather than made again; where the voices differ it is a genuine second
  recording, which is the point rather than the cost. A twin in the *same*
  Sammlung is still a merge, and now a no-op.
- **bildhaft: one.** Asked on its merits and answered no: a Sammlung there is a
  book or a topic, and a line translated for one book is not thereby part of
  another. The unit-of-reuse principle its README states argues for reusing the
  *translation* — which `findByNormalized` already does across every Sammlung —
  not for the row appearing in two places.
- **vorlaut: one, necessarily.** A Sammlung there is a whole layout. It cannot
  be in two, because it *is* the contents of one.

Existing mitreden libraries were carried across rather than dropped
(`f75949c`): a sentence in several Sammlungen kept its id and stayed in the
first — the one it was originally added to — while each further Sammlung got a
row of its own with a copy of the clip, so nothing was re-recorded and nothing
was deleted. A sentence in none stayed in none. That is a deliberate exception
to "One rule about the rules" above, and argued on merits rather than on cost:
the Sicherung carries no audio because audio is reproducible, and reproducing a
whole library is exactly the bill somebody would want to see the new arrangement
before agreeing to. Anything older than the shape it carried across is still
dropped outright.

design.md §3.1 previously made many-to-many a family rule with bildhaft owing
the change; it was amended on 2026-08-24. Arity is a fact about what a product
holds, and a rule that overrides it makes one product's model into the others'
decoration.

**That argument is untouched by 2026-08-25, and this change was made under it
rather than against it.** The two cases look alike from a distance — a section
that used to name three different answers now names one, three times — and a
reader has to be able to tell them apart. What moved here is what mitreden
*holds*: a sentence stopped carrying its own voice, so it stopped being the kind
of thing that can sit in two Sammlungen, and the arity followed the model. It
was not imposed. No section of this document or of design.md asked for it, the
other two products were neither told nor changed, and this section's own closing
argument was read before the decision rather than discovered after it. A family
rule overriding a product's model is the failure named above; three products
agreeing, each for a reason of its own, is not.

### 4.2 Multi-select in the sidebar

mitreden only, where Cmd- or Ctrl-click adds a second Sammlung to the open set.
Elsewhere a rail that toggles would have one reachable state, which is why the
other two pass one id and ignore the additive flag. mitreden's reason for having
it is its own: sentences are worked on across several Sammlungen at a sitting,
and the union of the open set is the view that supports that.

**Amended 2026-08-25.** This was headed "follows from arity", and the derivation
was wrong. Multi-select is about how many Sammlungen may be *open at once*;
arity is about how many one sentence may be *in*. They are independent, and
mitreden's arity change is the proof: arity went to one and the multi-select
stayed exactly as it was. `src/ui/rail.ts` is still the one caller passing more
than one id in `open`, still acts on `additive`, and the list still shows the
union of whatever is open — read 2026-08-25 at mitreden `e5a6449`, which says
the same thing in its own words. It was useful when a sentence could be in the
morning Sammlung and the nursery one, and it is useful now that it cannot.

The wrong derivation was not free. It made §4.2 read as a consequence of §4.1,
so anybody amending §4.1 would have taken the behaviour down with it as
housekeeping.

### 4.3 What deleting takes with it

mitreden keeps the sentences and drops only the membership: a sentence is the
irreplaceable half and outlives any grouping over it. bildhaft and vorlaut
delete the contents, because nothing else refers to them and leaving them would
leave rows nothing can reach.

Both are right for their model. What must stay the same is §1.7 — the question
says which of the two is about to happen.

**Re-read 2026-08-25 against mitreden's arity going to one (§4.1), because "a
grouping over it" was written when there could be another one. It holds.**
`dropCollection` deletes the Sammlung and strips the `collection` field from
each of its sentences in a single transaction; the rows stay, and so do their
clips. Whether membership is one field or an entry in a list is not something
this section ever rested on, and the argument for keeping the sentences is
stronger now, not weaker: each row is one recording of its own, so a deletion
that took the sentences would take audio that only exists there.

What is new is that deleting a Sammlung is now the ordinary way a sentence
becomes uncollected, where before it could land in the other one it was in.
Uncollected is a real state and stays one: a sentence with no Sammlung records
in the settings voice, which is the same answer a Sammlung without a voice gets.
One consequence to know before somebody reports it as a bug — an orphaned
sentence keeps its clip but is compared against the settings voice from then on,
so it can read *stale* where it read *ok*. Nothing is deleted and nothing is
re-recorded unasked. The sentence outlives the grouping; the mark over it need
not.

### 4.4 Nothing duplicates a Sammlung

**Amended 2026-08-24.** This section said the opposite: that duplicate existed
in vorlaut alone and was justified there by `exchange/SPEC.md` §8. Re-read, that
argument does not hold up. §8 says what a copy *must do if one is made* — mint a
fresh id, because a copy that kept its original's silently overwrites that
original on the viewer — and none of the three products has a use for making
one. vorlaut's was built because the rule existed, which is a feature satisfying
a table rather than a person.

The rule itself is untouched and still matters: it is why an id is minted in the
storage layer and never derived from a name or a position, so that nothing here
*can* hand two Sammlungen one identity. What went is the button.

### 4.5 And what design.md exempts

The accent hue, the ground (light or dark), density, and what fills the third
slot of the work head — see design.md §4.4. Nothing here overrides that list.

### 4.6 The empty state is three answers, and all three are right

**Settled 2026-08-25**, after a sweep for the drift this document had not looked
for. What a product shows when there is nothing yet follows from what "nothing"
means there, and the three do not mean the same thing:

- **mitreden** distinguishes two empties. A Sammlung with no sentences says how
  to add one; a *search* with no matches says so instead. They look alike and
  are not: one is a place waiting to be filled, the other is a question that
  came back empty, and telling somebody how to type a sentence is the wrong
  answer to the second.
- **bildhaft** swaps the row list for a panel that names the act — a sentence
  goes in and symbols come out, and the empty state is where that is said.
- **vorlaut** has none, and cannot. A Sammlung there *is* a layout, and a
  layout is a fixed set of slots: an empty one is a board of empty keys, which
  is already the thing you edit. There is no state in which there is nothing to
  show.

The shape of the argument is §4.1's. vorlaut's absence is not a gap to fill, and
mitreden's second empty is not a flourish the others owe — the number of empty
states a product has is a fact about its model.

**What is shared** is the class: `components.css` owns `.empty`, so the two that
have one draw it the same. That is the line this section is drawing — the *look*
converges, the *count* does not.

### 4.7 Wochenwerk's appointment sheet commits, and design.md §3.5 is right anyway

**Settled 2026-09-01, and re-argued on the same day** — the first version of this
entry gave three reasons and two of them do not survive being read against §1.5.
What is left is one reason, and it is enough because it is about something no
other product in this family has.

design.md §3.5 says everything is saved as it is done, and allows a save button
in exactly one place: a settings field whose half-typed value would do something
wrong — "its scope is one field, never a screen". Wochenwerk's appointment sheet
is a whole screen with a draft behind it and an Abbrechen beside a Fertig.
Nothing is written until the button.

**The button said „Sichern" until 2026-09-02 and says „Fertig" now**, which is a
change to the word and not to anything above. The reason is one this section
never had to consider: the same product says „Sicherung als Datei" and
„Sicherung einlesen" for the backup, so one stem was doing two unrelated jobs in
one settings sheet. „Fertig" is what the settings dialog's own footer already
said. A reader coming here from that rename should find the argument unmoved —
§3.5's exception is about a screen having a boundary, not about what is printed
on it.

**The reason: what is being edited and what is being shown are not the same
screen, and the other one is on a wall.** In the three, the surface you edit is
the surface you look at — a live write shows the author their own half-finished
state, which is exactly what they were doing anyway. Wochenwerk has two
surfaces. The calendar is the editor; the board is a separate page in the
hallway, and `src/main.ts` re-reads the database on every minute boundary
(`setTimeout(tick, 60_000 - …)`). So a write as you type puts a half-planned
appointment — no symbol yet, or still on yesterday — in front of a two-year-old
who cannot read, within sixty seconds, where it is not a draft but a statement
about what happens next. The save button is the line between planning something
and telling a child it is happening.

**Two reasons that were here and are not good enough**, kept because a reader
will think of both:

- *"A new appointment does not exist until the button, so there is nowhere to
  write."* §1.5 answers this: the family's response to a new thing is to create
  it immediately with a default and select the name. Wochenwerk could do the
  same. The reason it does not is the one above, not this one.
- *"A change to a recurring appointment has to ask which days it reaches, and
  that needs an edge."* It needs *an* edge, not this one. A live-writing version
  could write the single occurrence and offer "apply to the series" as its own
  act, which is what several calendars do. This is a good design, not a forced
  one, and it should not be filed as a constraint.

**The alternative that was considered and rejected**: keep the live write and
give every record a "not ready yet" flag the board skips. That does not remove
the boundary, it moves it out of the sheet and into the data model, where every
reader of the database has to know about it — and one that forgets draws the
draft. A boundary in one dialog is cheaper than a third state on every record.

**What is not exempted.** Everything else in Wochenwerk's calendar saves as it is
done, and the exception is this one sheet rather than the product. The board
writes what a child picked immediately; the settings panels write as they are
touched. A second screen growing a Sichern is drift, and this line is not cover
for it — the test it has to pass is the one above: is there a second surface, and
is somebody being told something by it?

### 4.8 A new appointment is not named for the day

**Settled 2026-09-01.** §1.5 gives a new Sammlung a name — `"Sammlung vom
24.08.2026"` — and selects it, so the first keystroke replaces it. Wochenwerk
gives a new appointment nothing, and focuses an empty field. Half of §1.5 is
taken and half is not, deliberately.

**Why.** §1.5's reason is that a Sammlung with no name is *nameless*: nothing
else about it answers "what is this called", so an invented date is a true
answer for the many nobody will name. An appointment is not in that position. It
is named by what it holds — `derivedName` in `src/model.ts` reads the birthday
on it, or the cards it offers, or its symbol's label — and `titleOf` is
`title?.trim() || derivedName(…)`. The title is an *override*, not the name.

So a suggestion would not fill a hole; it would cover one that is not there, and
it would keep covering it. A stored `"Termin vom 02.09.2026"` shadows
`derivedName` permanently, which means an appointment named for the day it was
created goes on being called that after a Spielplatz symbol arrives — while the
name that follows the symbol sits underneath it, unused. §1.5's own argument
against an unselected default is that it is "a small chore charged on every
creation"; here the chore is charged whether or not it is selected, because the
cost is not the deleting, it is what the record is called afterwards.

**What is taken from §1.5 is the focus.** The caret lands in the name field on a
new appointment, for the reason `.title-input` needs one at all — it is a field
that does not look like one until it is asked to, and on a new sheet nothing had
asked it, so it read as the sheet's heading. The field shows `derivedName` as
its placeholder, so what stands there is what the appointment will be called if
nothing is typed. Nothing to select, because there is nothing to replace.

**This is §4.1's shape again.** What the product holds is different: a Sammlung
holds things that do not name it, and an appointment holds the thing that does.

---

### 4.9 The two folder questions, and what each product answers

**Written 2026-09-02.** §4.7's neighbour in subject: there are two questions a
product can put to a folder, and they are not two answers to one question.

- **Ablage** — the folder *is* the store. Several writers, sync between
  machines, conflicts as the central problem. `@lautstark/sicherung/ablage`,
  drawn by the shared `wherePanel`.
- **Sicherung** — the folder receives an *aging copy*. One writer, dated files
  pruned to `keep`, no conflicts possible. `@lautstark/sicherung`.

They are complementary, and the distinction is not academic. An Ablage answers
"the laptop died". Only a dated copy answers "we did that on purpose and were
wrong", because a synced store carries a mistake to every machine within seconds
and has no history behind it.

All four editors answer both, as of 2026-09-02. Until that day wochenwerk
answered only the first — the one combination nobody intended, a store in a
folder with nothing behind it, in the product whose own settings panel argued for
the second in as many words while offering a download somebody had to remember.
It now carries both, in two panels rather than one: „Ablage" says where the
calendar *is*, „Sicherung" where the copy goes, because one heading cannot carry
both answers.

**How that gap went unseen is worth more than the gap.** It was looked for by
grepping `vorlaut` for the import, finding nothing, and concluding that three
products diverged four ways. `vorlaut` is the talker and the site; the editor is
`vorlaut-editor`, a separate repository since it split. One repository looked at,
four conclusions drawn, and every one of them wrong. Whatever else these
documents are for, an audit of "who does what" is worth nothing unless the list
of repositories was checked first.

### 4.10 The backup panel is shared, and was the last thing four products drew alone

**Done 2026-09-02, `@lautstark/sicherung/backup-panel`.** The Ablage half had
been extracted as `wherePanel` and was identical everywhere. The Sicherung half
was written out four times over the same `actionsFor` and `lineFor` — bildhaft
211 lines, vorlaut-editor 170, mitreden 161, druckwerk 112 — and had drifted in
ways no test could see, because each copy was internally consistent:

- **only bildhaft carried a headline**, the line a panel's summary shows so the
  „Daten" section stops being the one whose state you unfold it to learn, and the
  only thing keeping *being written* apart from *looks like it is*;
- **only bildhaft handed back a `dispose`**, so the other three leaked a listener
  per reopen of a settings dialog;
- **mitreden's English carried German quotation marks**, in two arms, for as long
  as they existed.

Two rules survived the move by becoming the module's rather than a product's. The
headline is bildhaft's. **`lang` read on every paint rather than captured** is
mitreden's: that page changes language without reloading, and a locale taken once
answers in the language the reader has just left while staying perfectly
well-formed. mitreden's own `backup-language.test.ts` is what caught the shared
module's first draft taking it once — which is the argument for extracting *into*
tests rather than deleting them, and every assertion in the package's
`backup-panel.test.ts` was watched to fail before it was allowed to count.

What stays with the product: which `Sicherung` it is, where a spoken sentence
goes, and which heading the state line belongs in.

### 4.11 The sheet's backdrop is still an open fork, and here is the evidence

**Read 2026-09-02, not settled.** components.css says the backdrop weight is
"deliberately not settled here — the audit left that fork open". It is worth
recording what the four products have since done with that freedom, because a
reader will otherwise rediscover it:

| | `dialog.sheet::backdrop` |
| --- | --- |
| bildhaft | `rgba(22, 20, 17, .38)` + `blur(3px)` |
| mitreden | `rgba(22, 20, 17, .38)` + `blur(3px)` — byte-identical |
| vorlaut-editor | `rgba(0, 0, 0, .6)`, no blur |
| wochenwerk | none at all; the browser's own |

Two agree exactly, one differs, one abstains. **That is not enough to close the
fork**, and the temptation is to close it anyway on a 2:1 count — which would
change two products' appearance on a vote rather than an argument. The test this
file states is "only what the products demonstrably duplicated", and a duplicate
that two of four share while a third contradicts it is not that.

What it *is* enough for is to stop calling it a freedom anybody is using. Nobody
chose black-60 over warm-38; vorlaut's is the oldest of the four and predates the
other two. When somebody has an argument, this table is the starting point.

**The sheet's width was the other half of this and has been closed** — see
`--sheet-w` in components.css. That one was not a fork: `wide` was a class the
file named and never drew, so three products filled the hole three ways. A hole
and a fork look identical from a distance and are not the same thing.

### 4.12 A shared module that emits markup brings its CSS

**Rule, written 2026-09-03 after a review found four copies of one panel's
appearance.**

`@lautstark/sicherung/ablage-panel` hands a product a finished block of markup
carrying `.where`, `.where-panel`, `.where-share`, `.tree` and `.acts`.
`components.css` drew none of them. So every product wrote the rules itself —
bildhaft 7, mitreden 10, vorlaut-editor 10, wochenwerk 7 — with identical values,
arrived at four times.

That is not sharing. It is sharing the *markup* and distributing the *work*, and
the four results then look different, which is the one thing a shared panel
exists to prevent. The user who reported it had four screenshots of the same
settings surface and asked why none of them matched.

So: **a module that emits class names ships the rules that draw them.** If the
rules cannot go in `components.css` — because they are product layout rather than
vocabulary — then the module should not be emitting those classes either; it
should hand back a node the product styles, and say so.

`.collections` is the test, and it is the older evidence: `drawCollections` and
`.collections` are in the same package, and it is the only composed surface in
the family that looked the same in all three products that had it. It was not
luck.

**What this cost, and where it was nearly repeated.** The `backup-panel`
extracted on 2026-09-02 shipped `.backup-panel` and `.acts` into four products
that drew neither — the same mistake, made the same day the older one was found
and by the same reader. Both are fixed here. A rule that is easy to break twice
in a day is a rule worth writing down.

**And a shared module may decide the words on its own surface.** Written
2026-09-03, because the rule above has a twin that reads as its opposite and is
not.

`@lautstark/bildquelle`'s README says the package "returns ids and shapes, never
words", and `@lautstark/sicherung/ui` says the same about `actionsFor` and
`lineFor`. That rule is about **a provider's status codes**: `permission-needed`
is a fact a host has to phrase in its own voice, at whichever of its three
sites it turns up, in whichever of its languages — and a German default shipped
in a package is a trap a host cannot fix from outside, which is exactly what
`ProviderStatus.message` was until bildquelle 2.0.0.

**The fixed furniture of one panel is the other kind of thing.** „Ordner
wählen" on a button in a block the package itself builds is not a fact being
phrased; it *is* the panel. A product that phrases it differently has not
localised anything — it has produced a fourth panel that looks like the other
three and reads differently, which is the failure this whole section is about.
So a module that emits a surface carries that surface's words in every language
the family reads, the way `@lautstark/sicherung/backup-panel` and
`@lautstark/bildquelle/metacom-panel` both do.

The line between them is **who asks the question**. A status code is asked
about from anywhere; a button label is only ever asked about by the module that
draws the button. Where a product must still differ, it differs by being handed
the module's sentence and adding to it — `say(line, action)` — rather than by
replacing it.

This is written down because the two rules met in one review and the older one
was read as forbidding the newer. Left unwritten it is a contradiction the next
extraction has to rediscover.

### 4.14 Three sheet widths, named for what is in them

`--sheet-w` (600px) is a sheet asking one question. `--sheet-w-panels` (900px)
is a column of `<details>`. `--sheet-w-wide` (1060px) is a grid of cards.

Before 2026-09-03 there were two, and the settings dialog — the same column of
panels in all four products — was 600px in bildhaft, mitreden and
vorlaut-editor and 900px in wochenwerk, which had set the wide token locally
and said why: its wide sheet is the settings dialog, a column of panels rather
than a grid of cards, and 900px is where a line of German stops being
comfortable to read.

That reason was the only one written down anywhere, and it was right. It just
applied to three products that were not following it. So it became the
family’s figure and got a name of its own.

The 1060px stayed, because exactly one surface wants it and it is the one that
reason excludes: bildhaft’s print dialog, a grid of cards. Shrinking the
shared wide token to 900 would have taken the card grid with it — which is how
a fix for a complaint about consistency turns into a regression somewhere
nobody was looking.

The corollary is the part worth keeping. A divergence that is written down can
turn out to be the correct behaviour the others are missing. wochenwerk’s
comment was not an exception to be tidied away; it was the decision, sitting in
the wrong repository.

### 4.13 vorlaut-editor has no ZIP door and no „Neu einlesen", and neither is a decision

**Read 2026-09-03, while extracting the METACOM panel. Both are holes.**

This section is where a difference goes to be justified, and these two came here
to be justified and failed. They are recorded under §4 anyway, the way §4.4 is,
because the next reader will ask the same question and deserves the answer
rather than the search.

- **The ZIP door is built and nothing opens it.**
  `vorlaut-editor/src/data/symbols.ts:72` exports
  `readMetacomZip = (file) => metacom.useZip(file)`. It has **no callers** —
  not in `src/`, not in `tools/`, not in the tests. The settings sheet's
  template (`src/shell/templates/settings_sheet.ts`) has `metacomChoose`,
  `metacomFiles` and `metacomForget` and nothing for a ZIP. That is a wrapper
  written for a button somebody meant to add, which is the clearest evidence a
  gap can leave behind: a deliberate absence does not build the plumbing first.
- **„Neu einlesen" is not even plumbed.** No `rebuildIndex` wrapper exists over
  there. The workaround is re-picking the folder in the operating system's own
  dialog, which is the step §4.9 already records people giving up at — and it is
  strictly worse than the other two products' one press.

**The shape of the argument that would have made these correct, and why it does
not apply.** §4.6's absences are absences of a *state that cannot occur*:
vorlaut has no empty state because a layout is always a set of slots. Nothing
like that holds here. A vorlaut-editor user has the same folder, the same
licensed ZIP off the same shop page, and the same reason to re-read it after
adding files to it. What varies is which product somebody happened to write the
button in.

**What the shared module does about it, and what it deliberately does not.**
`metacomPanel` takes an `actions` list and will draw three of the four. That is
not this section being overruled — it is the migration being allowed to land the
panel without also deciding vorlaut-editor's two gaps in the same change, and it
is where a *justified* absence would be recorded if one ever turned up. Today
none is. The default is all four, and a product passing `actions` owes this
section an entry saying why.

## 5. Extractions, in the order to do them

Sizes assumed the release-and-pin loop the family had when this was written: a
tag, a bump in three `package.json`s, and `pins.js` noticing when one is
behind. **Since 2026-09-16 the loop is shorter.** A `feat:` commit on a
package's `main` is tagged by CI with the version the prefix implies, and
Renovate merges that minor into each product once its tests pass; the bump in
three `package.json`s is nobody's job. What stays true is the
second sentence: an extraction is the work itself, not a migration, and it
replaces the copies in the same change that publishes the shared one — now
with the change in the product waiting on the release rather than on a hand.

Everything in 1, 2, 5a and 5b belongs in **`@lautstark/design`**, beside
`./theme`, which already ships behaviour rather than only CSS, and beside
`components.css`, which already styles `.menu`, `.menu-anchor`, `.sheet` and now
`.collections`. Putting the JS next to the CSS that draws it is the smallest
true home.

Two are exceptions, and each says so where it is described. #9 stayed in
**`@lautstark/bildquelle`** because every line of it is a call on a provider
that package owns; only its CSS came here. #7 got its own package,
**`@lautstark/werkzeuge`**, because none of it draws anything: a blob handed to the browser, a `Set` of listeners, a
transliteration, and `Math.round`. `@lautstark/design` is the look, and a package
whose README opens by saying so is the wrong place to keep a notifier that a
storage layer imports.

The numbering is not tidy on purpose: 5a and 5b are what came out of #5 once it
was designed on paper, and #5 itself is struck through below with the reasoning
that killed it. Renumbering them 6 and 7 would leave nothing pointing at the
question, which is the part worth keeping. #4 is struck through the same way and
for a related reason — designing it on paper is what showed there was nothing
left to extract, and what the real risk turned out to be instead.

| # | what | where | rough effort | |
| --- | --- | --- | --- | --- |
| 1 | menu helper | `@lautstark/design/menu` | **S** — half a day | done |
| 2 | dialog layer | `@lautstark/design/dialog` | **M** — one to two days | done |
| 3 | `touched()` + `slug`/`safeName` | with the storage work | **S**, as a rider | done |
| ~~4~~ | ~~backupFolder panel~~ | — | — | **not doing** |
| 5a | the name field | `@lautstark/design/rename` | **S** | done |
| 5b | the Sammlung rows | `@lautstark/design/collections` | **S** | done |
| 6 | the status line | `@lautstark/design/toast` | **S** | done |
| 7 | the crop geometry | `@lautstark/design/crop` | **S–M** | **proposed** |
| ~~5~~ | ~~the Sammlung shell~~ | the frame only: `@lautstark/design/svelte/Sidebar`, §6.3 | — | **not doing** the shell; the frame is done — amended 2026-09-18 below |
| 7 | the download trigger, `touched()`, `downloadSlug`, `weighs` | `@lautstark/werkzeuge` | **S** — half a day | done |
| ~~8~~ | ~~`el()`, `debounce`/`throttle`~~ | `el()` in `@lautstark/werkzeuge/dom`, 1.2.0 | — | **not doing** — then done, then without a caller; amended 2026-09-18 below |
| 9 | the METACOM folder panel | `@lautstark/bildquelle/metacom-panel` | **M** | migrated — bildhaft, vorlaut-editor, wochenwerk import it (2026-09-16); a Svelte component too since 2026-09-17, §6.8 |
| 10 | the voice picker | `@lautstark/stimmquelle/voice-picker` | **M** | migrated — mitreden, vorlaut-editor, wochenwerk import it (2026-09-16); a Svelte component too since 2026-09-17, §6.8 |

**1. The menu helper.** `menuOn` / `closeMenus` / `ItemOpts` / `AddItem` are
already near-identical files in mitreden and vorlaut; bildhaft's `actionMenu` is
the same behaviour wearing a different shape, and its own comment says `checked`
exists only so the three describe an item with the same word. First because it
is the smallest thing that proves the whole loop — extract, tag, bump three
products, delete three copies — on a component where the three already agree
about the answer.

**2. The dialog layer.** `openDialog` + `confirmDialog`, taking bildhaft's as
the base: it has the top-layer handling, the backdrop-press test done on
`mousedown` against the dialog's own rect, the single `close` exit, and the
`settled` guard. Highest value of the five, because it removes a bug class
rather than duplication — vorlaut rebuilt a poorer version of this and hit
exactly the hang that guard prevents. It carries mitreden's move off native
`confirm`/`prompt` (§3.4), which is the reason it is two days and not one.

**3. `touched()` and `slug`/`safeName`.** Ten lines and forty lines. Neither
earns a package; they ride along with the storage work §2.1 implies and should
not be a task of their own.

*Amended 2026-08-29.* Half right. The storage work landed and neither of these
came out of it — what each product did instead was put its copy in a file of
its own and write down that the day it earned a package should be a move rather
than an excavation. vorlaut's `data/changed.ts` and `shell/filename.ts` say so
in their headers. #7 is that day, and the files were right: adopting the package
was one line in each. What the entry above got wrong is not the size — they are
still ten lines and forty — it is that size was the wrong question. See #7.

**~~4. The backupFolder panel.~~ Not doing, 2026-08-24.** The entry above was
right that it is less duplicated than three ~150-line files suggest, and
measuring it after #2 showed how much less. Comments stripped, the three files
are 67, 61 and 77 lines of code, and **twelve lines are identical across all
three — half of them closing braces.** The two most similar, mitreden's and
vorlaut's, share 27 lines and differ on 74.

The reason is that the extraction already happened, in pieces and under other
names. `@lautstark/sicherung/ui` took the action table at v1.1.0, `ago()` with
it, and `needsAttention()` at v1.2.0; `components.css` styles the panel by
`status.kind` verbatim. What is left is a product's own words and its own way of
getting nodes onto a page — bildhaft builds and hands back a node, the other two
paint into markup that is already there — and design.md §4.4 puts that on the
identity side of the line. `@lautstark/sicherung/ui`'s own header says the same
in more detail, and says why the package refuses to render text: bildhaft has no
`t()`, deliberately, because it turns *German* sentences into pictograms. A
shared panel would hand it exactly the indirection it exists to refuse, in
exchange for twelve lines.

What was actually worth doing came out of designing it: **one contract really
was written three times with nothing checking the three agree** — that
`needs-permission` and `failed` both carry the age of the last real copy. Both
mean no backup is being written and it will not resume by itself, and the age is
what makes that a deadline rather than a complaint somebody can put off. All
three now have a test over their own `sentence()` holding it. That is the risk
the extraction was for, met at a cost the extraction could not have matched.

One thing that test learned the hard way is worth carrying: vorlaut's first
version ran only in whichever language the runner picked, so taking `{age}` out
of the German string left it green. A product with two languages has to assert
in both.

**5a. The name field.** `@lautstark/design/rename`. Renaming is typing in the
title (§1.6), and the timing under that was written three times: debounce, write
on the way out, and a repaint that must not assign over somebody mid-word. Done
2026-08-24, and it is #2-shaped rather than #1-shaped — `refresh()` is the only
way the field can be assigned, so the guard holds by construction instead of
being remembered at each repaint. Three separate failures came out of reading the
three copies against each other: mitreden's blur re-armed its debounce instead of
writing, so a name clicked away from was lost unless nothing navigated in the
next beat; bildhaft's blur wrote unconditionally, which in vorlaut would have
been a sidebar reorder and a backup announcement per visit to the field; and
bildhaft's guard was a value comparison that only held because it echoed each
keystroke into its own state first.

**5b. The Sammlung rows.** `@lautstark/design/collections`, with `.collections`
in components.css beside it. The rows — name, count, ellipsis, tabular figures,
the accent behind the open one — were the part of the three sidebars that
genuinely matched. Done 2026-08-24. It carries `aria-current`, which two of the
three were missing, so the one fact the list exists to convey was not there for
anyone not looking at the accent; and it owns the Cmd-or-Ctrl chord §4.2
settles, which only mitreden uses — it is the one product that opens more than
one Sammlung at a time (§4.2) — but which all three would otherwise have had a
chance to get differently.

The class names became `.collections__*` rather than the `.list__item` two of
the three already shared. Standardising on the majority name would have moved
one product instead of three, and it was still wrong: this package's own gallery
uses `.list` and `.item` for a demo of *sentence* rows, so a `.list` rule in
components.css reached straight into a different component that happened also to
be a list. bildhaft's sidebar makes the same point at run time — its search
results are a `.list` too. A name generic enough to collide once will do it
again.

**7. The download trigger, and three things beside it.**
`@lautstark/werkzeuge`, 2026-08-29. Four modules, no dependencies, and nothing
in it is more than fifteen lines — which is the entry #3 above said was a reason
not to. It is #2-shaped rather than #1-shaped: it removes a bug class, and the
duplication is the second reason rather than the first.

**Six copies of the download trigger, and two of them were wrong.** bildhaft
revoked its blob URL on the line after `click()`, which is a download that
silently never begins — the click returns before the browser has opened the URL.
Both other products carried a comment saying exactly that, in mitreden's case
two lines away from a copy that got it right. vorlaut's `offer()` never appended
its anchor to the document, so it never removed one either, and a session that
exported ten packages left ten detached nodes holding ten blob URLs. Neither
failure is visible from inside a product: one reports itself as the browser
being odd, and the other reports itself as nothing at all.

The delay is 60 seconds, vorlaut's, and the reasoning is in the module. The
costs are not symmetric — too early is an export that has to be done again with
no error to go on, too late is one blob held for a minute on a page that just
built it — so the long side wins. mitreden's 2 seconds was a guess about how
fast a machine is; a minute is a guess about nothing.

**The signatures genuinely differ and were not forced together.**
`download(blob, filename)` is the primitive with a thin `downloadJson` over it,
because mitreden and bildhaft both have a JSON door and mitreden also has a raw
one. The filename is taken **whole**: vorlaut composes `<name>-app.zip` and
stamps nothing, deliberately, while the other two date everything, so the prefix
and the stamp stayed in the products.

**`downloadSlug` converges three rules into one, and it is user-visible.**
`Häufige Wörter!` was `häufige-wörter` in mitreden, `Häufige Wörter` in bildhaft
and `Haeufige_Woerter_` in vorlaut; it is vorlaut's everywhere now. Nothing
reads a download's name back and a person reads it, so spelling the umlaut out
beats both mapping it and stripping it — `Woerter` is a word somebody
recognises and `Worter` is not one. vorlaut's `shell/filename.ts` had already
argued this and copied mitreden's table character for character so that the
shared one would have a transliteration to inherit rather than three to choose
between; the package inherited exactly that, and the file it came from is gone.

**Two tables that look like it and must not become it.** mitreden's
`core/ids.ts` `slug()` makes sentence ids and vorlaut's `data/store.ts`
`safeName()` makes IndexedDB keys. Both have frozen output — an id is a file
name on a talker, a key round-trips through `.obz` and Sicherung files — so
adding one letter to the shared table would rename files on somebody's device
or lose a picture. They keep their own copies and say so, and `werkzeuge`'s
RELEASING.md makes a change to `downloadSlug` a major for the same reason.

**What was declined, and why it is worth naming.** mitreden's `ui/state.ts` is
the family's fifth `subscribe`/`notify` pair and it did not convert. It is
array-backed, its `subscribe` returns nothing so nothing can unsubscribe, and
its `notify()` writes the open-Sammlungen record before it walks its listeners.
That last one is the whole answer: §2.2's notifier announces that a *Sicherung's
contents* changed, and this one persists a preference and repaints. Same shape,
different job — §4 is the list of exactly those, and converting it would have
been an unforced behaviour change with no caller asking for one.

**~~8. `el()` and `debounce`/`throttle`.~~ Not doing, 2026-08-29.** Both came
out of the same audit as #7 and both dissolved on being measured, which is worth
recording because the audit will suggest them again.

`el()` reads as a three-way duplication and is not one. Only bildhaft has an
element builder; mitreden's `el(id)` and vorlaut's `$(id)` are `getElementById`
wrappers that happen to share a name with it. A shared builder would collide
with roughly ninety `el(id)` call sites in mitreden — so the cost is a rename
across one product, and the benefit is deduplicating one function that exists
once.

`debounce`/`throttle` is the opposite mistake: no product defines one. There are
four inline `setTimeout`/`clearTimeout` sites, with different delays and
different needs — two want a way to flush early, one re-checks staleness after
an await — and a helper general enough for all four would be longer than the
four. The one case that genuinely was shared is the rename field's timing, and
it went to `@lautstark/design/rename` as 5a, where it could take the three
failures those three copies were hiding with it.

*Amended 2026-09-18.* Wrong about `el()`, and then right again for a reason the
audit could not have offered. `@lautstark/werkzeuge/dom` shipped it at v1.2.0 on
2026-09-02, and its README says what the measurement above missed: `el` *built*
a node in two products and *fetched* one in a third, and a name that means
opposite things in sibling repositories is the trap, not the thirty lines. So
`el` makes and `byId` finds, and all four products took the pair the same day,
the rename in mitreden included. The `debounce`/`throttle` half stands, and the
README declines it in the same words. Then the Svelte move of 2026-09-16/17 took
every caller with it: a component's markup is the template, so nothing builds an
element and nothing looks one up by id. As of 2026-09-18 no product imports the
module, and werkzeuge has a branch open to drop it. The row is struck through
twice over, and the second strike is the one to carry — a DOM helper is a
vanilla page's need, and none of the four has one left.

**7. The crop geometry.** `@lautstark/design/crop`. **Proposed 2026-08-29, and
not started: it wants the owner's agreement first.** `bildhaft/src/ui/crop.ts`
and `vorlaut-editor/src/shell/crop.ts` are 551 lines between them and were read
against each other rather than counted from a distance, because #4 is what
happens when a pair of lookalikes is only counted.

**They are not #4.** Comments stripped, the two files are 138 and 137 lines of
code. **73 lines are identical, and only nine of those are bare closers** —
sixty-four substantive lines, just under half of either file. #4's three files
shared twelve, half of them closing braces. The measurement is the same
measurement and it comes out the other way.

**And the identical half is the subject, not the scaffolding.** `FRAME = 0.84`,
`MARGIN`, `CLOSEST = 4`, the two-per-cent tolerance that decides a picture is
already square, `clamp()`, `place()`'s percentage layout, the zoom that works
about the square's own centre rather than its corner, the pointer-capture drag
with the backwards sign, and the arrow-key nudge at four per cent of the square.
Byte-identical, constants included. The class names agree too — `.crop`,
`.crop__frame`, `.crop__zoom` — which is what a copy looks like from the outside.

**The stylesheets are the second copy, and they carry a number that cannot be
checked.** Both products write `.crop__frame { inset: 8% }`, and 8 is `MARGIN`:
`(1 - FRAME) / 2 * 100`, computed by hand from a constant in the TypeScript and
written as a literal in the CSS, twice, with nothing connecting the four. Change
`FRAME` in either product and the frame that shows what is being cut off stops
agreeing with the square that is being kept — silently, in the one place where
being off by a little is invisible and being wrong is the whole failure.

**What genuinely differs is `cut()`, and it must.** vorlaut always writes PNG
with its alpha kept and caps the square at `IMAGE_SIZE` — 512, out of
`exchange/SPEC.md` §5.3 — because those bytes go into a package on somebody's
tablet. bildhaft follows the source format, keeps a JPEG a JPEG at quality 0.92,
and caps at nothing at all: `print.css` forbids downscaling before printing, and
a twelve-megapixel photograph re-encoded as PNG would land in IndexedDB and then
in every exported backup as a `data:` URL. Opposite answers, each argued from
its own product's downstream. That is §4-shaped and belongs on §4's side of the
line. The naming helper follows from it — `cropName(name, type)` against
`pngName(name)` — and is not part of this proposal in any case: a filename
helper is `@lautstark/werkzeuge`'s subject.

Two more differences, both real and neither an obstacle. The crop **mounts**
differently, because vorlaut's picker refuses a modal over a modal and replaces
`.pick__preview` in place while bildhaft opens a box inside its picker; that is
the field named `surface` in one and `box` in the other, and the outer `.crop`
rule that sizes it. And the DOM is **built** differently — bildhaft's `el()`
against `document.createElement` — which §5's declined shell entry treats as a
real obstacle and which is not one here, for the reason below.

**The argument for doing it is a divergence that reading found and neither file
knows about.** bildhaft's keydown handler calls `event.stopPropagation()`, with
a comment: *"or the picker's own Enter/key handling sees a keystroke that was
meant for the picture"*. vorlaut's handler is otherwise line-for-line the same
and does not. One of the two is wrong, or their hosts differ in a way nothing
written down says. That is #4's finding in a different form — one contract
written twice with nothing checking the two agree — and there the answer was a
test, because there was nothing left to extract. Here it is one function.

**So: extract the model, not the component.** The shareable piece owns no DOM
and has no opinion about one: given a picture's dimensions it holds `x`, `y` and
`side`, and answers clamp, place-as-three-percentages, zoom-to-factor,
drag-by-pixels and nudge. That is roughly forty-five lines, all of them currently
identical in both products. What stays with each product is the elements, the two
accessible labels, and `cut()`.

**That is what makes this S–M rather than the L the shell was.** The
DOM-ownership question §5 declines the shell over does not have to be answered,
because the extracted piece does not touch the DOM — it is the one shape that
takes the question off the table rather than picking a winner. There is no
adapter, no arity, and no layering disagreement. `.crop__frame`, `.crop__zoom`
and `.crop:focus-visible` go to `components.css` with it, and `MARGIN` reaches
the frame as a custom property so that `inset: 8%` stops being a number written
out twice.

**The honest weakness: this is two products, not three.** mitreden has no
pictures to cut, so unlike 5a and 5b there is no third copy to delete and no
third opinion to reconcile. Two copies of a geometry model with a divergence
already in them is still worth one, but it is a weaker case than the rows were,
and somebody declining it on that ground would not be wrong.

**9. The METACOM folder panel.** `@lautstark/bildquelle/metacom-panel`,
published 2026-09-03. Three products drew the same surface — the licence
notice, the state line, and four buttons — in three vocabularies, and the words
were the smallest part of what had drifted.

**It went to `@lautstark/bildquelle` and not here, which is the exception the
preamble above allows for and should say out loud.** The rule is that the JS
lives beside the CSS that draws it. This panel cannot: every one of its four
acts is a method on `MetacomProvider`, its state line is that provider's
`status()`, and which states are somebody's to act on is `needsAttention()` —
all of it in bildquelle already. A copy in `@lautstark/design` would be a module
whose every line reaches into another package, and the family would gain a
second place to look for the same thing. What comes here instead is the half
that belongs here: `.metacom-panel`, `.metacom-panel__note`, and the two
`.standing` arms for bildquelle's status kinds. §4.12 is satisfied because the
rules are in `components.css`, not because the module is.
`@lautstark/sicherung/backup-panel` sits the same way for the same reason.

**What the three copies disagreed about, beyond the words.** Only bildhaft put
the state in the panel's own summary, so the other two made a reader unfold a
panel to learn whether the folder still worked. Only vorlaut-editor tried
`requestPermission()` on the stored handle before opening a picker, so §3.7's
"what one press does" was false in bildhaft — every Chromium visit cost
re-picking the folder — and wochenwerk grew a second button rather than fixing
the first. Only bildhaft had a `busy` flag, so the other two can be pressed
twice into two walks over the same ten thousand files. And bildhaft's folder
button is a `<label class="btn">` wrapping a file input, which has no tab stop
and no Enter: unreachable from the keyboard, in the product whose whole subject
is somebody who cannot use a mouse well. Each copy was internally consistent,
which is why none of it was visible from inside a product.

**One rule survived the move by becoming the module's, and it came from a file
that was not one of the three copies.** `symbolSources.ts` shows a source that
cannot draw as *visible and disabled* rather than removing it, and argues the
case: a row that is not there says nothing, and a group the keyboard cannot
enter is worse than one whose entry point is not the answer. All three panels
did the opposite with their buttons — they rebuild the row without the acts that
cannot run, so its width and order change under the pointer as a folder arrives,
and a keyboard on „Neu einlesen" when a folder is forgotten lands back on the
document. The shared panel disables; it does not delete. bildhaft had written
the argument down and then not applied it eight lines away, which is the ordinary
way a good rule stays local.

**What was left out, and it is the finding rather than the omission.** The index
kind — „mit Schlagwörtern" / „nur Dateinamen" — exists in vorlaut-editor alone
and is dead text: `src/backend/local.ts`'s `readSettings()` rebuilds
`settings.metacom` from the browser provider and writes `keywords: false` as a
literal, so the first arm has been unreachable since the search moved into the
browser. A folder read in a browser has no keywords to have. Two answers where
only one can ever print is not a line worth sharing.

*Amended 2026-09-18.* The panel is a Svelte component as well,
`@lautstark/bildquelle/svelte/MetacomPanel`, and §6.8 is its entry. Same
options, same emitted markup, same words, same `WORDS` table. `data-state` is
still `status.kind` verbatim, and blocked is still drawn rather than removed.
The same three products import it; what they still take from the vanilla entry
is the `MetacomAction` type. The vanilla panel stays until no consumer is left,
which is §6.8's rule rather than this entry's.

**10. The voice picker.** `@lautstark/stimmquelle/voice-picker`, published
2026-09-03. Three products drew the same list — a field to narrow it with, the
language pills, and rows carrying a name, four facts and a note — in three
stylesheets.

**It is the sharpest case §4.12 has produced so far, because the markup had
already converged and the drawing had not.** mitreden, vorlaut-editor and
wochenwerk all emit `.voices`, `.voice`, `.voice__name`, `.voice__facts` and
`.voice__hint`, with `role="radiogroup"`, `role="radio"`, `aria-checked` and a
roving `tabindex`. Nobody coordinated that; they arrived at one vocabulary and
then drew it three times. **Not one of those five names was in
`components.css`**, and they had drifted: `.voice` is `display:block;width:100%`
in one and `flex:1 1 auto;min-width:0` in the other two; `.voice__facts` is 12px
in `--text-faint` twice and has *no rule at all* in the third, which writes
`class="voice__facts small muted"` instead and lands on 13.5px in `--text-dim`.
Neither `.small` nor `.muted` is drawn in this file. So the third product's
picker differs from its two siblings by a size and a token step, through two
utility classes nothing in the shared stylesheet owns, and no screenshot of any
one product could show it.

The direction §4.12 already settles: the properties go on the component class
and the module emits no utility class. What comes here is `.voice-picker`,
`.voice-picker__search`, `.voice-picker__filters`, `.voices`, `.voices__row`,
`.voices__play`, `.voices__none`, and the four `.voice*` names — all of them
additive, because this file drew none of them before.

**Where the majority lost, and it is the entry worth reading.** Two of the three
put `max-height: min(46vh, 340px); overflow: auto` on `.voices`, on the sound
argument that a personal key turns three voices into three hundred. vorlaut-
editor had that too, measured what it did and took it out: a wheel gesture
latches to the element under the pointer for its whole run, so a 340px list
inside a 460px sheet body meant the sheet did not scroll and the panel below
could not be reached. This file's own sheet section had already said that two
nested scrolling areas is how a Save button goes missing. The shared `.voices`
has no box of its own, so the other two lose theirs when they migrate.

**What reading the three against each other found, in the order of how much it
costs somebody.** vorlaut-editor's list has no roving `tabindex`, no arrow keys
and no accessible name — with an Azure key that is several hundred plain buttons
between the search field and the settings under it, in a family whose subject is
people who cannot use a mouse well. Only vorlaut-editor draws a chosen voice
that is no longer in the catalogue, so in the other two a withdrawn key makes a
deliberate choice show as nothing chosen and the next save drops it silently.
And the two products that *do* have arrow keys have them working exactly once:
the repaint belongs to the product, so the row holding focus is replaced by a
detached node and the second press does nothing. That last one is neither
product's fault and is the clearest argument for the extraction — nobody owned
both the key handler and the paint until this module did.

**What deliberately stays with the product**, beyond `voices()`, `current()` and
`pick()`: what a preview is spoken with, the second language control beside the
list, and `notes()`. That last one is §4-shaped rather than a gap. `offline:
false` is a slow start in a browser tab at a desk and total silence on a
wall-mounted board; `makesFile: false` means "will not be levelled to match the
others" on that board and "cannot be saved at all" in the product whose entire
output is a recording. Same catalogue fact, opposite weights, so the module says
neither and says the one sentence all three had already agreed on — the note
about a voice that crams single words — in its own two languages.

*Amended 2026-09-18.* A Svelte component as well,
`@lautstark/stimmquelle/svelte/VoicePicker`, under §6.8 beside the METACOM
panel. Same options, same emitted markup, same words; the in-flight job is the
component's own, and `lang` is a prop. The same three products import it;
vorlaut-editor still takes the `Pickable` type from the vanilla entry. What
stays with the product is unchanged from the paragraph above.

### ~~5. The Sammlung shell~~ — and why it is not being extracted

The row above this one used to be a single **L**: the registry, the sidebar list
with counts, the active item, create-with-a-date-name, the debounced rename, the
delete confirm, "there is always one", collapse-and-remember, behind an adapter
saying what is inside a Sammlung. It was designed on paper first, and the paper
is the reason it is not being built. This is the most useful thing in §5, because
without it somebody re-proposes the shell in six months from the same audit that
suggested it the first time.

**The adapter does not come out small.** Written honestly it is `list`,
`create`, `rename`, `remove`, `count`, `activate`, `collapsed.read`,
`collapsed.write` — eight methods — plus a bag of strings and a flag for arity.
It can be made to *look* like five by saying "pass your existing repo object"
for the first four, since all three have one; that changes the field count and
not what a product has to supply, so it is not an answer.

**Three things do not fit in an adapter at all.**

*The sidebars are not the same object.* bildhaft's holds a search over every
sentence whose results replace the list; the other two do not. This used to be a
three-way split — vorlaut's was neither a drawer nor a searchable rail — and
half of it closed on 2026-08-25 when §3.1's narrow-screen behaviour was settled
and all three became drawers below 820px. What is left is bildhaft's search,
which is a real difference and enough on its own: "the sidebar list" is still a
shared thing living inside sidebars that are not the same.

That this argument got *smaller* without changing the answer is worth noticing.
Converging the drawer was worth doing on its own merits, and it moved the shell
question by nothing at all, because what stops the shell was never the part that
was easy to agree on.

*The three disagree about who owns the DOM.* bildhaft's sidebar is already
`sidebar(handlers) → {node, render(state)}` — props in, node out, which is the
shape an extracted shell would have. vorlaut and mitreden reach into
`getElementById` for a page they do not own and repaint imperatively. A shared
shell has to pick one, and picking bildhaft's means the other two restructure
their page wiring — work the **L** did not include. §3.1 settles that the page
*is* a sidebar shell and says nothing about this.

*There is a live layering disagreement underneath it.* Create-with-a-date-name
is one of the eight things the shell was to own, and it lives in the **repo** in
mitreden and bildhaft and in the **shell** in vorlaut — whose own comment
explains why it had to move up there, since the storage layer has no language to
name anything in. That is a disagreement about where the seam goes, not about
packaging, and an adapter written over it would freeze one product's answer into
the other two.

**What was actually shared is 5a and 5b**, which are both **S**, both landed
independently, and neither needed the arity question, the DOM-ownership question
or the layering question answered first. What is left of the old #5 after them —
create, the delete confirm, "there is always one", collapse-and-remember — is
four call sites per product, and they are mostly wording and storage, which is
exactly where §1.3, §1.7 and §4.3 already record the differences as correct.

**If somebody wants to revisit this**, the thing that would change the answer is
not more agreement about rows. It is the DOM-ownership question being settled in
§3, and mitreden's storage moving to §2.1. Those are worth doing on their own
merits; the shell is not the reason to do them.

**Related, and not an extraction.** §2.1 asked two products to move to `idb`
with real stores; both did, on 2026-08-24, and that rule now has nobody
diverging. Nothing shared came out of it, which is why it was never on this
list. It used to be filed here as something the Sammlung shell wanted done
first — and now that it is done, it is worth saying plainly that it did not
change the answer above: all three products keep their libraries in indexed
stores and the shell is still not extractable, because what stopped it was
never the storage. It was the three sidebars, the DOM-ownership question and
the layering disagreement. One of the two things that would reopen this has
happened; the other has not.

**Reopened 2026-09-17, and it comes out half true.** The entry above named two
things that would change the answer: the DOM-ownership question being settled
in §3, and mitreden's storage moving to §2.1. The storage moved on 2026-08-24
and changed nothing, which is recorded above. **The DOM-ownership question is
now settled, and by something none of this anticipated** — all four products
are Svelte, so props in and markup out is not bildhaft's answer winning over
two imperative repainters, it is the only shape any of them has left. Nobody
restructured a page wiring to get there; the framework decision did it on the
way past.

So the sidebar *is* being extracted, as §6.3, and the paragraph above that said
it could not be is spent. Three corrections to what it claimed, each worth more
than the conclusion it is amending:

- **bildhaft's search is not what stopped it.** The entry called it "a real
  difference and enough on its own". It is a real difference and it is a
  *snippet*: bildhaft replaces the primary list while a search is running, and
  a seam that can be replaced rather than only decorated says that in one prop.
  What made it look load-bearing was that the only shape on offer was an
  adapter with a fixed list in the middle of it.
- **There are three sidebars, not three of four.** wochenwerk has none, and
  never did — the audit that suggested the shell the first time was written
  when there were three products. A fourth arriving without the thing is not
  evidence against sharing it.
- **The adapter is still not worth writing, and that half of the entry
  stands.** What §6.3 takes is the furniture — the column, the drawer, the
  scrim, the reveal, the topbar, the host the rows are drawn into, the settings
  door. What it does not take is the eight methods: create, rename, the delete
  confirm, "there is always one", collapse-and-remember. Those are still four
  call sites per product and still mostly wording and storage, and the layering
  disagreement the entry names — create-with-a-date-name living in the repo in
  two products and in the shell in the third, for a reason that product wrote
  down — has not moved at all. An adapter over it would still freeze one
  product's answer into the other two.

The lesson the entry was written to carry survives intact, and is now better
evidenced: **what stopped the shell was never the rows.** It was the three
sidebars, the DOM-ownership question and the layering disagreement. Two of
those are gone; the third is the one that was actually load-bearing, and it is
why what comes out is a shell and not a Sammlung.

*Amended 2026-09-18.* Built, adopted, and the row above points at §6.3. The
reopening says what changed the answer; this says what came of it. What was
extracted is the furniture it named: the column, the drawer below 820px, the
scrim, the reveal, the top bar, and the rows — those still through
`@lautstark/design/collections`, with one seam added, a per-row `after` that
takes a `Node` and moves it rather than drawing it, so vorlaut's page list can
follow the open row without a remount. bildhaft, mitreden and vorlaut-editor
import all four components. wochenwerk has no sidebar and imports none, which
§6.3 says first.

What was deliberately not extracted is the adapter, and the component's own
props are the proof. `Sidebar` takes an id and a `closeId`, a label for the
column and one for the `✕`, `drawer`, `collapsed`, a bindable `showing`,
`ondismiss`, and four snippets. It has no `create`, no `rename`, no `remove`,
no `count`, and nothing in it reads or writes a preference: `collapsed` arrives
as a value, and the product keeps it where §1.3 says. So create-with-a-date-name
is still the repo's in two products and the shell's in the third. The delete
confirm is still each product's `<dialog>` under §1.7, asking the question §4.3
says differs. "There is always one" is still each product's own, §1.9. And the
collapse control is still the product's, drawn inside the brand snippet with
the wiring the component hands it. Four call sites per product, mostly wording
and storage, exactly as the entry said. What is gone is everything around them,
and that was the L.

---

## 6. The shared components, and what each of them is

Written 2026-09-17, after all four products moved to Svelte 5 and the
two-consumer bar was met several times over. §5 is about *what* to extract and
in which order; this section is the extraction itself — one entry per
component, saying what it takes, what it draws, and which of the four answers
it settles on when the four disagreed.

**Why it is a section rather than four ADRs.** The components are being written
once and adopted four times, and the thing that goes wrong in that shape is not
the writing. It is that the fourth adopter finds a prop that was shaped for the
first, and either bends its markup to fit or quietly keeps its copy. So the
reconciliation is written down before the code, against all four
implementations at once, and an adopter that cannot use a component as
specified has found a defect in the spec rather than a reason for an island.

**And the first draft of this section was read back against all four products
before any of it was built.** That pass found about forty defects in it,
including one silent correctness bug (§6.2's `open`), two claims about rules
nobody had opened (`#legal`'s width, wochenwerk's theme boot), a
misattributed measurement, and a compliance census that was wrong twice over.
Every one of those is corrected below rather than quietly fixed, because the
useful thing about this section is not that it is right — it is that it can be
checked, and the checking is what made it right.

### 6.0 The rules that hold for every entry

**A component lives in the package that owns its subject, not in the package
that owns its look.** `@lautstark/design` gets the furniture — the sheet, the
panel, the sidebar, the small pieces. A panel *about* backups goes to
sicherung, one about a licensed symbol folder to bildquelle, one about voices
or a speech key to stimmquelle. The test is which package would have to change
when the thing itself changes.

**A provider package does not gain design as a runtime dependency.** Today the
coupling between the two is nominal: a panel emits a class vocabulary and
design draws it. That direction is what makes §4.12 affordable, and reversing
it would make every provider release wait on a design release. The Svelte
panels keep the same bargain — they emit the vocabulary and import nothing from
design. Where a provider panel needs the sheet or the panel frame, the *host*
supplies it and passes the provider's panel in as content.

**Raw `.svelte` sources, compiled by the consumer.** design keeps no build step
(§7 of design.md and the whole argument for a dependency-free generator), and
none of the packages grows one for this. Measured on 2026-09-17 against the
versions the family actually has: a dependency's `.svelte` compiles in the
consumer, its scoped `<style>` is emitted into the consumer's CSS bundle, and
its `.svelte.ts` rune modules compile too. What makes that work is the
**`svelte` export condition**:

```json
"./svelte/Sheet": { "svelte": "./svelte/Sheet.svelte", "default": "./svelte/Sheet.svelte" }
```

`@sveltejs/vite-plugin-svelte` looks for a key named `svelte` anywhere in the
`exports` map, and a package that has one is excluded from dependency
pre-bundling and compiled in the consumer's own pass. Without it the build
still succeeds and **dev mode silently pre-bundles a second compiled copy** of
the component and of any `.svelte.ts` state it imports — which for a
module-scope rune means two of it, with the writer moving one and the readers
watching the other. That is a defect no test in this family can see: it is
correct in the build and half-correct in dev. Declare
`"peerDependencies": { "svelte": "^5" }` beside the condition, and add the
directory to `files`.

**A shipped component imports the package's published entry, never its own
`src/`.** All three provider packages broke this, none of their suites could
see it, and it blocked the adoption in all four apps for an afternoon. It is the
most expensive thing this section did not say.

The failure: a consumer holds the **published** type, because `exports` points
at `dist` and `tsc` emits `#private;` for a class's private fields. A component
importing `../src/index.js` holds a second, nominally distinct declaration of
the same class, so **a product cannot pass its own object to its own
component**:

```
Type 'Ablage' is missing the following properties from type 'Ablage':
  #options, #folder, #status, #listeners, and 18 more.
```

Three things make it worse than a type error, and each was measured:

- **The build succeeds and ships two copies.** Not only of the class — of every
  module the components reach. Removing bildquelle's duplicate took **32,913
  bytes** out of a consumer's bundle.
- **It reaches the consumer's compiler options.** Pulling a package's `src/`
  into a consumer's type program pulls in everything beside it; wochenwerk's
  typecheck failed on a BigInt literal in a stimmquelle module it never uses,
  and the only way through was raising that product's `target` from ES2017.
- **The consumer-side workaround looks like a fix.** Two products got a green
  typecheck by casting the identity away at the call sites, each with a comment
  saying the package must fix it. Both backed it out. A cast there hides the
  duplicate bundle and the `tsconfig` bill behind a green check.

So: anything a consumer could be holding — a class, a status union, a provider
interface, anything crossing a prop boundary — comes from the published entry.
Something a consumer never holds may stay internal, and a `WORDS` table is the
clear case; judge each import by "could a consumer be holding this?" rather than
by a blanket rule. In practice a whole module usually moves anyway, because
leaving one export behind buys the duplicate copy back for nothing.

Two consequences, both paid once per package: `svelte-check` then needs `dist`,
so the gate builds before it typechecks; and **the package's own tests must
import the way a consumer does**, or they go on being blind. That last is the
fix — the imports are the symptom. Each package now carries a guard asserting
nothing under `svelte/` reaches outside it except into the published entry, and
that guard fails with the rule rather than with the double-named type error
nobody could read.

Either spelling of the entry works and both are in use: `../dist/index.js`
resolves directly, the package's own name resolves through `exports` exactly as
a consumer's import does.

**A `.svelte.ts` must not reach a `tsc` build.** werkzeuge and the three
provider packages all build `src/` with `tsc`, which emits `$state(0)` as a
call to an undefined identifier and cheerfully publishes it. Any rune module
shipped as source is excluded from `tsconfig.build.json`'s `include` and
reaches consumers only through the `svelte` condition.

**Scoped styles are the §4.12 mechanism, the class vocabulary is still the
contract, and neither of them settles the cascade.** A shared component's own
layout goes in its `<style>` block, which travels with it by construction. What
must *not* go there is a name the products already speak: `.btn`, `.field`,
`.panel`, `.sheet`, `.collections__*` and the rest stay in `components.css`.

The part the first draft missed: **every guarantee here is about specificity,
and some of these products have rules that turn on source order.** vorlaut has
two written down — `[hidden]` losing to `.reveal` and `.scrim` "further up this
file", and `dialog.sheet--page` having to out-specify `dialog.sheet--button`
rather than merely follow it. A scoped block emitted "into the consumer's
bundle" says nothing about *where* in the bundle, and that is the bundler's
answer, not ours. So: **a shared component's scoped rules may not rely on
beating a product rule of equal specificity.** Where a product must win, it
wins by specificity or the component takes a prop.

**The contract tests catch this in three packages and in none of the apps.**
sicherung, bildquelle and stimmquelle each hold their panels' emitted classes
against `components.css`. wochenwerk, mitreden and bildhaft have no such test,
and **vorlaut has no contract test at all** — its only guard against vocabulary
drift is five visual baselines. That is worth knowing before renaming anything
over there.

**`emittedClasses()` needs one change, and it was measured.** A component with
a `<style>` block puts its scoping hash into `classList` beside the real names —
a panel emitted `["panel", "svelte-1fnslke", "section", "state", "body"]`. The
hash has no selector in `components.css` and never will, so an unmodified
contract test fails every Svelte panel that styles itself and reports a hash as
the missing class. The helper skips `/^svelte-[0-9a-z]+$/`.

**`drawnClasses()` comes home in the same pass.** All three packages carry a
character-identical copy and all three say in their header that it belongs in
design. A design release can carry it now, so it does: `@lautstark/design/css`
exports `drawnClasses()` and `emittedClasses(root)`, the latter with the filter
above — precisely the kind of thing that should be learned once. The
`KNOWN_MISSING` maps stay per package: they are dated local exceptions, and
sicherung's guard test, which asserts its three exceptions are *still* undrawn,
stays with them.

**The test runner needs `resolve: { conditions: ['browser'] }`.** Without it
vitest resolves svelte's `server` export, `mount()` throws
`lifecycle_function_unavailable`, every test in the file fails at once, and the
message says nothing about configuration. And mitreden cannot use the full
plugin in vitest at all — it ships twelve lines of `compileModule` at
`enforce: 'post'` instead, and the toolchain's vitest base sets no
`server.deps.inline`, so a `.svelte.ts` arriving from `node_modules` is
externalised and never reaches that transform. Any package shipping one owes
its consumers that line.

**Every shared component takes an `id`.** This is the correction that touches
the most tests. mitreden's suite is built on ids — `#infotitle`, `#infobody`,
`#setupclose`, `#p-lang` through `#p-danger`, and `#voicestate`, `#azurestate`
and `#datastate`, which are the **mask locators** for its visual baselines.
vorlaut's is the same: `#voiceClose` alone is clicked in fourteen places, and
`tests/unit/settings_panels.test.ts` reads the markup as *text*, matching
`/id="(\w+Panel)"/`. A component that cannot emit an id does not silently break
those — it breaks the masks, which is worse, because an unmasked clock makes a
baseline flaky rather than red. So `id` is a prop on Sheet, on Panel, on the
Panel's state span, and on anything else a suite currently names.

**`aria-pressed` takes a boolean expression.** `components.css` selects
`[aria-pressed="true"]`, and Svelte compiles `aria-pressed={x}` to
`set_attribute`, which removes only on `null` — so `false` becomes the string
`"false"` and the DOM is identical to the ternary's. vorlaut's
`? "true" : "false"` exists as a guard against a vanilla helper writing a bare
attribute, which Svelte markup cannot do. One form, and it is the boolean —
and it is safe **only** because Svelte does not drop `false`, which matters
because vorlaut's own stylesheet records that absent and `"false"` are
semantically different and that its export cards deliberately carry neither.
**`aria-current` is not the same question** — it is a token attribute, so
`"true"` or absent is right, and `drawCollections` is already correct.

**A shared component carries no German.** Words arrive as props — including
`closeLabel`, which the first draft used in markup and declared in neither
signature. It is not a nit: vorlaut's `shell/dialog.ts` exists solely to name
the two dismissals once, and counts the cost of not doing so at "seventeen
chances for one of them to drift, the worst count in the family". A
declarative `<Sheet>` has no wrapper to route through, so `closeLabel` is a
required prop and the products pass their own `t()`.

The two exceptions are the ones §4.12 already records: a module that draws its
own fixed furniture carries that furniture's words in every language the family
reads, and language names are named rather than translated.

---

### 6.1 `@lautstark/design/svelte/Sheet`

**The one dialog idiom.** Both openings, one component, one markup.

```svelte
<Sheet bind:open {id} title={…} closeLabel={…} {panels} {wide} class={…} onclose={…}>
  {#snippet head()}…{/snippet}     <!-- optional; replaces the <h2> -->
  …body…
  {#snippet foot()}…{/snippet}     <!-- optional; the .foot is drawn only with it -->
</Sheet>
```

`open` may be bound or one-way. Two of mitreden's three sheets hold a
`Page | null` and a `string | null` rather than a boolean, and `bind:` cannot
take a `$derived`, so they pass `open={x !== null} onclose={() => x = null}`.
Both forms are supported and neither is the blessed one.

And the imperative half, in `./svelte/sheet`:

```ts
interface Handle { close(): void; dialog: HTMLDialogElement; body: HTMLElement }
function openSheet<S>(options: {
  title: string | (() => string);
  closeLabel: string; id?: string;
  panels?: boolean; wide?: boolean; class?: string; state: S;
  body: Component<{ s: S; handle: Handle }>;
  foot?: Component<{ s: S; handle: Handle }>;
  head?: Component<{ s: S; handle: Handle }>;
  onClose?: () => void;
}): Handle;
```

**`title` takes a thunk, because one product rewrites it on every keystroke.**
wochenwerk's appointment sheet renames the dialog as the title field is typed
into, and five of its e2e cases find that dialog by its *current* name. The
first draft blessed the behaviour and gave it no mechanism; today it survives
only because `handle.dialog.setAttribute` reaches past the component, which
works until anything re-renders the attribute. A thunk is the mechanism.

**`openSheet` is a name vorlaut already has**, for its picture-column sheet,
and `parts.ts` records that its own frame opener is called `openParts` for
exactly that reason. The shared one keeps the obvious name and vorlaut imports
it aliased; the collision is named here so nobody resolves it by renaming the
local one, which is a whole shape rather than a frame.

`Handle` is vorlaut's superset — `body` is on it because a caller sometimes has
to reach the region. **`openSheet` returns a handle and never a promise.** A
caller that wants an answer settles its own promise from the foot's presses
with a `settled` guard and uses `onClose` only for the dismissal paths, which
is §3.4's rule. **mitreden's `askPenExport` did not do that** — it resolved
from `close` alone, which §3.4 spells out as the shape that "hangs forever on
any host that closes the dialog without firing it", and two comments in that
file argued for it. It settles from the foot's presses behind a `settled` guard
as of 2026-09-17, with `onClose` covering only ✕, Escape and outside, and both
comments are rewritten. §3.4's divergence line is true again.

**Emitted markup**, identical for both openings:

```html
<dialog id="…" class="sheet[ panels][ wide][ …class]" aria-label="{title}">
  <div class="head">…head snippet… | <h2>{title}</h2>
    <button class="btn icon" type="button" aria-label="{closeLabel}">✕</button></div>
  <div class="body">…</div>
  <div class="foot">…</div>
</dialog>
```

- **The ✕ is `.btn.icon`**, which is what `@lautstark/design/dialog` has always
  emitted. The six hand-written sheets — mitreden's three and vorlaut's three —
  use `.btn.quiet.icon`, and three of them name that as the reason they could
  not adopt the frame. The frame wins, because converging the other way would
  move every sheet in the family that already goes through it, and those are
  not the copies being replaced. Two of vorlaut's also carry a `title`
  attribute beside the `aria-label`; that tooltip goes, and this sentence is
  where it is recorded.
- **The heading is `<h2>`.** vorlaut's three sheets use `<strong>` with only
  `flex` and `font-weight: 600` restored, so their headings are a genuinely
  different size. They move to the shared one.
- **The accessible name is `aria-label`, from `title`, always.** Five of the
  six hand-written dialogs have no accessible name at all and one uses
  `aria-labelledby`. vorlaut's `#legal` is that one, and it is deliberate — one
  dialog with three swappable prose sections, whose heading is `$derived`, "so
  a reader that announces it says 'Impressum' while the Impressum is showing".
  A thunked `title` preserves that; a fixed string would not, and the first
  draft got the right answer for the wrong reason.
- **`head` replaces the `<h2>`; it does not sit beside a hidden one.** That
  removes one of wochenwerk's two repairs. The other — rewriting `aria-label`
  as the draft changes — is what the `title` thunk removes, and the two
  together are the whole of that sheet's reaching past the frame.
- **`class` lands on the `<dialog>` itself, at construction.** The reason is
  not specificity, which the first draft got wrong: `dialog.sheet--page`
  out-specifies `dialog.sheet--button`, a modifier on the *same* element. The
  real reason is that six of vorlaut's rules are **direct-child** selectors —
  `.sheet--button > .body`, `.sheet--page > .body`,
  `.sheet--button > .body > .notice`, `.sheet--button > .foot`, and two more —
  and a wrapper breaks all six.
- **`.body` is always present and always carries the class.**

**Widths** stay the three tokens selected by `panels` and `wide` (§4.14).
vorlaut's 720px and 520px modifiers come through `class`. **`#legal`'s 520px
does not**, and the first draft said it did without opening the rule: it is an
ID selector, and the comment above it says the id is load-bearing — "an id
beats any class, so it quietly outranked whatever components.css drew for a
sheet". Demoted to a class it ties with `.sheet { width: … }` and the winner
becomes bundle order, which §6.0 has just forbidden relying on. It keeps its
id, which is why `id` is a prop.

**What this costs, and the first draft undercounted it in kind, not degree.**
Replacing six hand-written dialogs with the shared frame changes their pixels.
The ✕ tier in all six; the heading size in vorlaut's three. And for mitreden's
`#setup`, which today has no body region at all, the cost is **inheritance**
rather than a selector: `.sheet > .body` sets `color: var(--text-dim)` and
`font-size: 14px`, and a child combinator cannot protect descendants. Panel
headings lose their colour; `.where-panel p`, `.where` and `.backup-panel > p`
shift. (`.sheet > .body` has no padding at all, so the first draft's "the body
class and padding in mitreden's two" was wrong twice in five words.)

That reaches **five** of mitreden's six baselines, and one of them —
`wo-alles-liegt.png` — photographs two *other packages'* panels, which its own
test file says is exactly what that shot exists to watch. Re-recording it as
part of a design-package change destroys the evidence it was taken for. **That
one is not re-recorded on this pass**: either the panels keep their colour by a
rule that says so, or `#setup` keeps a body-less shape until the two can be
separated. It is the one place in this section where the convergence waits.

For vorlaut the unit is not sheets either: ten of its fourteen baseline files
are affected and four of the five affected tests are panel close-ups, which
§6.1's carve-out does not cover. Its `-linux` half cannot be recorded on a
development machine and goes through `baselines.yml`. And `#legal` and
`#collectionSheet` have **no baseline at all**, so their pixel changes are
invisible to the suite — the promise to record before and after cannot be kept
for them, and saying so is better than implying it was.

**Nothing that already went through `openDialog` moves.** wochenwerk and
bildhaft have no hand-written dialogs, so §6.1 costs them nothing.

**Adopted, and it cost two surfaces their focus without going red.** This is
the one finding of the adoption that would have shipped. Three of vorlaut's
bodies take focus when they mount — the picture column's search field, the
talker's set card, the send sheet's last octet — and that used to be "after the
sheet is shown", because `openDialog()` built and showed the dialog before any
body existed. `Sheet` shows it from an `$effect`, and a child's effects run
before its parent's, so all three were focusing inside a `display: none` dialog
and `showModal()` then took focus to the ✕.

**One of the three had an assertion and went red. The other two had none and
would have regressed in silence** — a field that no longer takes the keyboard on
open is exactly what a suite does not notice and a person notices within a
second. Both gained one.

The fix a product needs today is one `tick` between the frame being shown and
the body reaching for focus. The fix the package owes is to stop the ordering
being something a consumer has to know: a body that focuses on mount is the
normal case for a sheet, not the exotic one. Until that lands, **a body that
focuses at mount must wait a tick**, said here rather than left for the next
product to find with an assertion it may not have written.

**And the entry was short by three ids.** `Sheet` took an `id` for the
`<dialog>` and none for the ✕ or the `.body`, and both are locators: mitreden
finds `#infoclose`, `#setupclose` and `#colvoiceclose` and reads `#infobody`,
and vorlaut clicks `#voiceClose` in fourteen places across six spec files.
mitreden adopted the frame first and wrote them on afterwards through the
handle's own `dialog` — which works, because the frame declares no id on either
element and so never renders over one, and is still a reach past the component.
`closeId` and `bodyId` are props as of design v1.35.0, for the same reason `id`
is — and `titleId` as of v1.40.0, for a reason worth its own sentence. Without
it a product that needs an id on the heading has to pass a `head` snippet
reproducing the heading the component would have drawn: a snippet override
existing for an attribute, which also silently takes the heading over, so the
day the frame changes what a heading is, the products carrying one do not
follow. mitreden had one and deleted it when the id turned out to be read by
nothing; vorlaut has two, read in three e2e places, and they are the evidence.
Ignored when `head` is given, since then the heading is the caller's anyway.

**And the fork this entry left open for `#setup` has been taken: the panels keep
their colour by a rule that says so.** `#setup` takes the frame's `.body`, and
mitreden's stylesheet hands back the only two things `.sheet > .body` sets —
`color` and `font-size`, both inherited — as `inherit` rather than as two
literals, so nothing under the region inherits anything it did not before and
the rule cannot drift from the one it answers. That is pixel-neutrality by
construction rather than by measurement, and `wo-alles-liegt.png` came back
byte-identical on both platforms, which is what that shot is for.

**Built, and one thing the entry did not foresee.** wochenwerk adopted the
frame first and found it: `openSheet`'s contract is a piece of state handed to
a body component, and the moment that state travels through a component
boundary Svelte's development-mode ownership validator starts objecting to the
body mutating it — `ownership_invalid_mutation`, once per mutation site.

It is not a regression in the products and it is not shipped: the check is
compiled out of the production bundle, and it was silent before only because
`mount()` from a controller module has no parent component to own anything.
What changed is that the imperative half now goes through one component on its
way to `Sheet`, so there is an owner where there was none.

Three things follow, and the third is the one to act on:

- **A consumer cannot fix it.** The validator exempts a mutation on three
  conditions and a body component can reach none of them; declaring the prop
  `$bindable` in the child does not help, because the check reads the
  *incoming* props descriptor rather than the child's declaration.
- **It is console noise in `npm run dev` and in an e2e run, not behaviour.**
  Nothing renders differently and the production bundle contains none of it.
- **It is the package's to fix**, and the fix is to stop passing the state
  across that boundary — mount the body, head and foot into the regions `Sheet`
  has drawn, the way every product did before the extraction, so `Sheet` goes on
  being the only file that knows what a sheet looks like while the state never
  acquires an owner. Until that lands, every product adopting `openSheet` with a
  body that writes to `s` will see the warnings, and the right response is to
  recognise them rather than to work around them.

**Not converged, and recorded so the next reader does not try.** The scroll
model is two answers — bildhaft and vorlaut give `.sheet` a flex column and let
`.sheet > .body` scroll, wochenwerk and mitreden let the whole dialog scroll.
The flex form is better and moving it into `components.css` would touch every
sheet in four products including ones this pass does not otherwise open. A
deferral, not a blessing, so §4 gains no entry. Likewise `::backdrop`, which
§4.11 already holds open.

---

### 6.2 `@lautstark/design/svelte/Panel`

```svelte
<Panel {id} stateId={…} section={…} state={…} group="settings"
       bind:open class={…} current={…}>…body…</Panel>
```

```html
<details id="…" class="panel" name="{group}" open>
  <summary><span class="section">…</span><span class="state" id="…">…</span></summary>
  <div class="body …class">…</div>
</details>
```

**`open` is two-way, and the first draft's one-way prop was a silent
correctness bug.** `name="settings"` is the native accordion: opening one panel
makes the browser **remove another's `open` attribute directly**, and Svelte
never sees it. The caller's state still says open. On reopen the caller sets it
true again, Svelte's `set_attribute` short-circuits because its own record
already says `true`, no write happens, and the sheet reopens with everything
folded. So `open` is `$bindable`, written back from `ontoggle`. "The re-fold
belongs to the caller" was a correct allocation resting on a false premise
about what a caller can do.

**The body class is `.body`, and it takes an optional extra class.** Four
spellings today — `.panel__body` (wochenwerk), `.body` (mitreden, bildhaft),
`.setting` (vorlaut) — and `components.css` has drawn `.panel > .body` since
the panel went in. But the two outliers are not carrying *padding*, they are
carrying **layout**: wochenwerk's is `display:grid; gap:10px` and vorlaut's is
`flex-column; gap:6px`, and in vorlaut that gap is the only vertical separation
most of those bodies have, because the rules beneath it deliberately zero every
margin. Drop it and two label/input pairs in the Azure panel collapse flush and
two consecutive notes run together as one paragraph.

A gap cannot go into `components.css` either, because **mitreden deliberately
chose child margins instead and has a comment saying so**, and bildhaft has no
panel rule at all. Two products want a gap, two do not, and adding one would
move the two that do not.

So the body takes a class, exactly as the dialog does, and wochenwerk and
vorlaut keep their arrangement under their own name. That also preserves
wochenwerk's `> p:empty { display: none }`, which exists so the Azure panel's
persistent status paragraph does not spend 37px while empty — a rule the first
draft would have killed without noticing.

Vorlaut's `.setting > .row--apply` survives on the same mechanism. Its `-16px`
margin is coupled to a 16px inline padding, which the shared rule also has; but
its **bottom** padding goes 4px → 22px, putting 32px of dead air under a rule
that had 14px, and that is asserted in e2e and visible in a baseline. It is a
real change and it is budgeted, not hidden.

**A `{#key}` may not wrap a panel that is a member of an accordion.** vorlaut
found this rebuilding its collection sheet: destroying and recreating a
`name="…"` member puts the old and the new one in the document together for an
instant, the browser closes one of them, and the one it closed still has
`bind:open` attached and writes `false` into the record the new one reads. That
is this section's own bug through the other door — the browser writing the
attribute behind Svelte's back — and the binding is what makes it reachable.
Key the *body* rather than the panel: whatever the key exists to discard is
content, and the accordion member should outlive it. Related and the same
shape: binding an absent key of a record is binding `undefined` to a prop with
a fallback, which Svelte refuses at boot, so seed the record.

**`name="settings"` everywhere**, which all four already do. vorlaut's second
sheet keeps `name="collection"`; two exclusive groups in one product is
correct, and §3.5's argument is about one column at a time rather than one name.

**Arrival state is the caller's, and §3.11 says what it must be**: Sprache
first and the only one open. **The first draft's compliance census was wrong
twice.** wochenwerk is not out of compliance — it has no language setting at
all, no i18n module, both pages hardcoded `lang="de"`, and §3.11's own
divergence list is about three products and says "Diverging: nobody". Retrofitting
a fourth product into it repeats the exact mistake §5's reopened entry corrects
for the sidebar, two entries earlier. And **mitreden is** out of compliance, on
every reopen: its sheet is mounted for the life of the page and its `open`
attribute is set once at mount, with no re-fold. That is the unbudgeted fix
this section actually found.

**`tests/unit/settings_panels.test.ts` reads the markup as text**, matching
`/id="(\w+Panel)"/` and `/id="(\w+Panel)"[^>]*\bopen\b/`, and its header says it
does so on purpose, so rendering is not a fix. The `id` prop answers the first.
The second needs the arrival panel to carry a literal `open` and the others
none — which the two-way binding makes expressible, and which a blanket
`open={arrival === …}` on all nine would not.

---

### 6.3 `@lautstark/design/svelte/Sidebar` (+ `Scrim`, `Reveal`, `TopBar`)

**Three consumers, not four.** wochenwerk has no sidebar and no Sammlung: its
page is a board, and the `.rail` in it is a decorative `aria-hidden` daypart
strip that shares the name and nothing else.

**And the names move.** bildhaft's `.rail` is the *reveal* affordance;
mitreden's `.rail` is the *column*. The shared spelling is `.sidebar` for the
column and `.reveal` for the affordance. But this is not "each product renames
one thing": bildhaft's `.rail` is a **flex container holding two children**,
the `☰` and a small logo, so `Reveal` is a container that takes a brand
snippet rather than a bare control. And mitreden's rename reaches eighteen CSS
rules plus a **stored settings field**, `railOpen`, which three unit tests pin;
renaming only the CSS leaves `body.railed` as the odd name out, and renaming
the field is a migration. Budget it as such.

**`components.css` draws none of this.** There is no `.sidebar`, `.scrim`,
`.reveal` or `.topbar` rule in it. So unlike the sheet and the panel, this
component has no shared vocabulary to emit against and its own layout lives in
its scoped `<style>` — with §6.0's order caveat in force. One thing it cannot
own: mitreden's `--sidebar-w` is consumed by a rule on `<body>`, and no
component owns the body. The token is published by the product.

```svelte
<Sidebar {id} {drawer} {collapsed} ondismiss={…} oncollapse={…} label={…}>
  {#snippet brand()}…{/snippet}
  {#snippet search()}…{/snippet}
  {#snippet sections()}…{/snippet}
  {#snippet foot()}…{/snippet}
</Sidebar>
```

**The section seam is one snippet, not three.** The first draft had
`above`/`primary`, and bildhaft shows why that is wrong: the `<h2>` is part of
what a search swaps (Sammlungen becomes *n* Treffer), so the component must not
draw a heading; and a component-owned wrapper around `above` leaves an empty
section with a 20px gap while searching. The product draws its own sections,
and the component supplies the column, the drawer, the scrim, the reveal and
the foot around them. That also keeps bildhaft's
`.sidebar__section--words` / `--collections` hooks, which have **no CSS rule at
all** and exist purely so ten e2e selectors can tell the two lists apart — the
first draft proposed a `drawCollections` feature to solve a problem bildhaft
had already solved product-side, and would have deleted the solution on the way
in.

**The element stays `<aside>`**, because bildhaft locates it by
`getByRole('complementary')`.

**The collapse control is the product's**, not the component's. In bildhaft it
lives *inside* the brand row as its third flex child, so a component-owned
chevron and a product-owned `brand` cannot both be true. The component owns the
drawer's `✕` and the `aria-expanded`/`aria-controls` wiring; the brand snippet
receives what it needs to render the collapse control itself.

**The scrim is a focusable `<button>`, and the argument is consistency rather
than necessity.** The first draft claimed mitreden had been "bitten by a layer
with no way out" and cited the wrong comment: that one argues for **keeping the
✕**, which mitreden already has and draws on narrow only. Its scrim comment
argues deliberately for a `<div>`. Two real costs follow, and both must be paid
rather than waved: mitreden's `.scrim` rule has **no `border`**, and with
`box-sizing: border-box` a `<button>` picks up the user agent's
`border: 2px outset ButtonBorder` and draws a frame around the whole viewport —
bildhaft's rule has `border: none` and mitreden's does not. And no test would
catch it, because the one that exists clicks a position. The component's scoped
style carries the reset.

**Built late, because the first build shipped the list above without the two
that needed code.** The ARIA attributes are markup and went in; Escape and the
focus round trip are behaviour and did not, and this entry went on claiming
them. mitreden adopted the component, found them missing, and **declined to
write a product-local copy** — which was right, and is the whole argument of
this section: a copy in one of three products is the divergence the extraction
exists to end. They are in the component as of v1.38.0.

Two decisions inside them. Escape is claimed **only while the drawer is up and
only below the breakpoint** — above it the column is furniture, and Escape
belongs to whatever the person is working in; stealing it from a sheet or a menu
would be worse than not having it. And the listener is on the window rather than
on the `<aside>`, because the press that matters arrives while focus is
anywhere — the scrim, the work behind it, the rows. A listener on the column
only answers presses the column already has.

Focus goes to the `✕` rather than to the first row: it is the way out, which is
what somebody just handed a layer needs to find, and Tab reaches the list from
there in one press.

**820px, and the remembered collapse is ignored below it, not consulted.** The
component subscribes to a live `matchMedia`. **But "one implementation" is not
true for mitreden either way**, and the first draft said it was. Its
`body.railed` rules are on the body and stay media-scoped; the one the
component would take over is `body.railed .sidebar`, and lifting it out of the
media query is a live bug — it out-specifies `.sidebar.open` (0-2-1 against
0-2-0), so a drawer opened on a phone would not appear for anybody who had
collapsed on a laptop. That is the bug the media scoping prevents and the one
mitreden's mobile e2e catches.

**Arity and the open set stay props** — `open: Iterable<string>` and
`onPick(id, additive)`, which §4.1 and §4.2 already record as per product.

**`drawCollections` grows one thing, and it must be a node rather than a
snippet.** vorlaut inserts its page list after the active row, and its comment
is explicit that the host "is made once and moved, never rebuilt", because a
remount on every commit "would take the keyboard out of the list somebody is
arrowing through, on the very press that moved them". A per-row seam that takes
a `Node` and re-parents it with `.after()` does that, because appending an
existing node moves it. A Svelte snippet renders fresh content per row per
paint and reproduces exactly the remount that comment forbids. The first draft
said "slot" in a section whose every other seam is a snippet, and never drew
the distinction that is the whole feature. **bildhaft needs none of this** and
should not carry the API surface: the seam is optional and vorlaut is its only
caller.

**Built 2026-09-17, and four things this entry left open were settled in the
writing.** They are here rather than in the code alone, because each is a
decision somebody adopting the component will otherwise have to reverse-engineer.

*The scoped style beats the product, not the other way round.* §6.0's caveat is
about not relying on source order, and the direction that actually bites here is
the opposite one: a scoped selector carries the hash class, so `.sidebar` in the
component is 0-2-0 and out-specifies a product's plain `.sidebar` at 0-1-0. So
the components carry only the declarations all three already agree on, character
for character — and all three do agree on `.sidebar`'s six, `.sidebar__brand`'s
four and `.reveal`'s five — while every value a product varies (the placement,
the width, the overflow, every `z-index`, the transform the drawer slides on)
stays out. Two consequences: `TopBar` and `Reveal` must own their own
`@media (max-width: 820px)` rules, because a product's copy would lose to the
component's base rule and its bar would never appear; and `.scrim[hidden]` and
`.reveal[hidden]` go in the components, which is the one place the same
specificity fact helps — vorlaut's stylesheet already records that the UA's
`[hidden]` loses to those two class rules.

*The drawer's `✕` is drawn below the breakpoint and not above it*, rather than
drawn always and hidden by CSS. All three stylesheets say that today by id —
`@media (min-width:821px) { #railclose { display: none } }` and vorlaut's
`#sidebarClose` beside it — and the component knows the breakpoint anyway. The
product's collapse control is the mirror image and stays the product's: it
collapses a column, and below 820px there is no column.

*The brand snippet receives a `wired` object* — `aria-controls` and
`aria-expanded` — to spread onto the collapse control it draws. That is the
whole of "the brand snippet receives what it needs": the wiring is the one part
of that control which is about an element inside the component, and the same
object reaches `Reveal`'s and `TopBar`'s brand snippets so all three say the
same thing.

*`showing` is a bindable output.* It is what the live `matchMedia` has already
been applied to — `narrow ? drawer : !collapsed` — and `Reveal` and `TopBar` are
mounted elsewhere on the page and cannot see it. `NARROW`, the query string, is
exported as `@lautstark/design/svelte/sidebar` so the product's own stylesheet
and helper are written against the same string rather than the same memory of
it; a CSS file cannot read it, which is exactly why it is worth exporting.

*`TopBar` owns its `☰` and `Reveal` does not.* All three bars have exactly one
control, first, with the same class, the same tier and the same job, so only the
glyph is a snippet (`☰` by default; two products draw an inline `<svg>`). The
reveal's pair is a flex container whose composition this entry has already
settled as the product's. The bar is a `<header>`, which is bildhaft's element
— one product gains a `banner` landmark and none loses one, and all six
`.topbar` selectors across the three are on the class alone.

**bildhaft's default is a bug, not a difference** — `defaultSettings()` returns
`sidebarOpen: false` while its own reader says an absent preference means open,
and §1.3 says nothing about the default. It becomes open. **It is not free**:
fourteen e2e cases click the reveal unguarded and will time out on a control
that no longer renders, three doc comments assert the opposite, and a
seventeen-line comment about a flake becomes archaeology. No visual baseline
moves.

---

### 6.4 `@lautstark/bildquelle/svelte/SymbolSearch`

It goes to bildquelle rather than design because its subject is a provider: the
search, the eight-state `ProviderStatus`, and the attribution line that is a
licence condition rather than a courtesy. `TileGrid` and `Tile` go to design,
because a grid of labelled picture buttons is furniture and two products drew
it independently under the same two class names.

**And the search does not import the grid.** Those two homes look like a
dependency and must not become one: §6.0 says a provider package does not gain
design as a runtime dependency, and this is the entry where somebody would add
it without noticing. The search emits `.picker__grid` and `.picker__item`, and
design draws them — which is the bargain the vanilla panels have always had,
and it works now because those rules moved into `components.css` with the
components (design v1.33.0). `TileGrid` and `Tile` are for a *product* that
wants the component form; bildquelle speaks the vocabulary.

That is also why the BEM spelling survives in a file whose vocabulary is
otherwise a base class and modifier words. The names are the ones both products
already emit, and wochenwerk carries five more `.picker__item` rules that stay
home — the drag affordance, the carried tile, the thumbnail size, the tight
variant and the dashed empty slot. Renaming would orphan all five for nothing.

**The seam is a parameterised snippet over the answer, not two blocks around
it.** The first draft gave `before` and `extra`, and both are the wrong shape.
vorlaut's home tile and its `act` button are not caller content: they come out
of the *search answer* alongside the hits, and both render inside the results
box. The home tile carries the same `pick__hit` class as a hit and is
**index 0 of the roving-tabindex ring** — so the first draft shipped vorlaut's
arrows and removed the tile they start on. The snippet takes the answer.

```svelte
<SymbolSearch {provider} {words} {chosen} busy={…} minimum={3}
              onpick={(ref, searched) => …}>
  {#snippet lead(answer)}…{/snippet}
  {#snippet trailing(answer)}…{/snippet}
  {#snippet caption(candidate, among)}…{/snippet}
</SymbolSearch>
```

- **`onpick` is handed the word that found the picture**, not the field's
  current value. vorlaut keeps a `searched` mirror for exactly this and records
  the bug that made it so: a search for „trinken" that lands on a pictogram
  filed under „Getränk" used to name the key „Getränk".
- **`busy` suppresses the component's own field and grid.** bildhaft hides
  everything while a crop is in progress, including the search field and the
  results, and asserts it. A snippet around the component cannot hide what is
  inside it.
- **`chosen`** marks the stored choice, which bildhaft draws as an active tile.
- **`caption` is a seam, and the twin disambiguation is a convergence rather
  than a difference.** The first draft filed "bildhaft's METACOM twin captions"
  under per-product. Both bildhaft and vorlaut disambiguate repeated labels —
  one in visible text, one in `aria-label`. That is two products doing the same
  thing and the section should say so.
- **bildhaft's suggestions are not a block above the grid.** They go into the
  *same* results list, merged by the component's own search state, declining if
  anything has been searched since. That is the component's, not the caller's.

**The stale-answer guard is not optional.** bildhaft and vorlaut each hold a
token and drop an answer that is not the current one; **wochenwerk has none**,
and two in-flight searches there land in whatever order they resolve.

**One minimum, three characters, with Enter as the override.** wochenwerk
requires two, bildhaft none, vorlaut three, and vorlaut's is the argued one
with the escape hatch included. The debounce is 300ms.

**Enter searches in the field and does not escape it.** The field claims Enter,
calls `preventDefault` **and `stopPropagation`** — the first draft said only
`preventDefault`, which is not enough: bildhaft's sheet-level handler treats a
non-field Enter as Fertig, and once the field lives inside the component the
product's `target === search` comparison has no node to compare against, so
Enter in the search field would close the picker. A test asserts it must not.
Bildhaft's other two Enter exemptions — a press on a button or link, and a crop
in progress meaning "keep this square" — stay the sheet's and are not this
component's to know about.

**Escape in the field is taken back, but by the caller and not by Sheet.**
`<input type="search">` swallows the first Escape to clear itself, and vorlaut
is the only product that noticed. The first draft put the fix on Sheet;
wochenwerk shows why that is wrong — it nests a second search field inside a
card editor inside the appointment sheet, so a Sheet-level rule would discard
an unsaved appointment and an unsaved card together. The search takes an
`onescape` and the caller decides.

**Roving-tabindex arrows**, vorlaut's, delegated to the results box. Up and
Down are read off `offsetTop` rather than computed in fours, because a taller
first tile breaks the arithmetic; all four arrows call `preventDefault` even
when nothing moves, or the scroll box scrolls out from under the focused tile;
Up off the top row returns to the field; the `{#each}` is keyed. **wochenwerk
has an arrow collision to resolve**: its chosen-symbol grid already answers
← and → for reordering, one element away from the results grid.

**The credit line is computed from the source, not from the results**, so a
search that found nothing still says where the pictograms come from. Under
METACOM the attribution is empty and the component draws nothing rather than an
empty paragraph. It must not reuse bildhaft's `.footer__credit`, which is a
different assertion in that product.

**vorlaut's 31 `.pick__*` rules** either come into the package, which §6.0
forbids, or are rewritten against whatever the component emits. That is
vorlaut's largest single piece of adoption work and it has no contract test
watching it.

---

### 6.5 `@lautstark/design/svelte/TitleField`

One field, one debounced write, `@lautstark/design/rename` underneath
unchanged, and **an `oninput` echo the caller may take**.

That last is the correction. The first draft called this "one field, one
debounced write" and stopped. But `rename.js` takes listeners rather than
properties precisely so a product can keep its own, and two products rely on
it: bildhaft echoes each keystroke into the sidebar row and the top bar, and
vorlaut's page head assigns the model and repaints on **every** keystroke,
because the two lists carrying that name are drawn from the layout. Adopting a
component with only the debounced write moves those repaints to 400ms after
typing stops, which is a behaviour change and the one thing the e2e types then
asserts.

`class` is a prop too: vorlaut's page head is `.pagehead__name`, not
`.title-input`, and it carries its own id, placeholder and label.

**Three caret mechanisms become one prop.** mitreden reaches a component
instance method through two levels of props; bildhaft sets a `$state` enum an
effect reads and acknowledges; vorlaut calls a module singleton. Bildhaft's is
the shape, because it is the only one that does not couple the producer to the
consumer's identity.

`select` is a prop, true by default, false for vorlaut's page head whose
invented name is a placeholder rather than a name.

**And it carries the attributes a field carries.** bildhaft's sentence card was
the one call site that could not adopt it: its field has a `maxlength` and a
`title`, and two of its e2e cases read that title — one for its text and one for
its absence. With no rest props both would have been dropped in silence, which
is the worst shape a component gap can take: the adoption looks done and two
attributes a suite was reading are quietly gone. Added in v1.39.0, with the
eight attributes the component owns excluded from the type so a caller cannot
take `class` or `aria-label` away from it by accident.

bildhaft reported it and declined to adopt rather than dropping the two
attributes, which is the same call mitreden made about `Sidebar`'s missing
Escape. Both were right, and both are why the component changed instead.

**`refresh()` before focusing is free and becomes the rule.** It is a no-op
when the field already agrees, and it closes the window where a create button
has moved focus away.

**vorlaut's page head is the one rename field still on a hand-rolled guard**,
and it checks one of `refresh()`'s three conditions: it declines while focused,
but not while a write is pending and not when the value already agrees. That is
the in-flight-repaint bug `rename.js` was written for, still present in the
product that found it.

Enter is `renameField`'s: prevent the default, blur, let blur write. **Escape
is nobody's** — no product handles it, it does not revert, it does not cancel a
pending write. Left as it is, and named so the absence is a decision.

---

### 6.6 `@lautstark/design/svelte/Crop`

One component, both call shapes. bildhaft's is already a Svelte component whose
state is runes; vorlaut's is a DOM factory adopted through the vanilla host.
The component form wins — but vorlaut reaches `cut()` and `close()` through the
object its factory returns, and a component returns nothing, so the component
exposes them the way its sheet already exposes a settle closure. The first
draft said "vorlaut's factory goes" and did not say how the handle arrives.

The model, the constants and most of the comments are already the same file
twice: `FRAME` 0.84, `CLOSEST` 4, the two-per-cent square tolerance, the
`side * 0.04` keyboard step, the inverted drag mapping, the zoom about the
centre. One error string is verbatim identical and several comment blocks are
the same argument with "card" and "key" swapped.

**The output policy is four fields, not three**, and the first draft got both
halves of it wrong.

- `type` must be a sentinel or a callback. bildhaft **preserves the source**:
  jpeg stays jpeg, everything else becomes png. A MIME string cannot say that.
- `cap` must be nullable. bildhaft is **uncapped** — the square's own pixels,
  because print must not upscale or downscale — and four of its crop assertions
  depend on it.
- `quality` is a fourth field: 0.92, applied only when the encoding is jpeg.
- `colorSpace`.

**And two claims in the first draft were simply false.** vorlaut's 512 is not
"the device's format from the exchange spec": it is the **tablet package**
constant, the spec calls 512 a *recommendation* the format tolerates violating,
and it is not one of the seven pinned device numbers and has no fixture holding
it. It also never *enlarges*, which "capped at 512" loses. And vorlaut never
chose sRGB — it calls `getContext("2d")` with no options and inherited the
default. "Neither is a default the other can take" overstates a decision only
one product made.

**The P3 note is bildhaft's and must be quoted as what it is.** It measured a
stored Display P3 red of (254,0,0) coming back (235,50,36) — an on-screen
colour-management measurement about photographs. The first draft wrote "a print
at the wrong gamut was measured there", which is not what was measured. Do not
launder a measurement into an anecdote.

Two fixes that fall out of writing it once: **`touch-action: none`**, which
vorlaut has and bildhaft's `.crop` does not, so the first drag with a finger
scrolls the dialog; and **`stopPropagation` after the arrow keys**, which
bildhaft has so the picker's Enter handling does not see a keystroke meant for
the picture.

**Built 2026-09-17, and this is how the handle arrives.** `cut()` and `close()`
are **instance exports**, reached through `bind:this` — the mechanism
`TitleField.flush()` already uses in this package, and the same bargain the
sheet's settle closure makes. `focus()` comes with them, because bildhaft has
it and a caller that has just swapped a picture for a choice has to put the
caret in it.

The model, the constants and the encoder are `@lautstark/design/crop`, beside
`./rename` under `TitleField` and `./dialog` under `Sheet`: `cut()` is a canvas
and an encoder with no markup in it, and `loadSquare()` — which decides whether
there is anything to ask at all, and holds the two-per-cent square tolerance —
runs before any of this is on screen. `Loaded` gains one field over bildhaft's,
the source's own MIME, because that is what a `type` policy of `'source'`
preserves and neither product's loader was carrying it to the cutter.

The default policy is bildhaft's, on the grounds that it is the one that was
reasoned about: `{ type: 'source', cap: null, quality: 0.92, colorSpace:
'display-p3' }`. vorlaut passes three overrides, which is the shape of a policy
rather than a disagreement.

**What adopting it costs vorlaut is a layout change, not a detail.** Its
surface goes inside the square preview box it already had and its slider goes
under it in the column — two places rather than two siblings — and the
component draws them as siblings. The row the slider sits in takes the
product's own class name (`TitleField`'s bargain) so that `.crop__row`'s
`margin-top` does not add to the gap of the grid vorlaut puts it in.

---

### 6.7 `@lautstark/sicherung/svelte/Rescue`

Bildhaft's is the standard, on three counts: **the count line** (the number is
the one fact that could change a mind about whether the file is worth keeping,
which is §1.7's argument), **`role="status"` on the said line**, present from
the first paint and empty because `showModal()` makes the page behind inert and
the toast reaches nobody, and **a failure path on discard**.

**The failure path needs a reorder, and that is itself a behaviour change.**
vorlaut closes the sheet *before* discarding, so there is no region left to
report into and the boot has already restarted. Moving `close()` after the
await means the sheet stays up during the discard. Named here rather than
discovered.

**The two flags are not one.** vorlaut has a plain closure variable whose only
reader suppresses the "stopped" sentence on close, and it must stay
non-reactive; bildhaft's in-flight flag is `$state` and disables the download
button. The first draft conflated them.

The field names converge on bildhaft's, the disabled-until-saved rule stays as
the enforcement, and the download name stays the product's. Vorlaut's module
also carries the sentence said after a *successful* upgrade, whose timing its
own e2e forced; that is not part of this component and stays where it is.

---

### 6.8 The provider panels, beside the vanilla ones

`@lautstark/sicherung/svelte/BackupPanel` and `./svelte/AblagePanel`,
`@lautstark/bildquelle/svelte/MetacomPanel`,
`@lautstark/stimmquelle/svelte/VoicePicker`. Same options, same emitted markup,
same words, same `WORDS` tables. The vanilla versions stay until no consumer is
left.

- **`data-state` is `status.kind` verbatim.** Both panels write the kind
  straight onto the attribute and `components.css` styles the kinds by name. A
  mapping table in a port would break the styling and hide a new kind.
- **Blocked is drawn, not removed.** The METACOM panel disables what it cannot
  offer rather than dropping it, because all three products dropped them and
  thereby moved the row under the pointer and sent focus to the document.
- **Who repaints.** Two panels subscribe themselves, the voice picker owns an
  in-flight job, and the ablage panel subscribes to nothing and has no
  `dispose`. In Svelte the subscription is an `$effect` returning its teardown,
  and the ablage panel gains one, because a component that can be unmounted
  mid-flight is a different proposition from a node a page kept.
- **`lang` is a prop and reactivity is the framework's**, which removes the
  asymmetry where three panels read it per paint and one resolves it once.

---

### 6.9 `@lautstark/stimmquelle/svelte/AzurePanel`

**Three consumers, not two.** wochenwerk's and mitreden's are near-verbatim.
vorlaut has one too; what the editor reads from a server environment variable
is the *firmware's* key, in the vendored talker repository. It goes to
stimmquelle, which owns Azure as a backend and has no panel.

**The placeholder holds the key, and that is the whole design.** The stored key
sits in the placeholder, never in the value: a value can be revealed or
resubmitted and a placeholder cannot. Three consequences and all three are
required — the field starts empty on every draw, the save reads
`typed || stored` so an untouched field keeps the key it shows, and removal has
to be its own button because clearing the field cannot mean it.

**The probe is injected, not owned.** The first draft said the panel "returns
codes, not sentences" and called that the better half. It is not, for mitreden:
mitreden *uses* the probe's words in its error sentence, so taking codes only
would silently delete Azure's own message. And mitreden has **one** regex, not
two, and it lives in `core`, not the panel — a shared panel that owns the probe
duplicates a function that product already has. The panel takes a probe and
renders what it returns.

**What else it must take**, all of it found by reading mitreden rather than
assuming: a **plural formatter** for the answer count, a **`warning` snippet or
prop** (mitreden's extra notice uses a product rule, which §6.0 forbids the
package emitting), the **`.probe` line with its `:empty` guard**, a
**`hidden`-not-removed policy** for the forget button (which is §6.8's rule and
which mitreden already follows), and **ids** for field, region, save, forget and
probe with `for`/`id` pairing. Mitreden's own comment records the invariant
those names live under: they are hooks for the suite and none of them may be a
name `components.css` owns — which inverts the moment the package starts
emitting them, so the ids are props and the classes stay the product's.

The region list is a `<datalist>` and suggests rather than restricts, because a
region newer than the list still works when typed and the region is what a
rejected key usually turns out to be. Vorlaut's `local` gate is a vestige of a
Python backend that no longer exists and does not come into the shared panel.

---

### 6.10 The small pieces

**`Vanilla` is the cheapest item in the whole extraction.** Four files,
character-identical but for one token: two type the prop `HTMLElement`, two
`Node`. Take `Node`, and four files become one.

**`Overflow` and `Dropdown`.** Eleven call sites, seven distinct class strings.
Bildhaft's `ActionMenu` is the complete one and is the one promoted. Two things
come with it: **the ARIA is in the markup**, not added at open, because
`menuOn` setting it on first open leaves wochenwerk's two triggers correct only
after the first press; and **vorlaut's collision handling**, which is the only
implementation that flips the anchor upwards and caps the height so a long list
stays inside a sheet body.

`Overflow` must not bring its own `.menu-anchor` where a host already supplies
one — wochenwerk's `Row` provides it, and a promoted component that anchors
itself would nest two.

**A `<select>` is not a dropdown**, and the rule is written in three places.
bildhaft's METACOM rendering chooser and wochenwerk's repeat picker were the two
that broke it. **bildhaft's comment did not say so**: it argued about the *scope
of sharing* — that sharing the control would mean sharing a menu component — and
never called it a violation or named a fix. The first draft claimed otherwise
and was wrong about a comment it quoted.

Converting was not free. Four e2e cases across the two products drove these with
`selectOption`, which only works against a `<select>`, and all four were
rewritten. wochenwerk's existing `Dropdown` call site wrapped its trigger in a
`<label>`, which does not label a `<button>` — so `getByLabel` died there too,
and that call site was not a template but the same latent defect untested. The
shared Dropdown takes `aria-labelledby`, and both products use it.

**Both are converted as of 2026-09-18, and this paragraph is history rather than
a divergence.** It is left standing because the next reader will meet a
`<select>` somewhere and deserves the argument and its price, not only the rule —
and because the top of this document says a line describing a divergence that no
longer exists is the kind that reads as settled and is the last place anybody
looks. There is no `<select>` used for a choice in any of the four products.

One thing the conversion measured and this entry did not predict: wochenwerk
moved both its triggers to the `.field` variant rather than `.btn`, after
measuring them in place. A `.btn` trigger is as wide as the word on it — 108px
on „einmalig" — in a sheet where every other control starts at the same x and
takes the column's 422px, and it sits in bold 14px on a visible border where the
fields around it are regular 15px on none. It read as a command in a column of
answers. That is what `field` is for, and it is also why `.field.dropdown` not
drawing its chevron mattered.

**`ThemePicker`.** Four near-identical implementations over one shared runtime;
a storage key, a label lookup and the summary's state text are the props. Three
of the four carry a near-identical comment arguing `role="group"` over
`radiogroup`, which is the strongest evidence in the audit that a control is
ready to be shared.

**And the first draft's theme defect claim was false.** wochenwerk's calendar
page *does* carry the boot snippet, inline and verbatim, with a comment saying
the board next door must not grow one because it is a display on a wall
committed to dark. The real, narrower defect is that `initTheme` is never
called, so nothing subscribes to the operating system's preference and the
chrome paint never runs; neither page has a `theme-color` meta. Adopting the
picker includes adopting that — **on the calendar entry only**.

**`PlayButton` goes to stimmquelle, not design.** It hard-imports a speech
preview and reports a reason string, which is a speech contract rather than a
design one. The evidence is already in stimmquelle: the voice picker draws the
row wrapper whether or not a `hear` hook is passed, "so the day this page grows
a sample player nothing else moves" — and this is that player.

**`Row` is not extracted, and this is the entry saying why.** Exactly one
product has `lead · title · state · ⋯`: wochenwerk, in two call sites, with a
`state` prop typed `string | Snippet` that is a string in one and a snippet in
the other, and a required `actions`. Bildhaft's `.row` is a sentence card with
an editable title, two explicit buttons and no overflow menu; mitreden's is
`.item`, ordered by CSS, with a contenteditable line and an `<audio>`; vorlaut
has none. The three share three class names and one of them, `.row__title`, is
a read-only span in one product and an `<input>` in another.

Promoting it would mean a shared component with one consumer, which is what
this repository's own bar exists to prevent. What *is* shared and already
extracted is what sits inside the row. Left here rather than in §4, because
this is not a difference between products; it is one product having a thing.

---

### 6.11 `@lautstark/werkzeuge/reactive-text`

mitreden's `words.svelte.ts` and vorlaut's `live.svelte.ts` are the same trick:
a module-scope rune, `void <rune>;` as the first statement so that reading it
registers the dependency, then a delegate to the plain lookup.

**The first draft's signature was incoherent and this is the corrected one.**
It said `reactiveText(lookup) → { t, touched }`, generic over the key type "so
mitreden keeps its typed `Key` and its `tn`". Three things are wrong with that.
mitreden's `tn` takes a **stem** (`'count'`), composed into `${key}_one|_other`,
which is not a member of `Key` — one generic parameter cannot be both. A
factory returning a single `t` cannot host a second lookup sharing one rune,
and calling it twice makes two runes a single writer would have to bump. And
`touched` has to be **readable**, because `tn` needs `void <rune>` in its own
body; as a bump-only function it cannot be made reactive at all.

So the factory is generic over a whole lookup record and hands back the same
shape, reactive:

```ts
function reactiveText<Fs extends Record<string, (...a: never[]) => string>>(
  lookups: Fs,
): Fs & { touched(): number; moved(): void };
```

**What it does not carry is the language itself.** mitreden's rune holds a
`Lang` and four call sites read it as a value; vorlaut's holds a counter
because its table is a live binding it does not own. So mitreden keeps its own
`$state<Lang>` and its `setLang` regardless, and what is actually shared here
is about six lines. That is still worth sharing — it is the trick, and the
trick is the part that is subtle — but the entry should not pretend the module
goes away.

Vorlaut's file also carries the layout box, a different subject sharing a file,
and it stays where it is.

**The packaging**, with the two hazards §6.0 names: the module ships as source
behind a `svelte` condition, it is excluded from `tsconfig.build.json` so
werkzeuge's `prepare` does not run `tsc` over a rune, and consumers whose
vitest externalises `node_modules` need it inlined or the `$state` never
reaches a transform.

Neither wochenwerk nor bildhaft has one, and bildhaft decided deliberately not
to: its language switch reloads the page. That stays its decision.

---

### 6.12 `@lautstark/design/svelte/Footer` and `.../Legal`

The two §6 lists but never gave an entry of their own. Written 2026-09-17,
after reading the three real implementations, and the reconciliation is
narrower than it looks — because most of a footer is not shareable and saying
so is the entry.

```svelte
<Footer {id} credit={…} class={…}>…links…</Footer>

<Legal bind:page {pages} {id} closeLabel={…} class={…} onclose={…}>
  {#snippet children(key)}…{/snippet}
</Legal>
```

**The shell is shared and every word in it is the product's.** bildhaft's
attribution line is a licence condition and follows the source the open
Sammlung is using; mitreden opens three dialogs and has no outward link at all;
vorlaut has four, one of which is an anchor through its own outward-link guard.
And what a footer may *claim* is governed by "prose that denies must also
disclose" (§4.3), which is not a rule a shared component can keep on a
product's behalf. So the links arrive as children, in the product's order, in
the product's words.

**`components.css` already draws `.footer`, `.footer a` and `.linklike`**, and
its own comment says why the file has them at all: design.md's audit called the
two footers "not comparable", then mitreden's rewrite grew legal pages, needed
one after all, and built it by copying bildhaft's values with a comment saying
so. What was left over after that is what the component is — the landmark, and
the one line above the links.

**The links are not wrapped.** bildhaft puts its four in a
`<p class="footer__links">` with a 14px flex gap and the other two put their
buttons straight into the `<footer>`, where `text-align: center` and the word
space between them do the work. A wrapper in the component either nests two in
bildhaft or moves the other two by ten pixels each, in footers that are
photographed at a tolerance of zero. Same seam as §6.3's sections, same reason.

**`.footer__credit` keeps its name and is not tidied up.** It has no rule
anywhere — not here, not in bildhaft's own stylesheet — and its four pixels of
separation are an inline style. It is load-bearing twice over regardless: it is
a live e2e locator, and the footer it sits in is in a baseline. The margin
moves into the component's scoped block, which is the same four pixels arriving
by §4.12's mechanism; `components.css` still draws nothing for it, and should
not, because one product has an attribution obligation and a shared sheet that
drew the class would imply three do.

**The credit is a string, not a snippet**, which is what lets the `{#if}` stay
where bildhaft has it: the attribution is empty while no source is in force,
and an empty paragraph above the links is a row of air. The same argument §6.2
makes about the panel's empty state span, in an element that is photographed.

**`Legal` is one dialog with every page in it**, over §6.1's `Sheet`. Two of
the three already hold it that way — mitreden a `Page | null`, vorlaut a key
and three `<section>`s — and bildhaft's three separate `openSheet` calls
converge on them: three sheets differing only in their prose are three chances
for one of them to be reachable and the others not, which is the failure both
legal pages are required against.

**Every section is drawn and the ones not showing are `hidden`**, which is
vorlaut's shape and has to be. Its markup is *addressed*: `#aboutPage`,
`#impressumPage`, `#privacyPage` and forty-one ids beneath them, several of
them e2e locators. Mounting one page at a time takes the other two out of the
document, so whether a locator resolves would depend on which page happened to
be open. It costs the other two nothing — their bodies are one built HTML
string each.

**The accessible name is the current page's title**, through §6.1's thunk.
`#legal` is the one dialog in the family with `aria-labelledby` and a
`$derived` heading, deliberately, "so a reader that announces it says
'Impressum' while the Impressum is showing". The thunk preserves exactly that.

**From the top, every time.** The sheet keeps its scroll position and the
privacy notice is long enough that reopening it half way down reads as a page
that starts in the middle of a sentence. vorlaut's finding, and the only
behaviour in either component that is not markup.

**What it costs, and it is §6.1's bill rather than a new one.** mitreden's
`#info` has no `.body` class on its body, so the shared `.sheet > .body`
padding does not reach the prose, and its ✕ is `.btn.quiet.icon` where the
frame's is `.btn.icon`. Both are in `info.png`, compared at a tolerance of
zero. vorlaut's `#legal` has **no baseline at all**, so its ✕ tier and its
`<strong>`-to-`<h2>` heading change are invisible to its suite — which §6.1
already records, and which is worth repeating here because the footer is where
somebody meets it.

**Built, and it is not free for mitreden after all.** This entry said drawing
every page at once costs the other two products nothing, because their bodies
are one built HTML string each. That is true of the string and false of the
box around it. `Legal`'s `<section>` sits between `.sheet > .body` and the
prose, and `.sheet > .body > p` and `> p + p` are **child** combinators — so
they stop reaching it, and each page's first paragraph, which sets only its own
`margin-top` inline, gains the browser's 1em underneath and pushes the sheet
down. mitreden says those two rules again one level deeper with
`components.css`'s own values, and `info.png` then holds by construction. A
product adopting `Legal` whose prose leans on `.sheet > .body > p` owes itself
the same two lines.

**And the deferral in §6.1 had a consequence, in the first product to meet
it.** That entry left the scroll model unconverged — two products give `.sheet`
a flex column and let `.sheet > .body` scroll, two let the whole dialog scroll —
and called it a deferral rather than a blessing. `Legal` then reset the scroll
on the body, which is right in the two products that scroll it and a **no-op**
in the other two. wochenwerk found it with a 2024px notice inside an 860px
dialog, where "from the top, every time" quietly meant nothing at all.

It resets both as of v1.38.0, which costs one assignment on an element already
at zero. The lesson is the one to carry: **a shared component may not assume
which element scrolls while §6.1 leaves that per product.** A deferral is not
free — it is a fact every later component has to be written around, and this is
the first bill for it.

**And it happened twice more, in the two files that wrap the frame.** This rule
is written below, and both offenders were written by the session that wrote it.
`openSheet`'s options declared `id` and stopped, so **every product that opens
sheets imperatively could not reach any of the three** — wochenwerk found it,
where all five sheets go that way. And `Legal` took `closeId` and `bodyId` when
`Sheet` grew them, then `Sheet` grew `titleId` and `Legal` stopped; mitreden
found that one, and its heading is still located structurally as
`#info .head h2` because the prop it wanted had no way through.

Both forward all three as of v1.41.0. The lesson is not the fix — it is that a
rule about wrappers is broken by the next wrapper unless somebody checks the
wrappers, and a prop added to a component is only added to the products that
reach it directly.

**And a component that wraps `Sheet` forwards its ids.** `Legal` took
`closeLabel` and `id` and neither `closeId` nor `bodyId`, so mitreden adopted it
and lost `#infoclose` and `#infobody` — the two it had been writing onto the
frame by hand until `Sheet` grew the props to stop exactly that. Forwarded as of
design v1.37.0. The general rule is worth more than the fix: a wrapper that
hides a prop its own consumers need has not simplified anything, it has moved
the reach one level up.
---

## 7. What this changed in design.md

design.md is an audit of two products, written before vorlaut joined this
concept. Four of its decisions were re-read against three and amended on
2026-08-24; each amendment says so where it stands, so a reader who knows the
old text can see what moved and why.

1. **§3.1 and §3.6 — arity.** Was: many-to-many in both, bildhaft to migrate
   `collectionId` to a list. Now: per product, many where the model allows
   (§4.1 here).
2. **§3.6 and §5 — multi-select in the sidebar.** Follows from 1: mitreden only,
   not a family rule.
3. **§3.4 and §3.6 — where Einstellungen lives.** Was: `⚙` beside the mark, with
   bildhaft to move. Now: the foot of the sidebar, with mitreden to move (§3.2
   here).
4. **§4.4 — the navigation shell.** Was exempt from sharing. Now shared; the
   exemption narrows to density and to what fills the third slot of the work
   head.

**And again on 2026-08-25**, when mitreden's model moved under two of them.
1 and 2 are left as they stand: they record what the earlier amendment said,
which is not the same as what is true now.

5. **§3.1 and §3.6 — arity, a second time.** Was, after 1: per product, many
   where the model allows, with mitreden the one product saying many. Now: still
   per product, and all three answer one — a mitreden sentence carries one
   Sammlung because the Sammlung carries the voice (§4.1 here).
6. **§3.6 and §5 — the selection loses its derivation.** 2 above said
   multi-select follows from 1, and design.md said the sidebar's selection
   follows the arity "rather than the other way round". It follows neither way:
   multi-select is about how many Sammlungen may be open at once (§4.2 here).
   No product's behaviour changed — mitreden's arity went to one and its rail
   still multi-selects, which is what showed the derivation was never load-
   bearing.

---

## 8. A generated file may only contain what its inputs determine

No version, no commit sha, no date, no build number — nothing that changes when
the thing it is derived from has not.

**Why.** Because the only way to know a committed generated file is current is
to regenerate it and compare, and anything extrinsic in the output makes that
comparison always fail. The check then goes red permanently, and a check that is
always red is one people learn to scroll past — so the mechanism meant to catch
a stale file is the first casualty of the stamp, and the staleness it was there
to catch goes with it.

This is written down because `@lautstark/design` broke it twice, in opposite
directions, and neither break was noticed by anybody reading. `tokens/*.css`
carried the generating commit's sha first, which made every commit produce a
different file; that was replaced by the package version, which was stabler and
still not an input — a release bumps it without changing anything the tokens are
derived from, so the audit went red on the push after every release and stayed
red through six of them. The fix both times looked like regenerating and
committing. The actual fix was to stop stamping: the header names the generator
and the accent it derived from, both intrinsic, and nothing else.

**Where a file came from, when that is the real question.** `git log -1` on the
file, in the repository that generates it; and in a consumer, the pin in
`package.json`, which is authoritative and cannot disagree with what is
installed. A stamp inside the file can disagree, and did, for six releases.

**What this does not say.** Content is not the same as provenance: a generated
file should absolutely name its generator and its inputs — `tokens/vorlaut.css`
says it comes from Lautstark/design and follows from the accent `#9B7BFF`, and
both of those are facts about what produced it rather than about when. The rule
is about time-varying stamps, not about comments.

**Diverging: nobody.** `@lautstark/design` enforces it on itself in
`tests/generated.test.js`, which fails on the emitter rather than one release
later on the committed files. Any product that grows a generator wants the same
test; bildquelle's lemma tables are the next candidate.
