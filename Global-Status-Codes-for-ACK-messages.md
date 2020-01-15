This page only describes the status codes. For full information about the ACK messages please visit this page: [[ACK Message format]].

## Status Codes

Status codes are represented as `integer` values. Current usage covers the range `[200..510]`. Not every value is used, but in the future it is possible that more numbers will have special meanings.

The status code can be associated with 4 other properties: a type (global/partial), a meaning (what does it stand for), an alias (string representation of the code) and a description about its meaning.
The meaning and its alias is usually the same.

| Status code | Type | Meaning | Alias | Description |
| :---------: | ---- | ------- | :---- | ----------- |
|     200     |global| all right |   OK  | The request was accepted without any problems. |
|     201     |partial| created | CREATED | The `INSERT` request was created. |
|     202     |partial| Accepted, performed | ACCEPTED |  The `UPDATE` request was successful.  |
|     304     | global/partial| No modification | NOT_ACCEPTABLE| On `INSERT` queries the values already exist. On `UPDATE`, no values were updated. |
|     400     | global  | Bad Request | BAD_REQUEST | The request could not be interpreted or it is invalid. Details can be read from the `global exception`. |
|    401     | global/partial  | Unauthorized | UNAUTHORIZED | Access denied. The user is not allowed to log in or the user found in the certification is not the same as the one found in the request. |
|    403     | partial | Forbidden | FORBIDDEN | The request is valid but its serving got denied. |
|   404      | global | Request cannot be served. | NOT_FOUND | Necessary data to serve the request is missing from the system. |
|    406     | partial | Unexpected error | NOT_ACCEPTABLE | Unexpected error happened which makes serving the request impossible - like syntax error in the query. |
|    408     | global | Timeout | TIMEOUT | The request could not be served because it exceeded the allowed time frame. |
|    409     | partial | Version conflict | CONFLICT | Parts of the request could not be served because there was a version conflict. More information can be found in the data body part.  |
|    412     | global | Request failure | PRECONDITION_FAILED | The request could not be served because some parts failed, therefore the request is considered unsuccessful.  |
|    429     | global | Too many requests | TOO_MANY_REQUESTS | The GDS cannot accept the request because it would exceed its limits. |
|    500     | global/partial | Internal error| INTERNAL_SERVER_ERROR | Unexpected, internal server error happened. More information about it can be read from the `global_exception` field.  |
|    509     | global | Bandwidth limit exceeded | BANDWIDTH_LIMIT_EXCEEDED | The bandwidth was exceeded therefore the request could not be served.  |
|    510     | global | Could not update records | NOT_EXTENDED  | The update was unsuccessful. |