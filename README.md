# Easy Mace

Client-side Minecraft mod that makes the Mace easier to use:

- **Auto-swap**: attacking with another weapon in hand swaps to the Mace for the hit
  (Breach preferred on normal hits, Density on slam hits), then swaps back.
- **Targeting margin**: expands an entity's crosshair targeting radius while you hold a
  Mace, so hits land without pixel-perfect aim.
- Config `easymace.json`: `enabled`, `slamHeightThreshold`, `preferredEnchantForNormal`,
  `preferredEnchantForSlam`, `hitboxExpand`, `hitboxEnabled`, `hitboxAllEntities`,
  `hitboxEntities`.

## Variants

One independent Gradle project per loader/version in this repo:

| Variant | Loader | Mappings |
|---|---|---|
| 1.21.1-fabric | Fabric | Yarn |
| 1.21.11-fabric | Fabric | Mojang |
| 26.3-fabric | Fabric | Mojang |

The Mace item only exists in Minecraft 1.21+, so older versions (1.12.2, 1.20.1, ...) are
out of scope unless the Mace itself is backported first.

Builds run only on GitHub Actions (`.github/workflows/build.yml`).
