# 🔌 Referencia de Mixins y puntos de inyección

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes o características en desarrollo no disponibles aún en CurseForge o Modrinth.

Better Bats uses Bytecode Mixins to modify vanilla entity and world spawning behavior while keeping world saves 100% vanilla-safe.

> ☕ *Nota del desarrollador*: Si disfrutas de los murciélagos en bandadas 3D realistas y fertilizando cultivos con guano, ¡apoya mi trabajo en [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 📋 Tabla completa de inyecciones Mixin

| Mixin Class | Target Vanilla Class | Target Method | `@At` Injection Point | Cancellation / Behavior |
|---|---|---|---|---|
| `BatMixin` | `net.minecraft.world.entity.ambient.Bat` | `<init>` | `@At("TAIL")` | Registers custom AI goals (Panic, Sleep, HuntLight, DiveBomb) into `goalSelector`. |
| `BatMixin` | `net.minecraft.world.entity.ambient.Bat` | `customServerAiStep` | `@At("HEAD")` | `cancellable = true`. Completely replaces vanilla flight calculation with `BatFlightHelper` forces and resting logic. |
| `BatMixin` | `net.minecraft.world.entity.ambient.Bat` | `checkBatSpawnRules` | `@At("HEAD")` | `cancellable = true`. Validates surface nighttime spawning rules. |
| `BatMixin` | `net.minecraft.world.entity.ambient.Bat` | `addAdditionalSaveData` | `@At("TAIL")` | Writes `betterbats:guano_ticks` integer tag to `ValueOutput`. |
| `BatMixin` | `net.minecraft.world.entity.ambient.Bat` | `readAdditionalSaveData` | `@At("TAIL")` | Reads `betterbats:guano_ticks` integer tag from `ValueInput`. |
| `GameEventDispatcherMixin` | `net.minecraft.world.level.gameevent.vibrations.VibrationSystem$Listener` | `handleGameEvent` | `@At("HEAD")` | Notifies nearby bats of sprint/explosion vibrations. |
| `NaturalSpawnerMixin` | `net.minecraft.world.level.NaturalSpawner` | `m_6419_` | `@At("HEAD")` | Replaces vanilla bat spawn weights with `bat_spawn_weight` GameRule. |

---

**See also**: [[Arquitectura y paquetes|es_es-Architecture-and-Package-Layout]] | [[Perfiles de comportamiento AI|es_es-Behavior-Profiles-and-Conditions]]