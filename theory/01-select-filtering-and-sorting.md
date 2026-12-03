# SELECT, filtering and sorting

> Demo: [`demonstrations/demo01_select_from`](../demonstrations/demo01_select_from)

`SELECT` reads data from a table. This sheet covers how to choose the columns to display, how to keep only some rows (`WHERE`) and how to sort the result (`ORDER BY`). Examples use the school database `dbslide` (table `student`).

## SELECT … FROM

**Definition** — Retrieves columns from a table. `FROM` names the table, `SELECT` lists the columns to display.

**Syntax**

```sql
SELECT column1, column2, ...
FROM table_name;

SELECT student_id, last_name, first_name, birth_date, login
FROM student;

SELECT * FROM student;
```

**Key points**

- `*` = all columns, in the order of the table. Handy to explore, but list the columns you need in real queries.
- `SELECT` never modifies the table: it only builds a result.
- `--` starts a comment: the rest of the line is ignored (`SELECT last_name -- , first_name`).

📚 [PostgreSQL – SELECT](https://www.postgresql.org/docs/current/sql-select.html)

## Column aliases (AS)

**Definition** — Renames a column in the result, without touching the table.

**Syntax**

```sql
SELECT column AS alias

SELECT last_name AS "Nom de famille",
       section_id Section
FROM student;
```

**Key points**

- `AS` is optional: `section_id Section` works too.
- Without double quotes, PostgreSQL converts the alias to lowercase (`Section` → `section`). Double quotes keep the case, spaces and accents (`"Nom de famille"`).
- Double quotes `"…"` = names (columns, aliases); single quotes `'…'` = text values.

📚 [PostgreSQL – Select Lists: Column Labels](https://www.postgresql.org/docs/current/queries-select-lists.html#QUERIES-COLUMN-LABELS)

## Computed expressions and casts

**Definition** — A column of the result can be a calculation on other columns. `::TYPE` converts (casts) a value to another type.

**Syntax**

```sql
expression::TYPE

SELECT last_name,
       year_result * 5 "percentage"
FROM student;

SELECT (year_result::NUMERIC / 20) * 100 "percentage"
FROM student;
```

**Key points**

- Dividing two integers gives an integer: `10 / 3` = `3`. As soon as one side is a decimal, the result is decimal: `10 / 3.0` = `3.333…`.
- Converting one side with `::NUMERIC` avoids the integer division.
- `::` is PostgreSQL syntax; the standard equivalent is `CAST(expression AS TYPE)`.

📚 [PostgreSQL – Value Expressions: Type Casts](https://www.postgresql.org/docs/current/sql-expressions.html#SQL-SYNTAX-TYPE-CASTS)

## Concatenation

**Definition** — Joins several text values into one: with the `||` operator or the functions `concat()` and `concat_ws()`.

**Syntax**

```sql
SELECT last_name || ' ' || first_name "fullname"
FROM student;

SELECT concat(last_name, ' ', first_name) "fullname",
       concat_ws(' ', last_name, first_name, birth_date) "informations"
FROM student;
```

**Key points**

- `||` returns `NULL` if one of the values is `NULL`; `concat()` ignores `NULL` values.
- `concat_ws(separator, …)` ("with separator") puts the separator between each value: no need to repeat `' '`.

📚 [PostgreSQL – String Functions and Operators](https://www.postgresql.org/docs/current/functions-string.html)

## DISTINCT

**Definition** — Removes duplicate rows from the result.

**Syntax**

```sql
SELECT DISTINCT column1, column2
FROM table_name;

SELECT DISTINCT first_name, last_name
FROM student;
```

**Key points**

- `DISTINCT` applies to the **whole row** of the result: two rows are duplicates only if all the selected columns are equal.

📚 [PostgreSQL – Select Lists: DISTINCT](https://www.postgresql.org/docs/current/queries-select-lists.html#QUERIES-DISTINCT)

## Constant values

**Definition** — A `SELECT` can display fixed values (literals), with or without a table.

**Syntax**

```sql
SELECT 'Hello la préfo', 12 * 4;

SELECT last_name, first_name, 'élève' "role"
FROM student;
```

**Key points**

- In PostgreSQL, `FROM` is optional: `SELECT 12 * 4;` works like a calculator.
- With a table, the constant is repeated on every row.

📚 [PostgreSQL – Lexical Structure: Constants](https://www.postgresql.org/docs/current/sql-syntax-lexical.html#SQL-SYNTAX-CONSTANTS)

## WHERE

**Definition** — Keeps only the rows for which the condition is true.

**Syntax**

```sql
SELECT ...
FROM table_name
WHERE condition;

SELECT * FROM student WHERE year_result >= 10;
SELECT * FROM student WHERE NOT(year_result >= 10);
```

**Key points**

- Comparison operators: `=`, `<>` (or `!=`), `<`, `<=`, `>`, `>=`.
- `NOT` reverses a condition.
- `WHERE` filters rows **before** they are displayed: it cannot use a column alias defined in the `SELECT`.

📚 [PostgreSQL – Comparison Functions and Operators](https://www.postgresql.org/docs/current/functions-comparison.html)

## BETWEEN

**Definition** — Tests whether a value is inside an interval, **bounds included**.

**Syntax**

```sql
value BETWEEN low AND high

SELECT * FROM student WHERE year_result BETWEEN 7 AND 14;
SELECT * FROM student WHERE birth_date BETWEEN '1940-01-01' AND '1955-12-31';
```

**Key points**

- `x BETWEEN 7 AND 14` is equivalent to `x >= 7 AND x <= 14`.
- Works on numbers, dates (written `'YYYY-MM-DD'`) and text.
- `date_part('year', birth_date)` extracts the year from a date: `WHERE date_part('year', birth_date) BETWEEN 1940 AND 1955`.

📚 [PostgreSQL – Comparison Functions and Operators](https://www.postgresql.org/docs/current/functions-comparison.html)

## IN

**Definition** — Tests whether a value belongs to a list.

**Syntax**

```sql
value IN (value1, value2, ...)

SELECT * FROM student
WHERE first_name IN ('tom', 'Georges', 'Natalie');
```

**Key points**

- Shorter than a chain of `OR`: `first_name = 'tom' OR first_name = 'Georges' OR …`.
- The comparison is case-sensitive: `'tom'` does not match `Tom`.

📚 [PostgreSQL – Row and Array Comparisons: IN](https://www.postgresql.org/docs/current/functions-comparisons.html#FUNCTIONS-COMPARISONS-IN-SCALAR)

## LIKE / ILIKE

**Definition** — Searches text that matches a pattern. `LIKE` is case-sensitive, `ILIKE` is not (PostgreSQL only).

**Syntax**

```sql
column LIKE 'pattern'

SELECT * FROM student WHERE first_name LIKE 'A%';    -- starts with A
SELECT * FROM student WHERE first_name ILIKE '%A%';  -- contains a or A
SELECT * FROM student WHERE first_name ILIKE '__E%'; -- 3rd letter is e or E
```

**Key points**

- `%` = any sequence of characters (0 to n); `_` = exactly one character.
- Without `%` or `_`, `LIKE` behaves like `=`.
- `ILIKE` does not exist in SQL Server or MySQL: elsewhere, use `LOWER(column) LIKE '…'`.

📚 [PostgreSQL – Pattern Matching: LIKE](https://www.postgresql.org/docs/current/functions-matching.html#FUNCTIONS-LIKE)

## Negations: NOT BETWEEN, NOT LIKE / NOT ILIKE, NOT IN

**Definition** — Each filter operator has its negated form, which keeps the rows the operator would reject.

**Syntax**

```sql
SELECT * FROM student WHERE year_result NOT BETWEEN 5 AND 15;
SELECT * FROM student WHERE first_name NOT ILIKE '%E%';
SELECT * FROM student WHERE section_id NOT IN (1010, 1020, 1310, 1320);
```

**Key points**

- Rows where the column is `NULL` are **excluded** by both the condition and its negation: `NULL` is neither in nor out.

📚 [PostgreSQL – Comparison Functions and Operators](https://www.postgresql.org/docs/current/functions-comparison.html)

## IS NULL / IS NOT NULL

**Definition** — Tests whether a column has no value (`NULL`).

**Syntax**

```sql
SELECT * FROM student WHERE year_result IS NULL;
SELECT * FROM student WHERE year_result IS NOT NULL;
```

**Key points**

- `= NULL` never works: any comparison with `NULL` gives `NULL` (unknown), never true. Always write `IS NULL`.
- `NULL` is not `0` nor `''`: it means "unknown / missing".

📚 [PostgreSQL – Comparison Functions and Operators](https://www.postgresql.org/docs/current/functions-comparison.html)

## AND / OR

**Definition** — Combine several conditions: `AND` requires all of them, `OR` at least one.

**Syntax**

```sql
SELECT student_id, first_name, last_name, year_result
FROM student
WHERE first_name LIKE 'J%' AND year_result >= 10;

SELECT student_id, first_name, last_name, year_result
FROM student
WHERE first_name LIKE 'J%' OR year_result >= 10;
```

**Key points**

- `AND` is evaluated before `OR`: `a OR b AND c` means `a OR (b AND c)`. Add parentheses as soon as you mix them.

📚 [PostgreSQL – Logical Operators](https://www.postgresql.org/docs/current/functions-logical.html)

## ORDER BY

**Definition** — Sorts the rows of the result, on one or more columns.

**Syntax**

```sql
ORDER BY column1 [ASC | DESC], column2 [ASC | DESC]

SELECT year_result, first_name, last_name
FROM student
ORDER BY year_result DESC, first_name, last_name ASC;
```

**Key points**

- `ASC` (ascending) is the default; `DESC` = descending.
- The second column only decides between rows that are equal on the first.
- Without `ORDER BY`, the order of the rows is not guaranteed.
- `ORDER BY` is executed last: it can use a column alias of the `SELECT`.

📚 [PostgreSQL – Sorting Rows (ORDER BY)](https://www.postgresql.org/docs/current/queries-order.html)
