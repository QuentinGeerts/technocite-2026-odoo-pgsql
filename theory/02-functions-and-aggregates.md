# Functions, CASE and aggregates

> Demos: [`demonstrations/demo02_function_groupby_having`](../demonstrations/demo02_function_groupby_having), [`demonstrations/demo04_subqueries`](../demonstrations/demo04_subqueries)

This part goes beyond reading rows one by one: `CASE` computes a value depending on conditions, and aggregate functions summarise many rows into one value, globally or per group (`GROUP BY`), with a filter on the groups (`HAVING`).

## CASE (searched form)

**Definition** — Returns a value according to the first true condition, like `if / elif / else` in Python.

**Syntax**

```sql
CASE
  WHEN condition1 THEN value1
  WHEN condition2 THEN value2
  ELSE default_value
END

SELECT last_name,
       first_name,
       CASE
         WHEN year_result >= 19 THEN 'Excellent'
         WHEN year_result >= 10 THEN 'Réussi'
         ELSE 'Raté'
       END
FROM student;
```

**Key points**

- Conditions are tested in order; the first true one wins (a 19 gives `Excellent`, not `Réussi`).
- Without `ELSE`, the result is `NULL` when no condition is true.
- Do not forget `END`, and give the column an alias (`END AS "mention"`), otherwise it is called `case`.

📚 [PostgreSQL – Conditional Expressions: CASE](https://www.postgresql.org/docs/current/functions-conditional.html#FUNCTIONS-CASE)

## CASE (simple form)

**Definition** — Compares one expression with a list of values, like `match … case` in Python.

**Syntax**

```sql
CASE expression
  WHEN value1 THEN result1
  WHEN value2 THEN result2
  ELSE default_result
END

SELECT last_name,
       section_id,
       CASE section_id
         WHEN 1010 THEN 'Informatique de gestion'
         WHEN 1020 THEN 'Comptabilité'
         ELSE 'Sans section'
       END
FROM student;
```

**Key points**

- Only tests equality: for `>=`, `BETWEEN`, `LIKE`…, use the searched form.

📚 [PostgreSQL – Conditional Expressions: CASE](https://www.postgresql.org/docs/current/functions-conditional.html#FUNCTIONS-CASE)

## Aggregate functions

**Definition** — Compute **one** value from a set of rows: `COUNT` (number of rows), `AVG` (average), and also `SUM`, `MIN`, `MAX`.

**Syntax**

```sql
SELECT COUNT(student_id) FROM student;
SELECT AVG(year_result) FROM student;
```

**Key points**

- `COUNT(*)` counts all rows; `COUNT(column)` only counts rows where the column is not `NULL`. `AVG`, `SUM`… also ignore `NULL`s.
- Mixing an aggregate and a normal column without `GROUP BY` is an error: `SELECT COUNT(student_id), first_name FROM student;` fails, because there is one count but 25 first names.

📚 [PostgreSQL – Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)

## GROUP BY

**Definition** — Splits the rows into groups that share the same value(s), then computes the aggregates once per group.

**Syntax**

```sql
SELECT column, AGGREGATE(...)
FROM table_name
GROUP BY column;

SELECT section_id, AVG(year_result)
FROM student
GROUP BY section_id;

SELECT section_id, course_id, AVG(year_result)
FROM student
GROUP BY section_id, course_id
ORDER BY section_id;
```

**Key points**

- Every column of the `SELECT` that is not inside an aggregate must appear in the `GROUP BY`.
- Grouping by two columns = one group per **combination** (section + course).

📚 [PostgreSQL – GROUP BY and HAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)

## ROLLUP

**Definition** — Adds subtotal and grand-total rows to a `GROUP BY`.

**Syntax**

```sql
GROUP BY ROLLUP(column1, column2)

SELECT section_id, course_id, AVG(year_result)
FROM student
GROUP BY ROLLUP(section_id, course_id)
ORDER BY section_id, course_id;
```

**Key points**

- `ROLLUP(section_id, course_id)` gives: one row per section + course, one subtotal row per section (`course_id` is `NULL`), and one grand-total row (both `NULL`).
- The order of the columns matters: subtotals are computed from right to left.

📚 [PostgreSQL – GROUPING SETS, CUBE, and ROLLUP](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUPING-SETS)

## HAVING

**Definition** — Filters the **groups** after `GROUP BY`, on the result of an aggregate.

**Syntax**

```sql
SELECT column, AGGREGATE(...)
FROM table_name
GROUP BY column
HAVING condition_on_aggregate;

SELECT section_id, AVG(year_result)
FROM student
GROUP BY section_id
HAVING AVG(year_result) >= 8.76;
```

**Key points**

- `WHERE` filters rows **before** grouping; `HAVING` filters groups **after**. An aggregate (`AVG(…) >= …`) can only be tested in `HAVING`.
- Logical order of execution: `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`.
- The value `8.76` is hard-coded here (it is the overall average); a subquery can compute it automatically (demo 04).

📚 [PostgreSQL – GROUP BY and HAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)
