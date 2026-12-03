# Subqueries and CTEs

> Demo: [`demonstrations/demo04_subqueries`](../demonstrations/demo04_subqueries)

A subquery is a `SELECT` written inside another query, between parentheses. It replaces a value you would otherwise look up by hand and copy (Bruce Willis's section, the overall average). The demo builds each one in three steps: the main query with a hard-coded value, the query that finds that value, then both assembled.

## Subquery in WHERE (single value)

**Definition** — A subquery that returns **one** value (one row, one column), used like a constant in a comparison.

**Syntax**

```sql
WHERE column = (SELECT ... )

-- Students in the same section as Bruce Willis
SELECT last_name, first_name, section_id
FROM student
WHERE section_id = (
  SELECT section_id
  FROM student
  WHERE last_name = 'Willis' AND first_name = 'Bruce'
);
```

**Key points**

- Write and test the inner query alone first, then paste it between parentheses.
- With `=`, `<`, `>`…, the subquery must return a single row; if it returns several, PostgreSQL raises an error ("more than one row returned by a subquery").
- If it returns no row, the value is `NULL` and the condition is never true.

📚 [PostgreSQL – Value Expressions: Scalar Subqueries](https://www.postgresql.org/docs/current/sql-expressions.html#SQL-SYNTAX-SCALAR-SUBQUERIES)

## Subquery with IN (list of values)

**Definition** — A subquery that returns **one column and several rows**, used as the list of an `IN`.

**Syntax**

```sql
WHERE column IN (SELECT column FROM ...)

SELECT last_name, first_name, section_id
FROM student
WHERE section_id IN (
  SELECT DISTINCT section_id
  FROM student
  WHERE first_name IN ('Bruce', 'Natalie', 'Tom', 'Georges')
);
```

**Key points**

- Use `IN` as soon as the subquery may return more than one row.
- Beware of `NOT IN` with a subquery that returns a `NULL`: the result is then always empty.

📚 [PostgreSQL – Subquery Expressions: IN](https://www.postgresql.org/docs/current/functions-subquery.html#FUNCTIONS-SUBQUERY-IN)

## Subquery in HAVING

**Definition** — The same principle, applied to a filter on groups: the subquery computes the value the aggregate is compared to.

**Syntax**

```sql
-- Sections whose average is at least the overall average
SELECT section_id, AVG(year_result)
FROM student
GROUP BY section_id
HAVING AVG(year_result) >= (
  SELECT AVG(year_result)
  FROM student
);
```

**Key points**

- The subquery replaces a hard-coded value (`8.76`): if the data changes, the result stays correct.

📚 [PostgreSQL – GROUP BY and HAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)

## Subquery in FROM (derived table)

**Definition** — A subquery used as a table: the outer query selects from its result.

**Syntax**

```sql
SELECT ...
FROM (SELECT ...) [AS alias];

SELECT last_name, first_name, section_name, course_name
FROM (
  SELECT last_name, first_name, s.section_id, section_name, c.course_id, course_name
  FROM student st
    JOIN section s ON st.section_id = s.section_id
    JOIN course c ON st.course_id = c.course_id
);
```

**Key points**

- The outer query only sees the columns returned by the subquery.
- The alias after the parentheses is optional since PostgreSQL 16; older versions (and other databases) require it: `) AS student_section_course`.

📚 [PostgreSQL – Subqueries in FROM](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-SUBQUERIES)

## CTE (WITH)

**Definition** — A *Common Table Expression* gives a name to a query, written before the main query, which then uses it like a table.

**Syntax**

```sql
WITH name AS (
  SELECT ...
)
SELECT ... FROM name;

WITH student_section_course AS (
  SELECT last_name, first_name, s.section_id, section_name, c.course_id, course_name
  FROM student st
    JOIN section s ON st.section_id = s.section_id
    JOIN course c ON st.course_id = c.course_id
)
SELECT *
FROM student_section_course;
```

**Key points**

- Same result as a subquery in `FROM`, but read from top to bottom: easier to understand and to reuse several times in the main query.
- The CTE only exists during the query that follows it.

📚 [PostgreSQL – WITH Queries (Common Table Expressions)](https://www.postgresql.org/docs/current/queries-with.html)
