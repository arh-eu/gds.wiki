This page only describes the status codes. For full information about the ACK messages please visit this page: [[ACK Message Format]].

## Status Codes

Status codes are represented as `integer` values. Current usage covers the range `[200..510]`. Not every value is used, but in the future it is possible that more numbers will have special meanings.

The status code can be associated with 4 other properties: a type (global/partial), a meaning (what does it stand for), an alias (string representation of the code) and a description about its meaning.
The meaning and its alias is usually the same.

| Status code |   Type            |                  Meaning | Description |
| :---------: |   ----            |                  ------- | ----------- |
|     200     |          global   |        all right         | The request was accepted without any problems. Alias: `OK` |
|     201     |          partial  |        created           | The `INSERT` request was created. Alias: `CREATED` |
|     202     |          partial  |      Accepted, performed | The `UPDATE` request was successful. Alias: `ACCEPTED` |
|     304     |  global / partial |      No modification     | On `INSERT` queries the values already exist. On `UPDATE`, no values were updated. Alias: `NOT_ACCEPTABLE` |
|     400     |           global  |      Bad Request         | The request could not be interpreted or it is invalid. Details can be read from the `global exception`. Alias: `BAD_REQUEST` |
|     401     |  global / partial |      Unauthorized        | Access denied. The user is not allowed to log in or the user found in the certification is not the same as the one found in the request. Alias: `UNAUTHORIZED` |
|     403     |          partial  |      Forbidden           | The request is valid but its serving got denied. Alias: `FORBIDDEN` |
|     404     |          global   | Request cannot be served | Necessary data to serve the request is missing from the system. Alias: `NOT_FOUND` |
|     405     |          global   | Request cannot be served | The current operation is not supported by the GDS in this format. Alias: `METHOD_NOT_ALLOWED` |
|     406     |          partial  |      Unexpected error    | Unexpected error happened which makes serving the request impossible - like syntax error in the query. Alias: `NOT_ACCEPTABLE` |
|     408     |          global   |      Timeout             | The request could not be served because it exceeded the allowed time frame. Alias: `TIMEOUT` |
|     409     |          partial  |      Version conflict    | Parts of the request could not be served because there was a version conflict. More information can be found in the data body part. Alias: `CONFLICT` |
|     412     |          global   |      Request failure     | The request could not be served because some parts failed, therefore the request is considered unsuccessful. Alias: `PRECONDITION_FAILED` |
|     417     |          global   |      Request failure     | The request could not be served because some parts failed, therefore the request is considered unsuccessful. Alias: `EXPECTATION_FAILED` |
|     429     |          global   |      Too many requests   | The GDS cannot accept the request because it would exceed its limits. Alias: `TOO_MANY_REQUESTS` |
|     500     |  local / partial  |    Internal server error | Unexpected, internal server error happened. More information about it can be read from the `global_exception` field. Alias: `INTERNAL_SERVER_ERROR` |
|     509     |          global   | Bandwidth limit exceeded | The bandwidth was exceeded therefore the request could not be served. Alias: `BANDWIDTH_LIMIT_EXCEEDED` |
|     510     |          global   | Could not update records | The update was unsuccessful. Alias: `NOT_EXTENDED` |