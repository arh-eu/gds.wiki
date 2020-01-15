Headers have to contain a total of 9 fields to be accepted by the GDS. The first 4 fields are used for identification, the latter 5 are for fragmented message description (sometimes messages can be too large in size to be sent in one part, in these cases the GDS can process _fragmented_ messages as well - similar to the logic by the TCP protocol in the transport layer of network communication models).

The Header fields are all required, but their value _might be_ null. It's important that the header is structured as an _array_, not as a _map_. The followings are only named here so its easier to talk refer to them (ie. `username` instead of _first element of the array_).

The fields (in order) are:
1. `username :: String` The username. Cannot be null.
2. `messageID :: String` ID of the message to identify the request. Cannot be null.
3. `create_time :: Long` Creation time of the message - in epoch timestamp format.
4. `request_time :: Long` Time of the request - in epoch timestamp format.
5. `is_fragmented :: Boolean` Whether the current message is fragmented or not. Cannot be null. Not all fields can be fragmented, see these later.
6. `first_fragment :: Boolean` Whether it's the first fragment of a fragmented message. If the value is null, the `is_fragmented` field _has to be_ `false`, otherwise the `is_fragmented` field cannot be `null`.
7. `last_fragment :: Boolean` Whether it's the last fragment of a fragmented message. If the value is null, the `is_fragmented` field _has to be_ `false`, otherwise the `is_fragmented` field cannot be `null`.
8. `offset :: Integer` If the `is_fragmented` field is `true`, this contains the value of bytes successfully forwarded from the original message. If the `is_fragmented` is false, and this message is a chunk  If the value is null, the `is_fragmented` field _has to be_ `false`, otherwise the `is_fragmented` field cannot be `null`.
9. `full_data_size :: Integer` Size of the `data` field combined in the fragmented messages. If the value is null, the `is_fragmented` field _has to be_ `false`, otherwise the `is_fragmented` field cannot be `null`.


The header can be represented by the following `JSON` object, where the fields marked with `*` cannot have `null` values:
```js
[
    "<username>"*,
    "<messageID>"*,
    <create_time>*,
    <request_time>*,
    <is_fragmented>*,
    <first_fragment>,
    <last_fragment>,
    <offset>,
    <full_data_size>
]
```
