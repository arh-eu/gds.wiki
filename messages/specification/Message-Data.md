Once you have specified your header and filled in the required info, the only thing left is to create your data body (usually referred as _Message Data_).

The Message Data can represented as a `JSON` object as well; just like how we represented our header.

Every Message Data has a different layout, based on the type of the request - therefore there is no general "base template" to fill in.

However, ACK messages are all similar, so they can be described generally - read about that here: [[ACK Message Format]].

## Start Connection [Data Type 0]

The message is for initiating connection.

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
The password field is optional and can be null. The array contains the password field is also can be null. The only requirement is that if the array is present, it must contain one element (the password field but it can be null)._

Where:

- serveOnTheSameConnection (boolean, cannot be null): If true, the clients only accepts the response on the same connection the message was sent (on the connection it established).
- protocolVersionNumber (int, cannot be null): The version number of the protocol, with which the connected client communicates. A value with 4 bytes, which contains the main and sub version. Both values with 16 bits represents an unsigned number.
	- The Major version is on the upper 2 bytes.
	- The Minor (sub)version is on the lower 2 bytes.
- fragmentationSupported (boolean, cannot be null): If true, the client indicates that it accepts messages on this connection fragmented too.
- fragmentTransmissionUnit (int, nullable): If fragmentation is supported, it determines the size of chunks the other party should fragment the data part of the message. Of course, the size of the last chunk may be smaller (the remaining bytes). If the size of the data part does not exceed this limit, the other party must send the message unfragmented. It can only be null if the value of fragmentationSupported is false, since this value cannot be interpreted in that case.
- reservedFields (array, nullable): Reserved fields, which is currently contain one element which is the password field. The array is skippable, or it can be null. If the array is present, the first element (password) cannot skippable, but can be null.


## Start Connection ACK [Data Type 1]

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._

