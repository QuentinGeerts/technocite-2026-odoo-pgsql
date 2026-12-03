# Joins and set operators

> Demo: [`demonstrations/demo03_joins`](../demonstrations/demo03_joins)

Data is spread over several tables linked by keys (`student.section_id` → `section.section_id`). **Joins** combine tables *horizontally* (columns side by side); **set operators** combine query results *vertically* (rows one under the other).

## [INNER] JOIN

**Definition** — Combines each row of a table with the rows of another table that satisfy the join condition (`ON`). Rows without a match are left out.

**Syntax**

```sql
SELECT ...
FROM table1
  [INNER] JOIN table2 ON table1.column = table2.column;

SELECT student_id, last_name, first_name, section.section_id, section_name
FROM student
  JOIN section ON student.section_id = section.section_id;
```

**Key points**

- `JOIN` alone means `INNER JOIN`.
- A column that exists in both tables (`section_id`) must be prefixed by its table, otherwise PostgreSQL reports an ambiguous column.
- Old syntax still met: `FROM student st, section s WHERE st.section_id = s.section_id`. Same result, but the explicit `JOIN … ON` separates the link from the filters.
- A student whose `section_id` is `NULL` does not appear in an inner join.

📚 [PostgreSQL – Joined Tables](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN)

## Table aliases

**Definition** — A short name given to a table in the `FROM`, used to prefix its columns.

**Syntax**

```sql
FROM table_name alias

SELECT student_id, last_name, first_name, s.section_id, section_name
FROM student st
  JOIN section s ON st.section_id = s.section_id;
```

**Key points**

- Once an alias is given, use it everywhere in the query (`s.section_id`, not `section.section_id`).
- Aliases are mandatory when the same table appears twice (self join).

📚 [PostgreSQL – Table and Column Aliases](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-TABLE-ALIASES)

## Multiple joins and self join

**Definition** — A query can chain several joins. A **self join** joins a table with itself, under two different aliases.

**Syntax**

```sql
SELECT st.last_name, s.section_name,
       del.last_name "delegate_lastname",
       p.professor_name
FROM student st
  JOIN section s ON st.section_id = s.section_id
  JOIN student del ON s.delegate_id = del.student_id   -- self join: the delegate is a student
  JOIN professor p ON p.section_id = s.section_id;
```

**Key points**

- Each `JOIN` adds one table and its own `ON` condition.
- In a self join, each alias plays a role (`st` = the student, `del` = the section delegate): name aliases after that role.

📚 [PostgreSQL – Joined Tables](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN)

## Non-equi join

**Definition** — A join whose condition is not an equality: here, each student is linked to the grade whose interval contains their result.

**Syntax**

```sql
SELECT st.last_name, st.year_result, g.grade
FROM student st
  JOIN grade g ON st.year_result BETWEEN g.lower_bound AND g.upper_bound
ORDER BY g.upper_bound DESC;
```

**Key points**

- Any condition can follow `ON` (`BETWEEN`, `<`, `>=`…), not only a key equality.
- The intervals of the `grade` table must not overlap, otherwise a student gets several grades.

📚 [PostgreSQL – Joined Tables](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN)

## LEFT [OUTER] JOIN

**Definition** — Keeps **all** the rows of the left table (the one in `FROM`), even without a match; the columns of the right table are then `NULL`.

**Syntax**

```sql
SELECT s.section_name, p.professor_name, p.professor_surname
FROM section s
  LEFT JOIN professor p ON s.section_id = p.section_id;
```

**Key points**

- Shows the sections without a professor (professor columns `NULL`).
- To keep **only** the rows without a match, add `WHERE p.professor_id IS NULL`.

📚 [PostgreSQL – Joined Tables](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN)

## RIGHT [OUTER] JOIN

**Definition** — The mirror of `LEFT JOIN`: keeps all the rows of the right table (the one after `JOIN`).

**Syntax**

```sql
SELECT s.section_name, p.professor_name, p.professor_surname
FROM professor p
  RIGHT JOIN section s ON s.section_id = p.section_id;
```

**Key points**

- `A RIGHT JOIN B` gives the same rows as `B LEFT JOIN A`: this query returns the same result as the `LEFT JOIN` above. Most people write `LEFT JOIN` and put the table to keep first.

📚 [PostgreSQL – Joined Tables](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN)

## FULL [OUTER] JOIN

**Definition** — Keeps all the rows of **both** tables: matched rows are combined, the others are completed with `NULL`.

**Syntax**

```sql
SELECT s.section_name, p.professor_name, p.professor_surname
FROM professor p
  FULL JOIN section s ON s.section_id = p.section_id;
```

**Key points**

- Shows at once the sections without a professor and the professors without a section.

📚 [PostgreSQL – Joined Tables](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN)

## UNION

**Definition** — Stacks the rows of two queries into one result, without duplicates.

**Syntax**

```sql
query1
UNION
query2;

SELECT last_name "lastname", first_name "firstname", 'Élève' "role"
FROM student
UNION
SELECT professor_name, professor_surname, 'Professeur'
FROM professor
ORDER BY "lastname", "firstname";
```

**Key points**

- Both queries must return the **same number of columns**, with compatible types, in the same order.
- Column names come from the first query; `ORDER BY` is written once, at the very end, and applies to the whole result.

📚 [PostgreSQL – Combining Queries (UNION, INTERSECT, EXCEPT)](https://www.postgresql.org/docs/current/queries-union.html)

## EXCEPT

**Definition** — Keeps the rows of the first query that are **not** in the second (a difference).

**Syntax**

```sql
-- Sections that have no professor
SELECT section_id FROM section
EXCEPT
SELECT section_id FROM professor;
```

**Key points**

- The order of the queries matters: `A EXCEPT B` is not `B EXCEPT A`.
- Same result as a `LEFT JOIN … WHERE … IS NULL`, often easier to read.

📚 [PostgreSQL – Combining Queries (UNION, INTERSECT, EXCEPT)](https://www.postgresql.org/docs/current/queries-union.html)

## INTERSECT

**Definition** — Keeps only the rows present in **both** queries.

**Syntax**

```sql
-- Sections that have a professor
SELECT section_id FROM section
INTERSECT
SELECT section_id FROM professor;
```

**Key points**

- Like `UNION` and `EXCEPT`, duplicates are removed from the result.

📚 [PostgreSQL – Combining Queries (UNION, INTERSECT, EXCEPT)](https://www.postgresql.org/docs/current/queries-union.html)
