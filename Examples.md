Creating your first project
-----

This will allow you to join an already running Kademlia Node
```java
Kademlia kad = new Kademlia();
kad.join(6881, InetAddress.getByName("HOSENAME"), 6881);
```

This will allow you to become a genesis for a network.
```java
Kademlia kad = new Kademlia();
kad.bind(6881);
```

Node Information
-----
Here is how you can get node information from Kademlia

```java
kad.getRoutingTable().getDerivedUID(); //GETS DERIVED UID
kad.getRoutingTable().getConsensusExternalAddress(); //GETS THE ADDRESS BASED ON WHAT OTHER NODES RESPOND WITH (COULD BE LOCAL IF ALL NODES RESPOND WITH LOCAL IP)
```

UPnP port forwarding
```java
kad.getUPnP().forward(6881);
```

Secure UID Requirement
-----
Requiring Secure UID. By default Secure UID is set to true.

```java
kad.getRoutingTable().setSecureOnly(false); //DISABLES SECURE UID REQUIREMENT
```

Bogon Packet Checks
-----
For local networks and testing make sure to enable Bogon.

```java
kad.getServer().setAllowBogon(true); //ALLOWS BOGON PACKET SENDING AND RECEIVING
```

Sending Message
-----
Here is an example of how to send a request.

```java
PingRequest request = new PingRequest();
request.setUID(kademlia.getRoutingTable().getDerivedUID()); //OPTIONAL - IN MOST CASES THE SERVER WILL SET THIS
request.setDestination(/*InetSocketAddress*/);

RequestEvent event = new RequestEvent(request); //YOU CAN PASS NODE AS SECOND ARGUMENT WITH REQUESTS
//CALLBACK IS NOT REQUIRED
event.setResponseCallback(new ResponseCallback(){
    @Override
    public void onResponse(ResponseEvent event){
    }

    @Override
    public void onErrorResponse(ErrorResponseEvent event){
    }

    @Override
    public void onStalled(StalledEvent event){
    }
});

try{
    kad.getServer().send(event);
}catch(IOException e){
    e.printStackTrace();
}
```