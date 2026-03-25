Cloaks in SaturnClient are **resource-driven cosmetics**.
They are defined by:

1. Texture files in `resources/`
2. Registration in `Cloaks.java`

---

# 1. Add the Texture Files

Location:

```id="k2n9xp"
common/src/main/resources/assets/saturnclient/textures/cloaks/
```

---

## Static Cloaks (PNG only)

For a normal cloak, add a single `.png` file:

```
my_cloak.png
```

---

## Animated Cloaks (GIF + PNG)

Animated cloaks require **two files**:

```
my_cloak.gif
my_cloak.png
```

### Why both?

* `.gif` → Used for animation
* `.png` → Used as:

  * Fallback while the GIF loads
  * Future performance option (static-only mode)

If you omit the `.png`, rendering may fail or behave incorrectly.

---

## Naming Rules

* Use lowercase
* Use underscores instead of spaces
* The filename (without extension) is the **cloak ID**

Examples:

```
black_hole_flame.png
black_hole_flame.gif
```

Cloak ID:

```
black_hole_flame
```

---

# 2. Register the Cloak

Open:

```id="x7m2qp"
org.saturnclient.cosmetics.Cloaks
```

---

## Add to `ALL_CLOAKS`

```java id="k9p3zt"
public static final String[] ALL_CLOAKS = {
    "glitch",
    "mercedes_flow",
    ...
    "my_cloak"
};
```

This makes the cloak **globally known** to the system.

---

## If Animated: Add to `ANIMATED_CLOAKS`

```java id="j4t8rm"
private static final String[] ANIMATED_CLOAKS = {
    "glitch",
    ...
    "my_cloak"
};
```

This tells the system to use `.gif` instead of `.png`.

---

# 3. How Cloak Resolution Works

Cloak textures are resolved via:

```java id="v2n6sq"
public static IdentifierRef getCurrentCloakTexture(String cloakName)
```

Logic:

```java id="8y1kdx"
if (animated) {
    return "textures/cloaks/<name>.gif";
} else {
    return "textures/cloaks/<name>.png";
}
```

So your filenames must match exactly.

---

# 4. Availability System

Cloaks are not automatically usable just by being in `ALL_CLOAKS`.

You must also contribute to [Our session server](https://github.com/saturnclientmc/server) by editing [src/cosmetics.rs](https://github.com/saturnclientmc/server/blob/master/src/cosmetics.rs), this makes the cloak buy able and equipable

---

## Default Behavior

```java id="s3z1wd"
availableCloaks.add(0, "");
```

* `""` represents **no cloak**
* Other cloaks are added dynamically

---

# 5. Equipping a Cloak

Cloaks are applied via:

```java id="p8y2fw"
Cloaks.setCloak("my_cloak");
```

This:

1. Updates the local `SaturnPlayer`
2. Sends the change via `ServiceClient`

```java id="r1x7mq"
ServiceClient.setCloak(cloakName);
```

---

# 6. Rendering Flow (Conceptual)

```id="z4m8qp"
Cloak name (string)
        ↓
Cloaks.getCurrentCloakTexture(...)
        ↓
IdentifierRef ("textures/cloaks/...")
        ↓
Render system (version-specific)
```

---

# 7. Testing Checklist

Before committing a cloak:

* Texture exists in the correct directory
* Filename matches the registered name exactly
* Added to `ALL_CLOAKS`
* Added to `ANIMATED_CLOAKS` (if applicable)
* `.png` exists for animated cloaks
* Cloak appears in UI / selection system
* Renders correctly in-game

---

# Common Mistakes

## Missing PNG fallback for GIF cloaks

This will break:

```
my_cloak.gif   (exists)
my_cloak.png   (missing)
```

Always include both.

---

## Name mismatch

Incorrect:

```
File: redBull.png
Registered: "redbull"
```

Correct:

```
redbull.png
```

---

## Forgetting `ANIMATED_CLOAKS`

If omitted, the system will try to load:

```
my_cloak.png
```

even if a `.gif` exists.

---

## Not registering in `ALL_CLOAKS`

Unregistered cloaks will never appear.

---

# Minimal Example

## Files:

```
textures/cloaks/nebula.gif
textures/cloaks/nebula.png
```

---

## Registration:

```java id="y2p6mw"
public static final String[] ALL_CLOAKS = {
    ...,
    "nebula"
};

private static final String[] ANIMATED_CLOAKS = {
    ...,
    "nebula"
};
```

---

# Summary

Adding a cloak consists of:

1. Adding texture files (`.png`, and `.gif` if animated)
2. Registering the name in `Cloaks.java`
3. Marking it as animated if needed
4. Registering it on our [Server cosmetics.rs](https://github.com/saturnclientmc/server/blob/master/src/cosmetics.rs)

Core rule:

```id="w8n3rx"
filename == cloak ID == registration string
```
