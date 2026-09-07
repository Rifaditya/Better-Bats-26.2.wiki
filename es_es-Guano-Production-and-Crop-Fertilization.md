# 🌱 Producción de guano y fertilización de cultivos

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes o características en desarrollo no disponibles aún en CurseForge o Modrinth.

| Parameter | Specification Details |
|---|---|
| **NBT Persistence Tag** | `betterbats:guano_ticks` (Integer) |
| **Default Timer Threshold** | `12000 ticks` ($600\text{ seconds} / 10\text{ minutes}$) |
| **Speed GameRule Key** | `better-bats:bat_guano_threshold` |
| **Item Drop GameRule Key** | `better-bats:bat_drop_guano_item` (Default: `false`) |
| **Crop Target Interface** | `net.minecraft.world.level.block.BonemealableBlock` |
| **Farmland Search Depth** | Up to `20 blocks` vertically below roost position |
| **Fertilizer Particles** | `HAPPY_VILLAGER` (Success) / `MYCELIUM` (Soil drop) |
| **Item Entity Drop** | `minecraft:bone_meal` (When item drop enabled) |

> ☕ *Nota del desarrollador*: Si disfrutas de los murciélagos en bandadas 3D realistas y fertilizando cultivos con guano, ¡apoya mi trabajo en [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## ⌛ Acumulación de guano y activación

While a bat is roosting (`isResting() == true`), each game tick increments its internal `guano_ticks` counter. Once the counter reaches the threshold specified by `better-bats:bat_guano_threshold`:
1. A downward raycast checks up to 20 blocks below the bat's position.
2. If a `BonemealableBlock` (e.g. wheat, carrots, potatoes, beetroots) is detected, bone meal fertilization is applied automatically with green `HAPPY_VILLAGER` sparkles.
3. If `better-bats:bat_drop_guano_item` is `true`, a physical `minecraft:bone_meal` item drops at the ground coordinate.
4. The `guano_ticks` counter resets to `0`.

---

## 🌾 Reacción en cultivos y suelo

$$\text{Fertilization Interval} = \frac{T_{\text{threshold}}}{20.0} \quad (\text{seconds})$$

Setting `bat_guano_threshold` to a lower value increases the frequency of automatic crop fertilization.

---

**Next**: [[Tabla de reglas GameRules|es_es-Dynamic-GameRules-Reference]] | [[Ecología y reposo diurno|es_es-Bat-Ecology-and-Photophobia]]