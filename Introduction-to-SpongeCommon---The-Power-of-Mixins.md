## SpongeCommon Mixins

### Flippin Mixins... What the heck are those?

I'm glad you asked! It's a bit of tech that we've developed and you can read a lot about Mixins on the [Mixin wiki].

### Wow... Ok, so now what? How does `SpongeCommon` make use of these things?

Well, we kinda take pride in our incredible implementation to say that we try to *implement all of our API interfaces onto Vanilla constructs*. This means that an `org.spongepowered.api.entity.Entity` object will be the same object as a `net.minecraft.entity.Entity` object! There's a bit to how we go about naming these things though, so keep reading.

### Naming Mixin Classes
All mixins are to be contained with the `org.spongepowered.common.mixin` package according to the provided format:
`org.spongepowered.common.mixin.{grouping}.{leastPackage}.Mixin{target}_{grouping|subgroup}`

Some definitions:

Key | Definition | Example
---|---|---
`grouping` | The group of mixins backed by what would be otherwise defined as a "common group" or "part" of the program. Mixins that are to be toggleable based on a configuration value would be part of the group that the overall configuration is targeting. | All API implementing mixins are grouped under `api`, while Optimization based mixins are grouped under `optimization`. 
`target` | The target class name if targeting a single class to mix into, or the common interface being implemented onto the multiple targets. | If targeting `net.minecraft.entity.Entity`, the `target` is `Entity`. If implementing `DataHolder` onto multiple uncommon classes, the `target` is `DataHolder`
`leastPackage` | The least common package based on a root where other possible mixins sharing the same common root will exist. | If all the mixins are targeting classes in the `net.minecraft` namespace, and you have a mixin targeting `net.minecraft.entity.Entity` and `net.minecraft.world.World` etc, the least common package will be `entity` for the mixin targeting `Entity`, and `world` for targeting `World`.
`subgroup` | Used if there's multiple optional mixins based on configuration for the overall `grouping`. | If there's multiple mixins targeting `Entity` where each was performing a specific optimization in the `grouping` of `optimization`, each would be a `subgroup` of the type of optimization or change. If modifying `Entity` to optimize collisions, the `subgroup` would be `Collisions`.

An overall example with some targets:

#### Case 1
I want to implement some methods from `org.spongepowered.api.world.World` onto `net.minecraft.world.World`

##### Solution
`org.spongepowered.common.mixin.core.world.MixinWorld_API`

#### Case 2
I want to modify some interaction to a configuration value that can change throughout the game, while implementing tracking for setBlock on `net.minecraft.world.WorldServer`

##### Solution
`org.spongepowered.common.mixin.core.world.MixinWorldServer_Impl`
Because we're using the configuration option to implement tracking as part of our implementation, it will be in the implementation grouping, combined with the other bits to implement onto `WorldServer` since it's related to the modification of `setBlock`.

#### Case 3
I want to `target` `net.minecraft.entity.Entity` to implement `org.spongepowered.api.entity.Entity` and add some `collision` `optimization`, with some `implementation` changes to throw events.

##### Solution

`org.spongepowered.common.mixin.api.entity.MixinEntity_API implements org.spongepowered.api.entity.Entity`
`org.spongepowered.common.mixin.optimization.MixinEntity_Collision`
`org.spongepowered.common.mixin.core.entity.MixinEntity_Impl`

[Mixin wiki]:https://github.com/SpongePowered/Mixin/wiki