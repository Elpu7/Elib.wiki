Elib is a client-side configuration library for Minecraft mods. It provides JSON config storage, UI helpers, a shared language setting, and an in-game list that opens config screens registered by other mods.

This wiki documents **Elib 2.0.1+26.4** for **Minecraft 26.4** and **Java 25**. Maven provides separate artifacts for Fabric, NeoForge, and Quilt. Choose the artifact for your loader.

## Start here

- [[Getting Started|Getting-Started]] — add Elib to your build and declare the runtime dependency.
- [[Config Menu Integration|Config-Menu-Integration]] — add your mod's settings screen to the Elib menu.
- [[Localization]] — make your mod follow Elib's language setting and provide translations.
- [[Config Storage|Config-Storage]] — load and save a JSON configuration.
- [[UI Helpers|UI-Helpers]] — use Elib's slider, boolean option helper, and reset notification.

Your mod owns its settings, screen layout, and save/reset behavior. Elib supplies reusable pieces and a shortcut to the screen you register. Each feature can be used independently.

Elib's language picker supports 20 languages. Elib bundles translations for its own UI, Freecam, and PieChart. Other mods can follow the same preference by registering their namespace and supplying their own translations, or by contributing translations to Elib.

## In-game settings

Open **Elib Config** from the face button in Minecraft's **Options** screen, or from **Mod Menu** when that integration is available. **Mod settings…** opens the scrollable list of registered mods and shows their versions when supplied.

**QoL Features** adjusts client visuals.

- **Effects** lets you hide the dimming and fog from Darkness and Blindness or hide the carved pumpkin mask.
- **Fog** gives you separate visibility controls for distance, environment, water, lava, and powder snow.

These settings affect client rendering. Status effects and world behavior still apply.

## Links

- [Source code](https://github.com/Elpu7/Elib)
- [Download on Modrinth](https://modrinth.com/mod/elib)
- [Maven repository](https://maven.elpu7.dev/#/releases)

## API documentation

| Loader | Online Javadoc | Javadoc JAR |
| --- | --- | --- |
| Fabric | [Browse 2.0.1+26.4](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-fabric/2.0.1+26.4) | [Download](https://maven.elpu7.dev/releases/dev/elpu7/elib-fabric/2.0.1+26.4/elib-fabric-2.0.1+26.4-javadoc.jar) |
| NeoForge | [Browse 2.0.1+26.4](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-neoforge/2.0.1+26.4) | [Download](https://maven.elpu7.dev/releases/dev/elpu7/elib-neoforge/2.0.1+26.4/elib-neoforge-2.0.1+26.4-javadoc.jar) |
| Quilt | [Browse 2.0.1+26.4](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-quilt/2.0.1+26.4) | [Download](https://maven.elpu7.dev/releases/dev/elpu7/elib-quilt/2.0.1+26.4/elib-quilt-2.0.1+26.4-javadoc.jar) |
