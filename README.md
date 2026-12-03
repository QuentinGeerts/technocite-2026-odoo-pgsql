<!-- auto:entete -->
# PostgreSQL – Préformation Odoo 2026 Training

> Commented demos, exercise statements and solutions for the **PostgreSQL** module of the **Préformation Odoo** training at **Technocité** (October 2026).

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
<!-- /auto:entete -->

---

<!-- auto:objectifs -->
## 🎯 Objectives

By the end of this module, learners will be able to:

- create tables with `CREATE TABLE` and protect data with **constraints** (`PRIMARY KEY`, `UNIQUE`, `CHECK`, `FOREIGN KEY`);
- **query** a table with `SELECT`, **filter** rows (`WHERE`, `BETWEEN`, `IN`, `LIKE` / `ILIKE`, `IS NULL`) and **sort** them;
- use **functions**, `CASE` expressions and **aggregates** with `GROUP BY` / `HAVING`;
- combine tables with **joins** (inner, outer, non-equi, self) and **set operators** (`UNION`, `EXCEPT`, `INTERSECT`);
- write **subqueries** in `WHERE`, `HAVING` and `FROM`, and **CTEs** (`WITH`);
- modify data with **DML** (`INSERT`, `UPDATE`, `DELETE`, `RETURNING`) inside **transactions**.
<!-- /auto:objectifs -->

<!-- auto:prerequis -->
## 📋 Prerequisites

