# Java API: Core Concepts

> [Home](Home) › Java API › Core Concepts

This page is for mod developers. It covers the core design of the Collapsible Groups Java API, the `GroupFilter` abstract syntax tree, and the main `Filters` helpers.

**Related pages:**
- [GroupDefinition](Java-API-GroupDefinition) — the full group object, display names, icons, and examples
- [Providers and Advanced Usage](Java-API-Providers) — `DefaultGroupProvider`, `CGApi`, editor behavior, and override rules

---

## When to Read This Page

- You are a mod author preparing to provide groups from Java
- You want the model first, before you start copying code
- You want to understand why Java, JSON, KubeJS, and the in-game editor can interoperate

## Quick Take

- Java, JSON, KubeJS, and the in-game editor all converge on the same core model
- Writing a group in Java means building a `GroupFilter` tree
- If you understand `GroupFilter` and `Filters.*`, the rest of the API becomes much easier to follow

## Core Design: all entry points converge on one model

The key point is not that every entry point does its own thing. The key point is that all entry points converge on the same core model:

- `GroupDefinition`
- `GroupDisplayName`
- `GroupFilter`
- `Filters`

That shared model allows Java, JSON, KubeJS, and the in-game editor to share:

- normalization
- validation
- matching logic
- rule summaries
- editability checks

If you are a mod author, the important idea is not memorizing helper names. It is understanding that you are building a structured `GroupFilter` tree.

---

## Core Concept: `GroupFilter`

Current node types:

- `Any`
- `All`
- `Not`
- `Id`
- `Tag`
- `BlockTag`
- `ItemPathStartsWith`
- `ItemPathEndsWith`
- `Namespace`
- `ExactStack`
- `HasComponent`
- `ComponentPath`

You can think of them in two groups:

- **atomic nodes**: `Id`, `Tag`, `BlockTag`, `ItemPathStartsWith`, `ItemPathEndsWith`, `Namespace`, `ExactStack`, `HasComponent`, `ComponentPath`
- **structural nodes**: `Any`, `All`, `Not`

Why this matters:

- Java can express complex logic precisely
- JSON and KubeJS can map to the same underlying model
- the editor can decide which groups are directly editable

---

## Reference: `Filters` helpers

Common helpers:

```java
Filters.any(...)
Filters.all(...)
Filters.not(...)

Filters.id(type, id)
Filters.tag(type, tag)
Filters.blockTag(tag)
Filters.itemPathStartsWith(prefix)
Filters.itemPathEndsWith(suffix)
Filters.namespace(type, namespace)
Filters.exactStack(...)

Filters.itemId(...)
Filters.itemTag(...)
Filters.itemNamespace(...)

Filters.fluidId(...)
Filters.fluidTag(...)
Filters.fluidNamespace(...)

Filters.genericId(...)
Filters.genericTag(...)
Filters.genericNamespace(...)

Filters.itemComponent(componentTypeId, encodedValue)
Filters.itemComponentPath(componentTypeId, path, expectedValue)
```

Notes:

- `Filters.blockTag(...)` is item-only. It matches item entries by checking whether the backing `BlockItem`'s block belongs to the given block tag.
- `Filters.itemPathStartsWith(...)` and `Filters.itemPathEndsWith(...)` are also item-only. They match against the registry path part of the item ID, for example `gutter_middle_yellow` in `mcwroofs:gutter_middle_yellow`.
- The player editor currently treats `BlockTag` and `itemPath*` filters as read-only / unsupported.

---

**Continue reading:**
- [GroupDefinition](Java-API-GroupDefinition)
- [Providers and Advanced Usage](Java-API-Providers)
