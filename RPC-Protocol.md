**RPC Protocol** is a built-in protocol allowing transferring any objects serialized as **JSON** in RPC style.  
This means that for each transfer sent you can receive response.  


***
_**NOTE**: For JSON serialization used the Jackson library._ [Github](https://github.com/FasterXML/jackson)

***


The RPC protocol works the same on both, the server side and the client side, so server also can send request to the client and get response.

## Origins and Endpoints

For sending request we need to define interface with methods on each request (we are call it _**origin**_). It can look like this.  
```java
interface MyFirstOrigin {

	void sendString(String s);

	void sendNumbers(int[] arr);
}
```

And to receive and handle requests, we need define on the other side a class with methods for each request (we are call it _**endpoint**_).
```java
class MyFirstEndpoint {

	public void sendString(String s) {
		System.out.println(s);
	}

	public void sendNumbers(int[] arr) {
		System.out.println(Arrays.toString(arr));
	}
}
```

So how the protocol can guess which method and which class will be called?  
We need to define identificators for class and each method (we are call it _**path**_).  
For this is used annotatins _**com.github.tix320.sonder.api.common.rpc.Origin**_ and _**com.github.tix320.sonder.api.common.rpc.Endpoint**_.
```java
@Origin("firstRPC")
interface MyFirstOrigin {

	@Origin("sendString")
	void sendString(String s);
	
	@Origin // you can omit the path, in which case the method name will be taken i.e. "sendNumbers"
	void sendNumbers(int[] arr);
}
```

```java
@Endpoint("firstRPC")
class MyFirstEndpoint {
	
	@Endpoint("sendString")
	public void sendString(String s) {
		System.out.println(s);
	}

	@Endpoint // The same logic here
	public void sendNumbers(int[] arr) {
		System.out.println(Arrays.toString(arr));
	}
}
```

### Response
 
To send response from endpoint just need change the return type:
```java
@Endpoint("sendString")
public int sendString(String s) {
	System.out.println(s);
	return s.length();
}
```

In origin side there is small complexity due the asynchronous communication. Method must return not the exact type of data, but the **MonoObservable** object.
```java
@Origin("sendString")
MonoObservable<Integer> sendString(String s);
```

Complete example:
```java
MyFirstOrigin myOrigin = ...;

myOrigin.sendString("my_first_rpc_call").subscribe(length -> {
		System.out.println(length);
		assert length == 17;
	});
```

### Subscriptions
The protocol also allows subscription to any resource. By invoking some endpoint you will subscribe to stream of objects.  
In that case both sides must annotate method with _**com.github.tix320.sonder.api.common.rpc.Subscription**_ annotation and make return type **_Observable_**.

```java
@Origin
@Subscription
Observable<Integer> subscribeToNews();
```


***


```java
import com.github.tix320.kiwi.api.reactive.publisher.Publisher;

@Endpoint("sendString")
@Subscription
public Observable<Integer> subscribeToNews() {
	Publisher<Integer> publisher = Publisher.simple();

	CompletableFuture.runAsync(() -> {
		for (int i = 0; i < 5; i++) {
			publisher.publish(i);

			try {
				Thread.sleep(1000);
			}
			catch (InterruptedException e) {
				throw new IllegalStateException(e);
			}
		}
		publisher.complete();
	});

	return publisher.asObservable();
}
```

Usage:
```java
MyFirstOrigin myOrigin = ...;

myOrigin.subscribeToNews().subscribe(number -> {
		System.out.println(number );
	});
// Output 1 , 2, 3, 4, 5 with 1sec interval
```

### Extra parameters
In RPC protocol to send request to certain client, you need specify clientId in method call, adding parameter with type **long** and annotate it with **@ClientId**.
```java
@Origin
MonoObservable<Integer> sendString(String s, @ClientId long clientId);
```
***
_**NOTE**:_ On the server side, origin method's **clientId** parameter is required for obvious reasons.

***

In endpoints you can inject source clientId similary.
```java
@Endpoint
public int sendString(String s, @ClientId long sourceClientId) {
	System.out.printf("Received from %s: %s", sourceClientId, s);
	return s.length();
}
```

The @ClientId parameter is not part of transfer content in both cases, so we are call it **extra paramter**.  
You can define your own custom extra parameters by implementing interfaces _**com.github.tix320.sonder.api.common.rpc.extra.OriginExtraArgExtractor**_ and _**com.github.tix320.sonder.api.common.rpc.extra.EndpointExtraArgInjector**_ for origins and endpoints respectievly.  
Below is implementation of **ClientId** extra param for endpoint:
```java
import java.lang.reflect.Method;

import com.github.tix320.sonder.api.common.communication.Headers;
import com.github.tix320.sonder.api.common.rpc.extra.ClientID;
import com.github.tix320.sonder.api.common.rpc.extra.EndpointExtraArgInjector;
import com.github.tix320.sonder.api.common.rpc.extra.ExtraParamDefinition;

public final class EndpointClientIdInjector implements EndpointExtraArgInjector<ClientID, Long> {

	@Override
	public ExtraParamDefinition<ClientID, Long> getParamDefinition() {
		return new ExtraParamDefinition<>(ClientID.class, long.class, false);
	}

	@Override
	public Long extract(Method method, ClientID annotation, Headers headers) {
		return headers.getNonNullLong(Headers.SOURCE_ID);
	}
}
```