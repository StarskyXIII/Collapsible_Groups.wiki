# Collapsible Groups — Wiki

Collapsible Groups folds related items, fluids, and supported custom ingredients into a single entry in the JEI ingredient list or the EMI index sidebar. Click a group header to expand or collapse it.

## Minecraft and Viewer Support

| Minecraft | JEI | EMI |
|---|---|---|
| 1.20.1 | Fabric, Forge | Fabric, Forge |
| 1.21.1 | Fabric, Forge, NeoForge | Fabric, NeoForge |
| 26.1.2 | Fabric, NeoForge | Unavailable |

When both supported viewers are installed, Collapsible Groups uses EMI.

## Start Here

Not sure where to begin? Pick the line that sounds like you:

- **"I just want to tidy up my ingredient list."** → [Player Guide](Player-Guide). The in-game editor can do everything — grouping, rules, icons, colors — no files needed.
- **"I'm building a modpack and want groups to ship with my scripts."** → [KubeJS Guide](Modpack-Guide-KubeJS).
- **"I version-control my pack and want to edit the group files directly."** → [Config File Reference](Config-Reference).
- **"I'm a mod developer and want to register a custom JEI ingredient type."** → [Java API](Java-API).
- **"I want to translate group names."** → [Localization](Localization).
- **"I want to distribute groups in a resource pack."** See [Resource Pack Format](Config-Reference#resource-pack-format).

## What Can It Group?

Three kinds of entries, all in the same group if you like:

- **Items** — the classic case: all the oak furniture, every music disc, one group each.
- **Fluids** — water, lava, every Create or Mekanism fluid.
- **Custom ingredient types** like Mekanism chemicals can appear when exposed by the active viewer. JEI types are discovered automatically. EMI displays the custom entries available in its index. See the [KubeJS Guide](Modpack-Guide-KubeJS) for scripting support.

## The Three Ways to Make Groups

| You are… | Use… | Groups live in… |
|---|---|---|
| A player (or a pack dev who likes GUIs) | The in-game editor | `config/collapsiblegroups/groups/*.json` — ship them with your pack if you want |
| A pack dev with existing KubeJS scripts | The [KubeJS integration](Modpack-Guide-KubeJS) | Your scripts |
| A pack author distributing groups as assets | A [resource pack](Config-Reference#resource-pack-format) | Your resource pack |

All three produce the same kind of group and the same rule model underneath — they differ only in where the definition lives and who maintains it.
