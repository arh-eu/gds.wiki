Functions work a bit different than usual - therefore the required syntax is unique as well.

They are similar to the _scalar-valued_, user-defined functions - where the user who defined them is the admin of the current GDS cluster.

Functions are all imported into global scope in a _case-insensitive_ way. Just like how in most `SQL` implementations, the user can specify the "_scope_" of their functions, and with the support of the underlying logic, functions can have _overloads_ as well - unlike most `SQL` versions.

## Syntax

Scopes and names of the functions are separated by a hash mark (`#`) character in the `SQL` code. There is no whitespace between the two, as it would lead to syntax error in the parser.

To call a function in your `SQL` statement, you have to specify their scope and name - for example `SELECT my_scope#my_function(field, constant_value) FROM table`.

Scoping is mandatory - meaning the request will fail if the scope-specifier is missing.

The GDS system comes with some pre-defined functions - these can be found in the `system` scope.
More about these can be found here: [[Predefined SQL functions]].