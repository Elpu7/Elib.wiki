Elib provides small pieces for a config screen. Your mod still owns the screen layout and decides when to save.

## Numeric slider

`DoubleSliderWidget` supports a minimum, maximum, optional step size, label, optional tooltip, and change callback:

```java
DoubleSliderWidget slider = new DoubleSliderWidget(
    x, y, 150, 20,
    0.1, 5.0, 0.1,
    ExampleConfigManager.get().speed,
    value -> Component.literal("Speed: " + value),
    null,
    value -> ExampleConfigManager.get().speed = value
);
addRenderableWidget(slider);
```

Call `slider.syncFromValue(newValue)` after an external reset. This updates the displayed value without firing the change callback. A step of `0` makes the slider continuous.

## Boolean option

`ConfigWidgets.booleanOption(...)` creates a Minecraft `OptionInstance<Boolean>` using your label and tooltip keys, an initial value supplier, and a change callback. Minecraft displays the option's name and Elib supplies the localized On or Off value.

```java
import dev.elpu7.elib.client.gui.ConfigWidgets;
import net.minecraft.client.OptionInstance;

OptionInstance<Boolean> enabled = ConfigWidgets.booleanOption(
    "option.examplemod.enabled",
    "tooltip.examplemod.enabled",
    () -> ExampleConfigManager.get().enabled,
    value -> ExampleConfigManager.get().enabled = value
);
addRenderableWidget(enabled.createButton(minecraft.options));
```

When resetting settings on an open screen, set the new value on the `OptionInstance` and call `resetValue()` on its `AbstractCycleButton`, or rebuild the screen's widgets.

## Reset notification

After a **successful** reset and save, you may call `ElibConfigNotifications.reset()`. It shows a Minecraft system toast only when the player has enabled **Config Notifications** in Elib's settings. The old `saved(...)` methods are deprecated no-ops; saving intentionally has no notification.

```java
ExampleConfig config = ExampleConfigManager.get();
config.enabled = true;
config.speed = 1.0;
if (ExampleConfigManager.save()) {
    ElibConfigNotifications.reset();
}
```

See the Javadoc for [ConfigWidgets](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-fabric/2.0.1+26.4/raw/dev/elpu7/elib/client/gui/ConfigWidgets.html) and [DoubleSliderWidget](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-fabric/2.0.1+26.4/raw/dev/elpu7/elib/client/gui/DoubleSliderWidget.html).
