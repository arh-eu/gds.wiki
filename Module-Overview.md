## What are these?

GDS is made up from modules. Each module can work independently on its own or have dependencies on other modules.
Every module can send and receive messages to/from other modules.

## What do they do?

Each module has its own purpose, covering a unique functionality in the GDS System. Fe. the _store_ is responsible for communicating with the underlying database API, the _DQS_ is in charge of validating and handling `SELECT` queries, the _config_ module's responsibility is handling the config files, the _ERS_ is processing the incoming `INSERT` or `UPDATE` requests, etc.

## How do I use them?

Users do not have to worry about specifying the right module they want to communicate with, because the format and structure of the messages they send are bound to the modules internally.

Every message sent by the users are received by the _gate_ module. If the message format is appropriate, it's forwarded to the right module to be processed, then the reply is sent back to the gate which will forward it back to the sender.

## Modules in the GDS <!-- to be expanded -->
* [[Gate Module]]
* [[ERS Module]]
* [[DQS Module]]