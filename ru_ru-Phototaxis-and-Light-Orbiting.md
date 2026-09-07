# 🏮 Фототаксис и ночное кружение вокруг источников света

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Отказ от ответственности относительно исходного кода**: Документация в этой вики отражает **текущее состояние исходного кода в репозитории**, которое может содержать недавние невыпущенные коммиты или разрабатываемые функции, опережающие общедоступные сборки на CurseForge и Modrinth.

| Parameter | Specification Details |
|---|---|
| **AI Goal Class** | `net.vanillaoutsider.betterbats.ai.BatHuntLightGoal` |
| **Detection Light Level** | `Block Light > 8` (`LIGHT_DETECT_THRESHOLD`) |
| **Continue Light Level** | `Block Light > 6` (`LIGHT_CONTINUE_THRESHOLD`) |
| **Search Radius** | `10 blocks` (Deterministic `BlockPos.findClosestMatch`) |
| **Search Throttle** | Executes light search once every `30 ticks` (~1.5s) |
| **Orbit Duration** | `200` to `600 ticks` ($10 - 30\text{ seconds}$) |
| **Goal Cooldown** | `200` to `400 ticks` ($10 - 20\text{ seconds}$) |
| **Approach Mode** | Curved banking flight vector ($d > 2.5\text{ blocks}$) |
| **Orbiting Mode** | Tangential velocity vector with sine-wave vertical bobbing |
| **Visual Particles** | `CRIT` (10% tick probability during orbit) |

> ☕ *Заметка соло-разработчика*: Если вам нравятся реалистичные 3D-стаи летучих мышей и удобрение посевов гуано, поддержите меня на [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🌙 Эффект мотылька (The Moth Effect)

At night, bats are attracted to artificial light sources (torches, lanterns, campfires, sea lanterns). When within 10 blocks of a valid light block with Block Light > 8, `BatHuntLightGoal` activates. Bats approach the light and transition into smooth circular orbits.

---

## 📐 Математика тангенциального кружения

The orbital velocity vector is calculated perpendicularly to the radial position vector $\vec{r} = \vec{P}_{\text{bat}} - \vec{P}_{\text{light}}$:

$$\vec{V}_{\text{tangent}} = \frac{(-r_z, 0, r_x)}{\|\vec{r}\|} \times v_{\text{orbit}}$$

A sine-wave vertical modulation adds organic natural bobbing:

$$V_y = A \sin(\omega t)$$

---

**Next**: [[3D-стаи BOIDs и механика|ru_ru-3D-BOIDs-Flocking-and-Steering]] | [[Охота на чешуйниц и бой|ru_ru-Pest-Control-and-Predatory-Combat]]