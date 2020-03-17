Once you have specified your header and filled in the required info, the only thing left to to is to create your data body (usually referred as _Message Data_).

The Message Data can represented as a `JSON` object as well; just like how we represented our header.

Every Message Data has a different layout, based on the type of the request - therefore there is no general "base template" to fill in.

However, ACK messages are all similar, so they can be described generally - read about that here: [[ACK Message Format]].

## Query request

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

## Query Request ACK

Responses for [[Query request]]s or [[Next Query Page request]]s are given in these messages.

As this is an `ACK` type of message, its base structure follows the [[ACK Message Format]]. Therefore only the structure of the `ack_data` field is specified here.


The `ack_data` is an array, made up from 6 elements.


1. `hits :: Long` number of hits, never `null`. Value is equal to the size of the `records` field.
2. `filtered_hits :: Long` number of filtered hits which where discarded by the rule system. Never `null`.
3. `more_pages :: Boolean` Tells if the query can be continued by a [[Next Query Page request]] message for more hits (there are more records to be queried but they could not fit in to the current page). Value never `null`.
4. `query_context_descriptor :: Array` the context descriptor, only used by the GDS if the user wants to continue the query. Never `null`.
5. `field_descriptors :: Array` basic descriptors for the fields found in the hits. Never `null`. See more about this below.
6. `records :: Array` an array of arrays, containing the records returned in the query. Never `null`.


The message data can be represented as the following:

```js
[
    <hits>*,
    <filtered_hits>*,
    <more_pages>*,
    [<query_context_descriptor>]*,
    [<field_descriptors>]*,
    [<records>]*
]
```


### Query context descriptor

Query context descriptors are composite arrays, used to identify the query so it can be continued by any GDS node in the server not just the one that started it. This array is made up from 9 elements, but its structure or values are not used by users.

The array itself, however should be kept if the user wants to continue a query as this descriptor can identify the query (see: [[Next Query Page request]]).


### Field descriptor

A field descriptor is an array of 3 elements, used to tell information the data found in the `records`.

1. `field_name :: String` name of the field that was queried (usually the name table column, or the alias value from the `SELECT` statement). Never `null`.
2. `field_type :: String` the type of the field as a String value. See more about these here: [[Message Field descriptor]] Never `null`.
3. `mime_type :: String` the associated mimetype with the field value. Value never is `null` but it might be an _empty string_.

Field descriptor structure:

```js
[
    "<field_name>"*,
    "<field_type>"*,
    "<mime_type>*
]
```


## Example 

An example message body can be represented like this:


```js
[
    5,
    4,
    true,
    [<query_context_descriptor>],
    [
        ["ID", "Long", "text/plain"],
        ["last_name", "String", "text/plain"],
        ["binary_hash", "Binary", "application/x-binary"],
    ],
    [
        [1, "Banner", 0b011000100110000101101110011011100110010101110010],
        [3, "Barton", 0b011000100110000101110010011101000110111101101110],
        [4, "Rogers", 0b011100100110111101100111011001010111001001110011],
        [5, "Stark", 0b0111001101110100011000010111001001101011],
        [9, "Romanoff", 0b0111001001101111011011010110000101101110011011110110011001100110]
    ]
]
```