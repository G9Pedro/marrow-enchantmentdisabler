# Enchantment Disabler (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Enchantment Disabler in the game](./docs/cover.webp)
<!-- /pictures -->

Switch enchantments off, so that new ones do not appear in loot, villager offers or the enchanting table.
For vanilla Minecraft `26.4.1`, written in Blood for [Marrow](https://marrowmc.com).

> **Unofficial port:** an independent Marrow port of
> [pajicadvance/enchantmentdisabler](https://github.com/pajicadvance/enchantmentdisabler) (commit
> `fd47693bd1f49b77a1bb58736e4e8748f542b87e`, MIT). It is not made by, endorsed by, or affiliated with the
> upstream author or Mojang Studios.

A switched off enchantment is never among the offers of an enchanting table, for items and books.

It runs on the server only. Players do not need it to join. Enchantments that items already have stay.

## Options

In singleplayer, use the mod's settings screen. On a dedicated server, edit `config/enchantmentdisabler.bcfg`
(written when a world loads). A wrong entry is left out and named in the server log. While every option is at
its default, the mod does nothing.

| Key | Default | Meaning |
|---|---|---|
| `disabledEnchantments` | empty | `mending, sharpness@loot@trade`. Without `@`: everywhere. Sources: `table`, `loot`, `trade` |
| `limitObtainableEnchantmentLevel` | `false` | Use the next option |
| `obtainableEnchantmentLevels` | empty | `sharpness=3, protection=2` |
| `limitBookTradeLevel`, `bookTradeLevelLimit` | `false`, `5` | Highest level on a traded book |
| `modifyEnchantedBookTradeUses`, `maxEnchantedBookTradeUses` | `false`, `12` | Uses of a book offer |
| `modifyEnchantedItemTradeUses`, `maxEnchantedItemTradeUses` | `false`, `3` | Uses of an item offer |
| `enchantingTableEnabled` | `true` | `false`: the table does not open |

## What is left out

- A level limit does not change what the enchanting table **shows**. A higher level is lowered right after
  enchanting, and the item moves to your inventory. A shift click in the same instant can get past this.
- Table costs (lapis and levels), the bookshelf limit, the highest power for loot, and changing the game's own
  maximum levels (`maxLevels`, `globalMaxLevel`).
- Stopping restocks.
- Gear that mobs spawn with, and hiding enchanted books from creative menus and recipe viewers.

## Better than the original

- Options apply after a config reload, without a restart.

## Install

In the Marrow launcher, or `marrow add enchantmentdisabler`.

## Status

Tested with `marrow test`, `marrow check --strict-wiring`, `marrow pack`, a compile and a short fuzz.
Its in-game test, [`tests/e2e/enchantmentdisabler.json`](./tests/e2e/enchantmentdisabler.json), passes in the real Minecraft 26.4.1.

## License

MIT: port code [`LICENSE`](./LICENSE), upstream [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM).
