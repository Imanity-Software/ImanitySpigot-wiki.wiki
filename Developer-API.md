This section will place all api usage documentation of the spigot
And with some explain comments.

Index:
* [PacketHandler](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#packethandler)
* [MovementHandler](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#movementhandler)
* [AIHandler](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#aihandler)



***

## PacketHandler

PacketHandler is the thing to control packets.
To make everything easier without any plugin and doing any reflection.


`Class Interface: spg.lgdev.handler.PacketHandler`

`void handleReceivedPacket(PlayerConnection connection, Packet packet)`

`void handleSentPacket(PlayerConnection connection, Packet packet)`

`boolean handleSentPacketCancellable(PlayerConnection connection, Packet packet)` (Optional)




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

`Class: spg.lgdev.handler.MovementHandler`

`void handleUpdateLocation(Player player, Location to, Location from, PacketPlayInFlying packet)`

`void handleUpdateRotation(Player player, Location to, Location from, PacketPlayInFlying packet)`

```java
import net.minecraft.server.v1_8_R3.PacketPlayInFlying;
import org.bukkit.Location;
import org.bukkit.entity.Player;
import spg.lgdev.handler.MovementHandler;

public class ExampleMovementHandler implements MovementHandler {

    @Override
    public void handleUpdateLocation(Player player, Location to, Location from, PacketPlayInFlying packet) {
        if (from.getBlockX() == to.getBlockX()
                && from.getBlockY() == to.getBlockY()
                && from.getBlockZ() == from.getBlockZ()) {
            return;
        }

        player.teleport(from);
        player.sendMessage("Don't try to move!");
    }

    @Override
    public void handleUpdateRotation(Player player, Location to, Location from, PacketPlayInFlying packet) {

    }
}
```



***

## AIHandler

AIHandler is the thing to control entities AI

You can decide inject the ai to the entity or not.

`Class: spg.lgdev.handler.AIHandler`

`boolean insertAI(Entity entity)` return false will not insert ai

`boolean insertPathFinderGoal(Entity entity, PathfinderGoal pathfinderGoal)` return false will not insert specific path finder ai

```java
import net.minecraft.server.v1_8_R3.Entity;
import net.minecraft.server.v1_8_R3.EntityCreeper;
import net.minecraft.server.v1_8_R3.EntityEnderman;
import net.minecraft.server.v1_8_R3.PathfinderGoal;
import spg.lgdev.handler.AIHandler;

public class ExampleAIHandler implements AIHandler {
    
    @Override
    public boolean insertAI(Entity entity) {
        if (entity instanceof EntityCreeper || entity instanceof EntityEnderman) {
            return false;
        }
        return true;
    }

    @Override
    public boolean insertPathFinderGoal(Entity entity, PathfinderGoal pathfinderGoal) {
        if (entity instanceof EntityCreeper || entity instanceof EntityEnderman) {
            return false;
        }
        return true;
    }
}
```