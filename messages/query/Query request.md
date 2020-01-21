Query requests are used as the main "I want to `SELECT` records!" messages.

The data is an array, made up from 3 _or_ 5 elements.

1. `select_string :: String` the select string in SQL format. Value cannot be `null`. Limitations can be found here: [[SQL support and restrictions]].
2. `consistency :: String` consistency type. More about this here: [[Consistency types]].
3. `timeout :: Long` timeout of the query in milliseconds as a `long` value. If there is no reply within this time, the reply is not needed anymore. Cannot be `null`.
4. `query_page_size :: Integer (optional)`: Size of a page in the result. If given, value cannot be null.
5. `query_page_type :: Integer (optional)`: Type of the query. If `query_page_size` was given, this value must be set as well and the value cannot be `null`.


The data can be represented as the following: (`*` means _required_, `**` means _optional_, but if given, all fields with `**` must be there.)

```js
[
    "<select_string>"*,
    "<consistency>"*,
    <timeout>*,
    <query_page_size>**,
    <query_page_type>**
]
```