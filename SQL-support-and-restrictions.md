# Overview

The supported operations can be seen as a narrow subset of the `SQL99` standard - but there are some differences.

The _keywords_ in these operations are _case-insensitive_, meaning that `SELECT * FROM table` and `select * from table` are equal.

Our examples will use these keywords in uppercase, so it's easier to read and separate keywords from fields and values.

## Escaping and special characters

Since special characters may have special meanings, users have to use _escaping_ in many cases. 

System fields or system tables are using the _at_ symbol (`@`) as their prefix, which is usually not valid by the standard SQL as an identifier. Therefore users are required to use double quotes (`"`) on them. Example: `SELECT * FROM table WHERE "@timestamp" < 1234567890000`.

The language users will use usually treats double quotes as keywords for String identifiers. This leads to escaping them by their default symbol, in many cases the backslash character (`\`).

Example in Java:
```java
String query = "SELECT * FROM table WHERE \"@timestamp\" < 1234567890000";
```

Python (and many scripting languages) can use single and double quotes for string literals as well, therefore users can use them to avoid escaping:
```python
query = 'SELECT * FROM table WHERE "@timestamp" < 1234567890000'
```

## Literals
String literals in the expressions should be specified with single quotes: `SELECT * FROM table WHERE field = 'value'`

## Table names

Table names can be written as plain text. However, in some case (like system-queries) users have to use table names with special characters, which means it would be illegal in the SQL standard. It can also be the case if the field or table name stands for a reserved keyword in the SQL.

Therefore, if the _field_ or _table_ name has anything besides _letters_, _numbers_ or underscore (`_`), it should be "used" in double quotes: `SELECT * FROM "@special-table-name"`.

Most of the problems about a refused request comes from the wrong usage of single and double quotes. You might want to recheck your original query, as the expression `'@field' = 'value'` is parsed as (an always false) `String-String` relation instead of the (might) intended `Field-String` relation (which should be `"@field" = 'value'`) and vice versa.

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
