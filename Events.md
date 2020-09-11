After that you are created client or server instance, you can listen some events.
Events can be fired from core section or from custom protocols.    

For subscribing to events there are method **onEvent(Class<T> eventClass)** in **SonderClient** and **SonderServer**.  
Each event type is represented by some _class_ . So to listen event, you need to specify the class.  
The method returns **_Observable_** for handling events. If you familiar with reactive programming (e.g. RxJava), that's it.  


### Client side events

There are two core events related to connection establishment and closing, **ConnectionEstablishedEvent** and **ConnectionClosedEvent** respectively.

```java
SonderClient sonderClient = ...;

sonderClient.onEvent(ConnectionEstablishedEvent.class).subscribe(event-> {
	System.out.println("Connected to server");
});

sonderClient.onEvent(ConnectionClosedEvent.class).subscribe(event-> {
	System.out.println("Disconnected from server");
});
```

### Server side events

There are two core events related to client connection establishment and closing, **NewClientConnectionEvent** and **ClientConnectionClosedEvent** respectively.  
Events are also contain the id of client.

```java
SonderServer sonderServer = ...;

sonderServer.onEvent(NewClientConnectionEvent.class).subscribe(event -> {
	System.out.printf("Client %s connected", event.getClientId());
});

sonderServer.onEvent(ClientConnectionClosedEvent.class).subscribe(event -> {
	System.out.printf("Client %s disconnected", event.getClientId());
});
```
