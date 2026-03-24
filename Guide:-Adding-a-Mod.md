This guide explains how to correctly implement a mod using SaturnClient’s **actual mod contract**, based on the current codebase.

Mods live entirely in `common/` and must remain **cross-version safe**.

---

# 1. Create the Mod Class

Location:

```
common/src/main/java/org/saturnclient/mod/mods/
```

Your mod will typically:

* **Extend** `Mod`
* **Implement** `HudMod` (if it renders on screen)

Example structure:

```java
public class ExampleMod extends Mod implements HudMod {
    // properties + layout
}
```

---

# 2. Define Properties and Layout

Unlike a typical OOP design, SaturnClient uses a **property-driven constructor model**.

### Example:

```java
private static final BoolProperty enabled = Property.bool(false);
private static final ModLayout layout = new ModLayout(40, 75);
```

Properties are:

* Static
* Passed into the `Mod` constructor
* Automatically wired into config + UI

---

# 3. Construct the Mod (`ModSpec` + Properties)

All mod metadata and configuration is defined in the constructor.

Example:

```java
public ExampleMod() {
    super(
        new ModSpec("Example", "example")
            .description("Example mod")
            .version("v1.0.0")
            .tags("Utility")
            .requires(Providers.feature::player),

        enabled.named("Enabled"),
        layout.prop()
    );
}
```

### Important concepts:

#### `ModSpec`

Defines:

* Name
* Internal ID
* Description
* Version
* Tags
* Required features

#### `.requires(...)`

Declares dependencies on features.

Example:

```java
.requires(Providers.feature::player)
```

This ensures:

* The mod only runs when the feature is available
* Cross-version safety

---

# 4. Implement `HudMod` (Rendering)

If your mod renders something, implement `HudMod`.

### Required methods:

```java
@Override
public void renderHud(RenderScope scope) {
    // real data
}

@Override
public void renderDummy(RenderScope scope) {
    // preview data (HUD editor)
}
```

---

## Rendering Pattern

Use `RenderScope` exclusively.

Example:

```java
scope.drawText("Hello", x, y);
scope.drawItem(item, x, y);
```

Do not access rendering APIs directly.

---

## Dummy Rendering

Always provide a **dummy version**:

```java
PlayerFeature player = Providers.feature.player();

player.getDummyHelmet();
player.getDummyChestplate();
```

This is used in:

* HUD editor
* UI previews

---

# 5. Access Game Data via Features

You must use the **feature system**, never Minecraft classes.

Example:

```java
PlayerFeature player = Providers.feature.player();
```

Then:

```java
player.getHelmet();
player.getMainHand();
```

### Why:

* Keeps mods cross-version
* Delegates implementation to `versions/`

---

# 6. Use `Ref` Objects

Game objects are wrapped in `Ref` types.

Example:

```java
ItemStackRef item;
```

Usage:

```java
item.isEmpty();
item.getDamage();
item.getMaxDamage();
```

Never use native Minecraft classes.

---

# 7. Layout and Positioning

Mods use `ModLayout`:

```java
private static final ModLayout layout = new ModLayout(40, 75);
```

Expose it:

```java
@Override
public ModLayout getDimensions() {
    return layout;
}
```

Use it for:

* Position
* Font
* Colors

Example:

```java
layout.font.value
layout.fgColor.value
```

---

# 8. Enable / Disable Logic

Mods manage their own enabled state via properties.

```java
@Override
public boolean isEnabled() {
    return enabled.value;
}

@Override
public void onEnabled(boolean e) {
    enabled.value = e;
}
```

This integrates with:

* UI toggles
* Config system

---

# 9. Rendering Pattern (Real Example)

From your architecture, the correct pattern is:

```java
private void renderSlot(RenderScope scope, ItemStackRef item, int row) {
    scope.drawItem(item, 0, 15 * row);

    if (item.getMaxDamage() > 0) {
        int remaining = item.getMaxDamage() - item.getDamage();

        scope.drawText(
            0.5f,
            String.valueOf(remaining),
            17,
            (15 * row) + 3,
            layout.font.value,
            layout.fgColor.value
        );
    }
}
```

Key ideas:

* Layout is manual (row-based, pixel offsets)
* Rendering is deterministic and simple
* No hidden layout engine

---

# 10. Feature Dependency Pattern

If your mod depends on a system:

```java
.requires(Providers.feature::player)
```

Other examples might include:

* `render`
* `world`
* `network`

Never assume a feature exists without declaring it.

---

# 11. Registration

Mods are registered in:

```
ModManager.java
```

Example:

```java
new ArmorDisplayMod()
```

---

# 12. Minimal Example (Accurate to Your System)

```java
public class HelloMod extends Mod implements HudMod {

    private static final BoolProperty enabled = Property.bool(true);
    private static final ModLayout layout = new ModLayout(50, 50);

    public HelloMod() {
        super(
            new ModSpec("Hello", "hello")
                .description("Simple text mod")
                .requires(Providers.feature::player),

            enabled.named("Enabled"),
            layout.prop()
        );
    }

    @Override
    public void renderHud(RenderScope scope) {
        scope.drawText("Hello World", 0, 0,
            layout.font.value,
            layout.fgColor.value);
    }

    @Override
    public void renderDummy(RenderScope scope) {
        renderHud(scope);
    }

    @Override
    public ModLayout getDimensions() {
        return layout;
    }

    @Override
    public boolean isEnabled() {
        return enabled.value;
    }

    @Override
    public void onEnabled(boolean e) {
        enabled.value = e;
    }
}
```

---

# Common Mistakes

## Using Minecraft classes directly

Incorrect:

```java
MinecraftClient.getInstance()
```

Correct:

```java
Providers.feature.player()
```

---

## Forgetting `.requires(...)`

This can break compatibility across versions.

---

## Not implementing `renderDummy`

Leads to broken HUD editor previews.

---

## Not exposing `ModLayout`

Your mod will not position or render correctly.

---

# Summary

A mod in SaturnClient is:

* A **data-driven unit** (properties + spec)
* A **feature consumer** (via Providers)
* A **renderer** (via RenderScope)
* A **self-managed toggle** (enabled property)

Core flow:

```
ModSpec → Properties → Feature access → RenderScope → UI
```
