Hats in SaturnClient are **3D model-based cosmetics** composed of:

1. A model (`.obj`)
2. A transform definition (`model.json`)
3. A material (`.mtl`)
4. A registered name in `Hats.java`

A final hat is identified as:

```text
<hat-name>_<material>
```

Example:

```text
horns_black
halo_end
```

---

# 1. Create the Model Directory

Location:

```id="hatdir1"
common/src/main/resources/assets/saturnclient/models/cosmetic/hat/
```

Create a new folder for your hat:

```id="hatdir2"
my_hat/
```

---

# 2. Add the Model ملفات

Inside your hat folder:

```id="hatdir3"
my_hat/
├── model.obj
└── model.json
```

---

## `model.obj`

This is your 3D model.

Requirements:

* Standard Wavefront `.obj` format
* Should reference a material (`.mtl`)
* Keep it lightweight (this renders in real-time)

---

## `model.json`

Defines how the model is positioned on the player’s head.

Example:

```json id="hatjson1"
{
    "translate": [0.0, 0.4, 0.0],
    "scale": [0.9, 0.9, 0.9],
    "rotation": [0, 90, 0]
}
```

### Fields:

* `translate` → Position offset (x, y, z)
* `scale` → Size multiplier
* `rotation` → Rotation in degrees (x, y, z)

### Notes:

* Values are applied at render time
* You will likely need to tweak these manually

---

# 3. Add / Choose a Material

Location:

```id="hatdir4"
common/src/main/resources/assets/saturnclient/models/cosmetic/materials/
```

Available examples:

```id="hatdir5"
black.mtl
white.mtl
end.mtl
```

---

## Special Material: `end`

```id="hatdir6"
end.mtl
```

This uses the **End Gateway / Portal shader**, creating an animated visual effect.

This works for:

* Hats
* Cloaks (shared concept)

---

## Using Materials

Your `.obj` should reference a material name:

```id="hatdir7"
usemtl black
```

The engine resolves it to:

```id="hatdir8"
materials/black.mtl
```

---

# 4. Naming Convention

Hats are registered as:

```id="hatdir9"
<hat-name>_<material>
```

Examples:

```id="hatdir10"
my_hat_black
my_hat_white
my_hat_end
```

You do **not** create separate model folders per material.
The same model is reused with different materials.

---

# 5. Register the Hat

Open:

```id="hatdir11"
org.saturnclient.cosmetics.Hats
```

---

## Add to `ALL_HATS`

```java id="hatdir12"
public static final String[] ALL_HATS = {
    ...,
    "my_hat_black",
    "my_hat_white",
    "my_hat_end"
};
```

---

# 6. Availability System

Hats are not automatically usable just by being in `ALL_HATS`.

You must contribute to [Our session server](https://github.com/saturnclientmc/server) by editing [src/cosmetics.rs](https://github.com/saturnclientmc/server/blob/master/src/cosmetics.rs), this makes the hat buyable and equipable

---

# 7. Equipping a Hat

Hats are applied via:

```java id="hatdir15"
Hats.setHat("my_hat_black");
```

This:

1. Updates `SaturnPlayer`
2. Sends the update via `ServiceClient`

---

# 8. Rendering Flow (Conceptual)

```id="hatdir16"
Hat name (e.g. "horns_black")
        ↓
Split into:
    model = "horns"
    material = "black"
        ↓
Load:
    models/cosmetic/hat/horns/model.obj
    models/cosmetic/materials/black.mtl
        ↓
Apply model.json transforms
        ↓
Render on player head
```

---

# 9. Minimal Example

## Files:

```id="hatdir17"
models/cosmetic/hat/crown/
├── model.obj
└── model.json

models/cosmetic/materials/
├── gold.mtl
├── end.mtl
```

---

## Registration:

```java id="hatdir18"
public static final String[] ALL_HATS = {
    ...,
    "crown_gold",
    "crown_end"
};
```

---

# 10. Testing Checklist

Before committing:

* `model.obj` loads correctly
* `model.json` positions correctly on head
* Material renders as expected
* Added to `ALL_HATS`
* Naming follows `<hat>_<material>`
* Works in-game (not just UI)

---

# Common Mistakes

## Wrong folder structure

Incorrect:

```id="hatdir19"
hat/my_hat.obj
```

Correct:

```id="hatdir20"
hat/my_hat/model.obj
```

---

## Missing `model.json`

Without it, positioning will be incorrect or defaulted.

---

## Invalid naming

Incorrect:

```id="hatdir21"
myHatBlack
```

Correct:

```id="hatdir22"
my_hat_black
```

---

## Material mismatch

If your `.obj` uses:

```id="hatdir23"
usemtl gold
```

You must have:

```id="hatdir24"
materials/gold.mtl
```

---

## Forgetting registration

Unregistered hats will never appear.

---

# Summary

Adding a hat consists of:

1. Creating a model folder with `.obj` and `model.json`
2. Using or adding a material (`.mtl`)
3. Registering `<hat>_<material>` in `Hats.java`

Core rule:

```id="hatdir25"
model folder name == <hat-name>
registered as <hat-name>_<material>
```