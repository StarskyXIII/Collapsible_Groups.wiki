# Java API

> [Home](Home) › Java API

The public Java entry point is `com.starskyxiii.collapsible_groups.compat.jei.api.CGApi`. It exposes `registerIngredientType` and `registerIngredientTypeAlias` for custom JEI types. Treat implementation classes such as `GroupDefinition`, `GroupFilter`, and `Filters` as internal.

Collapsible Groups 2.0.0 ships bundled definitions as JSON. Distribute your own definitions with a client resource pack using the [Config Reference](Config-Reference).

## Gradle Setup (Optional Dependency)

Add the [CurseMaven](https://cursemaven.com) repository and a compile-only dependency to your mod's `build.gradle`.

```gradle
repositories {
    maven {
        url = uri("https://cursemaven.com")
        content { includeGroup("curse.maven") }
    }
}

dependencies {
    compileOnly "curse.maven:collapsible-groups-1495382:<file_id>"
}
```

Replace `<file_id>` with the ID of the file that matches your Minecraft version and mod loader. Find it on the [CurseForge files page](https://www.curseforge.com/minecraft/mc-mods/collapsible-groups/files/all).

If your build requires mod remapping, use `modCompileOnly` with Fabric Loom's remapping plugin or wrap the coordinate in `fg.deobf(...)` on ForgeGradle builds that require deobfuscation. Add the matching mod to your development runtime when testing the integration.

### Guard the integration at runtime

During client initialization, check for Collapsible Groups before calling a separate helper class. Register before KubeJS loads scripts to expose a custom event target.

On NeoForge, import `net.neoforged.fml.ModList`. On Forge, import `net.minecraftforge.fml.ModList`.

```java
if (ModList.get().isLoaded("collapsible_groups")) {
    CgCompat.register();
}
```

On Fabric, import `net.fabricmc.loader.api.FabricLoader`.

```java
if (FabricLoader.getInstance().isModLoaded("collapsible_groups")) {
    CgCompat.register();
}
```

Put the helper in `CgCompat.java` in the same package as your client initialization class. This example uses your mod's JEI ingredient type.

```java
import com.starskyxiii.collapsible_groups.compat.jei.api.CGApi;

final class CgCompat {
    static void register() {
        CGApi.registerIngredientType("mymod:mytype", MyJeiPlugin.MY_INGREDIENT_TYPE);
        CGApi.registerIngredientTypeAlias("mytype", "mymod:mytype");
    }
}
```

Keep references to Collapsible Groups classes inside the helper to avoid a `NoClassDefFoundError` when the mod is absent. If JEI is also optional in your mod, check that `jei` is loaded before calling this helper.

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
