SaturnClient is designed with **cross-version compatibility** and **strict separation of concerns** in mind.

The codebase is split into two primary modules:

* **`common/`** → Cross-version, platform-agnostic logic
* **`versions/<mc-version>/`** → Version-specific implementations (Fabric, mappings, mixins, rendering, etc.)

For example:

* `common/` contains logic that should work across *all Minecraft versions*
* `versions/1.21.4/` contains the **actual implementation bindings** for Minecraft 1.21.4

---

# 🧩 Core Design Philosophy

### 1. Abstraction First

Everything that depends on Minecraft internals is abstracted behind:

* `Feature` interfaces
* `Ref` wrappers
* `Provider` systems

### 2. Version Isolation

No Minecraft classes should leak into `common/`.

If you need Minecraft-specific logic:
➡️ Define an interface in `common/`
➡️ Implement it in `versions/<version>/`

### 3. Replace, Not Modify

Instead of directly modifying Minecraft behavior everywhere:

* Use **Mixins** only in `versions/`
* Expose clean APIs to `common/`

---

# 📦 Module Overview

## 🔹 `common/` — Cross-Version Layer

This is the **heart of the client**. It contains all logic that should not depend on a specific Minecraft version.

---

## 🧠 `org.saturnclient.common.feature`

Defines **core feature interfaces** that represent game systems:

* `EntityFeature`
* `RenderFeature`
* `PlayerFeature`
* `WorldFeature`
* `NetworkFeature`

These act as **contracts**.

👉 Example:

```java
public interface RenderFeature {
    void drawText(...);
}
```

Implemented in:

```
versions/.../impl/features/render/RenderFeatureImpl.java
```

---

## 🔌 `org.saturnclient.common.provider`

Provides **dependency injection** for version-specific implementations.

Key components:

* `FeatureProvider` → Supplies feature implementations
* `SaturnProvider` → Central access point
* `Providers` → Static access utility
* `GLFWProvider` → Input abstraction
* `RefConstructorProvider` → Creates `Ref` wrappers

> [!INFO]
> Think of this as the **bridge between common and version code**

---

## 🔗 `org.saturnclient.common.ref`

Wrapper layer around Minecraft classes.

Examples:

* `MinecraftClientRef`
* `ItemStackRef`
* `MatrixStackRef`
* `TextRef`

### Why this exists:

* Avoid direct Minecraft dependencies in `common`
* Allow version-safe access to game internals

👉 These are implemented via Mixins in `versions/`

---

## ⚙️ `org.saturnclient.config`

Handles **configuration and settings system**

* `ConfigManager` → Load/save configs
* `Property<T>` → Generic property system
* Typed properties:

  * `BoolProperty`
  * `FloatProperty`
  * `ColorProperty`
  * `KeybindingProperty`
  * etc.

Used heavily by:

* Mods
* UI

---

## 🧩 `org.saturnclient.mod`

The **modular system** for HUD and gameplay features.

Core classes:

* `Mod` → Base module
* `HudMod` → Renderable module
* `ModManager` → Registry & lifecycle
* `ModSpec` → Metadata definition

Concrete mods:

```
mod/mods/*
```

Examples:

* `FpsMod`
* `KeystrokesMod`
* `ZoomMod`

---

## 🎨 `org.saturnclient.ui`

Custom UI framework built on top of Minecraft rendering.

### Core Concepts:

* `Element` → Base UI node
* `RenderScope` → Rendering context
* `SaturnScreen` → Screen abstraction

### Structure:

* `elements/` → Primitive UI components (buttons, text, scroll, etc.)
* `components/` → Higher-level UI blocks
* `screens/` → Full screens (menus, editors)
* `anim/` → Animation system
* `resources/` → Fonts, textures

---

## 🎭 `org.saturnclient.cosmetics`

Handles:

* Cloaks
* Hats
* Emotes

Includes:

* GIF decoding system (`GifDecoder`, `GifFrame`)
* Cosmetic registries

---

## 🌐 `org.saturnclient.client`

Handles **external services and player data**:

* `ServiceClient` → API communication
* `SaturnPlayer` → Player metadata
* `Roles` → Permission system

---

# ⚙️ `versions/1.21.4/` — Implementation Layer

This module contains **all Minecraft-specific code**.

---

## 🔧 `impl.features`

Concrete implementations of feature interfaces:

* `EntityFeatureImpl`
* `RenderFeatureImpl`
* `PlayerFeatureImpl`
* etc.

These connect:
➡️ `common` abstractions
➡️ actual Minecraft code

---

## 🧬 `impl.mixins`

Mixin-based modifications to Minecraft:

Examples:

* Rendering hooks
* Entity behavior overrides
* TPS tracking
* Nametag rendering

⚠️ Rules:

* Never put mixins in `common`
* Keep them minimal and focused

---

## 🧱 `impl.provider`

Version-specific implementations of providers:

* `FeatureProviderFabric`
* `SaturnProviderImpl`
* `GLFWProviderImpl`

These wire everything together at runtime.

---

## 🎨 `impl.ui`

Bridges UI system with Minecraft rendering:

* `RenderScopeImpl`
* `SaturnScreenFabric`

---

## 🎭 `impl.cosmetics`

Rendering and loading of cosmetics:

* `CloakFeatureRenderer`
* `HatFeatureRenderer`
* OBJ model system (`ObjRenderer`, `ObjModel`)

---

## 🔗 `mixins` (root package)

Implements `Ref` system via Mixins:

Examples:

* `MinecraftClientMixin`
* `ItemStackMixin`
* `TextMixin`

These provide the **backing implementation** for `common.ref.*`

---

## 🚀 Entry Point

```
org.saturnclient.saturnclient.SaturnClient
```

Initializes:

* Providers
* Features
* Mod system
* UI

---

# 🔄 Data Flow Overview

```
[ UI / Mods (common) ]
          ↓
[ Feature Interfaces (common) ]
          ↓
[ Providers (common) ]
          ↓
[ Feature Implementations (versions) ]
          ↓
[ Mixins + Minecraft Engine ]
```

---

# 🧑‍💻 Contributing Guidelines

## ✅ When adding new functionality

### If it's cross-version:

* Add it to `common/`
* Use:

  * `Feature` interfaces
  * `Ref` wrappers

### If it's version-specific:

* Implement it in `versions/<version>/impl`

---

## 🚫 Do NOT:

* Import Minecraft classes in `common/`
* Add mixins outside `versions/`
* Bypass the provider system

---

## ✅ Prefer:

* Interfaces over direct usage
* Composition over inheritance
* Clear separation of responsibilities

---
