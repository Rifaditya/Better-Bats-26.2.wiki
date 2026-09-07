# 🦇 Écologie, photophobie et perchoirs diurnes des chauves-souris

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Clause de non-responsabilité relative au code source** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, incluant d'éventuels commits récents non publiés sur CurseForge ou Modrinth.

| Feature Parameter | Specification Details |
|---|---|
| **Primary AI Goal Class** | `net.vanillaoutsider.betterbats.ai.BatSleepGoal` |
| **Roost Validator Class** | `net.vanillaoutsider.betterbats.ai.BatRoostHelper` |
| **Daytime Sky Light Limit** | `Sky Light == 0` |
| **Daytime Block Light Limit** | `Block Light <= 7` |
| **Roost Search Radius** | `16 blocks` (Horizontal) / `10 blocks` (Vertical) |
| **Cluster Preference** | Prefers roosting within `5x3x5` blocks of existing resting bats |
| **Supported Roost Surfaces** | Solid ceilings, stalactites, lanterns, chains, fences, walls, leaves |

> ☕ *Note du développeur*: Si vous appréciez les nuées de chauves-souris en 3D réaliste fertilisant vos cultures avec leur guano, soutenez mon travail sur [Ko-fi](https://ko-fi.com/dasikigaijin) !

---

## ☀️ Mécaniques de photophobie diurne

When the sun rises in the Overworld (`world.isDay()`), bats activate **photophobia**. Bats will refuse to remain in exposed areas where daylight reaches (`Sky Light > 0`). Instead, they search for dark subterranean caverns or dense overhangs (`Sky Light == 0` and `Block Light <= 7`).

---

## 🪨 Surfaces de perchoir valides

`BatRoostHelper` dynamically evaluates ceiling blocks suitable for inverted hanging:
- Pointed dripstone tips (`#minecraft:pointed_dripstone`).
- Ceiling-mounted chains (`minecraft:chain`) and iron bars.
- Lantern bases (`minecraft:lantern`, `minecraft:soul_lantern`).
- Leaves in dark forest canopies.
- Any solid opaque block underside with clear air underneath.

---

**Next**: [[Nuées 3D BOIDs et cinématique|fr_fr-3D-BOIDs-Flocking-and-Steering]] | [[Guano et fertilisation sols|fr_fr-Guano-Production-and-Crop-Fertilization]]