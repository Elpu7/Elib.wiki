Elib is a client-side configuration library for Minecraft mods. It provides JSON config storage, UI helpers, a shared language setting, and an in-game list that opens config screens registered by other mods.

This wiki documents **Elib 1.5.2+26.4** for **Minecraft 26.4** and **Java 25**. Use the artifact that matches your mod loader: Fabric, NeoForge, or Quilt.

## Start here

- [[Getting Started|Getting-Started]] — add Elib to your build and declare the runtime dependency.
- [[Config Menu Integration|Config-Menu-Integration]] — add your mod's settings screen to the Elib menu.
- [[Localization]] — make your mod follow Elib's language setting and provide translations.
- [[Config Storage|Config-Storage]] — load and save a JSON configuration.
- [[UI Helpers|UI-Helpers]] — use Elib's slider, boolean option helper, and reset notification.

Your mod owns its settings, screen layout, and save/reset behavior. Elib supplies reusable pieces and a shortcut to the screen you register. Each feature can be used independently.

Elib's language picker supports 20 languages. Elib bundles translations for its own UI, Freecam, and PieChart. Other mods can follow the same preference by registering their namespace and supplying their own translations, or by contributing translations to Elib.

## Links

- [Source code](https://github.com/Elpu7/Elib)
- [Download on Modrinth](https://modrinth.com/mod/elib)
- [Maven repository](https://maven.elpu7.dev/#/releases)
- Online Javadoc for 1.5.2+26.4: [Fabric](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-fabric/1.5.2+26.4), [NeoForge](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-neoforge/1.5.2+26.4), [Quilt](https://maven.elpu7.dev/javadoc/releases/dev/elpu7/elib-quilt/1.5.2+26.4)
- Javadoc JARs: [Fabric](https://maven.elpu7.dev/releases/dev/elpu7/elib-fabric/1.5.2+26.4/elib-fabric-1.5.2+26.4-javadoc.jar), [NeoForge](https://maven.elpu7.dev/releases/dev/elpu7/elib-neoforge/1.5.2+26.4/elib-neoforge-1.5.2+26.4-javadoc.jar), [Quilt](https://maven.elpu7.dev/releases/dev/elpu7/elib-quilt/1.5.2+26.4/elib-quilt-1.5.2+26.4-javadoc.jar)

