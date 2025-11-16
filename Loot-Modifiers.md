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

---

### `add_entries`

The `add_entries` modifier adds loot entries into **every pool** in the given loot table(s).

```json
{
  "type": "datapatched:add_entries",
  "targets": "minecraft:gameplay/piglin_bartering",
  "entries": [
    {
      "type": "minecraft:item",
      "name": "minecraft:ghast_tear",
      "weight": 5
    }
  ]
}
```

- `entries`: A list of loot entries, identical to the format seen inside the `entries` fields in a loot pool.

---

### `add_pools`

The `add_pools` modifier adds loot pools into the given loot table(s).

```json
{
  "type": "datapatched:add_pools",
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

- `pools`: A list of loot pools, identical to the format seen inside the `pools` fields in a loot table.

---

### `apply_function`

The `apply_function` modifier applies an item modifier (also known as a *loot function*) to all outputs of the given loot table(s).

```json
{
  "type": "datapatched:apply_function",
  "targets": {
    "regex": ".*"
  },
  "function": {
    "function": "minecraft:filtered",
    "item_filter": {
      "items": [
        "minecraft:mutton",
        "minecraft:cooked_mutton"
      ]
    },
    "modifier": {
      "function": "datapatched:discard"
    }
  }
}
```

- `function`: A single item modifier or a list of multiple item modifiers.