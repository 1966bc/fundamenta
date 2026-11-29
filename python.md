# fundamenta — Python, Tkinter, SQLite

How I write desktop applications for the laboratory, and why.

The README holds the principles and they apply here unchanged: KISS, DRY,
YAGNI, fail fast, fail safe, errors never pass silently, no framework, no
dependency added to save twenty lines. This file is what those principles
become in Python, with Tkinter on top and SQLite underneath.

The database side, whatever the engine, is in `sql.md`; here only what
belongs to `sqlite3`.

A project keeps its own `CONVENTIONS.md` for what belongs to its domain —
what it must never do, what its results carry, its scope. It does not
restate these rules, and where it departs from one it says which and why.

---

## Target environment

**Write for the oldest interpreter the code will run on**, not for the one
on the machine where it is written. Development happens on Debian 12
(Python 3.11, SQLite 3.40); the laboratory runs Windows 10 LTSC 2019
(Python **3.7.0**, SQLite **3.21.0**). A project that goes to the laboratory
is a 3.7 project.

- Not available: the walrus `:=`, `match`, positional-only parameters,
  dict merge with `|`, `functools.cached_property`, `zoneinfo`. If you would
  not have written it in 2018, do not write it.
- Nothing removed after 3.7 either: `sqlite3.OptimizedUnicode` is gone in
  3.12 (`str` replaces it).
- Both operating systems: `os.path.join` always, `os.startfile` only with
  its `xdg-open` branch.
- On Debian, `tkinter` needs `python3-tk`; its absence looks like a bug in
  the code.

## Batteries included

The standard library and nothing else: `tkinter`, `sqlite3`, `threading`,
`unittest`. Laboratory machines have no administrator rights and often no
PyPI, and the program must still start in five years.

A dependency that earns its place is **optional**: imported in `try/except
ImportError` with a flag, and the program degrades cleanly without it — a
message, a hidden button, never a failed start. Its reason is written next
to the import.

Where a library is not really needed, a small class written by hand shows
what it does underneath — `Log`, `Config`, `Events`, `Windows` — and its
docstring names the library it stands in for.

## Language

- **The operator's language on screen.** Either through `_()`, whose keys
  are the English strings, or as Italian literals where the project has no
  i18n. A project chooses one and does not mix them.

## Style

- **PEP 8, 79 columns.** `lower_case_with_underscores` for functions and
  variables, `CapWords` for classes, `UPPER_CASE` for module
  constants. Imports in three blocks: standard library, third party, ours.
  No `import *`. `is None`, never `== None`. Older code written to 100
  columns is not reformatted for its sake: a line is rewrapped when it is
  touched for a reason of its own.
- **`.format()`**, not f-strings and not `%`. And never any of them to build
  SQL.
- **Object-oriented.** The logic lives in classes, one responsibility each.
  No free functions, except a
  trailing `main()`. A class with one method and no state is a function in
  disguise: the method belongs to another class.
- **Composition before inheritance.** A class *has* its collaborators as
  attributes. Inheritance only where *is a* is true — `App(tk.Tk)`,
  `ListWindow(tk.Toplevel)` — never to reuse a few lines. No mixins.
- **Böhm–Jacopini**, as in the README: guard clauses at the top, then the
  real work with no `return` in the middle, no `break` or `continue`.
  `raise` is allowed, for real errors only.
- **One sentence per line.** A plain `if`/`else`, never `x if c else y`.
  `self.engine` on every line, never an `engine = self.engine` alias. A value
  that needs working out is worked out on its own line and named — `sql`,
  `rows` — before the call that uses it.
- **A name is a contract**, readable at the call site:

| prefix | contract |
|---|---|
| `init_*` | builds widgets, called once from the constructor |
| `set_*` | changes state or fills widgets, returns nothing useful |
| `get_*` | returns a value and changes nothing |
| `is_*`, `has_*` | returns a bool, no side effects |
| `check_*` | verifies and **raises** when something is wrong |
| `on_*` | event handler, `def on_x(self, evt=None)` |
| `read_*` | reads from disk |
| `calc_*` | pure computation |

  Properties carry no prefix. Plain verbs where already unambiguous:
  `start`, `stop`, `run`, `dump`.

- **A constant lives where it is read**, at the top of that module, with
  the comment that says why it is that number and when to revisit it.
- **A docstring says what the thing does now**, not what it used to do: the
  story of a change belongs in its commit message.
- **Module header**, the same in every file:

```python
# -*- coding: utf-8 -*-
# -----------------------------------------------------------------------------
# project:  <name>
# authors:  Giuseppe Costanzi (1966bc)
# licence:  GPL-3.0-or-later, see LICENSE
# -----------------------------------------------------------------------------
```

  No modification date and no e-mail: git knows the first exactly, and the
  second belongs in the README once. A shebang and the executable bit only
  on the file that is started.

## The shape of an application

```
<name>.py        launcher, and nothing else
engine.py        Engine: owns the parts, knows no domain
dbms.py          DBMS: the connection, read() and write()     shared
tools.py         Tools: widget factories, styles, validation  shared
config.py        Config: the .ini, read by hand
log.py           Log: the log, written by hand
events.py        Events: subscribe / unsubscribe / notify
windows.py       Windows: the registry of open windows
version.py       __version__, __date__
<domain>/        the science: imports nothing of ours
ui/              the windows: calculates nothing
sql/             the schema as text, see sql.md
tests/
```

