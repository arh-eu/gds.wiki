Our SQL expressions have support for some built-in functions, but also have restrictions for performance reasons.

Function usage can be separated into two parts, _columns_ and _WHERE_ expressions.

## General syntax

The general syntax of the SQL functions follow the `SCOPE#functionName(parameters)` pattern. Since there are globally defined functions, available for everyone, the `SYSTEM` scope will indicate this. 
The hashmark (`#`) sign separates the scope from the function name, since it is supported by the SQL standard (usually refers to temporary tables or procedures in the local session).

These functions - just like in any general programming language - will return a value which is substituted in place of the original function call.

The function names (and scopes) are _case insensitive_, as defined in the SQL standard.

Some built-in functions do not need parameters but return one - like the `SYSTEM#now()` call which returns the current time in milliseconds.

## Functions in Columns

If you want to invoke a function on a field that you are about to query (or insert/update), you simply have to wrap it in a function call.

Functions can receive fields and constant values as well, for the proper signature, accepted parameters and returned values see the table below.

If you want to have the `front_plate` field in your result in capital letters, your query should look like this: `SELECT SYSTEM#toUpperCase(front_plate) FROM multi_event`.

By default the column header of the result will have the name `toUpperCase`, which might be confusing, so _aliasing_ can (and probably _should_) be used to clarify the headers in your result.
`SELECT SYSTEM#toUpperCase(front_plate) AS frontplate FROM multi_event`.

## Functions in `WHERE` expressions

If you want to include functions in your `WHERE` expression, you are restricted to use only _constant_ values, as function invoking on fields would result in a `SELECT * FROM table` type of query, making the `WHERE` expression basically insignificant in terms of the internal query, resulting in very slow queries where most of the result are dropped anyways because of the other expressions found in your `WHERE` clause.

## Nested functions

Nested functions are supported, since the evaluation order is well defined. This way you can combine multiple functions and values together to get your result.

`"SELECT SYSTEM#charAt(SYSTEM#toLowerCase(front_plate), 3) AS hyphen FROM multi_event"`.

## Available functions in the `SYSTEM` scope

The built-in functions can be separated into three major categories: mathematical, string and other functions.

Their name, parameters, return values and descriptions can be seen here:

### Mathematic functions

| Name    | Parameters     | Return value       | Description                                             |
|---------|----------------|--------------------|---------------------------------------------------------|
| `abs`   | NUMBER         | NUMBER             | The absolute value of the given number.                 |
| `min`   | NUMBER, NUMBER | NUMBER             | Returns the smaller of the two numbers.                 |
| `max`   | NUMBER, NUMBER | NUMBER             | Returns the greater of the two numbers.                 |
| `exp`   | NUMBER         | double             | Returns `e` raised to the power of the given number.    |
| `ln`    | NUMBER         | double             | Returns the natural logarithm of the given number.      |
| `log10` | NUMBER         | double             | Returns the base 10 logarithm of the given number.      |
| `sqrt`  | NUMBER         | double             | Returns the square root of the given number.            |
| `PI`    | -              | double             | Returns the value of PI (π) rounded to 20 decimals.     |
| `pow`   | NUMBER, NUMBER | double             | Returns x raised to the power of y.                     |
| `sin`   | NUMBER         | double             | Returns the trigonometric sine of an angle.             |
| `asin`  | NUMBER         | double             | Returns the arc sine of the given value.                |
| `cos`   | NUMBER         | double             | Returns the trigonometric cosine of an angle.           |
| `acos`  | NUMBER         | double             | Returns the arc cosine of the given value.              |
| `tan`   | NUMBER         | double             | Returns the trigonometric tangent of an angle.          |
| `atan`  | NUMBER         | double             | Returns the arc tangent of the given value.             |
| `round` | Double         | long               | Rounds the given number to the nearest integer.         |


### String functions

String indexing starts at 0, and the last valid index of a string is the length of it minus one. Specifing indices out of bounds will result in an error.


| Name               | Parameters         | Return value       | Description                                                                             |
|--------------------|--------------------|--------------------|-----------------------------------------------------------------------------------------|
| `charAt`           | String, long       | char               | Returns the character on the given index in the string.                                 |
| `concat`           | String, String     | String             | Concatenates two string values.                                                         |
| `contains`         | String, String     | boolean            | Checks whether the first string contains the second one.                                |
| `endsWith`         | String, String     | boolean            | Checks whether the first string ends with the second one.                               |
| `equalsIgnoreCase` | String, String     | boolean            | Returns whether the two strings are equal, ignoring lower- and uppercase differences.   |
| `length`           | String             | int                | Returns the length of the given string.                                                 |
| `remove`           | String, String     | String             | Removes every occurence of the seconds string from the first one, returning this value. |
| `replace`          | String, char, char | String             | Replaces every occurence in the given string of the first character with the second one.|
| `startsWith`       | String, String     | boolean            | Checks whether the first string starts with the second one.                             |
| `substring`        | String, int        | String             | Returns the substring from the given string starting from the given index to the end.   |
| `substring`        | String, int, int   | String             | Returns the substring from the given string between the two specified indices.          |
| `toLowerCase`      | String             | String             | Converts the given string to lowercase letters.                                         |
| `toUpperCase`      | String             | String             | Converts the given string to uppercase letters.                                         |
| `trim`             | String             | String             | Trims trailing whitespaces from the given string.                                       |


### Other, utility functions


| Name               | Parameters         | Return value       | Description                                                                                                  |
|--------------------|--------------------|--------------------|--------------------------------------------------------------------------------------------------------------|
| `dateNow`          |  -                 | char               | Returns the milliseconds passed from the 1st of January, 1970, 00:00:00:000.                                 |
| `dateToMillis`     | String             | long               | Converts a String to a timestamp (in milliseconds). The pattern is "yyyy-MM-dd/HH:mm:ss".                    |
| `millisToDate`     | long               | String             | Converts a timestamp (in milliseconds) to a String representation. Result pattern is: "yyyy-MM-dd/HH:mm:ss". |
| `toString`         | Object             | String             | Returns the String representation of the given object. Null values will have `null` results.                 |
| `kmhToMph`         | Double             | double             | Converts the given speed from kilometers-per-hour to miles-per-hour.                                         |
| `mphToKmh`         | Double             | double             | Converts the given speed from miles-per-hour to kilometers-per-hour.                                         |
| `equals`           | Object, Object     | boolean            | Checks whether the two given values are equal.                                                               |