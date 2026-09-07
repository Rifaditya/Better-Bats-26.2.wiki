# 🏮 Fototaxia e órbita noturna ao redor de fontes de luz

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre o Código-Fonte do Repositório**: A documentação desta Wiki reflete o **estado atual do código-fonte no repositório**, podendo incluir commits recentes ou recursos em desenvolvimento não lançados no CurseForge ou Modrinth.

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

> ☕ *Nota do desenvolvedor*: Se você gosta dos morcegos em revoadas 3D realistas e fertilizando plantações com guano, apoie meu trabalho solo no [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🌙 O efeito mariposa (The Moth Effect)

At night, bats are attracted to artificial light sources (torches, lanterns, campfires, sea lanterns). When within 10 blocks of a valid light block with Block Light > 8, `BatHuntLightGoal` activates. Bats approach the light and transition into smooth circular orbits.

---

## 📐 Matemática de vetores tangenciais

The orbital velocity vector is calculated perpendicularly to the radial position vector $\vec{r} = \vec{P}_{\text{bat}} - \vec{P}_{\text{light}}$:

$$\vec{V}_{\text{tangent}} = \frac{(-r_z, 0, r_x)}{\|\vec{r}\|} \times v_{\text{orbit}}$$

A sine-wave vertical modulation adds organic natural bobbing:

$$V_y = A \sin(\omega t)$$

---

**Next**: [[Revoadas 3D BOIDs e física|pt_br-3D-BOIDs-Flocking-and-Steering]] | [[Controle de pragas e combate|pt_br-Pest-Control-and-Predatory-Combat]]