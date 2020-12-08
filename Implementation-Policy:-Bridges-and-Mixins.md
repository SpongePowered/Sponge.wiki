# Preamble
In the past, Sponge had no distinct structural policy beyond a couple of followed "rules" when adding new mixins/interfaces to the various projects. One of these rules, `IMixin`-style interfaces, served us well and is followed by many projects out there but leads to hard-to-maintain code when it isn't clear where things are coming  from and going to. Likewise prefixing or lack thereof in several Mixins and their injectors/redirectors/etc makes for hard to decipher logs of exactly where problems are at and, on a more alarming level, general comprehension of the codebase. After discussion and coming to terms with this, [@gabizou](https://github.com/gabizou) and [@Zidane](https://github.com/Zidane) have decided to iron this out with a policy once and for all.

# Packages

## Rules
- Package root for `Mixin` **config** trees should be `mixin`.
  - [`SpongeCommon`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin) (`org.spongepowered.common.mixin`).
  - [`SpongeForge`](https://github.com/SpongePowered/SpongeForge/tree/stable-7/src/main/java/org/spongepowered/mod/mixin) (`org.spongepowered.mod.mixin`).
  - [`SpongeVanilla`](https://github.com/SpongePowered/SpongeVanilla/tree/stable-7/src/main/java/org/spongepowered/server/mixin) (`org.spongepowered.server.mixin`).
- Package trees for mixins should begin with the `Mixin` **config**`s name.
  - [`SpongeCommon`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) (`org.spongepowered.common.mixin.core`).
  - [`SpongeForge`](https://github.com/SpongePowered/SpongeForge/tree/stable-7/src/main/java/org/spongepowered/mod/mixin/core) (`org.spongepowered.mod.mixin.core`).
  - [`SpongeVanilla`](https://github.com/SpongePowered/SpongeVanilla/tree/stable-7/src/main/java/org/spongepowered/server/mixin/core) (`org.spongepowered.server.mixin.core`).
- Package branches should follow their target's package structure 1:1.
  - Branches starting with `com`, `net`, or other widely used top-level domains as well as `net.minecraft` are exempted and should be omitted.
    - Based on this exemption, if you are mixing into `net.minecraft.world.chunk.Chunk` from [**core**](https://github.com/SpongePowered/SpongeCommon/blob/stable-7/src/main/resources/mixins.common.core.json#L4), the mixin would be located in `org.spongepowered.common.mixin.core.world.chunk`.
- For multi-target mixins<sup>[1](https://github.com/SpongePowered/Mixin/wiki/About-Hierarchy-Validation-in-Mixins#mixin-inheritance)</sup>, it is at the discretion of the team on the most applicable spot to place the mixin.

# Mixins

## Rules

 - `Mixin` class names should be *prefixed* with the Mixin **target**'s name then the word `Mixin` followed by `_` and finally the Mixin **config's** name.
   - Only one config is exempt from this and that is mixins originating from the [`core`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) config in [*SpongeCommon*](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/resources/mixins.common.core.json#L4) as that is the baseline for the entire Sponge implementation.
      - Based on this exemption, if you are mixing into `net.minecraft.world.chunk.Chunk` from [**core**](https://github.com/SpongePowered/SpongeCommon/blob/stable-7/src/main/resources/mixins.common.core.json#L4), the mixin would be named `ChunkMixin`.
      - Based on this exemption, if you are mixing into `Chunk` from [**forge**](https://github.com/SpongePowered/SpongeForge/blob/75edb2e7d87ad2a535eebb2ea2bac7fddea9afc9/src/main/resources/mixins.forge.core.json#L4), the mixin would be named `ChunkMixin_Forge`.
 - For multi-target mixins<sup>[1](https://github.com/SpongePowered/Mixin/wiki/About-Hierarchy-Validation-in-Mixins#mixin-inheritance)</sup>, names should be prefixed with the most relevant name then the word `Mixin` followed by `_` and finally the Mixin **config**'s name.
   - Only one config is exempt from this and that is mixins originating from the [`core`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) config in [*SpongeCommon*](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/resources/mixins.common.core.json#L4) as that is the baseline for the entire Sponge implementation.
     - Based on this exemption, if you are mixing into `Entity` and `TileEntity` to implement `DataHolder` from **core**, the mixin would be [`DataHolderMixin`](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/java/org/spongepowered/common/mixin/api/data/MixinDataHolder.java#L61)<sub>2</sub>.
     - Based on this exemption, if you are mixing into `Entity` and `TileEntity` to implement `DataHolder` from **forge**, the mixin would be `DataHolderMixin_Forge`.
 
# Bridges

## Definition
Bridges bridge the gap between Minecraft classes (ex. `net.minecraft.world.chunk.Chunk`) and the Sponge implemented code via Mixins (ex. [`MixinChunk`](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/java/org/spongepowered/common/mixin/core/world/chunk/MixinChunk.java#L102). There are many times where we need to call methods to [perform logic off of those classes](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/java/org/spongepowered/common/event/tracking/PhaseTracker.java#L801) and can do so via these [distinct interfaces](https://github.com/SpongePowered/SpongeCommon/blob/stable-7/src/main/java/org/spongepowered/common/bridge/entity/EntityBridge.java#L47). Replaces legacy `IMixin` intefaces (ex. `IMixinChunk`).

## Rules

 - Bridge class names should be prefixed with the `Mixin`'s **target** name then the word "`Bridge`" followed by an *underscore* and finally the Mixin **config**'s name.
	 - Only one config is exempt from this and that is bridges originating from the [`core`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) config in [*SpongeCommon*](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/resources/mixins.common.core.json#L4) as that is the baseline for the entire Sponge implementation.
		- Based on this exemption, if you are writing a bridge for [`ChunkMixin`](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/java/org/spongepowered/common/mixin/core/world/chunk/MixinChunk.java#L102) from **core**, the bridge would be [`ChunkBridge`](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/java/org/spongepowered/common/bridge/world/chunk/ChunkBridge.java#L56).
		- Based on this exemption, if you are writing a bridge for `ChunkMixin_Forge` from **forge**, the bridge would be `ChunkBridge_Forge`.
 - For multi-target bridges, names should be prefixed with the most relevant name then the word `Bridge` followed by `_` and finally the `Mixin` **config**'s name.
 	 - Only one config is exempt from this and that is bridges originating from the [`core`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) config in [*SpongeCommon*](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/resources/mixins.common.core.json#L4) as that is the baseline for the entire Sponge implementation.
		- Based on this exemption, if you are mixing into `Entity` and `TileEntity` to implement Creator tracking in **core**, the bridge would be [`OwnershipTrackableBridge`](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/java/org/spongepowered/common/bridge/OwnershipTrackedBridge.java#L56).
		- Based on this exemption, if you are mixing into `Entity` and `TileEntity` to implement Creator tracking in **forge**, the bridge would be `OwnershipTrackableBridge_Forge`.
 - Bridge method names should be prefixed with the `Mixin` **config**'s name followed by the word `bridge` followed by an additional `$`.
    - Only one config is exempt from this and that is bridges originating from the [`core`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) config in [*SpongeCommon*](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/resources/mixins.common.core.json#L4) as that is the baseline for the entire Sponge implementation.
       - Based on this exemption, `setTransform` in `EntityBridge` from **core** would be named `bridge$setTransform`.
       - Based on this exemption, `setTransform` in `EntityBridge_Forge` from **forge** would be named `forgeBridge$setTransform`.
 - Bridges are not allowed to extend from other bridges, even if the bridge is effectively a subclass of another bridge (ex. `ChunkBridge_Forge` is effectively a child of `ChunkBridge`)
   - The reasoning for this is to prevent potential corner cases where a developer inadvertently performs a cast on code that will not exist on the platform currently running it.
     - For example, casting `ChunkProviderClient` to `ChunkProviderServerBridge` simply to call a method inherited from `ChunkProviderBridge`.	 

# Injections

## Definition
Injections "inject" Sponge logic into classes at explictly defined targets.

## Rules

- Injection method names should be prefixed with the Mixin config's name followed by an appropriate method name for the context.
  - Only one config is exempt from this and that is injections originating from the [`core`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) config in [*SpongeCommon*](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/resources/mixins.common.core.json#L4) as that is the baseline for the entire Sponge implementation. Instead we make this **impl**.
    - Based on this exemption, an injection into `onUpdate` of `Entity` in `EntityMixin` in **core** would be named `impl$onUpdate`.
    - Based on this exemption, an injection into `onUpdate` of `Entity` in `EntityMixin` in **forge** would be named `forge$onUpdate`.

# Accessors and Invokers

 ## Definition
Accessor and Invoker mixins allow Sponge logic to access fields in Minecraft classes whose visibility would not be available otherwise.

## Rules
 - `Accessor` class names should be *prefixed* with the Mixin **target**'s name then the word `Accessor` followed by `_` and finally the Mixin **config's** name.
   - Only one config is exempt from this and that is accessors originating from the [`core`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) config in [*SpongeCommon*](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/resources/mixins.common.core.json#L4) as that is the baseline for the entire Sponge implementation.
      - Based on this exemption, if you are accessing a field/method in `Entity` from [**core**](https://github.com/SpongePowered/SpongeCommon/blob/stable-7/src/main/resources/mixins.common.core.json#L4), the accessor would be named `EntityAccessor`.
      - Based on this exemption, if you are accessing a field/method in `Entity` from [**forge**](https://github.com/SpongePowered/SpongeForge/blob/75edb2e7d87ad2a535eebb2ea2bac7fddea9afc9/src/main/resources/mixins.forge.core.json#L4), the accessor would be named `EntityAccessor_Forge`.
 - Accessor method names should be prefixed with the `Mixin` **config**'s name followed by the word `accessor` followed by an additional `$` and finally the name of the field being targeted. 
    - Only one config is exempt from this and that is accessors originating from the [`core`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) config in [*SpongeCommon*](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/resources/mixins.common.core.json#L4) as that is the baseline for the entire Sponge implementation.
       - Based on this exemption, `rand` in `Entity` from **core** would be named `accessor$random()`.
       - Based on this exemption, `rand` in `Entity` from **forge** would be named `forgeAccessor$random()`.
 - Invoker method names should be prefixed with the `Mixin` **config**'s name followed by the word `invoker` followed by an additional `$` and finally the name of the method being targeted. 
    - Only one config is exempt from this and that is invokers originating from the [`core`](https://github.com/SpongePowered/SpongeCommon/tree/stable-7/src/main/java/org/spongepowered/common/mixin/core) config in [*SpongeCommon*](https://github.com/SpongePowered/SpongeCommon/blob/6a49f1b5ae250cc0843221b653e522cfdf59e19b/src/main/resources/mixins.common.core.json#L4) as that is the baseline for the entire Sponge implementation.
       - Based on this exemption, `getRandom` in `Entity` from **core** would be named `accessor$getRandom()`.
       - Based on this exemption, `getRandom` in `Entity` from **forge** would be named `forgeAccessor$getRandom()`.
