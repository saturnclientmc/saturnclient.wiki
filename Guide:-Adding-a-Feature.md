# Guide: Adding a Feature

Features are the **core abstraction layer** between `common/` and Minecraft internals.

They are:

* Defined as **interfaces** in `common/`
* Implemented in `versions/<version>/`
* Accessed via `Providers.feature`

A Feature represents a **game system** (player, render, world, network, etc.).

---

# 1. Define the Feature Interface

Location:

```id="m4s9qk"
common/src/main/java/org/saturnclient/common/feature/
```

Create a new interface:

```java id="n9r8z2"
public interface ExampleFeature {

    String getExampleText();

}
```

### Rules:

* No Minecraft imports
* Only use:

  * `Ref` types
  * Plain Java types
* Keep it minimal and focused

---

# 2. Design the API Carefully

Features are **long-lived contracts**, so design them with:

* Version compatibility in mind
* Minimal surface area
* Clear purpose

### Prefer:

```java id="7y0c4m"
ItemStackRef getMainHand();
```

### Avoid:

```java id="3n1wqk"
Object getInternalMinecraftObject();
```

---

# 3. Implement the Feature (Version Layer)

Location:

```id="f8p2xv"
versions/1.21.4/src/main/java/org/saturnclient/impl/features/<category>/
```

Example:

```java id="m6a1zt"
public class ExampleFeatureImpl implements ExampleFeature {

    @Override
    public String getExampleText() {
        return "Hello from 1.21.4";
    }
}
```

This is where you:

* Use Minecraft classes
* Use mappings
* Use internal APIs

---

# 4. Register the Feature in the Provider

Features are exposed through the **FeatureProvider system**.

Location:

```id="gk9xw1"
impl/provider/FeatureProviderFabric.java
```

Add your feature:

```java id="4w2m7o"
private final ExampleFeature example = new ExampleFeatureImpl();

@Override
public ExampleFeature example() {
    return example;
}
```

---

# 5. Expose It via `Providers`

Once registered, the feature becomes accessible:

```java id="p0n3vx"
Providers.feature.example();
```

This is how all `common/` code interacts with it.

---

# 6. Use the Feature in Mods or UI

Example usage:

```java id="h5z2kj"
ExampleFeature feature = Providers.feature.example();
String text = feature.getExampleText();
```

---

# 7. Optional: Add Requirements to Mods

If a mod depends on your feature:

```java id="9g7w1y"
.requires(Providers.feature::example)
```

This ensures:

* Safe execution
* No crashes if unavailable
* Proper version gating

---

# 8. When to Create a Feature

Create a Feature when:

* You need access to Minecraft internals from `common/`
* The logic is reusable across mods/UI
* It represents a clear subsystem

### Good candidates:

* Player data
* Rendering helpers
* World state
* Networking

### Bad candidates:

* One-off mod logic
* UI-only helpers
* Pure utility functions

---

# 9. Ref Integration (Important)

If your feature returns game objects, use `Ref` types.

Example:

```java id="3b8xra"
ItemStackRef getHelmet();
```

These are backed by Mixins in `versions/`.

Never return raw Minecraft classes.

---

# 10. Implementation Pattern (Realistic)

A typical flow:

```id="h0z7ys"
Feature (common)
    ↓
FeatureImpl (versions)
    ↓
Uses Minecraft classes
    ↓
Returns Ref objects
```

---

# 11. Minimal Example

## Interface (common)

```java id="7d5n0q"
public interface TimeFeature {
    int getTicks();
}
```

---

## Implementation (versions)

```java id="2qj6rm"
public class TimeFeatureImpl implements TimeFeature {

    @Override
    public int getTicks() {
        // Minecraft-specific access here
        return 0;
    }
}
```

---

## Provider Registration

```java id="2o3j9p"
private final TimeFeature time = new TimeFeatureImpl();

@Override
public TimeFeature time() {
    return time;
}
```

---

## Usage

```java id="y2m8qk"
int ticks = Providers.feature.time().getTicks();
```

---

# Common Mistakes

## Putting logic in the wrong layer

* Interface → `common/`
* Implementation → `versions/`

---

## Returning Minecraft classes

Incorrect:

```java id="6k3m1v"
ItemStack getHelmet();
```

Correct:

```java id="w7b2xp"
ItemStackRef getHelmet();
```

---

## Skipping provider registration

If it’s not in `FeatureProvider`, it doesn’t exist.

---

## Making features too large

Avoid “god interfaces”.

Split by responsibility:

* `PlayerFeature`
* `RenderFeature`
* etc.

---

# Summary

A Feature is:

* A **cross-version interface**
* Backed by a **version-specific implementation**
* Accessed via **Providers**

Core flow:

```id="n2q8zf"
Feature (interface)
    → FeatureImpl (version)
    → Provider
    → Used in common (mods/UI)
```
