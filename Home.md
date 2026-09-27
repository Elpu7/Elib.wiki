
# Elib

Elib is a client-side configuration library for Minecraft mods. It provides JSON config storage, small UI helpers, and an in-game list that can open config screens registered by other mods.

This wiki documents **Elib 1.3+26.3** for **Minecraft 26.3** and **Java 25**. Use the artifact that matches your mod loader: Fabric, NeoForge, or Quilt.

## Start here

- [[Getting-Started|Getting Started]] — add Elib to your build and declare the runtime dependency.
- [[Config-Menu-Integration|Config Menu Integration]] — add your mod's settings screen to the Elib menu.
- [[Config-Storage|Config Storage]] — load and save a JSON configuration.
- [[UI-Helpers|UI Helpers]] — use Elib's slider, boolean option helper, and reset notification.

Elib does **not** generate a complete settings screen for your mod. Your mod owns its settings, layout, and save/reset behavior; Elib supplies reusable pieces and a shortcut to the screen you register.

## Links

- [Source code](https://github.com/Elpu7/Elib)
- [Maven repository](https://maven.elpu7.dev/#/releases)
- Javadoc JARs: [Fabric](https://maven.elpu7.dev/releases/dev/elpu7/elib-fabric/1.3+26.3/elib-fabric-1.3+26.3-javadoc.jar), [NeoForge](https://maven.elpu7.dev/releases/dev/elpu7/elib-neoforge/1.3+26.3/elib-neoforge-1.3+26.3-javadoc.jar), [Quilt](https://maven.elpu7.dev/releases/dev/elpu7/elib-quilt/1.3+26.3/elib-quilt-1.3+26.3-javadoc.jar)