In case of a 200 (OK) global response, the acknowledgement "ack type data" object is the same as the data part of the [Start Connection](##Start Connection) data. 
In this case, the fields refer to the respondent.

In case of a 401 (Unauthorized) response, the server specifies the problem with the client, and this is indicated in the ack data part in JSON map format, 
where the key is the error code, and the value is the description of the error. 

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

## Event [Data Type 2]

The message is used to store or modify events.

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


## Event ACK [Data Type 3]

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
- Field descriptors (array, cannot be null): It only has items if the requester demanded a response with specifying the RETURNING clause (there is always a response in case of MERGE), otherwise it is an empty array. It contains further arrays, the items of which describe a field according to [[Message field descriptors]]:
	- Fieldname (string, cannot be null): The name of the field.
	- FieldType (string, cannot be null): The field value in the result is represented in such base type (string). For the list of valid types, see: [[Message field descriptors]].
	- MimeType (string, cannot be null): mime/type (string): a free textual mime/type descriptor. If the mime/type is not set, an empty string is present.
- Sub-results (array, cannot be null): contains the results of each sub-operation. Only contains multiple items in case of multi insert, because every other operation (standard INSERT, UPDATE, etc.) consists of only one sub-operation, which is the operation itself. So it always has at least one item. Each item in this array is a another array containing the description of the sub-operation’s result:
	- sub-status (int, cannot be null): The status code of the sub-operation. Other than multi insert, it is identical to the value of Status.
	- id (string, nullable): The unique identifier of the record. In case of unsuccessful execution, its value is null.
	- table_name (string, nullable): The name of the table in case of successful execution, otherwise its value is null.
	- created (boolean, nullable): Specifies whether the record was created at database level during the operation. True in case of successful INSERT, and always false in case of UPDATE. If the execution has failed, its value is null.
	- version (long, nullable): The version number of the record. It also can be null in case of successful execution, but it is always null in case of failure.
	- returning record values (array, cannot be null): The array containing the results requested in the RETURNING clause. There are results only in case of operation status 201 or 202, if the conditions are as described in the RETURNING rules section. The items are represented with the MessagePack data type corresponding to the field type and not as a string (eg. int type field content as int), according to [[Message field descriptors]]. The field value can be NULL.

Accordingly, 'a response for an operation' within the 'response ack data block to operations' always contains 4 items. Possible cases:
- It contains the status, the notification and the sub-results array, but the field descriptors and the returning record values array are empty because the status indicates failure or there is no RETURNING clause.
- In addition to status, notification and sub-results, the field descriptor and the records array also have content if the status value is 201 or 202 and the requester demands a response with specifying the RETURNING clause.

The structure contains well-separated types regarding operation results. The notification, the field descriptors, and the returning record values can optionally be omitted, but cannot be present as NULL values, only as empty strings - "" - or as empty arrays - [] - if we wish to assign them as placeholders. If the field descriptors is empty, then returning record values is also empty because the field names are required for the result.
In case of attachments, the GDS never sends results (returning record values)!

## Attachment Reqest [Data Type 4]

The message is for requesting an attachment which is mainly about querying a binary content.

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

## Attachment Request ACK [Data Type 5]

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
		- Client -> GDS direction*: Required. Always has one item, it contains the message identifier of the GDS’s request ([Attachment Request](##Attachment Request [Data Type 4])).
		- GDS -> client direction*: Always present and not null. It contains all request identifiers with which the client requested the attachment.
	- ownertable (string): The table name of the event record that owns the attachment.
		- Client -> GDS direction*: Required and cannot be null.
		- GDS -> client direction*: Always present and not null.
	- attachmentid (string): The unique identifier of the attachment.
		- Client -> GDS direction*: Required and cannot be null.
		- GDS -> client direction*: Always present in the message, even when the client has not demanded it.
	- ownerids (string block): The identifier(s) of the event(s) owning the attachment.
		- Client -> GDS direction*: Required and cannot be null. Always has one item, which is identical to the ownerid in the GDS’s attachment request ([Attachment Request](##Attachment Request [Data Type 4])).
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
			- When the key is not included in the message or is included but null, the client guarantees that it will send the [Attachment Response](##Attachment Response [Data Type 6]) data attachment response to the GDS, but at a later time(s). It is then the client’s responsibility to attempt to send the attachment response until it receives a positive [Attachment Response ACK](##Attachment Response ACK [Data Type 7]) data acknowledgement from the GDS. However, the GDS will only send a positive acknowledgement if it has successfully stored the attachment. The GDS can send an already exists response if the attachment is already stored.
			- If the client wants to add an attachment, the key must be included and cannot be null. An empty (0 item) block indicates that the attachment cannot be generated (unrecoverably) by the source client and it will not even be able to send it later. Such an error can occur eg. if the mass storage on which the attachments were stored is not working properly. Filling ttl is required if the attachment is included.
		- GDS -> client direction: Only included in the message if the client has demanded it in the request. If included, it cannot be null. An empty (0 item) block indicates that the attachment cannot be generated (unrecoverably) by the source client and it will not even be able to send it later.
	- registered remained wait time (long, nullable): Only interpreted for the GDS -> client direction. It indicates how many milliseconds are left of the attachment obtainment time (according to the FOR UPDATE WAIT clause) if the request cannot be served yet (the attachment is not yet in the database). This value corresponds to the maximum obtainment time from the same user and for the same attachment request according to the request type group.
		- Client -> GDS direction*: Not interpreted, but the key must be included in the message as a placeholder. Since it is not interpreted, its value can be null.
		- GDS -> client direction*: Required in the message. If the response also contains the attachment, its value is 0 because there is no waiting time, the attachment was served immediately. Its value is null if the waiting time cannot be determined. If the attachment is not included in the response, it specifies how many milliseconds are left of the obtainment time of the attachment taking the request type group into account.

## Attachment Response [Data Type 6]

The message is an incoming response from a client, or the GDS’s response to a client’s request.
A client can send it in case of an orphan attachment, or if it has not included the attachment in the [Attachment Response ACK](##Attachment Response ACK [Data Type 5]) data response (to a GDS attachment request) indicating that it will send the attachment later.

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
		- Client -> GDS direction*: Required and cannot be null. A block with one item, it contains the message identifier(request id) of the GDS’s request ([Attachment Request](##Attachment Request [Data Type 4])).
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

## Attachment Response ACK [Data Type 7]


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

## Event Document [Data Type 8]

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
- Field descriptors (block, cannot be null): Only one such field can be present in the data structure. It contains further blocks, the items of which describe a field according to the Message field descriptors (name, type, content) subsection. The unique identifier field will always be sent, even if no fields could be sent according to user’s OUTPUT rule(s).
	- Fieldname (string, cannot be null): The name of the field.
	- FieldType (string, cannot be null): The field value in the result is represented in such base type (string). For the list of valid types, see: Message field descriptors (name, type, content). The id field should be represented with the special ID type.
	- MimeType (string, cannot be null): a free textual mime/type descriptor. Its value can be an empty string.
- Records (block, cannot be null): List of the records, there is only one such block in the data structure. Within this block, each block contains field values of a record (these blocks cannot be null either). In the records, the field values are in the same order as the field names in the field descriptors. The items are represented with the MessagePack data type corresponding to the field type and not as a string (ie. int type field content as int), according to the Message field descriptors (name, type, content) chapter. The field content can be NULL.
- Returning options (map, cannot be null): Reserved for later development, it is not used in the current version (an empty map should be used). An optional clause that specifies which records (based on index numbers) should the client return after the operation, with the requested fields. The key of the map item (integer) is the index number, the value is a block containing the field names (string, cannot be null) of the values to be returned. If there is no such clause, the map is empty.

## Event Document ACK [Data Type 9]

_For the general structure of acknowledgement messages, see: [[ACK Message Format]]._


## Appendix

### Message field descriptors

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
| "INTEGER"       | number           | INTEGER	             | INTEGER 	        |
| "LONG"          | number           | INTEGER (asLong)	     | LONG 	        |
| "DOUBLE"	      | number           | FLOAT (asDouble)	     | DOUBLE 	        |
| "BINARY"*	 	  | array            | BINARY	             | BINARY 	        |
| "KEYWORD_ARRAY" | array            | ARRAY	             | KEYWORD 	        |
| "TEXT_ARRAY"	  | array            | ARRAY	             | TEXT 	        |
| "BOOLEAN_ARRAY" | array            | ARRAY	             | BOOLEAN 	        |
| "LONG_ARRAY"    | array            | ARRAY	             | LONG 	        |
| "STRING_MAP"*	  | map              | MAP	                 | -	 	        |

_The types marked with *, such as BINARY and STRING_MAP, are not handled by the GDS in the current version. The BINARY type is only used by the attachment tables, and the STRING_MAP type is only used by the DQS when querying system data._