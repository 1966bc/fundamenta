# fundamenta

*Italian: [`README.it.md`](README.it.md) — a translation of this file. The two
change in the same commit; where they disagree, this one wins.*

How I build software, and why.

This is not a standard and not a rulebook. It is the load-bearing structure of
what I write — the part that stays the same when the project, the domain and
the client change. If you ever end up reading my code, this document is the
answer to "why is it like this?".

It grew out of hand-written web applications, no frameworks, a relational
database underneath. Nothing that follows depends on that language or that
database.

---

## What I believe

I learned every principle below by getting it wrong. Leave out what that cost,
and this is just a list.

### A failure must not disguise itself as an absence

A read that fails and returns "no results" turns an error into a fact: the queue
is empty, the search found nothing, there is no work today. It is the worst kind
of lie, because nothing looks wrong — a loud error gets investigated, an empty
list gets believed.

When something breaks, say so. Silence is not robustness. It is a postponement.

### A rule written in two places is a rule enforced in one

Not because duplication is inelegant, but because it **diverges**. The two
copies start identical, then one gets fixed and the other does not, and nobody
notices until somebody comes through the wrong door. This holds for code, for
validation, for configuration and — above all — for documentation.

The uncomfortable corollary: if you are about to copy a rule into a second file,
the problem is not the copy. It is that you have not yet decided who owns it.

### Separate what you defend from what you endure

Half of what looks like an architectural choice is the consequence of a
constraint you did not choose: a machine nobody will upgrade, a format somebody
else controls, a deadline. The other half is a position, one you would defend
even if you were free to do otherwise.

Writing them in the same list makes the document lie about the reasons, and the
reader can no longer tell where your thinking ends and your circumstances begin.
Keep two lists. It costs one line and saves a career's worth of
misunderstanding.

### Control flow should be read, not simulated

Sequence, selection and iteration are enough — that is a theorem, not an
opinion. No jumping out of the structure, no cleverness the reader has to
execute in their head to find out where it lands.

When a function takes on a shape that would need a diagram to explain, the
answer is to give one of its parts a name, not to add a label.

### Know which way each control fails

Every defence, when it breaks, falls one way or the other: it blocks everything,
or it lets everything through. There is no neutral option — only a deliberate
one.

A brake that seizes can do more damage than what it prevents; an access control
that switches itself off when its backing service is down was never a control.
Same question, opposite answers, both right in their own context. What is never
acceptable is **not having asked**, and discovering the answer on the day it
fails.

### The reasoning belongs next to the code

A comment that says *what* the next line does is noise — the line says it
better. A comment that says **why** is the one thing the code cannot contain,
and without it the next person, who two years from now is you, will walk the
same road again from the start, or "simplify away" a defence without knowing it
was one.

The same goes for limits: when a solution has a known and accepted gap, write it
where the solution lives and **pin it with a test**, so it stays a decision on
the record instead of becoming a surprise.

### Simple first, and not "for now"

KISS, DRY and YAGNI are not three slogans. They are three ways of saying one
thing: the complexity you add today is paid for by somebody else, every day, for
the life of the system. Solve today's problem. Tomorrow's has a good chance of
never showing up, and one certainty — if it does, you will understand it better
then than you do now.

### Least surprise

Code should behave the way the person reading it expects. No hidden side
effects, no function that quietly does a second thing beyond what its name
promises. A name that lies is a defect, even when the program works.

---

## How I build a web application

This is the shape I keep coming back to, project after project. Not because it
is the only one possible, but because every part of it answers one of the ideas
above.

### One door

Every request enters through a single point, and the route table lives in one
file you can read end to end in a single screen. If finding out which URLs exist
means grepping the project, the project has already started getting away from
you.

### Pages display, APIs change

A hard separation with no exceptions: a page renders and mutates nothing; every
change goes through an API call. No form POSTs, no actions hidden inside a view.

The gain is not REST elegance. It is that **there is exactly one list of places
where state can change**. That list can be read, counted and reviewed one entry
at a time. With mutations scattered across views, the list does not exist, and
nobody can claim to have examined all of it.

### SQL lives in one place

One model per entity, the connection injected through the constructor, returning
plain data. It does not touch the session, does not know about HTTP, does not
produce HTML.

A question about the data then has exactly one place where it can be answered,
and a schema change has exactly one place to propagate from. It also makes the
models the part of the system you can test without inventing half a world around
them.

### Bound parameters, always, no shortcuts

Never concatenate input into a query — not even "it's just a number". Better
still: make the data layer **refuse** a malformed query instead of trusting the
discipline of whoever wrote it. Discipline has bad days. A runtime check does
not.

