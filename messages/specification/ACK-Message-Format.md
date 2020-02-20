Acknowledgment messages, aka. ACK messages share a similar structure. They are represented as an _array_ in the MessagePack, just like the headers.

The array always contains three values:

1. `status :: Integer` global status code about the current message. Possible values and meaning can be found here: [[Global Status Codes for ACK messages]]. Value is never `null`.
2. `ack_data :: Object` the data assigned to the current message. Might be an `array`, a `map`, an `object` or so. Actual type depends on the message type. Might be `null` if there was an error that results in no proper response data given.
3. `exception :: String` information about the error in English, if any. Value might be `null` if there was no error.

The ACK messages can be represented via the following array:

```js
[
    <status>*,
    <ack_data>*,
    <exception>*
]
```