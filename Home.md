# Collapsible Groups — Wiki

Welcome to the Collapsible Groups wiki.

## Start Here

If you're not sure where to begin, use this quick split:

- If you only want to organize JEI groups in-game, read [Player Guide](Player-Guide)
- If you want to build or maintain groups for a modpack, start with [Overview and Getting Started](Modpack-Guide)
- If you already know you want config files, use [JSON Guide](Modpack-Guide-JSON); if you want to keep rules with existing scripts, use [KubeJS Guide](Modpack-Guide-KubeJS)
- If you are a mod developer and want to provide groups from code or integrate KubeJS, read [Java API: Core Concepts](Java-API)

---

## Players

For players who only want to organize JEI groups in-game and do not plan to touch JSON, KubeJS, or Java.

- [Player Guide](Player-Guide)

---

## Modpack Developers

For pack authors who want to build or maintain groups and need to choose an entry point.

Recommended reading order:

1. [Overview and Getting Started](Modpack-Guide)
2. [JSON Guide](Modpack-Guide-JSON) or [KubeJS Guide](Modpack-Guide-KubeJS)

- [Overview and Getting Started](Modpack-Guide) — when to use JSON, when to use KubeJS, why groups become read-only, and how to troubleshoot
- [JSON Guide](Modpack-Guide-JSON) — JSON format, node types, and full examples
- [KubeJS Guide](Modpack-Guide-KubeJS) — compile / fallback model and Item / Fluid / Generic Type examples

---

## Mod Developers (Java API)

For mod authors who need to provide default groups from Java, define generic ingredient types, or integrate KubeJS.

- [Core Concepts](Java-API) — core model, `GroupFilter`, and `Filters` helpers
- [GroupDefinition](Java-API-GroupDefinition) — the full group object, display names, icons, and examples
- [Providers and Advanced Usage](Java-API-Providers) — `DefaultGroupProvider`, `CGApi`, override behavior, and editor impact

---

## Localization

For anyone who wants to translate built-in group names or generate translation files for custom groups.

- [Localization](Localization) — contributing translations for built-in groups, using `/cg group_key dump` for custom groups, and cleaning up stale keys
