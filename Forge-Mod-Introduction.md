# Introduction to Forge mods
This page contains a basic introduction into the key concepts required for understanding Forge mods.

## How you can modify Minecraft.

Forge mods are driven by events. 
These get posted whenever a certain part of the vanilla game code is executed. 
In your mod you can listen for these events to perform an action whenever the event you are listening for occurs.
In code this looks like the following:
```kotlin
    @SubscribeEvent
    fun onWorldLoad(event: WorldEvent.Unload) {
        // This code will be run when the world gets unloaded
    }
```
Here the annotations `@SubscribeEvent` marks that the method is listening for events and the argument type `WorldEvent.Unload` specifies for which type of event you are listening.
<br>
For this to work you need to register instances of classes in which you listen to these events to the Forge Event Bus.
This can be done with:
```kotlin
MinecraftForge.EVENT_BUS.register(InstanceOfYourClass)
```