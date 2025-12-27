Datapatched 2.1.0 and above backports the vanilla data-driven villager trade system introduced in 26.1 Snapshot 1. To find the format and location of these files, check [here](https://minecraft.wiki/w/Villager_trade_definition) for the wiki and [here](https://misode.github.io/villager-trade/) for the Misode generator.

Datapatched's backport is not a direct backport, with some things being under the `datapatched` namespace instead of `minecraft`. This includes:
- The `minecraft:filtered` item modifier / loot function
- The `minecraft:enchant_randomly` item modifier / loot function
- The `minecraft:enchant_with_levels` item modifier / loot function
- The `minecraft:additional_trade_cost` data component

In addition, Datapatched adds a new predicate / loot condition for checking villager types. Datapatched will continue to have this predicate in 26.1 to ensure compatibility between versions. It has a `types` field, which can be a single villager type or list of villager types.
```json
{
  "condition": "datapatched:villager_type",
  "types": [
    "minecraft:taiga",
    "minecraft:snow"
  ]
}
```

On top of all of this, preexisting modded trades will continue to work even though they are not data-driven! If you wish to disable them, set `override_modded_trades` to `true` in the corresponding `trade_set` file.