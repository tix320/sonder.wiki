_Sonder is very easy to configure, below are the server and client configurations._
***

### Server configuration

Server is an instance of class **_com.github.tix320.sonder.api.server.SonderServer_**.  
It can be created by builder **_com.github.tix320.sonder.api.server.SonderServerBuilder_**.  

```java
SonderServerBuilder sonderServerBuilder = new SonderServerBuilder(new InetSocketAddress(8888));
```
or
```java
SonderServerBuilder sonderServerBuilder = SonderServer.forAddress(new InetSocketAddress(8888));
```

Methods of builder:  
* workersCoreCount(int count) - specify threds pool's core count for processing connections and packets.
* contentTimeoutDurationFactory(LongFunction<Duration> factory) - timeout factory for incoming packets that will be dropped if the protocol has not had time to process them.
* registerProtocol(ServerSideProtocol protocol) - register some protocol for communication. **Can be called multiple times.**

Example:
```java
ServerSideProtocol protocol = ...; // your protocol or some built-in protocol.

SonderServer sonderServer = SonderServer.forAddress(new InetSocketAddress(8888))
	.contentTimeoutDurationFactory(contentLength -> Duration.ofMillis(contentLength / 100)) // default is hard :)
	.workersCoreCount(15) // defualt is Runtime.getRuntime().availableProcessors();
	.registerProtocol(protocol)
	.build();
```

It remains only to start the server.
```java
sonderServer.start();
```

### Client configuration

Client is an instance of class **_com.github.tix320.sonder.api.client.SonderClient_**.  
It can be created by builder **_com.github.tix320.sonder.api.client.SonderClientBuilder_**.  

```java
SonderClientBuilder sonderClientBuilder = new SonderClientBuilder (new InetSocketAddress("localhost", 8888));
```
or
```java
SonderClientBuilder sonderClientBuilder = SonderClient.forAddress(new InetSocketAddress("localhost", 8888));
```

Methods of builder:  
* contentTimeoutDurationFactory(LongFunction<Duration> factory) - timeout factory for incoming packets that will be dropped if the protocol has not had time to process them.
* registerProtocol(ClientSideProtocol protocol) - register some protocol for communication. **Can be called multiple times.**

Example:
```java
ClientSideProtocol protocol = ...; // your protocol or some built-in protocol.

SonderClient sonderClient = SonderClient.forAddress(new InetSocketAddress("localhost", 8888))
	.contentTimeoutDurationFactory(contentLength -> Duration.ofMillis(contentLength / 100)) // default is hard :)
	.registerProtocol(protocol)
	.build();
```

It remains only to connect to the server.
```java
sonderClient.connect();
```

### Next -> [Events](../wiki/Events)