- Basic notions of relational databases (tables, rows, columns, keys): see [`ressources/postgresql_theorie.pdf`](./ressources/postgresql_theorie.pdf)
- [PostgreSQL 18](https://www.postgresql.org/download/) with **pgAdmin 4** (included in the Windows installer): see [`ressources/procedure_installation_postgresql.pdf`](./ressources/procedure_installation_postgresql.pdf)
<!-- /auto:prerequis -->

<!-- auto:contenu -->
## 📂 Contents

```text
Technocite_PreformationOdoo__PostgreSQL/
├── demonstrations/   → commented SQL demos (5 demos)
├── docs/             → data models (Looping model, gaming platform schema)
├── exercices/        → exercise statements (.md) and solutions (.sql)
├── ressources/       → course material (PDF)
├── scripts/          → database setup scripts and table creation demo
└── theory/           → theory sheets (one per theme)
```

### Demos

| Folder | Topics covered |
|---|---|
| [`scripts/database.sql`](./scripts/database.sql) | `CREATE TABLE`, `DROP TABLE IF EXISTS`, `SERIAL`, `GENERATED ALWAYS AS IDENTITY`, `UUID`, `DEFAULT`, constraints (`PRIMARY KEY`, `UNIQUE`, `CHECK`, `FOREIGN KEY` with `ON DELETE` / `ON UPDATE`), `ALTER TABLE … ADD CONSTRAINT`, first `INSERT`s – data model: [`docs/TechnociteFitnessDB.loo`](./docs/TechnociteFitnessDB.loo) (Looping) |
| [`demonstrations/demo01_select_from`](./demonstrations/demo01_select_from) | `SELECT … FROM`, column aliases (`AS`), computed expressions and casts (`::NUMERIC`), concatenation (`\|\|`, `concat`, `concat_ws`), `DISTINCT`, `WHERE`, `BETWEEN`, `IN`, `LIKE` / `ILIKE`, `NOT`, `IS NULL`, `AND` / `OR`, `ORDER BY` |
| [`demonstrations/demo02_function_groupby_having`](./demonstrations/demo02_function_groupby_having) | `CASE` (searched and simple), aggregate functions (`COUNT`, `AVG`), `GROUP BY`, `ROLLUP` |
| [`demonstrations/demo03_joins`](./demonstrations/demo03_joins) | `[INNER] JOIN`, table aliases, self join, non-equi join, `LEFT` / `RIGHT` / `FULL [OUTER] JOIN`, `UNION`, `EXCEPT`, `INTERSECT` |
| [`demonstrations/demo04_subqueries`](./demonstrations/demo04_subqueries) | Subqueries in `WHERE` (`=`, `IN`), in `HAVING` and in `FROM`, CTE (`WITH`) |
| [`demonstrations/demo05_dml`](./demonstrations/demo05_dml) | `INSERT` (column list, multiple rows, `INSERT … SELECT`, `DEFAULT`, `IDENTITY`), `RETURNING`, constraint violations, `UPDATE` (computed values, `LEAST`, `CASE`, subqueries), `DELETE`, `TRUNCATE`, transactions (`BEGIN` / `ROLLBACK`) |

### Databases

| Script | Database |
|---|---|
| [`scripts/dbslide_db.sql`](./scripts/dbslide_db.sql) + [`scripts/dbslide_data.sql`](./scripts/dbslide_data.sql) | School database (`student`, `section`, `professor`, `course`, `grade`) used by the demos |
| [`scripts/pfo_games_database.sql`](./scripts/pfo_games_database.sql) + [`scripts/pfo_games_tables_data.sql`](./scripts/pfo_games_tables_data.sql) | Gaming platform database `pfo_games` used by the exercises – schema: [`docs/schema.png`](./docs/schema.png) |

### Course material

- [`ressources/postgresql_theorie.pdf`](./ressources/postgresql_theorie.pdf): PostgreSQL theory
- [`ressources/postgresql_memo.pdf`](./ressources/postgresql_memo.pdf): memo
- [`ressources/postgresql-cheat-sheet.pdf`](./ressources/postgresql-cheat-sheet.pdf): cheat sheet
- [`ressources/procedure_installation_postgresql.pdf`](./ressources/procedure_installation_postgresql.pdf): installation guide
<!-- /auto:contenu -->

<!-- auto:theorie -->
## 📖 Theory

| Sheet | Theme |
|---|---|
| [`theory/00-creating-tables-and-constraints.md`](./theory/00-creating-tables-and-constraints.md) | Creating tables and constraints |
| [`theory/01-select-filtering-and-sorting.md`](./theory/01-select-filtering-and-sorting.md) | `SELECT`, filtering and sorting |
| [`theory/02-functions-and-aggregates.md`](./theory/02-functions-and-aggregates.md) | Functions, `CASE` and aggregates (`GROUP BY`, `ROLLUP`, `HAVING`) |
| [`theory/03-joins-and-set-operators.md`](./theory/03-joins-and-set-operators.md) | Joins and set operators |
| [`theory/04-subqueries-and-ctes.md`](./theory/04-subqueries-and-ctes.md) | Subqueries and CTEs |
| [`theory/05-dml-and-transactions.md`](./theory/05-dml-and-transactions.md) | DML and transactions |
<!-- /auto:theorie -->

<!-- auto:exercices -->
## 📝 Exercises

All exercises use the gaming platform database `pfo_games` ([schema](./docs/schema.png)).

| Statement | Topic |
|---|---|
| [`exercices/exo1_select.md`](./exercices/exo1_select.md) | `SELECT`, filtering and sorting |
| [`exercices/exo2_fct_groupby_having.md`](./exercices/exo2_fct_groupby_having.md) | Functions, aggregates, `GROUP BY` / `HAVING` |
| [`exercices/exo3_joins.md`](./exercices/exo3_joins.md) | Joins (3 levels) |
| [`exercices/exo4_subqueries.md`](./exercices/exo4_subqueries.md) | Subqueries, `EXISTS`, `ANY` / `ALL` (3 levels) |
| [`exercices/exo5_dml.md`](./exercices/exo5_dml.md) | `INSERT`, `UPDATE`, `DELETE`, `INSERT … SELECT` in transactions |
| [`exercices/exos_supplementaires.md`](./exercices/exos_supplementaires.md) | Bonus: mix of everything (`CASE`, `ROLLUP`, joins, subqueries) |
<!-- /auto:exercices -->

<!-- auto:corrections -->
## ✅ Solutions

| Solution | Exercise |
|---|---|
| [`exercices/exo1.sql`](./exercices/exo1.sql) | `SELECT`, filtering and sorting |
| [`exercices/exo2.sql`](./exercices/exo2.sql) | Functions, aggregates, `GROUP BY` / `HAVING` |
| [`exercices/exo3.sql`](./exercices/exo3.sql) | Joins |
| [`exercices/exo4.sql`](./exercices/exo4.sql) | Subqueries |
| [`exercices/exo5.sql`](./exercices/exo5.sql) | DML |
| [`exercices/exos_supplementaires.sql`](./exercices/exos_supplementaires.sql) | Bonus exercises |
<!-- /auto:corrections -->

<!-- auto:lancer -->
## ▶️ Running the code

```bash
git clone https://github.com/QuentinGeerts/Technocite_PreformationOdoo__PostgreSQL.git
cd Technocite_PreformationOdoo__PostgreSQL

# Demo database (school)
createdb -U postgres dbslide
psql -U postgres -d dbslide -f scripts/dbslide_db.sql -f scripts/dbslide_data.sql

# Exercise database (gaming platform)
psql -U postgres -f scripts/pfo_games_database.sql
psql -U postgres -d pfo_games -f scripts/pfo_games_tables_data.sql
```

- Without a terminal: in **pgAdmin 4**, create the database, open the **Query Tool** on it and run the scripts in the order above. `pfo_games_database.sql` uses the psql command `\c`: run it from the **PSQL Tool** of pgAdmin.
- Open a demo or solution in the Query Tool and run the queries one at a time (select the query, then `F5`).
- [`scripts/database.sql`](./scripts/database.sql) creates its own tables: run it in a separate, empty database (PostgreSQL 18 or later, for `uuidv4()`).
<!-- /auto:lancer -->

<!-- auto:journal -->
## 🗓️ Session log

| Date | Covered in class |
|---|---|
| 8 October 2026 | Data model (Looping), `CREATE TABLE`, `SERIAL` / `IDENTITY` / `UUID`, constraints (`PRIMARY KEY`, `UNIQUE`, `CHECK`, `FOREIGN KEY`), `ALTER TABLE`; material: PostgreSQL theory, memo, cheat sheet, installation guide |
| 9 October 2026 | Demo and exercise databases, `SELECT … FROM`: aliases, computed expressions, concatenation, `DISTINCT`, `WHERE`, `BETWEEN`, `IN`, `LIKE` / `ILIKE`, `IS NULL`, `ORDER BY`; exercise: SELECT, functions and GROUP BY / HAVING, joins; solution: SELECT |
| 12 October 2026 | `CASE`, aggregate functions, `GROUP BY`, `ROLLUP` |
| 13 October 2026 | Joins (inner, self, non-equi, outer), `UNION` / `EXCEPT` / `INTERSECT`, subqueries in `WHERE`, `HAVING` and `FROM`, CTE (`WITH`); exercise: bonus exercises, subqueries; solution: functions and GROUP BY / HAVING, joins |
| 14 October 2026 | DML: `INSERT`, `UPDATE`, `DELETE`, `RETURNING`, `TRUNCATE`, transactions (`BEGIN` / `ROLLBACK`); exercise: DML; solution: subqueries |
| 20 October 2026 | Solution: DML, bonus exercises |
<!-- /auto:journal -->

<!-- auto:ressources -->
## 📚 Resources

- [PostgreSQL – CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
- [PostgreSQL – Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL – SELECT](https://www.postgresql.org/docs/current/sql-select.html)
- [PostgreSQL – Pattern Matching](https://www.postgresql.org/docs/current/functions-matching.html)
- [PostgreSQL – Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html)
- [PostgreSQL – Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
- [PostgreSQL – Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
- [PostgreSQL – Combining Queries (UNION, INTERSECT, EXCEPT)](https://www.postgresql.org/docs/current/queries-union.html)
- [PostgreSQL – Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
- [PostgreSQL – WITH Queries (Common Table Expressions)](https://www.postgresql.org/docs/current/queries-with.html)
- [PostgreSQL – Inserting Data](https://www.postgresql.org/docs/current/dml-insert.html)
- [PostgreSQL – Updating Data](https://www.postgresql.org/docs/current/dml-update.html)
- [PostgreSQL – Deleting Data](https://www.postgresql.org/docs/current/dml-delete.html)
- [PostgreSQL – Returning Data from Modified Rows](https://www.postgresql.org/docs/current/dml-returning.html)
- [PostgreSQL – Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
<!-- /auto:ressources -->

<!-- auto:contexte -->
## 🏫 Context

| | |
|---|---|
| **Training provider** | Technocité |
| **Training** | Préformation Odoo |
| **Module** | PostgreSQL |
| **Session** | October 2026 |
| **Trainer** | Quentin Geerts |
<!-- /auto:contexte -->
