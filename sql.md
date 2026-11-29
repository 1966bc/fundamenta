# fundamenta — SQL and databases

How I design a database and talk to it, and why.

The README holds the principles and they apply here unchanged. This file
holds what is true whatever the engine; an engine gets a section of its own
only for what is peculiar to it. Today that means MariaDB and SQLite, and
the rules above the engine sections are the ones a new engine inherits.

How a program reaches the database (driver, placeholder style, the data
layer) belongs to its stack: see `web.md` and `python.md`.

---

## The schema is text

```
sql/
  migrations/     schema history, in order
  ddl/            structure: tables, views, indexes
  dml/            service data and corrections
  dql/            verification queries, written by hand
```

These are service directories: not used by the application, used by us.

- The repository carries the schema and the seed data as `.sql` files, never
  a populated database.
- **A query worth a name is a file** in `sql/dql/`, readable and runnable at
  the shell. One query, not one per row of a loop.

## Names

- Keywords `UPPERCASE`; tables and columns `snake_case`.
- Tables plural, primary key `{entity}_id`, junction tables `{parent}_{child}`,
  views `v_{entity}`.
- **Units in the column name**: `rt_min`, `pressure_bar`.
- Column order: primary key, then foreign keys, then the entity's own columns,
  and last — always — a status flag, used for logical deletion. Its name
  belongs to the stack: `status` on the web, `enable` (0/1) in Python; below
  it is written `flag`.

## What a column holds

- **A datum is not a number just because it is made of digits.** In a laboratory
  a result arrives as `< 0.03`, as `absent`, as `traces`: the number is one case
  of the domain, not the domain. The same goes for tax codes, postcodes and
  staff numbers, where declaring them integers eats the leading zero. Those are
  text, and the check happens in the code — you will thank me. When you then
  need to compute or plot, add a numeric column derived from the text: the
  measure sits **next to** what the operator actually wrote, never in its place.
  Keys have nothing to do with this: primary and foreign keys are numeric, always.
- **Dates** as ISO 8601, `YYYY-MM-DD HH:MM:SS`. No locale formats in the
  database.
- Validation tables are a godsend: `units (unit_id, description, flag)`,
  `methods (method_id, description, flag)`. One row for each thing that
  repeats, and the rest of the database names it.
- **Foreign keys are enforced by the engine**, or the constraints are
  decorative.

## Nothing is deleted

Rows are disabled through their status flag, and every read filters on it: a
query that forgets it returns a number that is quietly wrong. A recorded
result (a measurement, a verdict) is corrected by a new revision, never by
`UPDATE`.

## Bound parameters, always, no shortcuts

Never concatenate input into a query — not even "it's just a number". Better
still: make the data layer **refuse** a malformed query instead of trusting the
discipline of whoever wrote it. Discipline has bad days. A runtime check does not.

The same applies to writes: a delete or an update without a `WHERE` clause is
refused by the layer, not remembered by the author.

## Migrations

- Numbered, applied in order, and they lose nothing.
- The schema version lives in the database and is checked before the program
  uses it.
- A database in service is never edited by hand, and is copied to `backup/`,
  dated, before any migration.

---

## MariaDB

Nothing of its own yet beyond the rules above.

## SQLite

- **`PRAGMA foreign_keys = ON`** on every connection: SQLite leaves it off by
  default.
- The schema version is `PRAGMA user_version`.
- **Design for the oldest SQLite the code will run on.** In the laboratory
  that is 3.21: no `ON CONFLICT DO UPDATE` (`INSERT OR REPLACE` instead), no
  `RENAME COLUMN`, no `DROP COLUMN`, no window functions, no `RETURNING`.
  Renaming or dropping a column is a table rebuild inside one transaction,
  indexes recreated.
