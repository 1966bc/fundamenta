# fundamenta — Web, PHP, JavaScript, MariaDB

How I write web applications, and why.

The README holds the principles and they apply here unchanged. This file is
what those principles become on a web server, with PHP behind and plain
JavaScript in front.

---

## Stack

At the time of writing, these are the tools of the trade I use. Nothing that
follows depends on this table: change the language, change the database, the
structure stays the same.

| Layer    | What I use            | Notes                                   |
|----------|-----------------------|-----------------------------------------|
| Backend  | PHP 8.x (pure)        | No frameworks                           |
| Frontend | JavaScript (pure)     | No frameworks, no bundler               |
| Markup   | HTML (pure)           | No template engines                     |
| Style    | CSS (pure)            | No preprocessors                        |
| Database | MariaDB / SQLite      | Prepared statements, no ORM             |
| API      | REST over HTTP        | Learn HTTP and `curl` before the rest   |

## Architecture

### Directory structure

```
public/                  <- the only directory the web server serves
  index.php              <- front controller (single entry point)
  css/  js/  icons/      <- static assets
  api/                   <- endpoints that change state
  pages/                 <- page handlers, reached through the router only
src/                     <- application classes, outside the docroot
  Model/                 <- one model per entity
includes/                <- shared partials, bootstrap
tests/                   <- automated tests
scripts/                 <- CLI maintenance
sql/                     <- the schema as text, see sql.md
```

Everything outside `public/` is physically unreachable over HTTP. Source code,
dependencies, configuration and logs are not "protected" by a rule someone can
delete — they are somewhere the web server cannot look.

### One door

Every request enters through a single point, and the route table lives in one
file you can read end to end in a single screen. If finding out which URLs exist
means grepping the project, the project has already started getting away from you.

```
Browser -> web server -> public/index.php (router)
  -> bootstrap (constants, session, auth)
  -> public/pages/*.php (handler)  or  public/api/*.php (endpoint)
```

### Pages display, APIs change

A hard separation with no exceptions: a page renders and mutates nothing; every
change goes through an API call. No form POSTs, no actions hidden inside a view.

The gain is not REST elegance. It is that **there is exactly one list of places
where state can change**. That list can be read, counted and reviewed one entry
at a time. With mutations scattered across views, the list does not exist, and
nobody can claim to have examined all of it.

### Model — SQL lives in one place

One model per entity, the connection injected through the constructor, returning
plain data. It does not touch the session, does not know about HTTP, does not
produce HTML.

```
class Entity
    __construct(db)
    getAll()      getById(id)      exists(name)
    insert(data)  update(id, data) delete(id)
```

`delete()` disables the row through its status flag: nothing is removed
(see `sql.md`, "Nothing is deleted"). The same holds for `DELETE` in the API.

A question about the data then has exactly one place where it can be answered,
and a schema change has exactly one place to propagate from. It also makes the
models the part of the system you can test without inventing half a world around
them. Junction and detail tables are managed by their parent model.

### API — the action lives in the URL

One endpoint per entity. Dispatch on HTTP method **and** URL shape — never on an
`action` field in the body. Workflow verbs become sub-resources:

```
GET    /api/entities
GET    /api/entities/{id}
POST   /api/entities
POST   /api/entities/{id}/send            # workflow verb
PUT    /api/entities/{id}/items/{item_id} # nested update
DELETE /api/entities/{id}
```

Response: `{ "success": true, "data": … }` or
`{ "success": false, "error": "message" }`. Status codes mean what they mean:
200, 201, 400, 401, 403, 404, 405, 409. Self-evident, no?

### Who you are, before what you can do

A password is not stored, neither in clear nor encrypted: what is stored is its
**fingerprint**, computed by a deliberately **slow** function with a **random
seed that differs for every user** (Argon2id, or bcrypt failing that). Slowness
here is the requirement, not a defect: it is what makes trying billions of
passwords one after another impractical. The seed — the *salt* — means two
people with the same password get different fingerprints, and it scraps
precomputed fingerprint tables. There is no way back from the fingerprint: at
login it is recomputed and compared, and not even the system knows the password
in clear.

