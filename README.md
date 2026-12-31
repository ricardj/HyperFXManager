# Hyper FX Manager

A Unity Package Manager (UPM) library (`com.hyperboys.hyperfxmanager`, v1.0.1) providing a ScriptableObject-based visual effects manager inspired by the Battletoads Unity conference talk ([YouTube](https://youtu.be/wWt29xdW_kA)).

## Features & Components

- **`HyperFXManager.cs`**: Core runtime manager responsible for triggering and handling registered visual effects.
- **`VisualEffectAsset.cs`**: Asset definition encapsulating individual visual effect configurations.
- **`VisualEffectsList.cs`**: Collection asset grouping visual effect definitions for centralized lookup and management.
- **Bundled Sample (`Core use case`)**: Includes `ExampleRandomExplosion.unity`, `ExampleRandomExplosion.cs`, and the required prefabs and ScriptableObjects to demonstrate integration.

## Package Structure

```text
HyperFXManager/
├── package.json                                    # UPM package manifest (com.hyperboys.hyperfxmanager)
├── Runtime/
│   └── FXManager/Core/Scripts/
│       ├── HyperFXManager.cs
│       ├── VisualEffectAsset.cs
│       └── VisualEffectsList.cs
├── Editor/                                         # Editor scripts/resources folder
└── Samples~/
    └── CoreUseCase/
        └── Examples/
            ├── ExampleRandomExplosion.cs
            └── ExampleRandomExplosion.unity
```

## Requirements

- **Unity**: `2019.1` (`2019.1.0b5`) or newer
- **Language**: C#

## Installation (Unity Package Manager)

### Option 1: Package Manager UI
1. In Unity, open **Window > Package Manager**.
2. Click the **+** button in the top-left corner and choose **Add package from git URL...**.
3. Enter:
   ```text
   https://github.com/ricardj/HyperFXManager.git
   ```

### Option 2: `Packages/manifest.json`
Add the following entry to your project's `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.hyperboys.hyperfxmanager": "https://github.com/ricardj/HyperFXManager.git"
  }
}
```

## Importing the Sample

After installing the package, open **Window > Package Manager**, select **Hyper FX Manager**, expand **Samples**, and click **Import** next to **Core use case** to inspect `ExampleRandomExplosion.unity` and `ExampleRandomExplosion.cs`.
