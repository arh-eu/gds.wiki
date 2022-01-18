In this section, you can read about the specification details. It includes the message structure, fields, data types, etc.
This can help implement the messages, but we provide [SDK](https://github.com/arh-eu/gds/wiki/SDK)s in some languages. So check it first.

The specification for the message format can be read [[here|Messages]].

<hr/>

The GDS is communicating via WebSocket protocol. The connection, however can be closed without any additional feedback if any of the followings happen:

- The user is trying to send a `Start Connection (0)` message while already having an active and successful connection (positive `Connection ACK (1)` received.) on the current WebSocket channel.

- The user is sending any, but a `Start Connection (0)` message without a previous successful connection.


It is allowed for the same user to log in simultaneously on multiple WebSocket channels with the same username. This, however, can lead to responses being sent on a different connection than the original request was sent. To configure this, see the `serve_on_the_same_connection` field in the [Start Connection](https://github.com/arh-eu/gds/wiki/Message-Data#Start-Connection---Data-Type-0) message.