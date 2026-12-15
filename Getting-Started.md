Elib 2.0.1+26.4 targets Minecraft 26.4 and Java 25. It runs on the client. Choose **one** Elib artifact for each loader-specific module of your mod.

## Add the Maven repository

Add the public release repository to the Gradle module that will use Elib. Maven downloads are available without signing in.

```groovy
repositories {
    maven {
        url = uri('https://maven.elpu7.dev/releases')
    }
}
```

## Add the dependency

These Groovy Gradle examples use the same `implementation` configuration as the Elpu7 mods that consume Elib:

| Loader | Dependency |
| --- | --- |
| Fabric | `implementation 'dev.elpu7:elib-fabric:2.0.1+26.4'` |
| NeoForge | `implementation 'dev.elpu7:elib-neoforge:2.0.1+26.4'` |
| Quilt | `implementation 'dev.elpu7:elib-quilt:2.0.1+26.4'` |

Add the dependency for your loader. If your build uses a dedicated configuration for mod JARs, add the dependency there. Users install Elib as a separate mod.

## Declare the runtime dependency

Your mod's loader metadata must require `elib` at runtime. Merge the relevant example into your existing metadata, keeping your other dependencies.

### Fabric

In `fabric.mod.json`, add these entries to `depends`:

```json
{
  "depends": {
    "elib": ">=2.0.1+26.4",
    "fabric-api": "*"
  }
}
```

Elib's Fabric build requires [Fabric API](https://modrinth.com/mod/fabric-api). Include it in your development run and require it in your release metadata.

### NeoForge

In `META-INF/neoforge.mods.toml`, add this block. Replace `examplemod` with your mod ID:

```toml
[[dependencies.examplemod]]
modId = "elib"
type = "required"
versionRange = "[2.0.1+26.4,)"
ordering = "NONE"
side = "CLIENT"
```

### Quilt

In `quilt.mod.json`, add an Elib entry to `quilt_loader.depends`:

```json
{
  "quilt_loader": {
    "depends": [
      {
        "id": "elib",
        "versions": ">=2.0.1+26.4"
      }
    ]
  }
}
```

The native Quilt artifact is available on Maven and runs without Fabric API. Check the [Quilt game version list](https://meta.quiltmc.org/v3/versions/game) for launcher compatibility before targeting a final Minecraft release.

### Release dependencies

Use the minimum Elib version your mod has actually been tested with. The examples use Elib 2.0.1+26.4.

On Modrinth, add **Elib** as a **Required** dependency on each loader-specific version. Select an Elib release for the same Minecraft version and loader. For Fabric versions, also add **Fabric API** as **Required**.

Mod Menu is optional for Elib on Fabric and Quilt. Elib can also be opened from Minecraft's Options menu.

## Choose the features you need

Call Elib's UI and language APIs during client initialization or on the client thread, and keep them out of dedicated-server initialization.

- [[Config Menu Integration|Config-Menu-Integration]] — register an existing settings screen.
- [[Localization]] — use the shared language preference.
- [[Config Storage|Config-Storage]] — load and save your settings.
- [[UI Helpers|UI-Helpers]] — add sliders, boolean options, and reset feedback.
