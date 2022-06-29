## What is it?

GDS stands for _Globessey Data Server_ which provides scalable storage capacity for traffic related records with geo-redundancy and load-balancing. The limitations are set by the underlying storage and hardware - not by the GDS.

## How do I communicate with it?

With our SDKs, you can easily send messages without implementing them at a low-level. So first see if the language you are using can be found in our [[SDK]] collection. If you can't find the right SDK or want to implement your own or use a different language, check the [[Specification]] to help you with the protocol for a low-level implementation. Once your user is registered in the GDS you can start sending (and receiving) messages. 

&#x26A0; The `username` has to be registered in the GDS system by an administrator, with the proper input/output rights and rules defined. The `GDS` and the `Dashboard` apps use different authentication servers, therefore users registered only in one are not visible to the other and vice versa.

### &#x26A0; Please keep in mind, that our data travels in MessagePack format, which can be seen as a compressed JSON. As most of the data here is represented as an array, the incoming binary message will not have named fields to access the elements. However, our SDKs provide easier access to these, with classes and objects representing the data in a manageable way. As different languages use different code-conventions, our SDKs can differ in namings for these classes and fields. Most of these are documented in the source files, making your development easier with your IDE's support. To avoid polluting the Wiki with complete code documentation, only the most necessary classes, methods and fields are included on these pages. The full documentation is attached to the source code.

## FAQ section

The Frequently Asked Questions and their answers can be checked [[here|FAQ]].

If you know how to use it but want to query something about the system, check the [[System queries|System-queries]] page.

* [[Home]]
* [[FAQ]]
* [[SDK]]
* [[Specification]]
	* [[Messages]]
		* [[Message Headers]]
		* [[Message Data]]
		* [[Global Status Codes for ACK messages]]
* [[Function support in SQL|Function-support-in-SQL]]
* [[System queries|System-queries]]
* [[SQL support and restrictions|SQL-support-and-restrictions]]
