# fundamenta — Conventions

How I write code, and why.

This is not a standard and not a rulebook. It is the load-bearing structure of
what I write — the part that stays the same when the project, the domain and the
client change. If you ever end up reading my code, this document is the answer to
"why is it like this?". Or you might adopt it.

The principles are here and hold everywhere. What they become in a given
stack lives in its own file, and a rule lives in one of them only:

- [`web.md`](web.md) — PHP, JavaScript, MariaDB, for web applications.
- [`sql.md`](sql.md) — SQL and databases: MariaDB, SQLite, and whatever
  comes next.
- [`python.md`](python.md) — Python, Tkinter, SQLite, for desktop
  applications.

---

## Philosophy

Every choice serves clarity, security and maintainability.
No magic, no voodoo programming. The code does what it says, and says what it
does. One class, one responsibility. One model, one entity. One endpoint, one resource.

Every principle below I chased by instinct and mostly learned by getting it wrong.

The Zen of Python (PEP 20, `import this`) has been an inspiration and a guide
well beyond Python: more than one principle below is one of its lines, taken at
its word.

## Principles

- **KISS** (Keep It Simple, Stupid) — Always the simplest solution that works.
  Complexity is the enemy of understanding, and projects get complicated on
  their own without help.
- **DRY** (Don't Repeat Yourself) — Every piece of knowledge has a single,
  unambiguous representation. Duplication is not inelegant, it **diverges**: the
  two copies start identical, one gets fixed and the other does not, and nobody
  notices until somebody comes through the wrong door.
- **YAGNI** (You Aren't Gonna Need It) — Solve today's problem today. The
  complexity you add now is paid for by somebody else, every day, for the life
  of the system.
- **SoC** (Separation of Concerns) — Each part has one job. Model queries, API
  changes, View displays. No God Objects.
- **Least Surprise** — Code behaves the way the reader expects. No hidden side
  effects, no function that quietly does a second thing beyond what its name
  promises. A name that lies is a defect, even when the program works.
- **Fail Fast** — When something goes wrong, stop. Never drag an error through
  the code hoping it will resolve itself.
- **Fail Safe** — When you fail, fail securely. Never leave the system in an
  inconsistent or unsafe state.
- **Errors never pass silently** — A read that fails and returns "no results"
  turns an error into a fact: the queue is empty, the search found nothing. It
  is the worst kind of lie, because nothing looks wrong — a loud error gets
  investigated, an empty list gets believed. Silence is acceptable only when it
  is a choice you can give a reason for — a declared `void` is a choice — never
  when it is simply the behaviour that was left there.
- **Know which way each control fails** — Every defence, when it breaks, blocks
  everything or lets everything through. There is no neutral option, only a
  deliberate one. A brake that seizes does more damage than what it prevents; an
  access control that switches itself off when its backing service is down was
  never a control. Same question, opposite answers, both right in their own
  context. What is never acceptable is not having asked, and discovering the
  answer on the day it gives way.
- **Capabilities, not ranks** — Ask *"may this user do this thing?"*, never
  *"what rank are they?"*. A linear hierarchy of roles forces you to lie the
  moment reality produces somebody who may do A but not B while their
  "superior" may do B but not A.
- **Separate what you defend from what you endure** — Half of what looks like an
  architectural choice is a constraint you did not choose: a machine nobody will
  upgrade, a format somebody else controls, a deadline. The other half is a
  position. Keep two lists; mixing them makes the document lie about the reasons.
- **Few steps, or nobody does it** — A feature is used in inverse proportion to
  what it asks. Every extra click, field or line to read is a reason to skip it,
  and a skipped record is worse than no feature at all: the register now says
  that nothing happened. Make the common case one gesture with the right default
  already chosen; ask for more only in the uncommon case — the notes when it
  failed, not when it went fine.
- **Stay inside the perimeter** — An application serves one domain. A field that
  belongs to another one — a quality-control flag inside a maintenance log — is
  not a free extra: it is a second system that nobody owns and nobody validates,
  and one day somebody will trust it. Every overreach breeds problems. When you
  port or import, leave behind what belongs elsewhere instead of carrying it
  "just in case".
- **Böhm–Jacopini (1966)** — Sequence, selection and iteration are enough. That
  is a theorem, not an opinion. No jumping out of the structure, no cleverness
  the reader has to execute in their head to find out where it lands. When a
  function takes on a shape that would need a diagram to explain, give one of
  its parts a name — do not add a label.
  This is **not** an argument against guard clauses. A flat run of preconditions
  at the top — "who may be here, what must be true" — followed by the real work
  is exactly what reads like prose. The defect the rule targets is the *nested*
  exit: the `return` buried inside the third `if` of a loop, where the reader can
  no longer tell which paths reach the end. Guards at the top: yes. Exits in the
  middle: split it.

## Programming paradigm

Object-oriented. Not because OOP is a virtue in itself, but because "one
thing, one owner" needs somewhere to live.

## Any language

- Indentation: 4 spaces, no tabs.
- One class per file, and the file is named after the class.
- **Plain text in the source.** No check marks, boxes, arrows or other
  glyphs: write `+/-`, `<=`, `->` instead. An accented letter is a letter
  and stays.

## Language

- Code — variables, methods, classes, comments, log messages, exception text:
  English. A log in two languages is a log nobody can grep.
- UI labels: the language of the people using it.
- The database is not translated: codes, table names and stored verdicts mean
  the same thing whoever wrote the row.
- Comments explain **why**, not how. The code makes the *how* self-evident; the
  reasoning is the one thing it cannot contain. Without it the next person — who
  two years from now is you — will walk the same road from the start, or
  "simplify away" a defence without knowing it was one.
- When a solution has a known and accepted gap, write it where the solution lives
  and **pin it with a test**, so it stays a decision on the record instead of
  becoming a surprise.

## Encoding

UTF-8 everywhere: files, database, HTTP headers, HTML meta tags. No BOM.

## How I document

Three documents on three different time horizons, because mixing them is the
reliable way to keep none of them current.

- **The handover** — what just happened, what is still pending, where the traps
  are. It lives for days, and it is **overwritten, never appended**: a status
  document that grows becomes an archive, and nobody reads an archive before
  starting work.
- **The decisions** — the reasoning behind non-obvious choices, in chronological
  order, appended and never rewritten. It lives as long as the project. It
  answers "why on earth is it like this?" without requiring you to be in the room.
- **The security posture** — the controls in place and, on the same page, the
  **conscious trade-offs**: what was accepted, why, what compensates for it, and
  under what condition it gets revisited.

That last point deserves to be spelled out, because it is the part everyone
leaves out: **a document that declares only what works is not a security
document, it is a brochure.** Residual risk written down, with a review date, is
what separates a decision that was taken from an oversight not yet discovered.
And it protects you: a deliberate, reasoned choice can be defended. An oversight
cannot.

One rule over all of them: **a document is judged on density, not length.** One
page where every line is anchored to something true is worth more than six pages
of general principles — including these, the day they stop being anchored to
anything.

## The VT100 rule

Everything needed to install, update, inspect and repair the application must be
doable from a character terminal, over a slow link, with no graphics stack. This
is not nostalgia: on a real server there is no desktop, and the day you
actually need to get in you are on `ssh` from somewhere inconvenient, with
somebody waiting.

- Schema and migrations are text files, loaded from the command line and read
  without a client.
- Configuration is a text file, not a screen to fill in.
- Logs are lines: one event per line, stable fields, `grep`-able. A log you can
  only read inside a dashboard is a log you will not read at three in the morning.
- Every maintenance operation has a script that runs without interaction and says
  on standard output what it did.
- Documentation is read with `less`: Markdown, 80 columns, no diagram that only
  exists inside a browser. If an explanation only stands up with a picture, it is
  usually the structure underneath that is too complicated.
- No mandatory tool with a graphical interface. If the only way to do something
  is to click it, that thing is not repeatable, not automatable and not
  verifiable.

I put this here although it applies from day one: projects are born by writing
the database structure on a blank sheet of paper — trust me, you need nothing
else. Then the trials are run strictly from the command line: you write the
statements into a text file and load it from there. You need no program like
DBeaver or other monsters of the kind, and in the meantime you learn a great deal.

The real reason, though, is another one: the terminal hides nothing from you. A
graphical client shows you the result it decided to show you; the terminal shows
you what happened.

Not that graphical tools are evil, and they are not forbidden: they are the
piano's sustain pedal, the one that — as they say — covers up your mistakes. Use
it, knowing that is exactly what it is doing. An interface resting on top of text
files is fine, but keep in mind that it may be hiding something from you — and
that something is exactly what you want to see. One that becomes **mandatory**
takes away composition, and with composition goes verification.

## Tests

- **Green before every commit.** A failing test is never commented out:
  either the code is fixed, or the test, with the reason in the commit.
- **One test per behaviour**, named after the expectation:
  `test_truncated_file_raises`, not `test_read_2`.
- **Negative cases count more than positive ones.** Software that fails by
  saying "I don't know" does far less harm than software that fails by
  producing a number.
- **Test data is built by the suite**, with ground truth exact by
  construction.
- **Test the test.** Disable the control it guards, run it, expect it to
  fail; then put the control back. A test you have never seen fail is a
  test you do not know works.
- The tools belong to the stack: see `web.md` and `python.md`.

## Git

- Conventional Commits: `feat:`, `fix:`, `refactor:`, `docs:`, `style:`,
  `test:`, `chore:`.
- One logical change per commit, files staged by name — never
  `git add .`.
- A pre-commit hook checks syntax, style and lint. A rule nobody enforces is a
  preference.

## Versioning

Semantic versioning, `MAJOR.MINOR.PATCH`, with a single source of truth in the
repository that the application reads at runtime — not a number copied into three
files.

| Component | When to bump                                          |
|-----------|-------------------------------------------------------|
| MAJOR     | Breaking change for users or an incompatible migration |
| MINOR     | New feature, hardening, no breaking change             |
| PATCH     | Bug fix, refactoring, documentation                    |

Bump **before** deploying, once per deploy, and tag the release.

---

## When to break a rule

> Special cases aren't special enough to break the rules.
> Although practicality beats purity.
>
> — PEP 20, The Zen of Python

A departure is allowed on three conditions:

1. You know which rule you are breaking.
2. The reason is written at that exact line, not in a commit message.
3. It stays local: that line, that function, that file.

Not broken, ever: bound parameters in SQL, nothing deleted from a record, no
failure hidden from the operator, no patient data where it does not belong.

---

## What I refuse to do

Refusals say more than affirmations.

- **No framework** where none is needed. A framework is a loan: it advances you
  time today and asks back a version constraint, an upgrade treadmill and a way
  of thinking. Sometimes it is worth it. Take it knowing it is debt, not because
  it is what one does.
- **No silent failures.** A swallowed error is an error that comes back later, in
  disguise. An error converted into a plausible value is worse: the swallowed one
  leaves nothing behind, the converted one leaves a lie shaped like data.
- **No security theatre.** A control that appears to be there and is not is worse
  than a missing one, because it spends the attention you would have used to look
  closer. And do not be in a hurry when you think it through.
- **No rule in two places.** If it lives in two files, chance decides which one
  wins. And if you are about to copy a rule into a second file, the problem is
  not the copy — it is that you have not yet decided who owns it.
- **No document that needs an erratum to be read.** If the manual has to say
  "ignore section three", section three should be deleted.
- **No patient data in the repository. Ever.** Not in fixtures, commit
  messages, issues, screenshots or sample logs. A private repository does
  not change this by one inch. Test data is synthetic, and a sample is
  named `run_005`, never after a person, not even an invented one.
- **No dependency added to save twenty lines.** Every dependency is code you have
  not read, running with your privileges, maintained on somebody else's schedule.

---

## Where I do not follow this yet

Written down, these read as if I had always done them. I have not — and the day
this document stops admitting it is the day it becomes the brochure it warns
about above.

Three of them are contradicted by my own older code. I know because I went
looking, on purpose, before publishing this.

- **Permissions as ranks.** Older code of mine compares numbers — *role <= 3*,
  *role < currentRole*. It holds up until reality produces somebody who may do A
  but not B while their "superior" may do B but not A, and from then on every
  exception is another condition bolted on. Only the newest of my codebases asks
  about capabilities. That is a direction, not a history.
- **SQL outside the data layer.** In the oldest one, queries live inside the
  screens that display their results. Every schema change becomes a hunt, and
  nothing can be tested without building half a world around it.
- **Mutations from a page.** A form POST handled by a page, sitting among pages
  that only render. One exception is enough to lose the property that made the
  rule worth having — that the list of places where state can change can be read
  to the end.

- **Pages drawn in the browser.** Two of my older web applications still
  build most of their screens in JavaScript, from a `GET` to their own API.
  The rule in `web.md` is that the server draws the page; they get there one
  page at a time, when somebody works on them, not in a rewrite.

And one that no code of mine follows yet:

- **JavaScript tests.** The front end is linted, not tested. The rule in
  `web.md` is written ahead of the code, on purpose.

None of this is on a schedule, and I am not promising to fix it. It is written
here because a principle nobody has ever paid for is only a preference, and
because anyone reading my code deserves to know which parts I would defend and
which parts I simply have not got to.

And finally: let us remember to keep learning, to keep getting better, and to
keep a certain openness of mind, always.

---

*Giuseppe Costanzi — [github.com/1966bc](https://github.com/1966bc)*
