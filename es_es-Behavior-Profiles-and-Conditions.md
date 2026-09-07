# 🤖 Perfiles de comportamiento y accesores de estado

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes o características en desarrollo no disponibles aún en CurseForge o Modrinth.

## 📊 Matriz de prioridades AI Goal

All custom goals set move flags (`this.setFlags(EnumSet.of(Goal.Flag.MOVE))`) to prevent conflicting movement vector calculations:

| Priority Level | Goal Class | Activation Condition | Behavior Summary |
|---|---|---|---|
| **Priority 1** | `BatPanicGoal` | Acoustic vibration detected (`distSq < 256.0`) | Instant flock dispersion, rapid fleeing away from disturbance |
| **Priority 2** | `BatSleepGoal` | Daytime (`world.isDay()`) or darkness retreat | Seeks dark ceilings, stalactites, lanterns; hangs inverted |
| **Priority 3** | `BatHuntLightGoal` | Nighttime & artificial light within `10 blocks` | Approaches lantern/torch, transitions into circular banking orbit |
| **Priority 4** | `BatDiveBombGoal` | Silverfish / Endermite within `8 blocks` | Ascends, locks target, delivers high-speed dive-bomb impact |
| **Priority 5** | `BatFlightHelper` / Flocking | Airborne, no high-priority interrupts | Continuous 3D BOIDs cohesion, alignment, separation flight |

> ☕ *Nota del desarrollador*: Si disfrutas de los murciélagos en bandadas 3D realistas y fertilizando cultivos con guano, ¡apoya mi trabajo en [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🔌 Protocolo de interfaz BatStateAccessor

`BatStateAccessor` allows external mods or internal mixins to inspect live bat state without reflection:
```java
public interface BatStateAccessor {
    boolean betterbats$isPanicking();
    boolean betterbats$isHuntingLight();
    BlockPos betterbats$getTargetLightPos();
}
```

---

**See also**: [[Arquitectura y paquetes|es_es-Architecture-and-Package-Layout]] | [[Integración para otros mods|es_es-Consumer-Mods-Integration-Guide]]