A failed login never says which of the two halves was wrong, the username or the
password. Attempts are counted per account **and** per address, with a delay
that grows on every failure.

The session is regenerated at login and at every change of privilege; the cookie
is `HttpOnly`, `Secure`, `SameSite`, and expires twice: on inactivity and in
absolute terms.

The **second factor** (TOTP, RFC 6238) is mandatory for anyone who can change
other people's permissions or take data out, and offered to everybody else. TOTP
and not SMS: a phone number can be taken away with a SIM swap, and the carrier
does not work for you. The secret is stored encrypted, the recovery codes are
hashed like passwords and are good for one use.

Be careful about what it protects: the second factor defends the **credential**,
not the session. After login it does nothing at all — if the risk is a stolen
session, the defence is rotation and expiry, not another code.

And here the question from the principles comes back: **which way does it
fail?** If the second-factor service does not answer, do people get in or not?
There is no right answer, there is the written one, decided in advance, with the
compensation stated — a recovery code, an out-of-band procedure. A second factor
that switches itself off when its service is down was never a control: it was a
label.

**The login brings you back.** Whoever is sent to the login was on their way to
do something: afterwards they land exactly there, not on the home page, or they
start again from scratch — and often they do not. Every road to the login
carries the page it came from: a protected page, a session that expired while
saving a form, the "Sign in" of the menu, a "sign in to…" inside a page. A user
who is already signed in and opens the login goes straight to that page. The
return address is accepted only if it is a page of the same application —
otherwise the login becomes an open redirect, a link that wears your name and
takes people somewhere else.

### Permission is checked twice

The route declares who may pass, and the endpoint checks again on its own. It
looks redundant and it is not: the day something reaches that file by another
path — a rewrite rule, a file served directly, a refactor of the route table —
the second check is the only one left.

**Authentication comes before authorisation.** "May this user do X?" is not a
question about whether there is a user at all. A role check that runs without an
auth gate works by coincidence until the day it does not.

### Markup in the page, behaviour and style outside

A page carries the HTML skeleton and nothing else: mount points, no function
definitions, no inline styles. Behaviour lives in the JavaScript directory, style
in the CSS directory.

This is not housekeeping. Code embedded in a page sits **outside every gate the
project has**: the linter does not see it, the style pipeline does not see it, CI
does not check it. It is also re-sent on every page view instead of being cached,
and server values interpolated into a JavaScript string are an injection seam
that HTML escaping does not close.

Server state crosses on a narrow, declared interface: `data-*` attributes for
scalars, or a single non-executable JSON block for structured data — never a
server tag inside a function body.

### Integrity and courtesy are not the same thing

The **optimistic lock** is a guarantee: whoever saves sends back the version they
loaded, and if it no longer matches, the save is refused. It genuinely prevents
two concurrent edits from overwriting each other.

The **notice** that somebody else has the record open is interface courtesy. It
makes life better, it guarantees nothing, and it must never be the only thing
standing between your data and a silent overwrite. Confusing the two is tempting,
because the courtesy is visible and the guarantee is not.

### Traceability is structure, not a feature

If it matters who saw or changed what, that record is designed together with the
schema and made **unwritable by the application itself** — using the database's
own mechanisms, not the good intentions of the code. A log the program can
rewrite documents only what the program is willing to admit.

Audit belongs in one central table, written by the data layer. Do not scatter
`log_*` columns across rows.

### No build step between you and what runs

Where it is possible, what you read is what executes. This is not nostalgia: it
is that every transformation between source and execution is one more place for a
defect to hide, and one more piece of machinery that has to still work in five
years, when nobody remembers how it was set up.

### The VT100 rule

Everything needed to install, update, inspect and repair the application must be
doable from a character terminal, over a slow link, with no graphics stack. This
is not nostalgia either: on a real server there is no desktop, and the day you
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

## Programming paradigm

Object-oriented on both sides — classes with clear responsibilities on the
server, classes with `async/await` on the client.

