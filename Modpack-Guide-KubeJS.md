# Modpack Guide: KubeJS

> [Home](Home) › [Modpack Developers](Modpack-Guide) › KubeJS Guide

This page explains how to define Collapsible Groups in KubeJS, including the compile / fallback / unsupported model and examples for item, fluid, and generic ingredient types.

---

## When to Read This Page

- You already use KubeJS and want group rules to live with your existing scripts
- You know script integration is the real goal, not just static data files
- You understand that some KubeJS forms depend more heavily on what JEI is currently showing

## Quick Take

- item rules are the most flexible, but structured forms are still better than predicates whenever possible
- item object filters can compile directly for `itemId`, `itemTag`, `itemNamespace`, `blockTag`, `itemPathStartsWith`, and `itemPathEndsWith`
- for fluid and generic types, stay with exact ID, `#tag`, `@namespace`, and list OR
- treat JS predicates as a fallback path, not your main long-term maintenance strategy
- JS functions are not supported for generic types

## Quick Strategy

The usual order of preference is:

1. See whether exact / tag / namespace / list is enough
2. For item groups, check whether an object filter can express the rule clearly
3. Then decide whether `.or()`, `.and()`, or `.except()` expresses the structure clearly
4. Only use item JS predicates when you cannot express the rule cleanly as a structure

That approach usually produces rules that are easier to understand and less sensitive to changes in JEI visibility.

---

## Basic API

```js
RecipeViewerEvents.groupEntries(entryType, event => {
  event.group(filter, groupId, description)
})
```

Common `entryType` values:

- `'item'`
- `'fluid'`
- `'mekanism:chemical'`
- `'chemical'` if the type registered an alias
- other generic types registered through the API

Notes:

- whether a short alias like `'chemical'` works depends on whether that type registered an alias
- when you want the most conservative form in documentation or pack rules, prefer the canonical type ID such as `'mekanism:chemical'`

---

## Core Concept: Compile, Fallback, Unsupported

You can think of the three layers like this:

- compile: the most stable form, closest to explicit data structure
- fallback: valid, but more dependent on JEI's currently visible entries
- unsupported: do not expect it to work reliably

### 1. Directly compilable structured filters

These are the most stable forms and the closest to explicit JSON-style structure.

Common item examples:

- `'minecraft:barrel'`
- `'#minecraft:logs'`
- `'block:#minecraft:logs'`
- `'@minecraft'`
- `['minecraft:barrel', 'minecraft:chest']`
- `{ itemNamespace: 'mcwfurnitures', itemPathEndsWith: '_chair' }`
- `{ itemNamespace: 'mcwroofs', itemPathStartsWith: 'gutter_' }`
- `{ blockTag: 'minecraft:logs' }`
- `Ingredient.of('minecraft:barrel').or(...)`
- `Ingredient.of(...).and(...)`
- `Ingredient.of(...).except(...)`

Common fluid / generic examples:

- `'minecraft:water'`
- `'#c:water'`
- `'@mekanism'`
- `['@mekanism', '#c:water']`

### 2. Not directly structured, but supported through fallback lowering

These forms do not compile directly into the AST. Instead, they scan JEI's currently visible content once and then lower the result into simpler nodes.

The most typical example is an item JS predicate:

```js
stack => stack.id === 'minecraft:apple' || stack.id === 'minecraft:bread'
```

This works, but keep these points in mind:

- it scans JEI's currently visible content when groups load
- it produces a one-time static snapshot, not a continuously reevaluated dynamic filter
- it is harder to read than JSON
- it is usually less stable for long-term maintenance than a structured form

So if visible entries change later, you usually need to reload groups before the result updates.

**About `HasComponent` in KubeJS:** there is currently no direct compile-time KubeJS binding for `HasComponent`. If you need component-value filtering in KubeJS, use a JS predicate on the fallback path, for example:

```js
stack => stack.hasComponent('apotheosis:gem') && stack.getComponent('apotheosis:gem').toString() === 'apotheosis:core/ballast'
```

This still goes through fallback lowering and still creates a one-time static snapshot. If you need a stable long-term component rule, use [JSON `HasComponent`](Modpack-Guide-JSON) instead.

**About `ComponentPath` in KubeJS:** there is also no compile-time KubeJS binding for `ComponentPath`. If you need to reach a nested field inside a component, use a JS predicate on the fallback path. For stable long-term rules of this kind, [JSON `ComponentPath`](Modpack-Guide-JSON) is the better choice.

### 3. Unsupported

Common examples:

- JS functions for generic types
- regex-like patterns
- special custom ingredient forms that cannot be lowered into structured nodes

If your rule is drifting into this area, it is usually a good time to stop and ask whether JSON would be clearer.

---

## Reference: Item

### Example 1: basic OR

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    ['minecraft:barrel', 'minecraft:crafting_table', 'minecraft:chest'],
    'mypack:utility_blocks',
    'Utility Blocks'
  )
})
```

### Example 2: OR with tag and namespace mixed in

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    ['#minecraft:logs', '@create', 'minecraft:barrel'],
    'mypack:woodish_and_create',
    'Woodish and Create'
  )
})
```

