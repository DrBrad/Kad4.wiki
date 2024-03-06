Creating your own message type
-----

You will first need to create a request type and a response type, unless you are making an error message in which case you only need to create the error message. Here is an example of how to create a message.

> [!NOTE]
> We recommend you set the method as all lowercase string as ping and find_node are already set this way. This is a case sensative protocol.

```java
@Message(method = "name", type = MessageType.REQ_MSG)
public class Name extends MethodMessageBase {

    public Name(byte[] tid){
        super(tid);
    }

    @Override
    public BencodeObject encode(){
        BencodeObject ben = super.encode();
        //ENCODE ANY VARIABLES FROM CLASS TO ben
        return ben;
    }

    @Override
    public void decode(BencodeObject ben){
        super.decode(ben);
        //SET VARIABLES IN CLASS FROM THE ben
    }
}
```

Registering Message
-----

After you have created your class you need Kademlia to recognize your newly created message. You can do so by registering the message here is an example.
```java
Kademlia kad = new Kademlia();
kad.registerMessage(Name.class);
```