## Coding standards

### PHP and JavaScript

- Classes: `PascalCase`. Methods and variables: `camelCase`. Constants:
  `UPPER_SNAKE_CASE`.
- Explicit visibility everywhere it exists.
- Types declared where the language allows it.

### JavaScript

- `const` or `let`, never `var`.
- `async/await` with `fetch`, never raw `.then()` chains.
- DOM built with `createElement()` and `textContent` — never `innerHTML` with
  data that came from outside.
- Semicolons: always.
- Two classes per entity: `*View` for the list, `*Form` for add/edit.

### SQL

The rules are in `sql.md`. Here only what belongs to PHP:

- Named placeholders (`:id`) in new code. Positional ones, if in a moment of
  weakness you used `?`, are migrated when you are already touching the query:
  no conversion-only commits, low value and real risk.

### HTML and CSS

- Semantic tags. Attributes in double quotes. IDs and classes in `kebab-case`.
- One CSS property per line, component files as the source, generated files never
  edited by hand.

## Tests

- **PHP**: PHPUnit, in `tests/Unit`, `tests/Integration` and
  `tests/Security`.
- **JavaScript**: ESLint on `public/js/`, and the logic tested with Node's
  own `node:test` and `node:assert`: no test framework, no dependency
  beyond the linter.
- What can be tested without a browser lives apart from the `*View` and
  `*Form` classes, which touch the DOM: a calculation or a validation
  buried in a click handler can only be tested by clicking.

### Security

The security rules above are enforced by one command, the in-house
pen-test, kept in `tests/Security/`. It runs the quality gates first, then
what an external pen-tester tries first, one tool at a time:

1. Unit and integration tests, coding style, static analysis, linting.
2. Taint analysis: input followed to SQL, HTML and file paths.
3. **The authorisation matrix** (below).
4. An anonymous sweep: every endpoint with every HTTP method. No server
   error, no successful write.
5. Hidden resources: configuration, logs, page handlers and library files
   must answer 403 or 404.
6. Directory discovery, known CVEs and misconfigurations, web server
   checks, open ports, and an active scan.

At the time of writing the tools are PHPUnit, PHPStan, Psalm, ESLint, ffuf,
Nuclei, nikto, nmap and OWASP ZAP. Nothing above depends on the list.

**The authorisation matrix** logs in as a fixed cast of actors and replays
what a pen-tester would try: a user on data outside their perimeter, on
endpoints of a higher role, an anonymous client on everything. Each case
states who must be allowed and who must be denied. A denied write must also
leave no row in the audit table, so an endpoint that answers 403 after
having written something is caught too. The cast gets random passwords that
are never printed or stored, and is disabled at the end of the run.

**The perimeter is in the script.** It targets localhost unless told
otherwise, refuses any other host without a written authorisation stated
in the environment, and never runs against production. Scanning a server
you were not authorised to scan is not a test, it is an attack.

## File naming

- File names: `snake_case`, lowercase. Plural for collections, singular for a
  single entity.
- Class files match the class name exactly.
- Deprecated files are **moved out of the docroot**, never renamed in place.
  A renamed source file is a source file served as plain text.

## Security (non-negotiable)

These are rules, not features. They apply from day one.

- **SQL injection** — Prepared statements always. Never concatenate user input.
- **XSS** — Escape on output, server side and client side. Never `innerHTML`
  with user data.
- **Input validation** — On the server. Client-side validation is for UX only,
  never for security.
- **CSRF** — Tokens on every state-changing operation.
- **Tenant isolation** — If you use this technique, remember that one tenant must
  never reach another's data. Every query filters by the owning organisation.
- **File security** — User files outside the document root, served through an
  authenticated proxy. Real MIME verified from the content, never from what the
  client claimed.
- **No path traversal** — Block `../` and absolute paths in user input.
- **Audit logging** — Record access to sensitive resources.
- **Document root separation** — Only the public directory is served.

Authentication is not on this list because it has its own section above, and a
rule written in two places is a rule enforced in one.
