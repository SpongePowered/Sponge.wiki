## SpongeCommon Mixins

### Flippin Mixins... What the heck are those?

I'm glad you asked! It's a bit of tech that we've developed and you can read a lot about Mixins on the [Mixin wiki].

### Wow... Ok, so now what? How does `SpongeCommon` make use of these things?

Well, we kinda take pride in our incredible implementation to say that we try to *implement all of our API interfaces onto Vanilla constructs*. This means that an `org.spongepowered.api.entity.Entity` object will be the same object as a `net.minecraft.entity.Entity` object! There's a bit to how we go about naming these things though, so keep reading.

## Sponge Implementation Policy

**Preamble**

In the past, Sponge had no distinct structural policy beyond a couple of followed "rules" when adding new mixins/interfaces to the various projects. One of these rules, IMixin-style interfaces, served us well and is followed by many projects out there but leads to hard to maintain code when it isn't clear where things are coming and going. Likewise prefixing or lack there of on Mixins and their injectors/redirectors/etc makes for hard to decipher logs of exactly where problems are at and, on a more alarming level, general comprehension of the codebase. After discussion and coming to terms with this, gabizou and Zidane have decided to iron this out with a policy once and for all.

## **Mixins**
Mixins "mix" Sponge logic into Minecraft (or other) classes.

**Rules**

 - Mixin class names should be prefixed with the Mixin target's name then the word "Mixin" followed by an underscore and finally the Mixin config's name.
	 - Only one config is exempt from this and that is mixins originating from the `core` config in SpongeCommon as that is the baseline for the entire Sponge implementation.
		  - Based on this exemption, if you are mixing into `Chunk` from SpongeCommon **core**, the mixin would be `ChunkMixin`.
		  - Based on this exemption, if you are mixing into `Chunk` from SpongeForge **forge**, the bridge would be `ChunkMixin_Forge`.
 - For multi-target mixins, names should be prefixed with the most relevant name then the word "Mixin" followed by an underscore and finally the Mixin config's name.
	 - Only one config is exempt from this and that is mixins originating from the **core** config in SpongeCommon as that is the baseline for the entire Sponge implementation.
		  - Based on this exemption, if you are mixing into `Entity` and `TileEntity` to implement `DataHolder` from SpongeCommon **forge**, the mixin would be `DataHolderMixin`.
		  - Based on this exemption, if you are mixing into `Entity` and `TileEntity` to implement `DataHolder` from SpongeForge **core**, the mixin would be `DataHolderMixin_Forge`.
 
## **Bridges**
Bridges bridge the gap between Minecraft classes (ex. `Chunk`) and the Sponge implemented code via Mixins (ex. `MixinChunk`). There are many times where we need to call methods to perform logic off of those classes and can do so via these distinct interfaces. Replaces legacy IMixin intefaces (ex. `IMixinChunk`).

**Rules**

 - Bridge class names should be prefixed with the Mixin's target name then the word "Bridge" followed by an underscore and finally the Mixin config's name.
	 - Only one config is exempt from this and that is bridges originating from the **core** config in SpongeCommon as that is the baseline for the entire Sponge implementation.
		- Based on this exemption, if you are mixing into `Chunk` from SpongeCommon **core**, the bridge would be `ChunkBridge`.
		- Based on this exemption, if you are mixing into `Chunk` from SpongeForge **forge**, the bridge would be `ChunkBridge_Forge`.
 - For multi-target bridges, names should be prefixed the most relevant name then the word "Bridge" followed by an underscore and finally the Mixin config's name.
 	 - Only one config is exempt from this and that is bridges originating from the **core** config in SpongeCommon as that is the baseline for the entire Sponge implementation.
		- Based on this exemption, if you are mixing into `Entity` and `TileEntity` to implement Creator tracking in SpongeCommon **core**, the bridge would be `OwnershipTrackableBridge`.
		- Based on this exemption, if you are mixing into `Entity` and `TileEntity` to implement Creator tracking in SpongeForge **forge**, the bridge would be `OwnershipTrackableBridge_Forge`.
 - Bridge method names should be prefixed with the Mixin config's name followed by the word "bridge" followed by an additional `$`.
	 - Only one config is exempt from this and that is bridges originating from the **core** config in SpongeCommon as that is the baseline for the entire Sponge implementation.
		- Based on this exemption, `setTransform` in `EntityBridge` from SpongeCommon **core** would be named `bridge$setTransform`.
		- Based on this exemption, `setTransform` in `EntityBridge` from SpongeForge **forge** would be named `forgeBridge$setTransform`.
 - Bridges are not allowed to extend from other Bridges, even if the Bridge is effectively a subclass of another Bridge (ex. `ChunkBridge_Forge` is effectively a child of `ChunkBridge`)
	 - The reasoning for this is to prevent potential corner cases where a developer inadvertently performs a cast on code that will not exist on the platform currently running it.
		- For example, casting `ChunkProviderClient` to `ChunkProviderServerBridge` simply to call a method inherited from `ChunkProviderBridge`.	 

## **Injections**
Injections "inject" Sponge logic into classes at explictly defined targets.

**Rules**

 - Injection method names should be prefixed with the Mixin config's name followed by an appropriate method name for the context.
 	 - Only one config is exempt from this and that is injections originating from the **core** config in SpongeCommon as that is the baseline for the entire Sponge implementation. Instead we make this **impl**.
	   - Based on this exemption, an injection into `onUpdate` of `Entity` in `EntityMixin` in SpongeCommon **core** would be named `impl$onUpdate`.
	   - Based on this exemption, an injection into `onUpdate` of `Entity` in `EntityMixin` in SpongeForge **forge** would be named `forge$onUpdate`.
[Mixin wiki]:https://github.com/SpongePowered/Mixin/wiki