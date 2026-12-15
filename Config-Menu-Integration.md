Use `ElibConfigRegistry` to add your mod's own config `Screen` to Elib's scrollable **Mod settings…** list.

Register once during client initialization, after loading any config data the screen needs.

```java
import dev.elpu7.elib.client.ElibConfigRegistry;
import net.minecraft.network.chat.Component;
import net.minecraft.resources.Identifier;

ElibConfigRegistry.register(
    "examplemod",
    Component.literal("Example Mod"),
    "1.0.0",
    Identifier.fromNamespaceAndPath("examplemod", "icon.png"),
    ExampleConfigScreen::new
);
```

In this example, `ExampleConfigScreen` has a constructor accepting its parent `Screen`. When the user closes your screen, return to that parent. The icon should be a resource at `assets/examplemod/icon.png`. Pass `null` if you do not want an icon.

The version string is shown beside your mod's name. To omit it, use the overload without the version argument.

```java
ElibConfigRegistry.register("examplemod", Component.literal("Example Mod"),
    null, ExampleConfigScreen::new);
```

Entries are keyed by mod ID. Use a valid resource namespace consisting of lowercase letters, digits, underscores, dots, or hyphens. An invalid ID is rejected without adding an entry. Registering a valid ID again replaces its previous entry.

For a complete working example, see [PieChart's client initialization](https://github.com/Elpu7/PieChart/blob/master/common/src/client/java/dev/elpu7/piechart/client/PiechartClient.java).

See the [ElibConfigRegistry Javadoc](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-fabric/2.0.1+26.4/raw/dev/elpu7/elib/client/ElibConfigRegistry.html).
