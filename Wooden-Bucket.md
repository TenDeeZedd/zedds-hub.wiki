**Zedd's: Wooden Bucket** is a simple wooden bucket for water, milk and other mods' liquids, which you can also set down as a decorative block. It works as a mod of its own, and it is also a shared part of other Zedd's mods.

<p align="center"><img src="images/wooden-bucket/wooden-bucket-web-banner.png" alt="Zedd's: Wooden Bucket"></p>

- **Minecraft:** 1.21.1
- **Loader:** NeoForge
- **Download:** [Modrinth](https://modrinth.com/mod/zedds-wooden-bucket)
- **Requires:** nothing else.

> **Playing another Zedd's mod?** Mods that need the Wooden Bucket (currently [Zedd's: Cheese Making](Cheese-Making)) already have it **bundled inside**, so you don't need to install it separately. It shows up in your mod list as its own mod. If you install it on its own as well, or have several Zedd's mods, the game loads just one copy (the newest), so there is always only one wooden bucket.

<table align="center"><tr><td align="center"><img src="images/wooden-bucket/empty-wooden-bucket-render.png" width="200" alt="Wooden Bucket"><br>Wooden Bucket</td><td align="center"><img src="images/wooden-bucket/water-wooden-bucket-render.png" width="200" alt="Wooden Water Bucket"><br>Wooden Water Bucket</td><td align="center"><img src="images/wooden-bucket/milk-wooden-bucket-render.png" width="200" alt="Wooden Milk Bucket"><br>Wooden Milk Bucket</td></tr></table>

## Crafting
**Wooden Bucket:** 3 wooden slabs in a U shape with an iron nugget in the middle. The empty bucket stacks to 16.

A full bucket in the crafting grid on its own gives the empty bucket back.

<p align="center"><img src="images/wooden-bucket/wooden-bucket-recipe.png" alt="Wooden Bucket recipe: wooden slabs in slots 4, 6 and 8, an iron nugget in slot 5"></p>

## Water and other liquids
- Right click a **water source** to fill it, right click again to pour the water out, like a vanilla bucket.
- It works with **cauldrons**: fill a cauldron, or take the water from a full one.
- In a **dispenser**, an empty wooden bucket scoops up the liquid in front of it and a full one pours it out.
- It also holds **liquids from other mods**, as long as they are not hot: it becomes a *Wooden Bucket of* that liquid (honey, oil...), and pours it out again the same way.
- **Tanks and pipes** of other mods can fill and empty it, one bucket at a time.

## Lava and anything hot
A wooden bucket can't hold lava or any other **hot** liquid (molten metals and the like): it **burns up** with a puff of smoke, in your hand or in a dispenser.

## Milking
- Right click a grown **cow**, **goat** or **mooshroom** with an empty wooden bucket to get a **Wooden Milk Bucket**.
- Each animal can be milked with the wooden bucket **once per Minecraft day**. If you try too early, it lets you know it's not happy.
- Nothing in a wooden bucket can be drunk: it is for carrying liquids, not for drinking them. Milk can't be poured out either.
- The vanilla bucket milks as usual (see Config below).

## Setting it down
- **Sneak + right click** a block to set the bucket down as a decoration, with whatever is inside. It turns in 8 directions, so it can stand at an angle too.
- **Sneak + right click with an empty hand** picks it back up, exactly as it was.
- A **shovel** empties a placed bucket.
- **Rain** slowly fills an empty bucket standing under the open sky.
- Breaking a placed bucket drops the **empty** bucket.

<table align="center"><tr><td align="center"><img src="images/wooden-bucket/milk-wooden-bucket-render.png" width="240" alt="A wooden milk bucket set down straight"><br>Straight</td><td align="center"><img src="images/wooden-bucket/angle-wooden-bucket-render.png" width="240" alt="A wooden bucket set down at an angle"><br>At an angle</td></tr></table>

## Config
`config/zedds_woodenbucket-common.toml`, or in game: **Mods** → **Zedd's: Wooden Bucket** → **Config**.

| Option | Default | What it does |
|---|---|---|
| `vanillaBucketMilking` | `false` | Off: the vanilla bucket milks as in vanilla (no waiting), and only wooden bucket milk works for cheese making. On: the vanilla bucket has to wait a day per animal too (the wait is shared with the wooden bucket), and vanilla milk can be used for cheese making as well. |

## Datapacks
| Tag | What it does |
|---|---|
| `#zedds_woodenbucket:milkable` (entity types) | the animals the Wooden Bucket can milk: cow, mooshroom, goat |
| `#zedds_woodenbucket:holdable` (fluids) | liquids it always holds, even hot ones (empty by default) |
| `#zedds_woodenbucket:unholdable` (fluids) | liquids it never holds, even cold ones (empty by default) |