### Example 3: AND

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    Ingredient.of('#minecraft:logs').and(Ingredient.of('@minecraft')),
    'mypack:vanilla_logs',
    'Vanilla Logs'
  )
})
```

Note: `.and()` expresses intersection — both conditions must be true at the same time. It does not merge two sets into one. If you want OR behavior, use an array or `.or()`.

### Example 4: EXCEPT / NOT

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    Ingredient.of('#minecraft:planks').except(Ingredient.of('minecraft:oak_planks')),
    'mypack:planks_except_oak',
    'Planks Except Oak'
  )
})
```

Note: `.except()` compiles to `All(..., Not(...))`, so groups that use it are usually read-only in the player editor.

### Example 5: nested AND/OR

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    Ingredient.of('#minecraft:logs')
      .and(Ingredient.of('@minecraft'))
      .or(Ingredient.of('#minecraft:planks').and(Ingredient.of('@create'))),
    'mypack:wood_family_mixed',
    'Wood Family Mixed'
  )
})
```

### Example 6: fallback predicate

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    stack => stack.id === 'minecraft:apple' || stack.id === 'minecraft:bread',
    'mypack:simple_food_pair',
    'Simple Food Pair'
  )
})
```

### Example 7: structured object filter for item path matching

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    { itemNamespace: 'mcwfurnitures', itemPathEndsWith: '_chair' },
    'mypack:macaw_chairs',
    'Macaw Chairs'
  )
})
```

This compiles directly into structured filter nodes. It is usually a better long-term choice than a JS predicate like `stack => stack.id.endsWith('_chair')`.

### Example 8: block tag with string or object syntax

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    'block:#minecraft:logs',
    'mypack:logs_by_block_tag',
    'Logs by Block Tag'
  )

  event.group(
    { blockTag: 'minecraft:logs', itemNamespace: 'minecraft' },
    'mypack:vanilla_logs_by_block_tag',
    'Vanilla Logs by Block Tag'
  )
})
```

Notes:

- `block:#...` is item-only
- object filters with multiple keys compile as `ALL(...)`
- item object filters currently support `itemId`, `itemTag`, `itemNamespace`, `blockTag`, `itemPathStartsWith`, and `itemPathEndsWith`

### Example 9: mixed structured filters in one group

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    [
      { blockTag: 'minecraft:logs', itemNamespace: 'minecraft' },
      { itemNamespace: 'mcwroofs', itemPathStartsWith: 'gutter_' }
    ],
    'mypack:wood_and_roof_mix',
    'Wood and Roof Mix'
  )
})
```

Why this is a good mixed example:

- the first branch uses `blockTag + itemNamespace` as a direct structured filter
- the second branch uses `itemNamespace + itemPathStartsWith` for a naming-based mod family
- the array gives you OR behavior without dropping back to a large JS predicate
- if you also need exclusions for an `itemPath*` branch, JSON is usually the clearer long-term format

---

## Reference: Fluid

### Example 1: basic OR

```js
RecipeViewerEvents.groupEntries('fluid', event => {
  event.group(
    ['minecraft:water', 'minecraft:lava'],
    'mypack:basic_fluids',
    'Basic Fluids'
  )
})
```

### Example 2: tag and namespace mixed

```js
RecipeViewerEvents.groupEntries('fluid', event => {
  event.group(
    ['#c:water', '@create'],
    'mypack:water_and_create_fluids',
    'Water and Create Fluids'
  )
})
```

### Example 3: namespace-focused

```js
RecipeViewerEvents.groupEntries('fluid', event => {
  event.group(
    '@mekanism',
    'mypack:mekanism_fluids',
    'Mekanism Fluids'
  )
})
```

---

## Reference: Generic Type

### Example 1: exact ID

```js
RecipeViewerEvents.groupEntries('mekanism:chemical', event => {
  event.group(
    'mekanism:hydrogen',
    'mypack:hydrogen',
    'Hydrogen'
  )
})
```

### Example 2: tag and namespace

```js
RecipeViewerEvents.groupEntries('mekanism:chemical', event => {
  event.group('#mekanism:gases', 'mypack:gases', 'Gases')
  event.group('@mekanism', 'mypack:mekanism_chemicals', 'Mekanism Chemicals')
})
```

### Example 3: list OR

```js
RecipeViewerEvents.groupEntries('mekanism:chemical', event => {
  event.group(
    ['mekanism:oxygen', 'mekanism:hydrogen', '#mekanism:gases'],
    'mypack:basic_gases_plus_tag',
    'Basic Gases Plus Tag'
  )
})
```

---

## Final Mixed Example

If you want one last copyable example that uses the newer item methods together, this is a good pattern to keep around:

```js
RecipeViewerEvents.groupEntries('item', event => {
  event.group(
    [
      { blockTag: 'minecraft:logs', itemNamespace: 'minecraft' },
      { itemNamespace: 'mcwroofs', itemPathStartsWith: 'gutter_' },
      { itemNamespace: 'mcwfurnitures', itemPathEndsWith: '_chair' }
    ],
    'mypack:wood_and_macaw_mix',
    'Wood and Macaw Mix'
  )
})
```

This works well because:

- `blockTag` handles block-backed vanilla families cleanly
- `itemPathStartsWith` handles prefix-based mod naming
- `itemPathEndsWith` handles suffix-based mod naming
- each branch stays structured and readable instead of turning into one large JS predicate

If you need exclusions on top of this kind of rule, JSON is usually the better long-term format.

---

**Continue reading:**
- [Overview and Getting Started](Modpack-Guide)
- [JSON Guide](Modpack-Guide-JSON)
