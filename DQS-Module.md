## What does this module do?

The DQS Module is in charge of handling the `SELECT` type of queries in the GDS System.

## What kind of messages can I send to the DQS?

DQS can process two types of requests: `Query request (10)` and `Next Query Page request (12)` (see [[Messages]]).

### Query request (10)

When you want to query from a table, you have to create a `SELECT * FROM table` query, create the appropriate message and send it to the GDS as a `Query request (10)` message. The DQS will receive your message, parse your query, and ask the store module to get your data from the database. This might contain so many rows that it cannot be displayed in one "page" - just like how your favorite search engine will not display _all_ results in one big page. Instead, the first page will be filled with the results, and you will be informed that other pages are still available.

### Next Query Page request (12)

If your query has more pages available you should not resend your request by sending the same query message again - because this would _restart_ your query instead of _continuing_ it. What you want to do is send a `Next Query page request (12)` kind of message - where you can specify which `SELECT` were you running last time that you wish to continue from where you left off.

### Special queries:

Users

## What kind of messages does the DQS send me?

DQS can only send `Query request ACK (11)` messages. Both the `Query request (10)` and the `Next Query Page request (12)` will be answered the same way - by creating a reply message containing the data of your request and information about whether your request can be continued.