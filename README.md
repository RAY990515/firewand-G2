# SuperWand

Single-player Fabric mod for Minecraft Java 26.2. Independent project (package `com.superwand`, mod id `superwand`).

| | |
|---|---|
| Minecraft | 26.2 |
| Fabric Loader | 0.19.3 |
| Fabric API | 0.152.1+26.2 |
| Java | 25 |
| Gradle | 9.5.1 |
| Loom | `net.fabricmc.fabric-loom` 1.17-SNAPSHOT |

Mojang names, `implementation` dependencies, no networking packets, no dedicated-server support (`"environment": "client"`).

## Use
`/wand` gives a vanilla Stick named **Super Wand** (enchantment glint, custom-data marker `superwand:true`).
A normal Stick never triggers anything.

* **RMB - Fire Beam:** independent cast per click, FLAME particle beam, speed 1.5, lifetime 30 ticks, range 20,
  damage 99, knockback 3.0, each cast hits each living entity once, never hits the caster, no cooldown,
  swept-segment collision against entity bounding boxes. The beam stops at solid blocks.
* **LMB - Teleport:**
  * Living entity under the crosshair: destination = player position + (target position - player position) x 2.
  * Otherwise: view-ray raycast, max 100 blocks. Block hit = destination; no hit = farthest safe point along the ray.
  * Safety: full bounding box, no solid blocks/lava/fire/other hazards, no void, world border, unloaded chunks
    are never loaded. Unsafe destination -> nearby search (3 blocks) and a short slide back along the ray;
    none found -> cancelled with an action-bar message and **no effects**.
  * Effects only after a successful teleport: one purple/black burst at the departure point, one around the whole
    body at the arrival point, one explosion *sound* (no Explosion object: no damage, block loss or TNT).

## How LMB works without packets
There is no server event for left-clicking air. The client reads fresh LMB presses while the wand is held and passes
them (with the exact view vector) to the integrated server running in the same JVM via `server.execute(...)`.

## Build
```
gradle wrapper --gradle-version 9.5.1   # once, to generate gradlew + wrapper jar
./gradlew build
```
The jar is in `build/libs/`. CI: `.github/workflows/build.yml`.

## API items to confirm at first compile (written without access to 26.2 sources)
* `ClientTickEvents.START_CLIENT_TICK`, `client.options.keyAttack.consumeClick()`
* `ServerPlayer.teleportTo(ServerLevel, x, y, z, Set<Relative>, yRot, xRot, boolean)` returning `boolean`
* `LivingEntity.hurtServer(...)`, `knockback(...)`, `DamageSources.indirectMagic(...)`
* `SoundEvents.GENERIC_EXPLODE` Holder vs SoundEvent (`.value()`), `DustParticleOptions(int, float)`
* `CompoundTag.getBooleanOr`, `CustomData.update/copyTag`, `Level.getMinY()/getMaxY()`, `Entity.resetFallDistance()`
