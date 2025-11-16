Datapatched introduces data-driven trade offers. You can fully customize villager and wandering trader trades with these!

The places trade offers are used is defined in [trade offer providers](Trade-Offer-Providers).

Trade offers are stored in the `datapatched/trade_offer` folder of the `data/(namespace)` folder. This means that a trade offer with the identifier `foo:bar` is stored in `data/foo/datapatched/trade_offer/bar.json`.

---

### `base`

The `base` offer is.. the basic offer. How shocking.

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

The `condition` offer only provides a trade if a predicate / loot condition is fulfilled.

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