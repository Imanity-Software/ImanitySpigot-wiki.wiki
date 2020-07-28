This section will place all api usage documentation of the spigot
And with some explain comments.

Index:
* [PacketHandler](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#packethandler)
* [MovementHandler](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#movementhandler)
* [AIHandler](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#aihandler)
* [Events](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#events)
  * [ArmorEvent](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#armorevent)
  * [PlayerAttackEvent](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#playerattackevent)
  * [ReachEvent](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#reachevent)
  * [PacketCustomPayloadEvent](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#packetcustompayloadevent)
  * [PlayerPearlRefundEvent](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#playerpearlrefundevent)
  * [PotionEffectEvent](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#potioneffectevent)
  * [EnderpearlLandEvent](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#enderpearllandevent)
  * [EntityStackEvent](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#entitystackevent)
  * [TabCompleteEvent](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#tabcompleteevent)
* [Extended API Methods](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#extended-api-methods)
  * [World](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#world)
  * [Entity](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#entity)
  * [Player](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#player)
  * [Server](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#server)
* [Properties](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#properties)
* [Knockback](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#knockback)
  * [Knockback Profile](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#profiles)
  * [Knockback Module](https://github.com/Imanity-Software/ImanitySpigot/wiki/Developer-API#modules)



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


***

# Events



### ArmorEvent



* spg.lgdev.events.ArmorEquipEvent

  The event that will execute when player equip the armor

  `Player getPlayer()`

  `ArmorType getArmorType()`

  `ItemStack getPrevious()`

  `ItemStack getNewArmor()`

* spg.lgdev.events.ArmorRemoveEvent

  The event that will execute when player unequip the armor

  `Player getPlayer()`

  `ArmorType getArmorType()`

  `ItemStack getPrevious()`

### PlayerAttackEvent

* spg.lgdev.events.PlayerAttackEvent

  The event that will execute when player trying to attack (used for anticheat mostly)

  `Player getPlayer()`

### ReachEvent

* spg.lgdev.events.ReachEvent

  The event that will execute when player trying to attack and including how far the player reach to the target (used for anticheat mostly)

  `EntityPlayer getPlayer()`

  `double getDistance()`

  `double getDistanceSqrt()`

### PacketCustomPayloadEvent

* spg.lgdev.events.PacketCustomPayloadEvent

  The event that will execute when player sent custom payload to the server (used for anticheat mostly)

  `CraftPlayer getPlayer()`

  `PacketPlayInCustomPayload getPayload()`

  `String getName()`

### PlayerPearlRefundEvent

* org.bukkit.event.player.PlayerPearlRefundEvent

  The event that will execute when pearl refunds to the player

  Cancellable

  `Player getPlayer()`

  `ItemStack getItemStack()`

### PotionEffectEvent

* org.bukkit.event.entity.PotionEffectAddEvent

  The event that will be execute when adding effect to a living entity

  Cancellable

  `LivingEntity getEntity()`

  `PotionEffect getEffect()`

  `PotionEffectAddEvent.EffectCause getCause()`

* org.bukkit.event.entity.PotionEffectRemoveEvent

  The event that will be execute when adding effect to a living entity

  Cancellable

  `LivingEntity getEntity()`

  `PotionEffect getEffect()`

* org.bukkit.event.entity.PotionEffectExpireEvent

  The event that will be execute when adding effect to a living entity

  Cancellable

  `LivingEntity getEntity()`

  `PotionEffect getEffect()`

  `int getDuration()`

  `void setDuration(int duration)`

### EnderpearlLandEvent

* org.bukkit.event.entity.EnderpearlLandEvent

  The event that will be execute when an enderpearl land to a place

  Cancellable

  `EnderPearl getEntity()`

  `EnderpearlLandEvent.Reason getReason()`

  `Entity getHit()`

### EntityStackEvent

* spg.lgdev.events.EntityStackEvent

  The event that will be execute when mob stacker triggered

  Cancellable

  `Entity getEntity()`

  `Entity getStacker()`

### TabCompleteEvent

* org.bukkit.event.server.TabCompleteEvent

  The event that will be execute when command tab complete

  Cancellable

  `CommandSender getSender()`

  `String getBuffer()`

  `List<String> getCompletions()`

  `boolean isCommand()`

  `org.bukkit.Location getLocation()`

  `setCompletions(List<String> completions)`

***

# Extended API Methods

### World

`Class: org.bukkit.World`

`CompletableFuture<Block> getBlockAtAsync(Location location)` get block without forcing chunk loading and doing in world thread

### Entity

`Class: org.bukkit.entity.Entity`

`boolean isStacked()` check if the entity is stacked (MobStacker)

`boolean canStack()` check if the entity is stackable (MobStacker)

`int getStackAmount()` get the stack amount of the entity (MobStacker)

`void setStackAmount(int amount)` set stack amount of the entity (MobStacker)

### Player

`Class: org.bukkit.entity.Player`

`void hidePlayer(Player target, boolean hideInTab)` hide player but you can chose to not hide in tablis

`Knockback getKnockback()` get knockback profile of the player

`void setKnockback(Knockback knockback)` set knockback profile to the player

`double getReachDistance()` get reach distance of the player

`void setReachDistance(double reachDistance)` set reach distance to the player

`boolean isCanPickupExperience()` check if the player is allowed to pickup experience orb

`void setCanPickupExperience(boolean can)` set the player is allowed to pickup experience orb or not

`int spigot().getPing()` get ping of the player


### Server

`Class: org.bukkit.Server`

`Properties getProperties()`

`void setBiomeBase(final Biome from, final Biome to, final int plus)`

`boolean isPrimaryThread(boolean includingWorlds)`

`boolean isWorldThread()`


***


## Properties

It is used to editing server properties while server is on

Get from: Server.getProperties()

`Class: spg.lgdev.Properties`

`void setServerProperty(ServerProperty property, Object value)`

`void savePropertiesFile()`


***



# Knockback

There is a class that sort all profiles and modules of knockback

`Class: spg.lgdev.knockback.KnockbackHandler`

Get from `iSpigot.INSTANCE.getKnockbackHandler()`

All methods below can be called from this class.

### Profiles

* Get profile

  `Knockback getKnockbackProfile(String profileName)`

* Register profile

  `void registerProfile(Knockback knockback)`

* Unregister profile

  `void unregisterProfile(Knockback knockback)`

* Set default profile

  `void setDefaultKnockback(Knockback knockback)`

### Modules

* Get module

  `Class<? extends Knockback> getModule(String name)`

* Register module

  `void registerModule(String name, Class<? extends Knockback> module)`

* Unregister module

  `void unregisterModule(String name)`