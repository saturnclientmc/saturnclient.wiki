# 🪐 Welcome to the Saturn Client wiki

This wiki is for developers who want to understand the codebase and contribute.

If you are looking for user-facing help or documentation, visit:

* [https://saturnclientmc.netlify.app/](https://saturnclientmc.netlify.app/)
* [https://discord.com/invite/HFRsNxfCqT](https://discord.com/invite/HFRsNxfCqT)

---

# Project Structure (Overview)

SaturnClient is split into two main parts:

* `common/` → Cross-version code (shared logic, mods, UI, features)
* `versions/<mc-version>/` → Version-specific implementations (mixins, rendering, bindings)

Example:

```text
common/                → reusable, version-independent
versions/1.21.4/       → implementation for Minecraft 1.21.4
```

All gameplay logic, mods, and UI live in `common/`.
All Minecraft-specific code lives in `versions/`.

For a full breakdown, see: **Codebase Architecture**

---

# Versioning Strategy

SaturnClient separates Minecraft versions at two levels:

### Major versions → Git branches

Major Minecraft versions are maintained as separate branches.

Examples:

```text
1.20 → branch
1.21 → branch
```

These branches may contain breaking changes and different implementations.

---

### Minor versions → `versions/` directory

Within a branch, specific patch versions are implemented in:

```text
versions/<mc-version>/
```

Examples:

```text
versions/1.21.1/
versions/1.21.4/
```

---

### Summary

```text
Git branch (major version)
    └── versions/<minor versions>
            └── implementation code
```

---

## Why this exists

* Major versions often require **large architectural or mapping changes**
* Minor versions typically only require **small implementation adjustments**
* Keeps the repository manageable while still supporting multiple versions

---

## Example

```text
Branch: 1.21
    ├── common/
    └── versions/
        ├── 1.21.1/
        └── 1.21.4/
```

---

# Git Notes (Important)

The `common/` module is a **Git submodule**.

This means it is a separate repository tracked inside the main project.

### What this implies

* Changes inside `common/` must be committed **inside the submodule**
* The root repository only tracks the **commit hash** of `common/`

---

## Typical Workflow

### 1. Make changes inside `common/`

```bash
cd common
git add .
git commit -m "Update common logic"
git push
```

---

### 2. Update the root repository

```bash
cd ..
git add common
git commit -m "Update common submodule reference"
git push
```

---

## Why this exists

This setup allows:

* Reuse of `common/` across multiple versions
* Independent versioning of shared logic
* Cleaner separation between API and implementation

---

## Common Mistake

Committing only in the root repository:

```bash
git add .
git commit -m "changes"
```

This will **not include your changes inside `common/`**.

You must commit both:

1. Inside `common/`
2. Then update the submodule reference in root

---

# Building & Running

Replace `1.21.4` with your target Minecraft version.

### Running

```bash
./gradlew :mc-1.21.4:runClient
```

---

### Building

```bash
./gradlew :mc-1.21.4:build
```

---

# Where to Go Next

* Codebase Architecture
* Adding a Mod
* Adding a Feature
* Adding Cosmetics (Cloaks / Hats)