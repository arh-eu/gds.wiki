## What syntax do I have to use?

The interface users can use to communicate with the GDS is mostly based on the `SQL` syntax and rule set.
The GDS does not have full SQL support yet, you can read about it here: [[SQL support and restrictions]].

However, these requests have to be embedded into bigger packages as there is many additional information required.

## Message compression

Messages are sent via MessagePack (you can check their [GitHub](https://github.com/msgpack) or [official](https://messagepack.org) sites). This means, packages in the communication are "compressed" (_packed_) by the MessagePack protocol - meaning their size can be significantly smaller than pure `JSON` objects with the same content.

Participants on the other have to "decompress" (_unpack_) these messages to get their content.

Our examples will never show the _"MessagePack-ed"_ versions - as these cannot be read easily - but the `JSON` representations.

## Message structure

Messages can be broke down to two big parts: _headers_ and _data_. Headers contain all information required to identify and process the requests properly, while the data contains the information itself. While we usually refer to them as separate things, they are in the same message, which can be represented as an array. The first 10 elements are called the _header_, while the last element (which is usually an array itself) is the data.

Both the received and sent messages by the GDS are in these formats.

More about the headers can be found here: [[Message Headers]].

If you want to check the data, go here: [[Message Data]].

For Status codes check [[Global Status Codes for ACK messages]].

## Example

A complete, full message (describing a [[Query request|[Message-Data#query-request---data-type-10]]) can be represented by the following:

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