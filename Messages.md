## Message structure

Messages are sent via [MessagePack](https://msgpack.org/) packages (there is also a [GitHub link](https://github.com/msgpack) for MessagePack). Messages can be broke down to two big parts: _headers_ and _data_. Headers contain all information required to identify and process the requests properly, while the data contains the information itself.

Both the received and sent messages by the GDS are in these formats.

More about the headers can be found here: [[Message Headers]].

If you want to check the data, go here: [[Message Data]].
