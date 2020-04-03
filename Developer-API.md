This section will place all api usage documentation of the spigot
And with some explain comments.

Index:
* [PacketHandler](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#packethandler)
* [MovementHandler](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#movementhandler)



***

## PacketHandler

PacketHandler is the thing to control packets.
To make everything easier without any plugin and doing any reflection.

Class: spg.lgdev.handler.PacketHandler

```java
public class ExamplePacketHandler implements PacketHandler {

    @Override
    public void handleReceivedPacket(PlayerConnection connection, Packet packet) {
        //The method to listen received packets
    }

    @Override
    public void handleSentPacket(PlayerConnection connection, Packet packet) {
        //The method to listen sent packets
    }

    @Override
    public boolean handleSentPacketCancellable(PlayerConnection connection, Packet packet) {
        return true; //The same as handleReceivedPacket, but this one is cancellable, return true or false
    }
}
```



***


## MovementHandler

MovementHandler is the thing to control player movements

It is way better from bukkit PlayerMovement due to performance

I would recommend to use this and disable PlayerMoveEvent if you can switch.