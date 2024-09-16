## Feature Toggle

The feature toggle system allows you to selectively disable blocks added by this mod without needing datapacks/CraftTweaker/KubeJS. Most of the blocks/items added by this mod can be controlled through this system, giving you the power to decide what fits in your game.

![feature_toggle](https://github.com/hlysine/create_connected/assets/25472513/770b04a8-69a4-412b-ac52-4edcdc3c46d9)

When you disable a feature:

- all related recipes are disabled, making the block unobtainable in survival
- the item is hidden in creative inventory and JEI
- existing blocks in the world are not affected, so existing machines won't break
- a config sync system is in place so that the server's config overrides all clients.
- datapacks are still respected, and will override the feature toggle unless the `feature_enabled` condition is
  included.

**Remember to RESTART after you enable/disable features**

You can also bulk disable an entire category of features:

![feature_categories](https://github.com/user-attachments/assets/a201df86-270c-487f-bb5d-5146d8db3424)

## Stress Configs

This is a set of server configs that allows you to configure the stress values of every kinetic component added by this mod.

![stress_config](https://github.com/hlysine/create_connected/assets/25472513/4fcbb442-20fd-4a50-a21d-5141bf89b44d)

It works similarly to Create's system, with the only exception being the Brake, which has another stress config called the "active stress". The Brake uses the active stress value when it is powered, and the default stress value when it is not. Whichever value is higher will determine when the Brake considers itself as "braking", hence handling particles and advancements accordingly.

## Schematics in Sub-folders

The `Schematics Nesting Depth` config allows you to control [this feature](https://github.com/hlysine/create_connected/wiki/Create-Enhancements#-schematics-in-sub-folders). The default is 5, which means schematics nested in up to 5 layers of sub-folders will be accessible in-game. Changing this to 0 reverts to base Create behavior.

![schematics nesting depth](https://github.com/hlysine/create_connected/assets/25472513/d1a14424-4023-4db4-b4e9-0ecfdf410ef1)

## Fluid Vessel Boiler Efficiency

Configures the heat level required and stress output of Fluid Vessels when compared to Fluid Tanks. Due to Fluid Vessels having more block spaces beneath for heat sources, the efficiency of these boilers is nerfed by default. You may set the stress output to 0 for an aesthetics-only boiler, or cap the boiler at level 9 to avoid abusing additional heating space for max-level boilers.

- `Vessel Boiler Stress Multiplier` modifies the final stress output. A lower value means it is less efficient than fluid tanks.
- `Vessel Heat Multiplier` modifies the heat level of fluid vessel boilers. A lower value means you need more burners to reach the same heat level.
- `Vessel Max Level` applies a limit to the max boiler level achievable by fluid vessel boilers. The limit will be visualized in the goggle UI.

![boiler level cap](https://github.com/hlysine/create_connected/assets/25472513/e360c03b-9364-4c3c-ae89-967d38f1bb33)

![fluid vessel boiler efficiency](https://github.com/hlysine/create_connected/assets/25472513/319a7076-6311-40aa-b683-5f7534292222)

## Automatic Copycat Migration

Configures whether Create: Connected automatically migrates copycats to Create: Copycats+ variants when both mods are installed. The conditions for copycats to migrate are:

- The block is from create: connected (its block ID starts with `create_connected:`)
- The corresponding block feature is enabled in copycats+
- The block has an active block entity (which means the block either has a copied material, or you have interacted with the block by walking over it, punching it, placing it, etc)
- The block is in a loaded chunk
- The block is not assembled on a contraption

![copycats automatic migration](https://github.com/hlysine/create_connected/assets/25472513/e396ae86-b444-4096-a15d-e5803dab6272)

## Crafting Remaining Item Fix for Manual Application Recipes

Controls whether [this small fix](https://github.com/hlysine/create_connected/wiki/Create-Enhancements#-fix-for-remaining-items-in-manual-application) is enabled on the server.

![application remaining item fix](https://github.com/hlysine/create_connected/assets/25472513/1920afa8-8133-4fdb-b913-36fb519ea1a0)
