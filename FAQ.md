### Abbreviations used in this document

 - `app` : The communication is between the GDS and the customer's application(s). The latter will be called *app* in the future.
 - `connection mode` : The GDS can act as a server and a client, just as *apps* can do both. This will be referenced as *connection mode*.

## Table of Contents

 - [Connection](#connection)

# Connection

## Who initiates the (re)connection?

It is always the **client** side that sends the first, `Start Connection (0)` type of message, based on the *connection mode*. Therefore, if the *app* is the client, it is the *apps* responsibility to initiate the (re)connection. Should the *app* be the server, the GDS will be the one that sends the first message.

## What's the difference between the server and the client?

The only difference is who initiates the (re)connection procedure (see above). Once it is usable, both the GDS and the app can send messages to each other.

## What happens when the connection drops for any reason?

If the client wants to establish it again, it should initiate the reconnection.

## How can I receive PUSH messages?

The connection message contains a field for `serve_on_the_same_connection` (*SotSC*). If this is set to `false` (regardless of the connection mode), the app can receive push messages once connected to the GDS, and the GDS can receive them from the app.

&#x26A0; The default value for the `SotSC` flag in the clients is `true`. If you are not receiving PUSH messages, please check if you have created your client with the flag set to `false` (in the builder/constructor). The ACKs you send to the PUSH messages **must** use the same message ID as the PUSH messages otherwise the GDS cannot make the connection between an ACK and the message it has sent previously.

## What else does the `SotSC` flag affect?

If set to `false`, the app and the GDS can communicate and serve requests on any open connection between them regardless of which the original request was sent on.

For example, if the app and the GDS has two active `WebSocket` connection (`A` and `B`), it is possible that a request sent on `A` will be processed, but the response is sent on the `B` connection.

If it is set to `true`, that means any response to the requests sent by the app **must be** served on that same `WebSocket` connection. Thus if the connection drops for any reason, even after reconnecting to the GDS no response will be sent, as the connections will differ. 

Limitations with `SotSC` flag set to `true`:
 - Push messages cannot be received as they usually arrive later, when the original connection is no longer available.
 - Apps can only store attachment IDs for event records (DML messages) if the attachments are sent in the same message.
 - If the connection drops for any reason, any kind of requests previously sent have to be repeated, as they cannot be served anymore.

## Is the connection automatically closed after each request?

**No.** Even though the `WebSocket` protocol is built upon `HTTP`, its main goal is to provide a two-way, continuous communication channel between two parties. The connection is therefore open and alive as long as both the client and the GDS is available and responsive. Because of this, you should not close and recreate the connection after each message to avoid unnecessary network and communication resource usage.

## Ping-Pong messages

As the [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455#section-5.5.2) states, the GDS will regularly send `Ping` messages to the connected clients to check whether the client is still active and responsive. If the client does not reply with a `Pong` message the GDS might drop and close the connection after a predefined timeout.

The [[SDK]]s available are implementing the `Ping-Pong` mechanism so client applications 
do not have to worry about these. However, if you develop your own SDK you should also 
keep *ping-ponging* in mind.

## Why did the GDS closed the connection towards me?

 - The app is trying to send a `Start Connection (0)` message while already having an active and successful connection (positive `Connection ACK (1)` received) on the *current* `WebSocket` channel.
 - The app is sending any, but a `Start Connection (0)` message without a previous successful connection.
 - The app did not reply with a proper `Pong` message to the `Ping` sent by the GDS, therefore the connection is considered unresponsive and is closed.