- **The Engine is composition.** `App(tk.Tk)` creates the one `Engine`,
  which owns its parts as attributes — `log`, `config`, `db`, `tools`,
  `events`, `windows` — so a call says who does the work:
  `self.engine.db.read(...)`, `self.engine.tools.center_me(self)`.
- **A window reaches the engine** through `ui.window.Window`, a property
  returning `self.nametowidget(".").engine`. Never a constructor argument.
- **Dependencies point one way.** The domain package imports no `tkinter`
  and none of our modules: hand it a path or an array, it hands back
  numbers, and it can be tested and run headless. `ui/` calculates nothing
  and does not import `sqlite3`.
- **`dbms.py` and `tools.py` are shared** between projects, from one
  mother copy. They name no table and no state: what belongs to one schema
  goes in a subclass or a sibling class of that project. A change is made
  in the mother copy first and copied outwards.
- **A folder exists** only if you can say in one sentence what it holds and
  what it must never import.

## Errors and the log

- **Errors rise to one net.** `DBMS.read/write` catch only `sqlite3.Error`:
  log the statement, roll back, `raise`. `App.report_callback_exception` is
  the net for callbacks — log the traceback, show `messagebox.showerror`.
  `main()` wraps startup the same way.
- **No bare `except:`.** No `None` returned in place of data. A failed read
  must not look like "no rows", and a statistic must never come back as 0.0
  because something went wrong.
- **Fail safe means no result rather than a doubtful one.** An import
  interrupted halfway is rolled back whole; a print that fails produces no
  report rather than a truncated one.
- **Three kinds of bad news, three places:**

| what | example | goes to |
|---|---|---|
| technical error | unreadable file, locked database | the log |
| abnormal result | control out of range | the database, as data |
| operator decision | run excluded | the database, with reason and operator |

- **The log is `Log`, written by hand**, beside the program: one event per
  line, stable fields, rotated by size, never truncated by the program.

## Tkinter

- **Widget prefixes**: `lst_`, `cb_`, `txt_`, `lbl_`, `frm_`, `btn_`,
  `ent_`, `chk_`.
- **Widgets come from `Tools`**: `get_tree`, `get_listbox`, `get_combo`,
  `get_entry`, `get_text`; buttons from `get_button_column`, which
  underlines the first free letter and binds it to Alt. Every ttk style is
  defined in `Tools.set_style()`.
- **One module per window; the plural opens the singular.** `suppliers.py`
  is a `ListWindow`, `supplier.py` is a `Dialog`. The dialog receives the
  **row id** (`None` for a new row) and reads the row itself. Windows open
  through `engine.windows`.
- **Observer, not reach-through.** A dialog saves and calls
  `events.notify(table, saved_id)`; the lists subscribed to that table
  reload and land on the row. A dialog never touches a list.
  - Events are declared in `Events.NAMES`; an unknown name raises, so a
    misspelt event fails at once instead of notifying nobody.
  - A window subscribes in `__init__` and unsubscribes when it closes
    (`on_cancel`): a closed window left subscribed is called on a widget
    that no longer exists.
  - Any window that shows the data subscribes, not only lists: the main
    window reloads its combos on `categories` and `suppliers`.
- **Built hidden, shown in place**: `tools.hide_me`, then
  `tools.center_me`, or the window appears empty in a corner and jumps.
- **No `__str__` on a widget class.** Tk uses `str(widget)` as its path
  name. Diagnostics go in `get_state()`.
- **Never block the main loop.** Anything slower than an eyeblink between
  `busy()` and `not_busy()`; anything long in a worker thread feeding a
  `queue.Queue`, drained with `after()`. Only the main loop touches
  widgets.
- **A confirmation is for what cannot be taken back.** Not for Save:
  pressing Save is the answer. A question with consequences has
  `default=messagebox.NO`. Nobody is told about a decision they just made:
  no "operation aborted". Routine outcomes go to the status bar.
- **A gesture for what is done daily, a button for what is not.** The test
  is frequency, and whether there is something on screen to do it to.

## sqlite3

- **`sqlite3.Row`**, columns by name: `row["code"]` survives a new column,
  `row[2]` does not.
- **`?`, always.** The one exception is `PRAGMA user_version`, which takes
  no placeholder: the value is an integer of ours, and the line says so.
- **`read()` and `write()` are the only methods that run statements.**
  INSERT and UPDATE are built from `PRAGMA table_info` by `get_insert` and
  `get_update`, from values keyed by column name; a missing or unknown
  column is refused, naming the table. No window writes a statement by
  hand.
- **The status flag is `enable`** (0/1).
- **Migrations run at startup**, before anything else.

## Tests

- **`unittest`**, not pytest. A database in memory; stand-ins such as a
  `MemoryLog` passed in, which composition makes possible.
- **A failing test is never commented out**: either the code is fixed, or
  the test, with the reason in the commit.
- **One test per behaviour**, named after the expectation:
  `test_truncated_file_raises`, not `test_read_2`.
- **Negative cases count more than positive ones.** Software that fails by
  saying "I don't know" does far less harm than software that fails by
  producing a number.
- **Test data is built by the suite**, with ground truth exact by
  construction.

## Versions and the repository

- **One place** holds `__version__` (semantic) and `__date__`, the release
  as a Latin season and a Roman year: `autumnus MMXXVI`. Where a clinical
  number is computed, a separate `ALGO_VERSION` changes only when the maths
  does, and is written on every result.
- Two machines, one repository: `.gitattributes` with
  `* text=auto eol=lf`, and the tests run again on the laboratory machine
  after the pull, before the program is used.
- Licence GPL-3.0-or-later.
