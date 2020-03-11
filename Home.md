## What is it?

GDS stands for _Globessey Data Server_ which provides scalable storage capacity for traffic related records with geo-redundancy and load-balancing. The limitations are set by the underlying storage and hardware - not by the GDS.

## How do I communicate with it?

If you want to use the system as a user, you can use its features by sending messages which are embedded into [MessagePack](https://msgpack.org/) packages (they are also on [GitHub](https://github.com/msgpack)). See the [[Specification]] for more details.

We also provide [[Libraries]] in some languages, so you may not need to implement it from scratch.

## What protocol does the GDS use?

You can communicate with the GDS via [WebSocket](https://en.wikipedia.org/wiki/WebSocket) protocol.

## What language do I have to use in my client code?

Since neither WebSocket nor the MessagePack are bound to a specific language, you can use (almost) any language you want! For the exact support check out their site.

We provide you libraries and examples in multiple languages so you will not have to figure out everything from scratch.

## Do I need to install any additional libraries?

The two things you will need are the MessagePack and WebSocket support in your language.
Nothing else is necessary!

## How do I install MessagePack?

This depends on what language you want to use. You can install/use it by `maven` for your `Java` code, set it up via `pip` if you are choosing `Python`, and if your choice is `C#`, it is available through `NuGet`.
For the full list of supported languages check out the [official](https://msgpack.org/) site of MessagePack for more information and install guide(s). For our libraries see the [[Libraries]] section.