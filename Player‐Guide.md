# Player Guide

> [Home](Home) › Player Guide

This page is for regular players. It explains what the in-game editor is good at, where its limits are, and when a modpack author needs to step in.

## Who This Page Is For

- Players who want to organize JEI groups directly in-game
- Players who do not plan to write JSON, KubeJS, or Java
- Players who want a clear boundary between what the editor can do and what it cannot

## Quick Take

- If you want to put a few specific items into one group, the player editor is a good fit
- If you need exclusion rules, intersections, namespace limits, or component-based rules, it usually is not
- Read-only usually does not mean broken; it usually means the rule is more advanced than the editor supports

## What the Player Editor Is Good At

Think of the player editor as a quick organization tool. It works best for:

- putting several specific items into one group
- grouping variants of the same item together
- renaming a group
- enabling or disabling a group
- viewing the rule summary

If you want logic like “match A but exclude B”, “must satisfy two conditions”, “only from one mod”, or “filter by data component value”, the player editor is usually not the right tool.

## Quick Start

The normal flow looks like this:

1. Open the group management screen
2. Create a new group
3. Enter the group name
4. Search for items on the left
5. Add the targets to the group
6. Check the preview on the right
7. Save the group

If the save button is disabled, the most common causes are:

- the group name is still empty
- there is no valid content in the group yet
- the group contains advanced structures that the editor cannot modify, so it is read-only

## Common Operations

### 1. Put a few common items into one group

This is the most typical use case. For example, you may want barrels, crafting tables, and chests in one JEI group.

### 2. Choose between the whole item and one exact variant

Some items only have one version. Others have many variants. The editor usually lets you choose between:

- adding the whole item category
- adding only one exact variant

This matters a lot for potions, enchanted books, and items that carry extra data.

The editor is also useful as a quick inspection tool for current contents, names, and enabled state.

## Limits: When a Group Becomes Read-Only

If you open a group and see one of these:

- the rule summary is visible but normal editing is not available
- the save button is disabled
- the rule page shows unsupported conditions

then the group is usually using logic that is more advanced than plain player-created multi-select groups.

Common reasons include:

- the group requires multiple conditions at once
- the group excludes some content
- the group limits matches to one namespace
- the group uses nested structures
- the group filters by data component value

This is expected behavior, not a bug.

## What To Do When a Group Is Read-Only

### If you only want to change the name or enabled state

Check whether those settings are still editable. Even if the rule itself is locked, settings like the name or enabled state may still be available.

### If you want to change the rule itself

Do not try to rebuild a "close enough" copy of the same group inside the player editor. Instead, go back to the source of the group.

The source is usually one of these:

- modpack configuration
- a KubeJS script
- a built-in group provided by the mod

For most players, the next step is usually:

- report it to the modpack author
- check the modpack documentation
- ask whether the group is intentionally read-only

## What the Player Editor Cannot Do

These requests usually belong to the modpack author or to advanced configuration:

- “A and B must both match”
- “Include the whole set, but exclude a few entries”
- “Only include content from one mod”
- “Share the same stable rule set with other players”
- “Maintain a large set of groups for the whole modpack”
- “Filter by a specific data field instead of item ID or tag”

Short version:

- personal day-to-day organization: player editor
- pack-level rule maintenance: modpack author

## Examples

### Example 1: Put a few utility blocks into one group

Goal: collect `minecraft:barrel`, `minecraft:crafting_table`, and `minecraft:chest`.

Steps:

1. Create a new group
2. Name it `Utility Blocks`
3. Search for the three blocks and add them
4. Check the preview
5. Save

### Example 2: Keep only one exact variant of an item

Goal: group one specific potion or one item with special data, instead of the entire item family.

Steps:

1. Search for the target item
2. Add the exact variant instead of the whole item
3. Check that the group only contains the version you expected

If other variants with the same ID also appear, you probably added the whole item rather than one exact variant.

### Example 3: You open an existing group and cannot save it

Suggested flow:

1. Read the rule summary so you understand what the group is doing
2. Check whether the UI says the rule structure is unsupported
3. If you only wanted to understand the group, stop there
4. If you actually need to change the rule, go to the modpack author instead of forcing the GUI to do the job

## Troubleshooting

If a group looks wrong, check these first:

1. whether the group now contains very little content
2. whether you added the whole item or only one exact variant
3. whether the group comes from an advanced source and is therefore read-only
4. whether another group consumed some members first
5. whether the rule depends on data component values, which usually means JSON or KubeJS was required

## Final Advice

Treat the player editor as a fast organization tool:

- use it for your own day-to-day groups
- do not force advanced rule work into the GUI
- when you see read-only, focus on finding the group source