### Permission is checked twice

The route declares who may pass, and the endpoint checks again on its own. It
looks redundant and it is not: the day something reaches that file by another
path — a rewrite rule, a file served directly, a refactor of the route table —
the second check is the only one left.

And permissions are **capabilities, not ranks**. A linear hierarchy of roles
forces you to lie the moment reality produces somebody who may do A but not B,
while their "superior" may do B but not A. Ask *"may this user do this thing?"*,
never *"what rank are they?"*.

### Two different things that look alike: integrity and courtesy

The **optimistic lock** is a guarantee: whoever saves sends back the version they
loaded, and if it no longer matches, the save is refused. It genuinely prevents
two concurrent edits from overwriting each other.

The **notice** that somebody else has the record open is interface courtesy. It
makes life better, it guarantees nothing, and it must never be the only thing
standing between your data and a silent overwrite.

Confusing the two is tempting, because the courtesy is visible and the guarantee
is not.

### Traceability is structure, not a feature

If it matters who saw or changed what, that record is designed together with the
schema and made **unwritable by the application itself** — using the database's
own mechanisms, not the good intentions of the code. A log the program can
rewrite documents only what the program is willing to admit.

### No build step between you and what runs

Where it is possible, what you read is what executes. This is not nostalgia: it
is that every transformation between source and execution is one more place for
a defect to hide, and one more piece of machinery that has to still work in five
years, when nobody remembers how it was set up.

---

## What I refuse to do

Refusals say more than affirmations.

- **No framework** where none is needed. A framework is a loan: it advances you
  time today and asks back a version constraint, an upgrade treadmill and a way
  of thinking. Sometimes it is worth it. Take it knowing it is debt, not because
  it is what one does.
- **No silent failures.** See above: a swallowed error is an error that comes
  back later, in disguise.
- **No security theatre.** A control that appears to be there and is not is worse
  than a missing one, because it spends the attention you would have used to look
  closer.
- **No rule in two places.** If it lives in two files, chance decides which one
  wins.
- **No document that needs an erratum to be read.** If the manual has to say
  "ignore section three", section three should be deleted.
- **No dependency added to save twenty lines.** Every dependency is code you have
  not read, running with your privileges, maintained on somebody else's
  schedule.

---

## How I document

Three documents on three different time horizons, because mixing them is the
reliable way to keep none of them current.

- **The handover** — what just happened, what is still pending, where the traps
  are. It lives for days. It is **overwritten, never appended**: a status
  document that grows becomes an archive, and nobody reads an archive before
  starting work.
- **The decisions** — the reasoning behind non-obvious choices, in chronological
  order, appended and never rewritten. It lives as long as the project. It is
  the document that answers "why on earth is it like this?" without requiring
  you to be in the room.
- **The security posture** — the controls in place and, on the same page, the
  **conscious trade-offs**: what was accepted, why, what compensates for it, and
  under what condition it gets revisited.

That last point deserves to be spelled out, because it is the part everyone
leaves out: **a document that declares only what works is not a security
document, it is a brochure.** Residual risk written down, with a review date, is
what separates a decision that was taken from an oversight not yet discovered.
And it protects you: a deliberate, reasoned choice can be defended. An oversight
cannot.

One last thing, and it applies to everything above: **a document is judged on
density, not length.** One page where every line is anchored to something true
is worth more than six pages of general principles — including these, the day
they stop being anchored to anything.

---

## Where I do not follow this yet

Written down, these read as if I had always done them. I have not — and the day
this document stops admitting it is the day it becomes the brochure it warns
about two paragraphs above.

Three of them are contradicted by my own older code. I know because I went
looking, on purpose, before publishing this.

- **Permissions as ranks.** Older code of mine compares numbers — *role ≤ 3*,
  *role < currentRole*. It holds up until reality produces somebody who may do
  A but not B while their "superior" may do B but not A, and from then on every
  exception is another condition bolted on. Only the newest of my codebases
  asks about capabilities. That is a direction, not a history.
- **SQL outside the data layer.** In the oldest one, queries live inside the
  screens that display their results. Every schema change then becomes a hunt,
  and nothing can be tested without building half a world around it.
- **Mutations from a page.** A form POST handled by a page, sitting among pages
  that only render. One exception is enough to lose the property that made the
  rule worth having — that the list of places where state can change can be
  read to the end.

None of this is on a schedule, and I am not promising to fix it. It is written
here because a principle nobody has ever paid for is only a preference, and
because anyone reading my code deserves to know which parts I would defend and
which parts I simply have not got to.

---

*Giuseppe Costanzi — [github.com/1966bc](https://github.com/1966bc)*
