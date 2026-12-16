# Config File Reference

> [Home](Home) › Config File Reference

The [in-game editor](Player-Guide) saves one JSON file per group in `config/collapsiblegroups/groups/`. Pack authors can edit those files directly or use the same document format in a [resource pack](#resource-pack-format).

## Quick Start: Minimal Examples

Save this JSON as `config/collapsiblegroups/groups/mypack_utility.json` to group barrels and crafting tables.

```json
{
  "id": "mypack_utility",
  "name": "Utility Blocks",
  "filter": {
    "any": [
      { "type": "item", "id": "minecraft:barrel" },
      { "type": "item", "id": "minecraft:crafting_table" }
    ]
  }
}
```

To ship the same group in a client resource pack, put the JSON at the path shown below. See [Resource Pack Format](#resource-pack-format) for the `pack.mcmeta` contents for your Minecraft version.

```text
My Groups/
+-- pack.mcmeta
+-- assets/
    +-- collapsible_groups/
        +-- groups/
            +-- mypack_utility.json
```

## Fields

| Field | Required | Notes |
|---|---|---|
| `id` | yes | Non-blank string and stable group ID. The filename can differ. Use a filename-safe ID such as `mypack_wood` for editor-managed files on Windows, because the editor saves to `<id>.json`. |
| `schema_version` | no | Use the number `1` for typed item data. Omit it for legacy documents. Unsupported versions are preserved as unavailable groups. |
| `name` | no | Use `{ "translate": "key", "fallback": "Display Name" }` for localization. A plain string or `{ "text": "Display Name" }` uses the generated translation key. A translation object with no fallback uses the group ID. |
| `filter` | yes | A JSON object containing the matching rule. |
| `enabled` | no | Boolean, defaults to `true`. |
| `priority` | no | Integer, defaults to `0`. Higher priority wins when different groups match the same entry. |
| `icon` | no | Collapsed-group icons. Omit to use the first two members. |
| `theme` | no | Object with optional color strings `name_color`, `collapsed_header_background`, `expanded_header_background`, `expanded_group_background`, and `expanded_group_border`. Use six-digit RGB or eight-digit ARGB, with `#`, `0x`, or no prefix. RGB inherits the default alpha. |
| `extra` | no | User metadata. Object contents are preserved across load and save. Other values are discarded. |

## Icons

Use an item ID string, an object with string fields `type` and `id`, or an array combining both forms. For example, `"icon": ["minecraft:bucket", { "type": "fluid", "id": "minecraft:lava" }]` uses an item and a fluid. For a custom type, use the ingredient identifier exposed by the active viewer. In JEI, this is the ingredient UID. Save an icon in the editor to see the exact identifier.

## Filters

Structural nodes can be nested:

- `{ "any": [ ... ] }` matches any child.
- `{ "all": [ ... ] }` matches every child.
- `{ "not": { ... } }` excludes matches of its child.

Matching nodes:

- `{ "type": "item", "id": "minecraft:stone" }` matches an exact ingredient ID.
- `{ "type": "item", "tag": "minecraft:logs" }` matches a tag.
- `{ "type": "item", "namespace": "create" }` matches a namespace.
- `{ "block_tag": "minecraft:logs" }` matches a block tag for an item.
- `{ "item_path_starts_with": "gutter_" }`, `{ "item_path_contains": "planks" }`, and `{ "item_path_ends_with": "_chair" }` match the item ID path after the colon.

Use `item`, `fluid`, or a supported custom ingredient type for ID, tag, and namespace rules. Block tags, registry path patterns, and the data rules below apply to items.

### Item data in 1.20.1

Set `"schema_version": 1` at the top level. Each item data filter uses `"data_format": "minecraft:nbt"` with SNBT encoded as a JSON string:

- `{ "type": "item", "nbt": { "data_format": "minecraft:nbt", "data": "{Potion:\"minecraft:healing\"}" } }` matches the entire item tag by equality.
- `{ "type": "item", "nbt_path": "Potion", "value": { "data_format": "minecraft:nbt", "data": "\"minecraft:healing\"" } }` matches the value at a path inside the item tag by equality.
- `{ "type": "item", "stack": { "data_format": "minecraft:nbt", "data": "{id:\"minecraft:potion\",Count:1b,tag:{Potion:\"minecraft:healing\"}}" } }` matches an exact variant using the serialized item stack.

### Item data in 1.21.1 and 26.1.2

Set `"schema_version": 1` at the top level. A component's `data` is the encoded JSON value itself. An exact stack's `data` is a serialized item stack object:

- `{ "type": "item", "component": "minecraft:damage", "value": { "data_format": "minecraft:data_component", "data": 7 } }` matches the full encoded component.
- `{ "type": "item", "component": "minecraft:custom_data", "path": "example.level", "value": { "data_format": "minecraft:data_component", "data": 2 } }` matches one field in the encoded component. Paths can include array indices such as `items[0].id`.
- `{ "type": "item", "stack": { "data_format": "minecraft:item_components", "data": { "id": "minecraft:stone", "count": 1 } } }` matches an exact variant.

Legacy files on these versions can still use string-encoded `stack` and component `value` fields. Use the editor to capture stack or component data in the format for your Minecraft version.

## A Full Mixed Example

This filter combines vanilla logs and Macaw's gutters, then excludes oak. Save it as `wood_but_fancy.json`.

```json
{
  "schema_version": 1,
  "id": "mypack_wood_but_fancy",
  "name": { "translate": "group.mypack.wood_but_fancy", "fallback": "Wood, But Fancy" },
  "priority": 10,
  "filter": {
    "all": [
      {
        "any": [
          { "all": [ { "block_tag": "minecraft:logs" }, { "type": "item", "namespace": "minecraft" } ] },
          { "all": [ { "type": "item", "namespace": "mcwroofs" }, { "item_path_starts_with": "gutter_" } ] }
        ]
      },
      { "not": { "type": "item", "id": "minecraft:oak_log" } }
    ]
  }
}
```

## Resource Pack Format

Save one group document per JSON file under `assets/collapsible_groups/groups/` in a client resource pack. For example, save the mixed example as `assets/collapsible_groups/groups/wood_but_fancy.json`. Use the same fields and filter syntax as local config on the target Minecraft version. Enable the pack in Minecraft's **Resource Packs** menu.

Place `pack.mcmeta` and `assets/` at the root of the folder or ZIP. Collapsible Groups uses Minecraft's normal resource pack metadata. Use the following `pack.mcmeta` contents for the target version:

| Minecraft | `pack.mcmeta` |
|---|---|
| 1.20.1 | `{ "pack": { "description": "My groups", "pack_format": 15 } }` |
| 1.21.1 | `{ "pack": { "description": "My groups", "pack_format": 34 } }` |
| 26.1.2 | `{ "pack": { "description": "My groups", "min_format": [84, 0], "max_format": [84, 0] } }` |

Declare each group ID once per pack. For the same ID, a higher-priority resource pack replaces the entire lower-priority definition, including a bundled definition, even if the filenames differ. Local files in `config/collapsiblegroups/groups/` take precedence for matching IDs. Local documents whose ID starts with `__default_` are skipped. The group's JSON `priority` field controls which different groups claim a shared ingredient.

Folders can organize group files. To name a category, add `assets/collapsible_groups/groups/<category>/metadata.json` with a non-empty `loaders` array of distinct loader IDs (`fabric`, `forge`, or `neoforge`) and a `category` object containing `translate` and `fallback` strings. An optional `requirement` can gate the category on installed mods, for example `"requirement": { "all": [{ "mod": "create" }] }`. Use `any` to require at least one listed mod. Minecraft's optional `filter.block` in `pack.mcmeta` can hide matching resource paths from lower-priority layers.

## Behavior Notes

- In `config/collapsiblegroups/`, the game manages `expand_state.json`, `ui_state.json`, and `enabled_overrides.json`.
- A rule for an unavailable custom ingredient type has no matching entries of that type. Unsupported filter nodes are preserved in the group document.
