Creating your own event listener
-----

You will first need to create an EventListener. Here is an example of how to create one.

> [!NOTE]
> EventListeners are triggered before callbacks are

```java
public class Listener extends EventListener {

    public Listener(Kademlia kademlia){
        super(kademlia);
    }

    @EventHandler(method = "ping", type = MessageType.REQ_TYPE)
    public void onPingRequest(RequestEvent event){
        //THIS WILL ONLY BE TRIGGERED BY PING REQUEST
    }

    @EventHandler
    public void onMessage(Event event){
        //THIS WILL BE TRIGGERED BY ANY MESSAGE - REQ, ERR, RSP & EVERY METHOD
    }
}
```

Registering EventListener
-----

After you have created your class you need Kademlia to recognize your newly created listener. You can do so by registering the message here is an example.
```java
Kademlia kad = new Kademlia();
kad.registerEventListener(Listener.class);
```