Datapatched introduces data-driven trade offers. You can fully customize villager and wandering trader trades with these!

The places trade offers are used is defined in [trade offer providers](Trade-Offer-Providers).

Trade offers are stored in the `datapatched/trade_offer` folder of the `data/(namespace)` folder. This means that a trade offer with the identifier `foo:bar` is stored in `data/foo/datapatched/trade_offer/bar.json`.

---

### `base`

This offer is.. the basic offer. How shocking.

```json
{
  "type": "datapatched:base",
  "buying": {
    "count": 32,
    "id": "minecraft:stick"
  },
  "experience": 2,
  "max_uses": 16,
  "price_multiplier": 0.05,
  "selling": {
    "count": 1,
    "id": "minecraft:emerald"
  }
}
```

- `buying`: The first item the merchant buys. Either a simple item id or an expanded object with `id`, `count`, and `component` fields.
- `buying_secondary`: The optional second item the merchant buys.
- `selling`: The item the merchant sells.
- `selling_modifier`: An optional item modifier to apply to the item upon unlocking the trade. You can use this for explorer maps or dyed items, for example.
- `max_uses`: The max uses of the trade before it locks. Defaults to 12.
- `experience`: The experience the villager gets. Defaults to 1.
- `price_multiplier`: The price multiplier. Defaults to 0.05.

---

### `condition`

This offer only provides a trade if a predicate / loot condition is fulfilled.

```json
{
  "type": "datapatched:condition",
  "condition": {
    "condition": "minecraft:location_check",
    "predicate": {
      "dimension": "minecraft:the_nether"
    }
  },
  "on_true": "example:nether_trade",
  "on_false": "example:normal_trade"
}
```

- `condition`: The predicate / loot condition to check. Provided context is the current entity (the villager) and it's position.
- `on_true`: The trade offer to provide if the condition passes. If not provided, no offer will be provided.
- `on_false`: The trade offer to provide if the condition fails. If not provided, no offer will be provided.

---

### `empty`

I wonder what this does.

```json
{
  "type": "datapatched:empty"
}
```

---

### `enchanted_book`

This offer enchants a book with a random level of a random enchantment from a list.

```json
{
  "type": "datapatched:enchanted_book",
  "buying_secondary": {
    "count": 1,
    "id": "minecraft:book"
  },
  "enchantments": "#minecraft:trades/plains_special",
  "min_level": 3,
  "max_level": 3,
  "experience": 1,
  "max_uses": 12,
  "price_multiplier": 0.2
}
```

- `buying_secondary`: The optional second item the merchant buys.
- `enchantments`: The list of possible enchantments to apply to the book. Can either be a single enchantment, list of enchantments, or #-prefixed tag of enchantments.
- `min_level`: The minimum level of the book. Defaults to 1.
- `max_level`: The maximum level of the book, clamped by the enchantment's max level. Defaults to 255.
- `max_uses`: The max uses of the trade before it locks. Defaults to 12.
- `experience`: The experience the villager gets. Defaults to 1.
- `price_multiplier`: The price multiplier. Defaults to 0.05.

---

### `enchanted_item`

This offer is very similar to `base`, but enchants the item with a random level range and adjusts the buying cost accordingly.

```json
{
  "type": "datapatched:enchanted_item",
  "buying": {
    "count": 3,
    "id": "minecraft:emerald"
  },
  "experience": 10,
  "levels": [
    5,
    19
  ],
  "max_uses": 3,
  "price_multiplier": 0.2,
  "selling": "minecraft:fishing_rod"
}
```

Identical format to `base` with these changes:

- `buying`: The `count` field is added to the level the enchantments are selected at. If the `count` is 3 and the level selected is 12, the final cost will be 15.
- `levels`: The level range that the enchantments are selected at. Either a single number or list of two numbers. Defaults to `[5, 19]`.

---

### `group`

This offer holds multiple other offers, selecting **all of them at once** if chosen.

```json
{
  "type": "datapatched:group",
  "trades": [
    "example:sell_red_bed",
    "example:sell_yellow_bed",
    "example:sell_blue_bed",
  ]
}
```

- `trades`: The trades that will **all** be accepted at the same time. Either a single trade, list of trades, or #-prefixed tag of trades. Trades can be inlined, but inlined and referenced offers cannot mix.

---

### `random`

This offer holds multiple other offers, only selecting one. This lets you hold multiple trade variants in a single trade, meaning you can only roll one in a tier.

```json
{
  "type": "datapatched:random",
  "trades": [
    "example:sell_red_bed",
    "example:sell_yellow_bed",
    "example:sell_blue_bed",
  ]
}
```

- `trades`: The trades to select **one** from. Either a single trade, list of trades, or #-prefixed tag of trades. Trades can be inlined, but inlined and referenced offers cannot mix.

---

### `type_specific`

This offer dispatches to other trade offers based on the village type (e.g. plains, swamp, snow).

```json
{
  "type": "datapatched:type_specific",
  "entries": [
    {
      "trade": "example:buy_iron_block",
      "types": [
        "minecraft:desert",
        "minecraft:plains",
        "minecraft:savanna",
        "minecraft:snow",
        "minecraft:jungle",
        "minecraft:swamp"
      ]
    },
    {
      "trade": "example:buy_diamond_block",
      "types": "minecraft:taiga"
    }
  ],
  "fallback": {
    "type": "datapatched:empty"
  }
}
```

- `entries`: A list of type entries.
  - `trade`: The trade offer. Either a reference to a trade offer file or an inlined offer.
  - `types`: The villager types to apply this offer to. Either a single type or list of types.
- `fallback`: The trade offer to provide if no types match. Defaults to an empty offer.