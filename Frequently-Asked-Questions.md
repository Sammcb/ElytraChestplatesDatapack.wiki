## Can the elytra chestplate be uncrafted?

No. This is not possible with the current Minecraft 1.21.10 recipe datapack configurations. This will likely be added if it becomes possible in the future.

## How are enchantments combined?

When crafting an elytra chestplate, the enchantments on the chestplate are retained while the enchantments on the elytra are ignored.

## Is flight time affected?

Yes. Unbreaking III applied to elytras is much more effective than when applied to armor. Because of this, even a Netherite Elytra Chestplate with Unbreaking III will result in less flight time compared to an Elytra with Unbreaking III. As of Minecraft 1.21.10, there is currently no way to configure how the Unbreaking enchantment applies to different damage sources. If Minecraft ever makes this possible, then in the future I will likely update Unbreaking so it behaves the same to a flying elytra or elytra chestplate.

## Why is the elytra texture rendering as black and purple squares?

This can be caused when the datapack is installed, but the resourcepack is not enabled. Make sure to follow the [installation instructions](https://github.com/Sammcb/ElytraChestplatesDatapack/wiki#installation) to install both files. If you run a server and do not want players to need to install the resourcepack, you can set it up as a [preloaded resourcepack](https://minecraft.wiki/w/Resource_pack#Preloaded_resource_packs).

## I upgraded my diamond elytra chestplate to netherite but it still uses the diamond texture?

This is a known issue. The chestplate _is_ a netherite chestplate. The main issue is currently, as of Minecraft 1.21.10, I cannot add a recipe to detect if a diamond elytra chestplate is upgraded instead of a regular diamond chestplate. Because of this, the data on the chestplate telling the Elytra Chestplates texturepack which texture to use is not updated. This can be fixed by re-crafting the elytra netherite chestplate using the newly upgraded netherite elytra chestplate with the broken texture as an input. I would love to solve this issue properly, but will need to wait for Minecraft to add the ability to use item components in recipe inputs.