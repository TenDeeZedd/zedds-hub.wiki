Settings are in `config/zedds_cheesemaking-common.toml`, or in game: **Mods** → **Zedd's: Cheese Making** → **Config**.

| Option | Default | What it does |
|---|---|---|
| `villagerTrades` | `true` | The cheese trades of butchers and farmers. Changes apply after `/reload` or a restart; villagers keep the trades they already have. |
| `mice` | `true` | Main switch for mice. Off: no mice spawn at all, neither on their own nor at cheese, and mice from spawn eggs leave cheese alone. Spawn eggs still work. |
| `mouseNaturalSpawn` | `true` | Mice spawning on their own in the dark: in forests, villages, caves and other places without a view of the sky. Does not affect mice coming to cheese. |
| `mouseCheeseSpawn` | `true` | Now and then, a ripe cheese wheel in the dark brings a mouse to a dark spot nearby. This only switches off the extra mice: mice that are already around still eat cheese. To keep mice away from cheese, turn off `mice` (or the `mobGriefing` game rule). |

Whether a **vanilla milk bucket** can fill a Curdling Vat is set in the **[Wooden Bucket](Wooden-Bucket#config)** config, together with milking.

On a server, the server's settings decide.
