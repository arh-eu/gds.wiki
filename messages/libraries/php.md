## Installation

...

## Examples

### Create the Gateway

A Gateway object acts as a websocket gateway between application and a remote GDS instance. To create this Gateway object first, you need to specify your connection details:

$connectionInfo = new \App\Gds\ConnectionInfo(
        "ws://user@127.0.0.1:8080/websocket",
        \App\Gds\Message\FragmentationInfo::noFragmentation(),
        true,
        false,
        null,
        null);