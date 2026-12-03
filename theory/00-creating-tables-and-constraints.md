# Creating tables and constraints

> Demo: [`scripts/database.sql`](../scripts/database.sql)

Before querying data, you need tables to hold it. This first part turns the fitness club data model ([`docs/TechnociteFitnessDB.loo`](../docs/TechnociteFitnessDB.loo), made with Looping) into PostgreSQL tables (`subscriptions`, `sessions`, `users`, `registers`, `profiles`) protected by constraints.

## DROP TABLE IF EXISTS

**Definition** — Deletes one or more tables, structure and data included. `IF EXISTS` avoids an error when the table does not exist yet, so the script can be run again and again.

**Syntax**

```sql
DROP TABLE IF EXISTS table1 [, table2, ...];

DROP TABLE IF EXISTS subscriptions, sessions, users, registers, profiles;
```

**Key points**

- A dropped table cannot be recovered (outside a transaction): everything it contained is lost.
- Tables referenced by a foreign key are dropped **in reverse order of creation**: first the tables that point to others, then the tables they point to. Listing them all in a single `DROP TABLE` lets PostgreSQL handle the order.

📚 [PostgreSQL – DROP TABLE](https://www.postgresql.org/docs/current/sql-droptable.html)

## CREATE TABLE and data types

**Definition** — `CREATE TABLE` creates a new table: a name, then a list of columns, each with a data type and optional settings (`NOT NULL`, `DEFAULT`…), then the table constraints.

**Syntax**

```sql
CREATE TABLE table_name (
  column_name TYPE [NOT NULL] [DEFAULT value],
  ...
  CONSTRAINT constraint_name ...
);

CREATE TABLE sessions (
  session_id INT GENERATED ALWAYS AS IDENTITY,
  title VARCHAR(50) NOT NULL,
  description TEXT,
  session_date TIMESTAMP NOT NULL,

  CONSTRAINT pk_sessions PRIMARY KEY (session_id)
);
```

**Key points**

- Types used in the demo: `INT` / `SMALLINT` (whole numbers), `NUMERIC(p, s)` (exact decimals: `NUMERIC(5,2)` = 5 digits, 2 after the point), `MONEY`, `VARCHAR(n)` (text up to *n* characters), `TEXT` (text without limit), `BOOLEAN`, `DATE`, `TIMESTAMP` (date + time), `UUID`.
- `NOT NULL` makes a column mandatory; without it, the column accepts `NULL` (no value).
- Tables are created **in dependency order**: a table referenced by a foreign key must exist before the table that references it.

**💡 Tips** — Give every constraint an explicit name with a prefix (`pk_`, `uk_`, `ck_`, `fk_`): PostgreSQL repeats it in its error messages, so you know at once which rule was broken.

📚 [PostgreSQL – CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)

## Auto-generated identifiers: SERIAL, IDENTITY, UUID

**Definition** — Three ways to let PostgreSQL produce the identifier of each new row, so you never have to choose it yourself.

**Syntax**

```sql
subscription_id SERIAL,                        -- auto-increment integer (PostgreSQL shortcut)
session_id INT GENERATED ALWAYS AS IDENTITY,   -- auto-increment integer (SQL standard)
user_id UUID DEFAULT uuidv4(),                 -- random unique identifier
```

**Key points**

- `SERIAL` is an older PostgreSQL shortcut; `GENERATED ALWAYS AS IDENTITY` is the standard form, recommended for new tables.
- With `GENERATED ALWAYS`, PostgreSQL refuses a value supplied by hand for that column.
- A `UUID` looks like `a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11`: unique across tables and databases, but longer and unordered.
- `uuidv4()` exists since PostgreSQL 18 (before: `gen_random_uuid()`).

📚 [PostgreSQL – Identity Columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html)

## DEFAULT

**Definition** — The value a column receives when an `INSERT` does not give one.

**Syntax**

```sql
column_name TYPE DEFAULT value

is_valid BOOLEAN NOT NULL DEFAULT false,
created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
```

**Key points**

- The default can be a constant (`false`) or an expression computed at insert time (`CURRENT_TIMESTAMP`, `uuidv4()`).
- Without `DEFAULT`, an omitted column receives `NULL`, which fails if the column is `NOT NULL`.

📚 [PostgreSQL – Default Values](https://www.postgresql.org/docs/current/ddl-default.html)

## PRIMARY KEY

**Definition** — The column (or group of columns) that identifies each row uniquely. A table has at most one primary key.

**Syntax**

```sql
CONSTRAINT pk_name PRIMARY KEY (column [, column2])

CONSTRAINT pk_users PRIMARY KEY (user_id),
CONSTRAINT pk_registers PRIMARY KEY (user_id, session_id),
```

**Key points**

- A primary key is automatically `NOT NULL` and `UNIQUE`.
- A **composite** key (`registers`: `user_id` + `session_id`) means the *pair* must be unique: one user can register for several sessions, but only once per session.

📚 [PostgreSQL – Constraints: Primary Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-PRIMARY-KEYS)

## UNIQUE

**Definition** — Forbids two rows from having the same value in a column (or combination of columns) that is not the primary key.

**Syntax**

```sql
CONSTRAINT uk_name UNIQUE (column)

CONSTRAINT uk_username UNIQUE (username),
CONSTRAINT uk_email UNIQUE (email),
```

**Key points**

- A table can have several `UNIQUE` constraints, but only one primary key.
- `UNIQUE` alone still accepts `NULL` (and several `NULL`s): add `NOT NULL` if the value is mandatory.

📚 [PostgreSQL – Constraints: Unique Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS)

## CHECK

**Definition** — A condition every row must satisfy; an `INSERT` or `UPDATE` that makes it false is refused.

**Syntax**

```sql
CONSTRAINT ck_name CHECK (condition)

CONSTRAINT ck_price_positive CHECK (price >= 0::MONEY),
CONSTRAINT ck_duration_enum CHECK (duration IN (1, 3, 6, 12)),
CONSTRAINT ck_note_between_0_and_5 CHECK (note BETWEEN 0 AND 5),
CONSTRAINT ck_birthdate_before_today CHECK (EXTRACT(YEAR FROM AGE(CURRENT_DATE, birthdate)) >= 14)
```

**Key points**

- The condition can use any operator seen with `WHERE` (`>=`, `IN`, `BETWEEN`…) and functions (`AGE`, `EXTRACT`).
- A condition that evaluates to `NULL` is accepted: `CHECK (size >= 0)` lets a `NULL` size through.

📚 [PostgreSQL – Constraints: Check Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-CHECK-CONSTRAINTS)

## FOREIGN KEY

**Definition** — Links a column to the primary key of another table: the value must exist in the referenced table (or be `NULL`).

**Syntax**

```sql
CONSTRAINT fk_name FOREIGN KEY (column)
  REFERENCES other_table (column)
    [ON DELETE action] [ON UPDATE action]

CONSTRAINT fk_users_subscriptions FOREIGN KEY (subscription_id)
  REFERENCES subscriptions (subscription_id)
    ON DELETE SET NULL ON UPDATE CASCADE
```

**Key points**

- `ON DELETE` / `ON UPDATE` say what happens to the linked rows when the referenced row is deleted / its key changes:
  - `CASCADE`: delete (or update) the linked rows too — a deleted user loses its registrations and profile;
  - `SET NULL`: set the foreign key to `NULL` — a deleted subscription leaves its users without a subscription;
  - nothing specified: the deletion is refused while linked rows exist.
- The referenced table must be created first.

📚 [PostgreSQL – Constraints: Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)

## ALTER TABLE … ADD CONSTRAINT

**Definition** — Modifies an existing table: here, adds a constraint after the table was created.

**Syntax**

```sql
ALTER TABLE table_name
ADD CONSTRAINT constraint_name ...;

ALTER TABLE profiles
ADD CONSTRAINT fk_profiles_users FOREIGN KEY (user_id)
  REFERENCES users (user_id) ON DELETE CASCADE ON UPDATE CASCADE;
```

**Key points**

- Useful when a constraint was forgotten, or to create all tables first and link them afterwards.
- Adding a constraint fails if the rows already in the table do not satisfy it.

📚 [PostgreSQL – ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
