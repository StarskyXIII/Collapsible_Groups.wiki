# Java API

> [Home](Home) › Java API

The public Java entry point is `com.starskyxiii.collapsible_groups.compat.jei.api.CGApi`. It exposes `registerIngredientType` and `registerIngredientTypeAlias` for custom JEI types. Treat implementation classes such as `GroupDefinition`, `GroupFilter`, and `Filters` as internal.

Collapsible Groups 2.0.0 ships bundled definitions as JSON. Distribute your own definitions with a client resource pack using the [Config Reference](Config-Reference).

## Custom Ingredient Types

- **For the in-game editor**, custom ingredient types are discovered from the active viewer. The JEI adapter discovers types registered with JEI. The EMI adapter uses the custom entries available in the EMI index.
- **For custom JEI ingredient targets in NeoForge KubeJS scripts, registration is required.** KubeJS fixes its event targets before JEI discovery runs, so a script can only target types that were pre-declared:

```java
// During mod init, before KubeJS loads scripts:
CGApi.registerIngredientType("mymod:mytype", MyJeiPlugin.MY_INGREDIENT_TYPE);
CGApi.registerIngredientTypeAlias("mytype", "mymod:mytype");
```

Now pack authors can write:

```js
RecipeViewerEvents.groupEntries('mymod:mytype', event => {
  event.group('@mymod', 'mypack:all_my_things', 'All My Things')
})
```

Notes:

- `item` and `fluid` are reserved.
- If you register an explicit ID for a type that auto-discovery also finds, your explicit ID stays canonical and the JEI UID becomes an alias — configs written either way keep working.
- Aliases are pure convenience (`'chemical'` vs `'mekanism:chemical'`); register one if scripts will use your type a lot.
