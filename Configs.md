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

## Stress Configs

This is a set of server configs that allows you to configure the stress values of every kinetic component added by this mod.

![stress_config](https://github.com/hlysine/create_connected/assets/25472513/4fcbb442-20fd-4a50-a21d-5141bf89b44d)

It works similarly to Create's system, with the only exception being the Brake, which has another stress config called the "active stress". The Brake uses the active stress value when it is powered, and the default stress value when it is not. Whichever value is higher will determine when the Brake considers itself as "braking", hence handling particles and advancements accordingly.