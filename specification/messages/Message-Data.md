ToC for easier navigation:

- [Start Connection - Data Type 0](#start-connection---data-type-0)
- [Start Connection ACK - Data Type 1](#start-connection-ack---data-type-1)
- [Event - Data Type 2](#event---data-type-2)
- [Event ACK - Data Type 3](#event-ack---data-type-3)
- [Attachment Request - Data Type 4](#attachment-request---data-type-4)
- [Attachment Request ACK - Data Type 5](#attachment-request-ack---data-type-5)
- [Attachment Response - Data Type 6](#attachment-response---data-type-6)
- [Attachment Response ACK - Data Type 7](#attachment-response-ack---data-type-7)
- [Event Document - Data Type 8](#event-document---data-type-8)
- [Event Document ACK - Data Type 9](#event-document-ack---data-type-9)
- [Query Request - Data Type 10](#query-request---data-type-10)
  * [Consistency types](#consistency-types)
  * [QueryTypes explained](#querytypes-explained)
- [Query Request ACK - Data Type 11](#query-request-ack---data-type-11)
  * [Query Context descriptor](#query-context-descriptor)
- [Next Query Page - Data Type 12](#next-query-page---data-type-12)
- [Message field descriptors](#message-field-descriptors)

Once you have specified your header and filled in the required info, the only thing left is to create your data body (usually referred as _Message Data_).

The Message Data can represented as a `JSON` object as well; just like how we represented our header.

Every Message Data has a different layout, based on the type of the request - therefore there is no general "base template" to fill in.

However, ACK messages are all similar, so they can be described generally - read about that here: [[ACK Message Format]].

There are 12 types of message data types:

- [Start Connection - Data Type 0](#Start-Connection---Data-Type-0)
    - _A message for initiating connection._
    - _Direction_
        - _Client -> GDS_
        - _GDS -> Client_

- [Start Connection ACK - Data Type 1](#Start-Connection-ACK---Data-Type-1)
    - _An acknowledgement message for a [Start Connection](#Start-Connection---Data-Type-0)._
    - _Direction_
        - _Client -> GDS_
        - _GDS -> Client_

- [Event - Data Type 2](#Event---Data-Type-2)
    - _The message is used to store or modify events. Attachments may also be included in the message, but only those that are linked (based on the identifier) to the record (to be stored or modified) field value. However, an attachment cannot be overwritten, only new ones can be added to the records._
    - _Direction_
        - _Client -> GDS_

- [Event ACK - Data Type 3](#Event-ACK---Data-Type-3)
    - _An acknowledgement message for an [Event](#Event---Data-Type-2)._
    - _Direction_
        - _GDS -> Client_

- [Attachment Request - Data Type 4](#Attachment-Request---Data-Type-4)
    - _The message is for requesting an attachment which is mainly about querying a binary content._
    - _Direction_
        - _Client -> GDS_
        - _GDS -> Client_

- [Attachment Request ACK - Data Type 5](#Attachment-Request-ACK---Data-Type-5)
    - _An acknowledgement message for an [Attachment Request](#Attachment-Request---Data-Type-4). The response acknowledgement acknowledges the receival of the request, it may also (optionally) contain the specific response to the request if the GDS or the source client can already fulfill it._
    - _Direction_
        - _Client -> GDS_
        - _GDS -> Client_

- [Attachment Response - Data Type 6](#Attachment-Response---Data-Type-6)
    - _The message is an incoming response from a client, or the GDS’s response to a client’s request. A client can send it in case of an orphan attachment, or if it has not included the attachment in the [Attachment Request ACK](#Attachment-Request-ACK---Data-Type-5) data response (to a GDS attachment request) indicating that it will send the attachment later._
    - _Direction_
        - _Client -> GDS_
        - _GDS -> Client_

- [Attachment Response ACK - Data Type 7](#Attachment-Response-ACK---Data-Type-7)
    - _Positive or negative acknowledgement response to an [Attachment Response](#Attachment-Response---Data-Type-6)._
    - _Direction_
        - _Client -> GDS_
        - _GDS -> Client_

- [Event Document - Data Type 8](#Event-Document---Data-Type-8)
    - _Event sending message. Usually, the GDS sends it to clients, but clients can also send it to the GDS. The GDS sends each event in the message because it is for the client. Attachments are never included in such messages._
    - Direction
        - _Client -> GDS_
        - _GDS -> Client_

- [Event Document ACK - Data Type 9](#Event-Document-ACK---Data-Type-9)
    - _An acknowledgement message for an [Event Document](#Event-Document---Data-Type-8)._
    - _Direction_
        - _Client -> GDS_
        - _GDS -> Client_

- [Query Request - Data Type 10](#Query-Request---Data-Type-10)
    - _A query request for a GDS user table. This message initiates the query. If absolute consistency doesn’t have to be used (so the result may consist of multiple pages), the additional pages should be queried with the [Next Query Page](#Next-Query-Page---Data-Type-12) message._
    - _Direction_
        - _Client -> GDS_

- [Query Request ACK - Data Type 11](#Query-Request-ACK---Data-Type-11)
    - _The response to the [Query Request](#Query-Request---Data-Type-10) or the [Next Query Page](#Next-Query-Page---Data-Type-12), which contains a single page of result records (if successful)._
    - _Direction_
        - _GDS -> Client_

- [Next Query Page - Data Type 12](#Next-Query-Page---Data-Type-12)
    - _If the query results contains multiple pages, the client must use this message to query the next page._
    - _Direction_
        - _Client -> GDS_

## Start Connection - Data Type 0

- _A message for initiating connection._
- _Direction_
    - _Client -> GDS_
    - _GDS -> Client_

The format of the message’s data part is the following:

```js
[
	serveOnTheSameConnection*,
	protocolVersionNumber*,
	fragmentationSupported*,
	FragmentTransmissionUnit**,
	[** //reservedFields,
		"password"**,
	]
]
```
`*` _means required, cannot be null_

`**` _The fragmentTransmissionUnit is required only if fragmentationSupported is true, otherwise it is not interpreted. 
The password field is optional and can be null. The array contains the password field also can be null. The only requirement is that if the array is present, it must contain exactly one element (the password field, but its value can be null)._

Where:

- serveOnTheSameConnection (boolean, cannot be null): If true, the clients only accepts the response on the same connection the message was sent (on the connection it established).
- protocolVersionNumber (int, cannot be null): The version number of the protocol, with which the connected client communicates. A value with 4 bytes, which contains the main and sub version. Both values with 16 bits represents an unsigned number.
	- The Major version is on the upper 2 bytes.
	- The Minor (sub)version is on the lower 2 bytes.
- fragmentationSupported (boolean, cannot be null): If true, the client indicates that it accepts messages on this connection fragmented too.
- fragmentTransmissionUnit (int, nullable): If fragmentation is supported, it determines the size of chunks the other party should fragment the data part of the message. Of course, the size of the last chunk may be smaller (the remaining bytes). If the size of the data part does not exceed this limit, the other party must send the message unfragmented. It can only be null if the value of fragmentationSupported is false, since this value cannot be interpreted in that case.
- reservedFields (array, nullable): Reserved fields, which is currently contain one element which is the password field. The array is skippable, or it can be null. If the array is present, the first element (password) cannot skippable, but can be null.


## Start Connection ACK - Data Type 1

- _An acknowledgement message for a [Start Connection](#Start-Connection---Data-Type-0)._
- _Direction_
    - _Client -> GDS_
    - _GDS -> Client_

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._

In case of a 200 (OK) global response, the acknowledgement "ack type data" object is the same as the data part of the [Start Connection](#Start-Connection---Data-Type-0) data. 
In this case, the fields refer to the respondent.

In case of a 401 (Unauthorized) response, the server specifies the problem with the client, and this is indicated in the ack data part in JSON map format, 
where the key is the error code, and the value is the description of the error. 

Please keep in mind that until you receive (the GDS sends) your Connection ACK message any other message you send to the GDS will be ignored and might lead to dropping your connection (the GDS will not communicate with unauthenticated clients).

The ack data object is as follows:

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
	- 2: The client is not willing to accept more connections, which also assumes that he already has a connection. This will also indicate to the other party attempting to connect that it should take into account that it will probably be rejected again.
	- 3: If the receiver does not know the actual version of the protocol, it rejects the request with this error code.
	- 6: A message arrived that could not have been sent by that user. For example, users that accept the response only on the same connection cannot send event messages.
- The value (string, cannot be null) of the map item: The description of the error in English.

## Event - Data Type 2

- _The message is used to store or modify events. Attachments may also be included in the message, but only those that are linked (based on the identifier) to the record (to be stored or modified) field value. However, an attachment cannot be overwritten, only new ones can be added to the records._
- _Direction_
    - _Client -> GDS_

The format of the message’s data part is the following:

```js
[
	"<operations string block>"*,
	{* //mapping of binary contents
		"binary id1" : byte[],
		"binary id2" : byte[],
		...
	},
	[* //execution priority structure
		[ //0. priority level: execution of operation 1 with adminlog writing
				{1:true}
		],
		[ //1. priority level: execution of operation 5 with adminlog writing
				{5:true}
		],
		[ //2. priority level: execution of operations 2 and 3 simultaneously, with adminlog writing for 3, and without it for 2
				{3:true},
				{2:false}
		],
		[ //3. priority level: execution of operation 4 without adminlog writing
				{4:false}
		]
	]
]
```
`*` _means required, cannot be null_

Where:

- Operations string block (string, cannot be null): The operations in standard SQL commands, separated with ';' characters.
- Mapping of binary contents (map, cannot be null): The descriptor of binary contents. Cannot be null, but can be an empty map. It may only contain attachments that are linked (based on the identifier) to a value in the field of a record to be stored or modified. Format of a map item:
	- „id” (string , cannot be null): Unique identifier. Hex string, without ’0x’ prefix!
	- value (byte[], cannot be null): The binary content.
- Execution priority structure (array, cannot be null): The case where there are no descriptors should be represented with an empty array. This outer array contains other arrays which are the priority level descriptors:
	- Priority level descriptor (array, cannot be null): The first array corresponds to priority 0, the next to priority 1 and so on (the priority determines the order of execution). Each priority level descriptor array contains one or more execution rules. There must be at least one rule, cannot be an empty array. Its items:
		- Operation execution rule (map, cannot be null): The description of a specific operation’s execution. Its items:
			- Key (integer, cannot be null): The number of the operation in the operation block. The first operation can be referred to with the value 1, the second with the value 2 and so on.
			- Value (boolean, cannot be null): Determines whether the adminlog should be written. For attachment operations, adminlog writing is not possible.


## Event ACK - Data Type 3

- _An acknowledgement message for an [Event](#Event---Data-Type-2)._
- _Direction_
    - _GDS -> Client_

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._

The ack data object is as follows:

```js
[//response ack data block to operations
    [//a response for an operation
        201 / 202 / 304 / 403 / 406 / 409 / 500 *, //status
        "notification", //notification
        [//field descriptors
            ["fieldname_1", "fieldtype_1", "mimetype_1"]* ,
            ["fieldname_2", "fieldtype_2", "mimetype_2"]* ,
            ...
            ["fieldname_n", "fieldtype_n", "mimetype_n"]*
        ] * ,
        [//sub-results
            [//result 1
                sub-status*,
                "id",
                "table_name",
                created (true/false/null)
                version,
                [//returning record values
                    field1_value,
                    field2_value,
                    ...
                    fieldn_value
                ]*
            ],
            ...
            []//result n (more than one is only possible for multi insert)
        ]*
    ]*,
    ...
    n: []
]
```
`*` _means required, cannot be null_

Where:

The ACK data block is an array (response ack data block to operations), each item of which is a response array to an operation. 
The operation can be standard or multi insert, update, etc.
A response belongs to each operation, corresponding to its position in the Operations string block (the result is in the first place if the related operation is in the first place in the Operations string block). 
In case of multiple insert, it is possible that some sub-operations are successful and others aren’t (eg. already exists). 
In this case, the status contains the strongest error code, and the results of each sub-operation are located in the sub-results block, in the same order as they were in INSERT.

The structure of the response array for one operation:

- Status (int, cannot be null): The status of the operation. In case of multi insert, it contains the strongest error code. If an operation could not be executed because an error occured on a previous level, then it will get the status 412 (PRECONDITION FAILED) and the notification „Job has not been executed due to previous error”. The possible field descriptors and returning record values content for the statuses below:
	- 201 (Created with insert, Created)
	- 202 (Successful update execution, Accepted)
	- 304 (The record already exists)
- Notification (string, nullable): The description of the error in case of one. If an operation could not be executed because an error occured on a previous level, then it will get the status 412 (PRECONDITION FAILED) and the notification „Job has not been executed due to previous error”. It can be an empty string, or its value can be null, but cannot be omitted.
- Field descriptors (array, cannot be null): It only has items if the requester demanded a response with specifying the RETURNING clause (there is always a response in case of MERGE), otherwise it is an empty array. It contains further arrays, the items of which describe a field according to [Message field descriptors](#Message-field-descriptors):
	- Fieldname (string, cannot be null): The name of the field.
	- FieldType (string, cannot be null): The field value in the result is represented in such base type (string). For the list of valid types, see: [Message field descriptors](#Message-field-descriptors).
	- MimeType (string, cannot be null): mime/type (string): a free textual mime/type descriptor. If the mime/type is not set, an empty string is present.
- Sub-results (array, cannot be null): contains the results of each sub-operation. Only contains multiple items in case of multi insert, because every other operation (standard INSERT, UPDATE, etc.) consists of only one sub-operation, which is the operation itself. So it always has at least one item. Each item in this array is a another array containing the description of the sub-operation’s result:
	- sub-status (int, cannot be null): The status code of the sub-operation. Other than multi insert, it is identical to the value of Status.
	- id (string, nullable): The unique identifier of the record. In case of unsuccessful execution, its value is null.
	- table_name (string, nullable): The name of the table in case of successful execution, otherwise its value is null.
	- created (boolean, nullable): Specifies whether the record was created at database level during the operation. True in case of successful INSERT, and always false in case of UPDATE. If the execution has failed, its value is null.
	- version (long, nullable): The version number of the record. It also can be null in case of successful execution, but it is always null in case of failure.
	- returning record values (array, cannot be null): The array containing the results requested in the RETURNING clause. There are results only in case of operation status 201 or 202, if the conditions are as described in the RETURNING rules section. The items are represented with the MessagePack data type corresponding to the field type and not as a string (eg. int type field content as int), according to [Message field descriptors](#Message-field-descriptors). The field value can be NULL.

Accordingly, 'a response for an operation' within the 'response ack data block to operations' always contains 4 items. Possible cases:
- It contains the status, the notification and the sub-results array, but the field descriptors and the returning record values array are empty because the status indicates failure or there is no RETURNING clause.
- In addition to status, notification and sub-results, the field descriptor and the records array also have content if the status value is 201 or 202 and the requester demands a response with specifying the RETURNING clause.

The structure contains well-separated types regarding operation results. The notification, the field descriptors, and the returning record values can optionally be omitted, but cannot be present as NULL values, only as empty strings - "" - or as empty arrays - [] - if we wish to assign them as placeholders. If the field descriptors is empty, then returning record values is also empty because the field names are required for the result.
In case of attachments, the GDS never sends results (returning record values)!

## Attachment Request - Data Type 4

- _The message is for requesting an attachment which is mainly about querying a binary content._
- _Direction_
    - _Client -> GDS_
    - _GDS -> Client_

The SELECT command in string format alone is the data part, which is a required field (cannot be null). The SELECT command and its items are in a bound form:

```SQL
SELECT { column_name = { id, meta, ownerid, data, "@ttl", "@to_valid" | * } 
  FROM { "table_name" = { <name_of_the_attachment_table> } } 
  WHERE { condition = { id = ’<@attachmentid>’ and ownerid = ’<@ownerid>’	 } }
  [FOR UPDATE WAIT 86400];
```

Eg.:
```SQL
SELECT meta, data, "@to_valid" 
FROM "events-@attachment" 
WHERE id = ’ATID201811071434257890’ and ownerid = ’EVNT201811020039071890’ 
FOR UPDATE WAIT 86400
```

Where:

- column_name: The field that belongs to the attachments. Any combination of fields can be used (eg. „id, data”), which correspond to the following field contents:
	- id: The unique identifier of the attachment, the type of its returned value in the response is string. It is always present in the GDS’s response, thus it doesn’t have to be specified separately.
	- meta: The meta descriptor of the attachment, the type of its returned value in the response is string (JSON).
	- ownerid: The identifier of the event record. In the response, the type of its returned value is string block, because when a client requests from GDS, it can ask for the same attachment with the same connection identifier (connection hash), but with a different request id, and with a different record identifier. It is always present in the GDS’s response, thus it doesn’t have to be specified separately. If the client responds to the GDS’s attachment request, it must specify in which event record the attachment belongs to.
	- data: The binary content, the type of its returned value in the response is byte block.
	- @ttl: The ttl value of the attachment, which is the retention time / time to live (from the time of creation) in milliseconds. Because it contains a special character, the field name should be put within quotation marks according to the SQL standard. The type of its returned value in the response is long. It is always present in the GDS’s response, thus it doesn’t have to be specified separately. Regarding ttl management, it is important to note that the expiration date determined by the ttl is not based on the creation time of the event or attachment, but the time of the storing.
	- @to_valid: The retention time of the attachment in milliseconds based epoch timestamp form. Because it contains a special character, the field name should be put within quotation marks according to the SQL standard. The type of its returned value in the response is long.

- table_name: The name of the attachment table. Due to the special @ character of the attachment table name, it should be specified escaped with ” characters. Its format: "<name of the main table>-@attachment". Eg. if the name of the main table is events, the name of the attachment table is: "events-@attachment". 

- condition: The search condition. It must contain the attachment identifier, and the owner id of the document regarding which the attachment is being requested.

- FOR UPDATE WAIT: An optional clause that determines how long the GDS will try to obtain the requested attachment. It specifies the expiration time of the attachment request in seconds relative to the time it was sent. If no clause is specified, the expiration time will be the default maximum time (24 hours).

_GDS --> Client direction_

_The GDS sends such requests to a client when it requests an attachment. In this case, the FOR UPDATE WAIT clause may be optional, and the table name is always put between quotation marks. The format is always the following:_
```SQL
SELECT * FROM { "table_name" = { ’<name_of_the_attachment_table>’ } }
WHERE attachmentid = ’@attachmentid’ and ownerid = ’@ownerid’
[FOR UPDATE WAIT 86400]
```

_Eg.:_
```SQL
SELECT * FROM "events-@attachment" 
WHERE id = ’ATID201811071434257890’ and ownerid = ’EVNT201811020039071890’ 
FOR UPDATE WAIT 86400
```

## Attachment Request ACK - Data Type 5

- _An acknowledgement message for an [Attachment Request](#Attachment-Request---Data-Type-4). The response acknowledgement acknowledges the receival of the request, it may also (optionally) contain the specific response to the request if the GDS or the source client can already fulfill it._
- _Direction_
    - _Client -> GDS_
    - _GDS -> Client_

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._

The data part in case of a 200 response:

```js
[
	201/202*, //status
	{ //result
		"requestids"* : ["requestid1", …],
		"ownertable"* : "@ownertable",
		"attachmentid"* : "@attachmentid",
		"ownerids"* : ["ownerid1", …],
		"meta" : "@meta",
		"ttl" : @ttl,
		"to_valid" : @to_valid,
		"attachment" : byte[]
	}*,
	<remained wait in millis>* //registered remained wait time
]
```
`*` _means required, cannot be null_

Where:

- status (int, cannot be null): The sub-type belonging to the global status.
- result (map, cannot be null): The description of the result.
	- requestids (string, cannot be null): Contains the request message identifier(s).
		- Client -> GDS direction*: Required. Always has one item, it contains the message identifier of the GDS’s request [Attachment Request](#Attachment-Request---Data-Type-4).
		- GDS -> client direction*: Always present and not null. It contains all request identifiers with which the client requested the attachment.
	- ownertable (string): The table name of the event record that owns the attachment.
		- Client -> GDS direction*: Required and cannot be null.
		- GDS -> client direction*: Always present and not null.
	- attachmentid (string): The unique identifier of the attachment.
		- Client -> GDS direction*: Required and cannot be null.
		- GDS -> client direction*: Always present in the message, even when the client has not demanded it.
	- ownerids (string block): The identifier(s) of the event(s) owning the attachment.
		- Client -> GDS direction*: Required and cannot be null. Always has one item, which is identical to the ownerid in the GDS’s attachment request [Attachment Request](#Attachment-Request---Data-Type-4).
		- GDS -> client direction*: Always present and not null. It always has at least one item, which is the ownerid of the request that has triggered the acknowledgement. 
		It may only have more items if the client has already asked for the same attachment with different ownerids.
	- meta (string): The meta descriptor of the attachment in JSON form. Note: it may contain the mime/type regarding the attachment.
		- Client -> GDS direction: Not required (if there is no meta). The null value means the same as it was not in the message. 
		The value is interpreted by the GDS only if the client also includes the attachment, otherwise it is ignored because the meta field value is being stored together with the attachment.
		- GDS -> client direction: The GDS returns it only if the client has demanded it in the request. 
		If the client has not demanded it, this key is either not included in the message or its value is null.
	- ttl (long): The preservation time of the attachment in milliseconds, relative to the date of storing.
		- Client -> GDS direction: the preservation time of the attachment in milliseconds. For 0, it is unlimited. 
		If the attachment is filled (so there is also an attachment reply in the message), it is mandatory to be specified and cannot be null. 
		If the attachment is not filled, it is not used because the preservation time must be specified together with the attachment. 
		In the latter case, the key does not have to be in the message or can be null. 
		The ttl in this version is based on the value specified by the client, or is unlimited if not specified. 
		It is not possible to specify this with a set of rules (there may be a need to set different times for attachments of the same table in the GDS system), so in this version, a business logic must be added to perform this task, which specifies or rewrites the ttl value.
		Regarding ttl management, it is important to note that the expiration date determined by the ttl is not based on the creation time of the event or attachment, but the time of the storing.
		- GDS -> client direction: If the attachment is included, the key will be included in the message as well and cannot be null. 
		In this case, it is included by all means, even if the client has not demanded it in the request. 
		If the attachment is not included, this key is not present in the message or its value is null.
	- to_valid (long): The preservation time of the attachment as a millisecond based epoch timestamp.
		- Client -> GDS direction: Not interpreted and not used by the GDS because the preservation time must be specified in the ttl field, and the client cannot write to_valid. Since the GDS ignores it, the key can be omitted or can be null.
		- GDS -> client direction: Only included in the message if the client has demanded it. If not, this key is either missing from the message or its value is null.
	- attachment (byte[]):The attachment in binary format. Attachments cannot be of null value, but can be empty blocks. If it is included in the message with null value, it means that the attachment is not included.
		- Client -> GDS direction:
			- When the key is not included in the message or is included but null, the client guarantees that it will send the [Attachment Response](#Attachment-Response---Data-Type-6) data attachment response to the GDS, but at a later time(s). It is then the client’s responsibility to attempt to send the attachment response until it receives a positive [Attachment Response ACK](#Attachment-Response-ACK---Data-Type-7) data acknowledgement from the GDS. However, the GDS will only send a positive acknowledgement if it has successfully stored the attachment. The GDS can send an already exists response if the attachment is already stored.
			- If the client wants to add an attachment, the key must be included and cannot be null. An empty (0 item) block indicates that the attachment cannot be generated (unrecoverably) by the source client and it will not even be able to send it later. Such an error can occur eg. if the mass storage on which the attachments were stored is not working properly. Filling ttl is required if the attachment is included.
		- GDS -> client direction: Only included in the message if the client has demanded it in the request. If included, it cannot be null. An empty (0 item) block indicates that the attachment cannot be generated (unrecoverably) by the source client and it will not even be able to send it later.
	- registered remained wait time (long, nullable): Only interpreted for the GDS -> client direction. It indicates how many milliseconds are left of the attachment obtainment time (according to the FOR UPDATE WAIT clause) if the request cannot be served yet (the attachment is not yet in the database). This value corresponds to the maximum obtainment time from the same user and for the same attachment request according to the request type group.
		- Client -> GDS direction*: Not interpreted, but the key must be included in the message as a placeholder. Since it is not interpreted, its value can be null.
		- GDS -> client direction*: Required in the message. If the response also contains the attachment, its value is 0 because there is no waiting time, the attachment was served immediately. Its value is null if the waiting time cannot be determined. If the attachment is not included in the response, it specifies how many milliseconds are left of the obtainment time of the attachment taking the request type group into account.

## Attachment Response - Data Type 6

- _The message is an incoming response from a client, or the GDS’s response to a client’s request. A client can send it in case of an orphan attachment, or if it has not included the attachment in the [Attachment Request ACK](#Attachment-Request-ACK---Data-Type-5) data response (to a GDS attachment request) indicating that it will send the attachment later._
- _Direction_
    - _Client -> GDS_
    - _GDS -> Client_

The format of the response message’s data part is the following:

```js
[
	{ //result
		"requestids"* : ["requestid1", …],
		"ownertable"* : "@ownertable",
		"attachmentid"** : "@attachmentid",
		"ownerids"** : ["ownerid1", …],
		"meta" : "@meta",
		"ttl"* : @ttl,
		"to_valid" : @to_valid,
		"attachment"* : byte[]
	}*
]
```
`*` _means required, cannot be null_

Where:

- result: The description of the result.
	- requestids (string): Contains the request message identifier(s).
		- Client -> GDS direction*: Required and cannot be null. A block with one item, it contains the message identifier(request id) of the GDS’s request ([Attachment Request](#Attachment-Request---Data-Type-4).
		- GDS -> Client direction*: Always present and not null. It contains all request identifiers with which the client requested the attachment.
	- ownertable (string): The table name of the event record that owns the attachment.
		- Client -> GDS direction*: Required and cannot be null.
		- GDS -> Client direction*: Always present and not null.
	- attachmentid (string): The unique identifier of the attachment.
		- Client -> GDS direction*: Required and cannot be null.
		- GDS -> Client direction*: Always present in the message, even when the client has not demanded it. Cannot be null.
	- ownerids (string block): The identifier(s) of the event(s) owning the attachment.
		- Ügyfél -> GDS direction*: Required and cannot be null. It contains the identifiers of the owner records to which the attachment belongs.
		- GDS -> Client direction*: Always present and not null. It contains the owner ids specified in the client’s requests for the attachment.
	- meta (string): The meta descriptor of the attachment in JSON format. Note: it may contain the mime/type regarding the attachment.
		- Client -> GDS direction: Not required (if there is no meta).
		- GDS -> Client direction: It is only included in the message if the client has demanded it in the request. If included, it can aslo be null.
	- ttl (long): The preservation time of the attachment in milliseconds, relative to the date of storing.
		- Client -> GDS direction*: Required and cannot be null. The preservation time of the attachment in milliseconds. For 0, it is unlimited. The ttl in this version is based on the value specified by the client, or is unlimited if not specified. It is not possible to specify this with a set of rules (there may be a need to set different times for attachments of the same table in the GDS system), so in this version, a business logic must be added to perform this task, which specifies or rewrites the ttl value. Regarding ttl management, it is important to note that the expiration date determined by the ttl is not based on the creation time of the event or attachment, but the time of the storing.
		- GDS -> Client direction*: Always present and not null. It is included in the message by all means, even if the client has not demanded it in the request.
	- to_valid (long): The preservation time of the attachment as a millisecond based epoch timestamp.
		- Client -> GDS direction: Not interpreted and not used by the GDS because the preservation time must be specified in the ttl field. If included in the message, its value must be null.
		- GDS -> Client direction: Only included in the message if the client has demanded it. If included, its value cannot be null.
	- attachment (byte[]):The attachment in binary format. It cannot be null, but can be an empty block (0 item). An empty block indicates that the attachment cannot be generated (unrecoverably) by the source client and it will not even be able to send it later. Such an error can occur eg. if the mass storage on which the attachments were stored is not working properly.
		- Client -> GDS direction*: Required and cannot be null, but can be an empty block.
		- GDS -> Client direction: Only included in the message if the client has demanded it in the request. If included, it cannot be null.

## Attachment Response ACK - Data Type 7

- _Positive or negative acknowledgement response to an [Attachment Response](#Attachment-Response---Data-Type-6)._
- _Direction_
    - _Client -> GDS_
    - _GDS -> Client_

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._

The data part in case of a 200 response:

```js
[
	201/202*, //status
	{ //result
		"requestids"* : ["requestid1", …]
		"ownertable"* : "@ownertable",
		"attachmentid"* : "@attachmentid",
	}*
]
```
`*` means _required_

Where:

- status (int, cannot be null): The sub-type belonging to the global status.
- result (map, cannot be null): The acknowledgement descriptor.
	- requestids (string): Contains the request message identifier(s).
		- Client -> GDS direction*: It must contain all request identifiers for which the operation has been successfully completed by the client (the request identifiers are sent by the GDS in the attachment response, and the client has forwarded them in its attachment requests). If the client does not include all request identifiers that were included in the GDS’s attachment response, the GDS will resend the attachment to those.
		- GDS -> client direction*: Always present and not null. It contains all request identifiers that the client has requested the attachment with according to the attachmentlog table entry, taking the request type grouping into account.
	- ownertable (string): The table name of the event record that owns the attachment.
		- Client -> GDS direction*: Required and cannot be null.
		- GDS -> client direction*: Always present and not null.
	- attachmentid (string): The unique identifier of the attachment.
		- Client -> GDS direction*: Required and cannot be null.
		- GDS -> client direction: only included in the message if the client has demanded it in the request. If included, it cannot be null.

## Event Document - Data Type 8

- _Event sending message. Usually, the GDS sends it to clients, but clients can also send it to the GDS. The GDS sends each event in the message because it is for the client. Attachments are never included in such messages._
- Direction
    - _Client -> GDS_
    - _GDS -> Client_

The format of the message’s data part is the following:

```js
[
	"tablename"*, //table name
	[* //field descriptors
		["fieldname_1", "fieldtype_1", "mimetype_1"],
		["fieldname_2", "fieldtype_2", "mimetype_2"],
		...
		["fieldname_n", "fieldtype_n", "mimetype_n"]
	],
	[* //records
		[
			fieldvalue_1,
			fieldvalue_2,
			...
			fieldvalue_n
		],
		[],
		...
		[]
	],
	{}* //returning options, reserved (not used)
]

```
`*` _means required, cannot be null_

Where:

- Table name (string, cannot be null): the name of the table.
- Field descriptors (block, cannot be null): Only one such field can be present in the data structure. It contains further blocks, the items of which describe a field according to the [Message field descriptors](#Message-field-descriptors). The unique identifier field will always be sent, even if no fields could be sent according to user’s OUTPUT rule(s).
	- Fieldname (string, cannot be null): The name of the field.
	- FieldType (string, cannot be null): The field value in the result is represented in such base type (string). For the list of valid types, see: [Message field descriptors](#Message-field-descriptors). The id field should be represented with the special ID type.
	- MimeType (string, cannot be null): a free textual mime/type descriptor. Its value can be an empty string.
- Records (block, cannot be null): List of the records, there is only one such block in the data structure. Within this block, each block contains field values of a record (these blocks cannot be null either). In the records, the field values are in the same order as the field names in the field descriptors. The items are represented with the MessagePack data type corresponding to the field type and not as a string (ie. int type field content as int), according to the [Message field descriptors](#Message-field-descriptors). The field content can be NULL.
- Returning options (map, cannot be null): Reserved for later development, it is not used in the current version (an empty map should be used). An optional clause that specifies which records (based on index numbers) should the client return after the operation, with the requested fields. The key of the map item (integer) is the index number, the value is a block containing the field names (string, cannot be null) of the values to be returned. If there is no such clause, the map is empty.

## Event Document ACK - Data Type 9

- _An acknowledgement message for an [Event Document](#Event-Document---Data-Type-8)._
- _Direction_
    - _Client -> GDS_
    - _GDS -> Client_

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._

```js
[* //response ack data block to operations
	[* //result – the response to the returning (referred to in the request)
		status_code *, //sub-status code (integer) 201 / 202 / 304 / 403 / 406 / 409 / 500
		"notification", //notification
		{* //return values, not used currently, always an empty map!
			"fieldname_1" : fieldvalue_1,
			"fieldname_2" : fieldvalue_2,
			...
			"fieldname_n" : fieldvalue_n
		}
	],
	...
	[ //the response to the returning (referred to in the request)
		...
	]
]
```
`*` _means required, cannot be null_

Where:

- Response ack data block to operations (array). An array item has the following format:
	o	(array, cannot be null):
	 - status_code (int, cannot be null): Sub-status code. Possible values:
		- 201 (Created with insert, Created)
		- 202 (Successful update execution, Accepted)
		- 304 (The record already exists)
		- 403, 406, 409, 500 (Process error code)
	- notification (string , nullable): Can be null or an empty string, but cannot be omitted.
	- return values (map , cannot be null): Reserved for future developments, it is not used in the current version (an empty map should be used). It is the response to the request in map structure, where the key is the field name (string, cannot be null), the value is the field content. If there is no return value, the map is empty. The field contents are represented with the MessagePack type corresponding to the field type and not as a string (ie. int type field content as int), according to the [Message field descriptors](#Message-field-descriptors). The field content can be NULL.

The structure contains well-separated types regarding an operation result. Filling the notification or the result is not mandatory. For attachments, the GDS never sends results.

You have to use this message type if you want to send [[System-queries]].

## Query Request - Data Type 10

- _A query request for a GDS user table. This message initiates the query. If absolute consistency doesn’t have to be used (so the result may consist of multiple pages), the additional pages should be queried with the [Next Query Page](#Next-Query-Page---Data-Type-12) message._
- _Direction_
    - _Client -> GDS_

The data is an array, made up from 3 _or_ 5 elements:

```js
[
	"<SELECT string block>"*, //SELECT operations as SQL statements
	"<Consistency type>"*,
	Timeout*,
	QueryPageSize**,
	QueryType**,
]
```
`*` _means required, cannot be null_

`**` _indicates fields that cannot be null but may be missing, and if one is specified, all must be present._

Where:

- SELECT string block (string, cannot be null): It can contain one SELECT operation with SQL syntax, supplemented with SELECT, FROM, WHERE and ORDER BY clauses (the latter two are optional). It is a restriction that it can only refer to one table, thus JOIN is not supported. Likewise, GROUP BY cannot be used. The following clauses are supported:
	- SELECT: field name or * can be used. Format: SELECT { field name [,field name [...]] | * }
	- FROM: only one table can be added. Format: FROM { table name }
	- WHERE: condition. Format: WHERE { condition }
	- ORDER BY: sort order. Format: ORDER BY { field name [ASC|DESC] [,field name [ASC|DESC] [...]] }
	- LIMIT: limitation of the number of the result. Format: LIMIT { record number }
- Consistency type (string, cannot be null): The consistency type used for the query. For consistency types, see [Consistency types](#Consistency-types)
- Timeout (long, cannot be null): The timeout value in milliseconds specified by the user. If it doesn’t receive a response from the GDS within this time, then it does not need the response anymore. Further attributes:
	- For the value 0, it uses the timeout of the GDS system.
	- The upper limit of the timeout is the timeout value specified in the GDS system. If the user specifies a greater value, the GDS’s timeout will be used.
- QueryPageSize (int, optional, but if present, it cannot be null): Specifies the page size, which is the number of records returned per page. Possible values ​​for PageSize:
	- \<if not present>: See below for -1.
	- -1: A page contains up to 300 records. If the Store configuration specifies a smaller page size, it will produce as many records (for example, if the Store configuration value is 100, it returns 100 records in one page).
	- 0: uses the page size specified in the store configuration (up to 10 000 records).
	- \> 0: The number of records returned per page is determined by the caller. NOTE! Cannot query more than the page size specified in the Store configuration because this will return GDS with the BAD_REQUEST error code and the „The QueryPageSize field cannot exceed the StoreConfig's maximal value (current: \<the value specified at the time of the call>, maximal: \<Store configuration value>)!” error description.
- QueryType (int, if QueryPageSize is missing then it cannot be present, or if QueryPageSize is present it is and cannot be null): Specifies the query mode.
	- \<if not present>: PAGE type query.
	- 0: PAGE type query.
	- 1: SCROLL type query.
	
	
### Consistency types

The values should be treated case sensitive.

- „PAGE”: Absolute consistency (one page consistency). Returns the result specified by the condition, but the result set must fit into one page. This type runs on a consistent snapshot of the internal store. Therefore if the result cannot fit into one page it raises an error as the consistency between queries cannot be guaranteed (records might be modified).

- „NONE”: Non-consistent query, without any restrictions. Since records can be updated between query requests, duplicate records (or records skipped) may occur between query pages. After the first successful result, if the result cannot fit into a single page, additional pages can be queried with the [Next Query Page](#Next-Query-Page---Data-Type-12) data message.

- „PAGES”: Consistent result over time (through pages). Only records updated before the start of the query will be returned, leading to a partially consistent result. If records are modified between queries, they will not be present, but duplicates will not be returned. After the first successful result, if there are more pages available, the additional pages can be queried with the [Next Query Page](#Next-Query-Page---Data-Type-12) data message.



### QueryTypes explained

There are two different QueryTypes, `PAGE` and `SCROLL`. The main difference between them is how is the result created, and returned to the user.

If you specify a `PAGE` type, it means that you will receive a total of `<QueryPageSize>` records (see its calculation above. For the rest of the explanation we will use the number 300 as it is the default value). As the GDS supports record filtering by lists, some results might be dropped by the rules. This means that from the total 300 rows let's say 100 will be filtered, leading to a page of 200 records. However, the user requested 300 per page, therefore additional records must be queried, until the page is full (or there are no more records left). This makes this type slower, as the GDS might have to query a lot internally to fill the page. This should be used by frontend applications.

Specifying `SCROLL`, however, skips this internal querying, making the GDS query only once, then do the filtering and return the result. This is a lot faster, however on the receiving side the result might seem weird. Since the page is not filled to the total page size, it is possible that all the records get filtered, leaving the page empty, but since there are more records to be queried the `has_more_page` flag in the ACK message (see below) might be set to `true`. This should be used for backend applications or if you want to query everything from a table.

## Query Request ACK - Data Type 11

- _The response to the [Query Request](#Query-Request---Data-Type-10) or the [Next Query Page](#Next-Query-Page---Data-Type-12), which contains a single page of result records (if successful)._
- _Direction_
    - _GDS -> Client_

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._

```js
[//response ack data block to operations
    <number of hits in this page>*,
    <number of filtered hits>*,
    <there are more pages true/false>*,
    [*//query context descriptor

    ],
    [*//field descriptors
         ["fieldname_1", "fieldtype_1", "mimetype_1"],
         ["fieldname_2", "fieldtype_2", "mimetype_2"],
        ...
         ["fieldname_n", "fieldtype_n", "mimetype_n"]
    ],
    [* //record hits
        [
            fieldvalue_1,
            fieldvalue_2,
            ...
            fieldvalue_n
        ],
        [],
        ...
        []
    ]
]
```
`*` _means required, cannot be null_

Where:

- Number of hits in this page (long, cannot be null): This many hits have been returned in this page. The value is identical to the number of items in the record hits block.
- Number of filtered hits (long, cannot be null): This many records have been filtered from the original result by the lists. The explanation can be found below.
- „There are more pages” (boolean, cannot be null): Its value is true if the result has not fitted into this page, meaning that there are more records. The additional pages can be queried with the Data Type: 12, „get next query page” data message.
- Query context descriptor (block, cannot be null): Query status descriptor for querying the next pages. If the result has not fitted into this page, the additional pages can be queried with the Data Type: 12, „get next query page” data message. Other GDS Nodes can only continue the query if this descriptor is included in the request. For its description, see: [Query Context descriptor](#Query-context-descriptor). When querying master data, this block is empty.
- The description of result fields (block, cannot be null): It contains further blocks, the items of which describe a field according to the [Message field descriptors](#Message-field-descriptors):
	- Fieldname (string, cannot be null): The name of the field.
	- FieldType (string, cannot be null): The field value in the result is represented in such base type (string). For the list of valid types, see: [Message field descriptors](#Message-field-descriptors).
	- MimeType (string, cannot be null): a free textual mime/type descriptor. If the mime/type is not set, an empty string is present.
- Record hits (block, cannot be null): The field values of the query result in the sort order. If there is no hit, the block is empty. Within the block, the first embedded block describes the first record, the second embedded block describes the second record and so on. The items are represented with the MessagePack data type corresponding to the field type and not as a string (ie. int type field content as int), according to the [Message field descriptors](#Message-field-descriptors). SELECT rights (RIGHTS) and rules (RULES) (and lists) can further filter the query result.

### Query Context descriptor

The task of the query context descriptor is to describe the actual status of a scrolled query. Any GDS Node is able to continue the query based on the data it includes (not just the one that started it).
Its format:

```js
[//query context descriptor
    "<scroll id>"*,
    "<the base query>"*,
    <the number of returned hits so far>*,
    <the start time of the query>*,
    "<consistency type>"*,
    "<the bucket id of the last record sent in the page>"*,
    [*//the descriptor of the GDS Node serving the request
        "<cluster name>",
        "<GDS Node name>"
    ],
    [*//the field values (included in the sorting condition) of the last record sent in the page
        fieldvalue_x,
        ...
        fieldvalue_y
    ],
    [//the GDS has not sent data from these partitions yet
        "<partition_name_1>",
        "<partition_name_2>",
        ...
        "<partition_name_n>"
    ]
]
```
`*` _means required, cannot be null_

Where:

- Scroll id (string): Uniquely identifies the query within the entire system. If a GDS Node receives the query context descriptor that has provided the result of the previous page, it can continue the query only using the scroll id (this is the optimal operation since the data in the previous query does not have to be retrieved again).
- The base query (string): The original SELECT query sent by the user. The GDS rechecks SELECT rights and rules (and lists) on this.
- The number of returned hits so far (long): This many records have been forwarded yet to the requester client.
- The start time of the query (long): A millisecond based epoch timestamp which is important at NONE consistency.
- Consistency type (string): For the description, see: Consistency types.
- Bucket id (string): The bucket id of the last record sent in the page.
- The descriptor of the GDS Node serving the request (block): It has two items, which are the cluster name (string) and the GDS Node name (string) respectively.
- The field values (included in the sorting condition) of the last record sent in the page (block): Contains the field values, the order of which corresponds to the field order within the ORDER BY clause. The items are represented with the MessagePack data type corresponding to the field type and not as a string (ie. int type field content as int), according to the [Message field descriptors](#Message-field-descriptors).
- The GDS has not sent data from these partitions yet (block): The list of partitions in a block, where the type of the items within the block is string. The partitions that are not listed here are no longer to be queried (or were not needed to be queried in the first place). This data is important if the GDS no longer has the scroll id, for which it stores the remainder of the previous query in the cache. Of course, the GDS also retains (in addition to what partitions it has not yet received from) the identifiers of the specific partitions from which it has to read data and add this to the cache. Partitions from which data need to be read by the GDS (if it has the scroll id) constitute a subgroup of the partitions that it has not yet received data from. This information is sent by the GDS in context data. If it has no items, it is an empty block.

## Next Query Page - Data Type 12

- _If the query results contains multiple pages, the client must use this message to query the next page._
- _Direction_
    - _Client -> GDS_

```js
[
	[//query context descriptor
		
	]*,
	Timeout*
]
```
`*` _means required, cannot be null_

Where:

- Query context descriptor: For its description, see: [Query Context descriptor](#Query-context-descriptor).
- Timeout (long): User-defined timeout value in milliseconds. If the client does not receive a response from GDS within this time, it will no longer require a response. Furthermore:
	- For value 0, use the GDS system timeout value.
	- The upper limit of the timeout value is the timeout value defined in the GDS system. If the user specifies a higher value, then the GDS timeout will take effect.

## Message field descriptors

Messages may also contain field contents of GDS tables. 
Due to the compact format, field contents are not stored in the MessagePack message as a string, but according to the type of the field (eg. boolean, integer, etc.). 
Each message that contains the field content of a GDS table also has a field descriptor structure that helps to read the field contents. 
The field descriptor contains the following items:

- Field name (string): The name of the field in the GDS table.
- Field type (string): On one hand, it defines the field of the GDS table. 
On the other hand, it also specifies what kind of MessagePack value the corresponding field values (record contents) are stored in in the message. 
The reason for this is that the field values in the message are not stored as strings, but in the type corresponding to the value. 
Each field value can be null. The unique ID field is of "ID" type. 
For block type data, there is no direct distinction between the field type of the table and the base type, indicated by the multiValue data section when specifying the field structure.


| Field type      | JSON data type   | MessagePack Data type | Table field type |
| --------------- | ---------------- | --------------------- | ---------------- |
| "ID"	          | (see: „KEYWORD”) |(see: „KEYWORD”)	     | KEYWORD 	        |
| "KEYWORD"	      | string           | STRING	             | KEYWORD 	        |
| "TEXT"	      | string           | STRING	             | TEXT 	        |
| "BOOLEAN"	      | boolean          | BOOLEAN	             | BOOLEAN 	        |
| "DOUBLE"	      | number           | FLOAT (asDouble)	     | DOUBLE 	        |
| "INTEGER"       | number           | INTEGER	             | INTEGER 	        |
| "LONG"          | number           | INTEGER (asLong)	     | LONG 	        |
| "BINARY"*	 	  | array            | BINARY	             | BINARY 	        |
| "GEO_POINT" 	  | string           | STRING	             | GEO_POINT        |
| "GEO_SHAPE" 	  | string           | STRING	             | GEO_SHAPE        |
| "DATE_TIME" 	  | string           | STRING	             | DATE_TIME        |
| "KEYWORD_ARRAY" | array            | ARRAY	             | KEYWORD 	        |
| "TEXT_ARRAY"	  | array            | ARRAY	             | TEXT 	        |
| "DOUBLE_ARRAY"  | array            | ARRAY         	     | DOUBLE 	        |
| "BOOLEAN_ARRAY" | array            | ARRAY	             | BOOLEAN 	        |
| "INTEGER_ARRAY" | array            | ARRAY	             | INTEGER 	        |
| "LONG_ARRAY"    | array            | ARRAY	             | LONG 	        |
| "BINARY_ARRAY"  | array            | ARRAY	             | BINARY 	        |
| "GEO_POINT_ARRAY" | array           | ARRAY	             | GEO_POINT        |
| "GEO_SHAPE_ARRAY" | array           | ARRAY	             | GEO_SHAPE        |
| "DATE_TIME_ARRAY" | array           | ARRAY	             | DATE_TIME        |
| "STRING_MAP"*	  | map              | MAP	                 | -	 	        |
