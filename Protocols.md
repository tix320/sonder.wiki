For any communication, sonder uses user defined protocols. But of course there are built-in protocols, which will be enough in most cases. [Built-In Protocols](https://github.com/tix320/sonder/wiki/Built-In-Protocols)
### Protocol
 
The protocol is just an implementation of the interface **_com.github.tix320.sonder.api.common.communication.Protocol_**.
```java
public interface Protocol {

	void init(TransferTunnel transferTunnel, EventListener eventListener);

	void handleIncomingTransfer(Transfer transfer) throws IOException;

	void destroy();

	String getName();
}
```

Each incoming or outgoing packets we are call a **_transfer_**, representing by interface **_com.github.tix320.sonder.api.common.communication.Transfer_**. 

* **init** - This method is called on server/client instance start for protocol initialization, **TransferTunnel** is used for sending transfers, **EventListener** described in [Events](https://github.com/tix320/sonder/wiki/Events).
* **handleIncomingTransfer** - handler function for incoming transfers of this protocol.
* **destroy** - This method will be called on server/client instance close or connection lost for some cleanup.
* **getName** - Returns the name of this protocol. Protocol name must be unique in server/client instance scope.


### Transfer Tunnel

This interface is injected in protocol for sending transfers from it. 

```java
public interface TransferTunnel {

	void send(Transfer transfer);
}
```

### Transfer

Transfers are represented by **headers** and **content**.  
Headers - interface **_com.github.tix320.sonder.api.common.communication.Headers_**.  
Content is a byte channel **_com.github.tix320.sonder.api.common.communication.CertainReadableByteChannel_**.  


There are two implementations of transfer, which you can use.
* **ChannelTransfer** - **Headers** + **CertainReadableByteChannel**.
* **StaticTransfer** - **Headers** + **byte[]**.

#### Headers

Headers are used for some **key-value** metadata, for example to specify **_destination client id_**.  
Keys are strings, values one of [Boolean, Number, String]. Other type headers will be dropped.

Headers usage:
```java
Headers headers = Headers.builder()
	.header(Headers.DESTINATION_ID, 15)
	.header("myHeader1", "foo")
	.header("myHeader2", true)
	.build();

headers.getLong(Headers.DESTINATION_ID); // 15
headers.getNonNullLong("any"); // throws RuntimeException
headers.getBoolean("myHeader2"); // true
headers.getNumber("myHeader1"); // throws RuntimeException

```

#### Content (CertainReadableByteChannel)

Content is a any binary data as a channel with known length.

***

_**Important:**_ Protocol must read every incoming transfer content, whether you needed it or not, this is because the content channel is just wrapper over socket channel (to avoid unnecessary copy), so socket channel will be blocked until full content of transfer not been read.

***

```java
public interface CertainReadableByteChannel extends ReadableByteChannel {

	long getContentLength();

	long getRemaining();

	@Ovveride
	int read(ByteBuffer dst) throws IOException;

	byte[] readAll() throws IOException;

	void readRemainingInVain() throws IOException;
}
```

* **getContentLength** - Returns bytes count of channel.
* **getRemaining** - Returns bytes count available in channel at that time.
* **read** - Read bytes to given buffer.
* **readAll** - Read all bytes and return as an array.
* **readRemainingInVain** - Read remaining bytes in vain, and close channel, this can be used to empty channel, whether you need content it or not to free socket channel.

There are several implementations of this channel, which you can use.
* **ReadableByteArrayChannel** - Wrapper of byte array.
* **LimitedReadableByteChannel** - Wrapper of any **java.nio.channels.ReadableByteChannel**.
* **EmptyReadableByteChannel** - Empty channel.