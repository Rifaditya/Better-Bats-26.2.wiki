# 🏮 Phototaxis & Nachts um Lichtquellen kreisen

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Quellcode-Hinweis**: Die Dokumentation in diesem Wiki gibt den **aktuellen Stand des Quellcodes im Repository** wieder, einschließlich unfertiger Commits und Entwicklungsfunktionen vor der offiziellen Veröffentlichung auf CurseForge und Modrinth.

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

> ☕ *Solo-Entwickler-Notiz*: Wenn dir die realistischen 3D-Fledermausschwärme und die Guano-Düngung deiner Felder gefallen, unterstütze mich gerne auf [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🌙 Der Motten-Effekt (The Moth Effect)

At night, bats are attracted to artificial light sources (torches, lanterns, campfires, sea lanterns). When within 10 blocks of a valid light block with Block Light > 8, `BatHuntLightGoal` activates. Bats approach the light and transition into smooth circular orbits.

---

## 📐 Tangentiale Orbit-Vektormathematik

The orbital velocity vector is calculated perpendicularly to the radial position vector $\vec{r} = \vec{P}_{\text{bat}} - \vec{P}_{\text{light}}$:

$$\vec{V}_{\text{tangent}} = \frac{(-r_z, 0, r_x)}{\|\vec{r}\|} \times v_{\text{orbit}}$$

A sine-wave vertical modulation adds organic natural bobbing:

$$V_y = A \sin(\omega t)$$

---

**Next**: [[3D-BOIDs Schwarm-Algorithmus|de_de-3D-BOIDs-Flocking-and-Steering]] | [[Schädlingsjagd & Sturzflug|de_de-Pest-Control-and-Predatory-Combat]]