`JsonConfigStore<T>` stores one JSON file. Your mod supplies the config class, defaults, validation, file path, and the point at which changes are saved.

```java
import dev.elpu7.elib.config.JsonConfigStore;
import java.nio.file.Path;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

final class ExampleConfig {
    boolean enabled = true;
    double speed = 1.0;

    static void sanitize(ExampleConfig config) {
        if (!Double.isFinite(config.speed)) {
            config.speed = 1.0;
        }
        config.speed = Math.clamp(config.speed, 0.1, 5.0);
    }
}

final class ExampleConfigManager {
    private static final Logger LOGGER = LoggerFactory.getLogger("examplemod");
    private static JsonConfigStore<ExampleConfig> store;

    static void initialize(Path configDirectory) {
        store = new JsonConfigStore<>(
            configDirectory.resolve("examplemod.json"),
            ExampleConfig.class,
            ExampleConfig::new,
            ExampleConfig::sanitize,
            LOGGER
        );
        store.load();
    }

    static ExampleConfig get() {
        return store.get();
    }

    static boolean save() {
        return store.save();
    }
}
```

During client startup, pass your loader's config directory to `initialize`. The store uses the following rules when loading.

- If the file is missing, `load()` creates it with the defaults.
- If the JSON is malformed, Elib moves it to a `.broken-<timestamp>` backup before writing defaults.
- If reading fails, or the backup cannot be created, Elib uses defaults in memory and blocks writes to protect the original file. `save()` will return `false`. Once the file or its permissions are fixed, load the configuration again or restart Minecraft.

Use `get()` to retrieve the active, mutable config. Fetch it again after calling `load()`, since loading can replace the object. Update the object when a setting changes and call `save()` when you want to persist it. The sanitizer must update the supplied object in place.

Check the result of `save()` before showing a success message. If your screen updates live settings before saving, it can restore the previous values and display an error when the save fails.

`JsonConfigStore` has no built-in reset button. To reset, restore your fields to their defaults, save, and then optionally call `ElibConfigNotifications.reset()` after a successful save. See [[UI Helpers|UI-Helpers]].

For a complete working example, see [PieChart's config manager](https://github.com/Elpu7/PieChart/blob/master/common/src/client/java/dev/elpu7/piechart/client/PiechartConfigManager.java).

See the [JsonConfigStore Javadoc](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-fabric/2.0.1+26.4/raw/dev/elpu7/elib/config/JsonConfigStore.html).
