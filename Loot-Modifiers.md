Datapatched introduces loot modifiers, a system where datapacks and mods can add, remove and replace values in loot table files in a compat-friendly way.

Loot modifiers are stored in the `datapatched/loot_modifier` folder of the `data/(namespace)` folder. This means that a loot modifier with the identifier `foo:bar` is stored in `data/foo/datapatched/loot_modifier/bar.json`.

Here's an example loot modifier:
```json
{
  "type": "lootpatched:add_pools",
  "targets": {
    "regex": ".*:entities/"
  },
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "minecraft:emerald"
        }
      ]
    }
  ]
}
```

All worldgen modifiers have two fields:

- `type`: The id of the loot modifier type.
- `targets`: The loot tables to target. Can either be a single loot table id, a list of loot table ids, or a regex as seen above.
