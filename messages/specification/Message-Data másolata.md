Once you have specified your header and filled in the required info, the only thing left is to create your data body (usually referred as _Message Data_).

The Message Data can represented as a `JSON` object as well; just like how we represented our header.

Every Message Data has a different layout, based on the type of the request - therefore there is no general "base template" to fill in.

However, ACK messages are all similar, so they can be described generally - read about that here: [[ACK Message Format]].

## Start Connection

The message is for initiating connection.

```js
[
    <serveOnTheSameConnection>*,
	<protocolVersionNumber>*,
	<fragmentationSupported>*,
	<fragmentTransmissionUnit>**
	[**
		"<password>"**
	]
]
```
`*` means _required_

`**` _The fragmentTransmissionUnit is required only if fragmentationSupported is true, otherwise it is not interpreted. 
The password field is optional and can be null. The array contains the password field is also can be null. The only requirement is that if the array is present, it must contain one element (the password field but it can be null)._

`serveOnTheSameConnection :: Boolean`: If true, the clients only accepts the response on the same connection the message was sent (on the connection it established).

`protocolVersionNumber :: Integer`: The version number of the protocol, with which the connected client communicates. A value with 4 bytes, which contains the main and sub version. 
Both values with 16 bits represents an unsigned number.
- The Major version is on the upper 2 bytes.
- The Minor (sub)version is on the lower 2 bytes.

`fragmentationSupported :: Boolean`: If true, the client indicates that it accepts messages on this connection fragmented too.

`fragmentTransmissionUnit :: Integer`: If fragmentation is supported, it determines the size of chunks the other party should fragment the data part of the message. 
Of course, the size of the last chunk may be smaller (the remaining bytes). 
If the size of the data part does not exceed this limit, the other party must send the message unfragmented. 
It can only be null if the value of fragmentationSupported is false, since this value cannot be interpreted in that case.

## Start Connection ACK

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._

In case of a 200 (OK) global response, the acknowledgement "ack type data" object is the same as the data part of the [Start Connection](##Start Connection) data. 
In this case, the fields refer to the respondent.

In case of a 401 (Unauthorized) response, the server specifies the problem with the client, and this is indicated in the ack data part in JSON map format, 
where the key is the error code, and the value is the description of the error in English. The ack data object is as follows:

```js
{
	0 : "unknown user name",
	1 : "cert user is not the same as the request user",
	2 : "multiconnection is not allowed",
	3 : "not supported protocol version",
	4 : "expected extended header but found base",
	5 : "expected base header but found extended",
	6 : "message not allowed to base user"
}
```

Where:
- The key (string, cannot be null) of the map item is the error code which may be the following:
	- 0: Unidentified user. In case of unencrypted connections, this means that there is no such user, or the user is not permitted.
	- 1: This value is possible when the cert-based connecting was successful, but a different user is indicated in the request message.
	- 2: The client is not willing to accept more connections, which also assumes that he already has a connection. This will also indicate to the other party attempting to connect that it should take into account that it will probably be rejected again. From the GDS's perspective, this is an indication that, although it should connect to the client, it should do so at increased time intervals. For example, the GDS Node must retry to connect to the client every 10 seconds in case of failure according to its configuration. The client indicates that it does not accept the connection because it already has one. At this point, the GDS raises the connection attempt frequency to eg. 10 minutes.
	- 3: If the receiver does not know the actual version of the protocol, it rejects the request with this error code.
	- 4: Extended header was expected, but the message arrived with a basic one.
	- 5: Basic header was expected, but the message arrived with an extended one.
	- 6: A message arrived that could not have been sent by that user. For example, a non-GDS client cannot send the GDS traffic statistics or routing table data, or users that accept the response only on the same connection cannot send event messages.
- The value (string, cannot be null) of the map item: the description of the error in English.

## Event

The message is used to store or modify events.

```js
[
	"<operations_string_block>"*,
	{<mapping_of_binary_contents>}**,
	[<execution_priority_structure>]**
]
```
`*` means _required_

`**` _The mapping_of_binary_contents and the execution_priority_structure field is optional but if they are present, they cannot be null (but can be empty map/array)._

`operations_string_block :: String`: The operations in standard SQL commands, separated with ';' characters.

`mapping_of_binary_contents :: Map`: ): The descriptor of binary contents.
It may only contain attachments that are linked (based on the identifier) to a value in the field of a record to be stored or modified. Format of a map item:
- „id” (string , cannot be null): Unique identifier. Hex string, without ’0x’ prefix!
- value (byte[], cannot be null): The binary content.

`execution_priority_structure :: Array`: This outer block contains other blocks which are the priority level descriptors:
- Priority level descriptor (block, cannot be null): The first block corresponds to priority 0, the next to priority 1 and so on (the priority determines the order of execution). Each priority level descriptor block contains one or more execution rules. There must be at least one rule, cannot be an empty block. Its items:
	- Operation execution rule (map, cannot be null): The description of a specific operation’s execution.Its items:
		- Key (integer, cannot be null): The number of the operation in the operation block. The first operation block operation can be referred to with the value 1, the second with the value 2 and so on.
		- Value (boolean, cannot be null): Determines whether the adminlog should be written. Adminlog writing cannot be set for tables that do not contain adminlog system fields. If the caller still asks for it, it will get an error messoge in response. For attachment operations, adminlog writing is not possible either.

## Event ACK

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._

```js
[
	[
		<status>*,
		"<notification>",
		<[field_descriptors]>*,
		<[sub_results]>*
	]
	...
	n: []
]
```

`status :: Integer`: The status of the operation. In case of multi insert, it contains the strongest error code.

`notification :: String`: The description of the error in case of one.

`field_descriptors :: Array`: It only has items if the requester demanded a response with specifying the RETURNING clause (there is always a response in case of MERGE), otherwise it is an empty block.
It contains further blocks, the items of which describe a field:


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