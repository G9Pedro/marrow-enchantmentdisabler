# Enchantment Disabler parity

- **Upstream:** `https://github.com/pajicadvance/enchantmentdisabler`, commit `fd47693bd1f49b77a1bb58736e4e8748f542b87e`
- **Target:** Minecraft `26.4.1`, Marrow SDK `^0.3.18`, `side: .Server`
- **Config:** settings screen in singleplayer; `config/enchantmentdisabler.bcfg` on a dedicated server

| Upstream | Here |
|---|---|
| Disable per source (table, loot, trade) | Same three sources |
| Loot tags and loot functions | Loot is rewritten as it is rolled (`LootModify`) |
| Mob spawn equipment | Left out |
| Trade tags and `VillagerTrade` mixin | Offers rewritten when the trader is clicked, when the trade screen opens and when the villager's level changes; an offer with nothing left is removed (not re-rolled) |
| Table tag, no offers when nothing is possible | Same: kept out of the offers, on items and books (`enchantment_deny`) |
| Obtainable level limit: loot, trade, table, anvil | Same limit; at the table the level is lowered after enchanting, offers are unchanged |
| Book trade level and trade uses | Same |
| Restock switches | Left out |
| Table off | The table does not open (upstream: it cannot enchant, anvil use grants the advancement) |
| Table costs, bookshelf cap, max levels, loot power | Left out |
| Creative and recipe viewer hiding | Left out |
