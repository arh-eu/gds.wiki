# Overview

The supported operations can be seen as a narrow subset of the `SQL99` standard - but there are some differences.

The _keywords_ in these operations are _case-insensitive_, meaning that `SELECT * FROM table` and `select * from table` are equal.

Our examples will use these keywords in uppercase, so it's easier to read and separate keywords from fields and values.

## Literals
String literals in the expressions should be specified with single quotes: `SELECT * FROM table WHERE field='value'`

## Table names

Table names can be written as plain text. However, in some case (like system-queries) users have to use table names with special characters, which means it would be illegal in the SQL standard. It can also be the case if the field or table name stands for a reserved keyword in the SQL.

Therefore, if the _field_ or _table_ name has anything besides _letters_, _numbers_ or underscore (`_`), it should be "escaped" in double quotes: `SELECT * FROM "@special-table-name"`.

## Arrays

Arrays differ from the SQL standards - they are introduced by the `ARRAY` keyword (also case-insensitive).

Users can specify arrays from different types - `ARRAY(true,false,true)`, or `ARRAY(99, 3, 23)` but values in the array should share the same type otherwise the array is ill-formed and is rejected by the parser. Therefore the following declaration is invalid: `ARRAY(true, 5, 'string_value')`.

The only exception to this rule are _functions_ (see more here: [[Function support in SQL]]), as their return value is not resolved or decided at the parsing phase, therefore it cannot be decided if it would violate the types.
 
## SELECT

### Allowed operations
  - `ALIASING`: you can use alias names for your columns, like: `SELECT field AS other_name FROM table` so in your reply the header will contain `other_name` instead of `field`.
  - Function calls on fields: you can use the pre- or the user-defined functions on your fields: `SELECT system#toUpperCase(field) FROM table`.

### Not allowed operations
 - `DISTINCT` queries.
 - Aggregating functions. `min(..)`, `max(..)`, `avg(..)`, `sum(..)` and `count(..)` are all prohibited. (Function calls on fields _are_ allowed - like `system#min(field1, field2)`).
 - `GROUP BY` on fields.


## FROM

### Not allowed operations

- Nested `SELECT` statements.
- Querying from multiple tables.
- Aliasing on table names.
- `JOIN` expressions.
- `UNION` expressions.

## WHERE

### Not allowed operations
 - `BETWEEN` statement - these should be flipped to `>=` and `<=` relations.
 - function calls on fields in the conditions (support for these is already on its way).

## INSERT

### Allowed operations
 - Multi-insert operations.

### Not allowed operations
 - `INSERT` without specifying the columns.
