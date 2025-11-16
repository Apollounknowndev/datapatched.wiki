Trade offer providers connect villager professions to their [trade offers](Trade-Offers).

Trade offer providers are stored in the `datapatched/trade_offer_providers` folder of the `data/(namespace)` folder. This means that a trade offer with the identifier `foo:bar` is stored in `data/foo/datapatched/trade_offer_providers/bar.json`.

**Where you place a trade offer provider is *very important*.**

- For a vanilla villager profession, the identifier of the trade offer provider should be `datapatched:(profession name)`. For example, the Librarian finds its trades from the `datapatched:librarian` provider.
- For a modded villager profession, the identifier of the trade offer provider should be the identifier of the profession. For example, a modded profession with the id `bumblezone:beekeper` finds its trades from the `bumblezone:beekeeper` provider.
- Wandering trader traders are found from the `datapatched:wandering_trader` provider.

```json
{
  "override_modded_trades": false,
  "trade_tiers": [
    {
      "count": 2,
      "entries": "#datapatched:librarian/novice"
    },
    {
      "count": 2,
      "entries": "#datapatched:librarian/apprentice"
    },
    {
      "count": 2,
      "entries": "#datapatched:librarian/journeyman"
    },
    {
      "count": 2,
      "entries": "#datapatched:librarian/expert"
    },
    {
      "count": 2,
      "entries": "#datapatched:librarian/master"
    }
  ]
}
```

- `override_modded_trades`: Whether to ignore modded trades. When this is disabled, modded trades will be mixed in with the data-driven trades defined via this mod. Defaults to `false`.
- `trade_tiers`: The list of trade tiers. For villagers, each level unlocks that trade tier (hence why all vanilla trade tier lists have 5 entries). For wandering traders, all tiers are unlocked at once.
  - `count`: The number of trades to select from this tier.
  - `entries`: The trade offers to select from. Either a single trade, list of trades, or #-prefixed tag of trades. Trades can be inlined, but inlined and referenced offers cannot mix.