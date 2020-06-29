## System queries

Querying data from or inserting to tables is really hard if you do not know what tables are out there and what columns do they contain.

To resolve this problem you can use system queries. Since they are given as `SELECT` queries, the standard [Query request type](https://github.com/arh-eu/gds/wiki/Message-Data#Query-Request---Data-Type-10) can (and have to be) used for them.

These queries use special table names, therefore they start with the _at_ symbol (`@`). To make it parsable you have to use double quotes for their names.

## Available tables

Users can query the tables in the system available to them (visibility can be limited by permission settings).

The `SELECT` string that can be used for this is: `SELECT * FROM "@gds.config.store.tables"`. Please note that there is no `WHERE` condition, or any field explicitly given.

The response will have the following format:

| Field (column) name   | Field Type | Description                                                                       |
| --------------------- | ---------- | --------------------------------------------------------------------------------- |
| `table_name`          | `Text`     | The name of the given table.                                                      |
| `fields`              | `Text`     | The name of the field structure assigned to the given table.                      |
| `id_field`            | `Text`     | The name of the field in the given structure with the unique identifier property. |
| `id_parser`           | `Text`     | The parsing format for the `id_field`, in text format.                            |
| `fixed`               | `Boolean`  | Whether the table is fixed (`true`) or partitioned (`false`).                     |
| `searchable`          | `Boolean`  | Whether the table is searchable through the `GUI` or not.                         |
| `max_query_page_size` | `Integer`  | The maximal amount of records returned in one page during a `SELECT` query.       |

```json
//example hits from the possible reply:
[
  [
    "multi_event",
    "fs-multi_event",
    "id",
    "@@@@yyMMddhhmmssSSS@",
    "@@@@yyMMddhhmmssSSS@",
    false,
    true,
    10000
  ],
  [
    "attachment_data",
    "fs-attachment_data",
    "attachment_id",
    "@@@@yyMMddhhmmssSSS@",
    "@@@@yyMMddhhmmssSSS@",
    true,
    false,
    10
  ]
]
```

You might be only interested in one table, not all. In this case you can add a `WHERE` condition with the `table='{tablename}'` part given.
In this case only one row will be returned, with the information on the given table.

`SELECT * FROM "@gds.config.store.tables" WHERE table='multi_event'`

```json
//example hit from the possible reply:
[
  [
    "multi_event",
    "fs-multi_event",
    "id",
    "@@@@yyMMddhhmmssSSS@",
    "@@@@yyMMddhhmmssSSS@",
    false,
    true,
    10000
  ]
]
```

## Table structure

You can query the structure of a table through an appropriate `SELECT` query as well.

Keep in mind that permission settings can limit the columns you can see (and access) in a table. This means that even if two tables have the same field-structure assigned to them it is possible that a field is accessible in one while not in the other.

| Field (column) name | Field type | Description                                                                                                     |
| ------------------- | ---------- | --------------------------------------------------------------------------------------------------------------- |
| field_name          | `Text`     | The name of the field.                                                                                          |
| field_type          | `Text`     | The type of the field.                                                                                          |
| mime_type           | `Text`     | The mimetype associated with the given field. If not given, will contain empty string (`""`).                   |
| searchable          | `Boolean`  | Boolean value indicating whether the user has search right on the field or not (use it in `WHERE`).             |
| attachment          | `Boolean`  | Whether the field is attachment descriptor. In this case `multi_value` is `true` and `field_type` is `KEYWORD`. |
| multi_value         | `Boolean`  | Whether the field can contain multiple values and not just one.                                                 |
| renewable           | `Boolean`  | If this is an attachment field, this indicates whether the attachment is renewable.                             |


The following query can result in the reply below: `"SELECT * FROM \"@gds.config.store.schema\" WHERE table='multi_event'"`

```json
[
    ["@timestamp", "long", "application/timestamp-data", true, false, false, false],
    ["all_img", "keyword", "image/jpeg", true, true, true, true],
    ["category", "keyword", "ectn-category", true, false, false, false],
    ["event_timestamp", "long", "application/timestamp-data", true, false, false, false],
    ["front_img", "keyword", "image/jpeg", true, true, true, true],
    ["front_img1", "keyword", "image/jpeg", true, true, true, true],
    ["front_nat", "keyword", "nationality", true, false, false, false],
    ["front_plate", "keyword", "licenseplate", true, false, false, false],
    ["id", "keyword", "eventid", true, false, false, false],
    ["lane_id", "integer", "lane", true, false, false, false],
    ["ov_img", "keyword", "image/jpeg", true, true, true, true],
    ["plate_confidence", "integer", "confidence", true, false, false, false],
    ["plate_frame", "keyword", "licenseplate-frame", true, false, false, false],
    ["speed", "integer", "speed-kmh-int", true, false, false, false],
    ["store_timestamp", "long", "application/timestamp-data", true, false, false, false]
]
```
