## What syntax do I have to use?

The interface users can use to communicate with the GDS is mostly based on the `SQL` syntax and ruleset.
The GDS does not have full SQL support yet, you can read about it here: [[SQL support and restrictions]].

However, these requests have to be embedded into bigger packages as there is many additional information required.

## Message structure

Messages are sent via [MessagePack](https://github.com/msgpack). Messages can be broke down to two big parts: _headers_ and _data_. Headers contain all information required to identify and process the requests properly, while the data contains the information itself.

Both the received and sent messages by the GDS are in these formats.

More about the headers can be found here: [[Message Headers]].

If you want to check the data, go here: [[Message Data]].

For Status codes check [[Global Status Codes for ACK messages]].

## Example

A complete, full message (describing a [[Query request]]) can be represented by the following:

```js
[
    "user521",
    "ABCD20200117091018364",
    "15792492001657",
    "15792492001657",
    false,
    null,
    null,
    null,
    null,
    10,
    [
        "SELECT * FROM table WHERE id IS NOT NULL",
        "NONE",
        3600000
    ]
]



```