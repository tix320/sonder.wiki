After that you are created client or server instance, you can listen some events. 

For subscribing to events interface _**com.github.tix320.sonder.api.common.event.EventListener**_ is used.  
```java
public interface EventListener {

	<T extends SonderEvent> Observable<T> on(Class<T> clazz);
}
```

 
Each event type is represented by some _class_ subtype of _**com.github.tix320.sonder.api.common.event.SonderEvent**_.  
You can use **EventListener** to listen any event by specifing the type.  
The method returns **_Observable_** for handling events. If you familiar with reactive programming (e.g. RxJava), that's it.  

For every client/server instance there are **EventListener**, which you can get via method **getEventListener()** in **SonderClient** and **SonderServer**. 

### Client side events

There are two events related to connection establishment and closing, **ConnectionEstablishedEvent** and **ConnectionClosedEvent** respectively.

```java
SonderClient sonderClient = ...;

sonderClient.getEventListener().on(ConnectionEstablishedEvent.class).subscribe(connectionEstablishedEvent -> {
	System.out.println("Connected to server");
});


sonderClient.getEventListener().on(ConnectionClosedEvent.class).subscribe(connectionEstablishedEvent -> {
	System.out.println("Disconnected from server");
});
```

### Server side events

There are two events related to client connection establishment and closing, **NewClientConnectionEvent** and **ClientConnectionClosedEvent** respectively.  
Events are also contain the id of client.

```java
SonderServer sonderServer = ...;

sonderServer.getEventListener().on(NewClientConnectionEvent.class).subscribe(event -> {
	System.out.printf("Client %s connected", event.getClientId());
});

sonderServer.getEventListener().on(ClientConnectionClosedEvent.class).subscribe(event -> {
	System.out.printf("Client %s disconnected", event.getClientId());
});
```

### Next -> [Protocols](../wiki/Protocols)