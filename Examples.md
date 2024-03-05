Creating your first project.
Below is an example of how you might create a Kademlia Node.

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