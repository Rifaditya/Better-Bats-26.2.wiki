# ⚔️ Contrôle des nuisibles et combat prédateur en piqué

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Clause de non-responsabilité relative au code source** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, incluant d'éventuels commits récents non publiés sur CurseForge ou Modrinth.

| Parameter | Specification Details |
|---|---|
| **AI Goal Class** | `net.vanillaoutsider.betterbats.ai.BatDiveBombGoal` |
| **GameRule Toggle** | `better-bats:bat_pest_control` (Default: `true`) |
| **Target Pest Entities** | `Silverfish` (`EntityTypes.SILVERFISH`), `Endermite` (`EntityTypes.ENDERMITE`) |
| **Detection Radius** | `8 blocks` (Bounding box inflation) |
| **Base Impact Damage** | `10.0` points ($5\text{ hearts}$) |
| **Genetics Damage Multiplier** | `attack_damage` trait ($1.0\times - 4.0\times$) |
| **Dive-Bomb Speed** | `0.3 blocks/tick` |
| **Audio Cue** | `minecraft:entity.bat.ambient` (Pitch `0.5f`) |

> ☕ *Note du développeur*: Si vous appréciez les nuées de chauves-souris en 3D réaliste fertilisant vos cultures avec leur guano, soutenez mon travail sur [Ko-fi](https://ko-fi.com/dasikigaijin) !

---

## 🦅 Mécaniques de prédation

Bats serve as natural biological pest controllers in deep caverns and strongholds. When `better-bats:bat_pest_control` is active, bats scan within an 8-block sphere for crawling pests (Silverfish and Endermites). Upon acquisition, the bat ascends and performs a high-speed dive-bomb.

---

## 🎯 Accélération en piqué et formules de dégâts

The impact damage delivered upon contact scales with genetics:

$$\text{Damage} = 10.0 \times M_{\text{genetics}}$$

Where $M_{\text{genetics}}$ is the inherited `attack_damage` modifier from `DasikLibrary` ($1.0 - 4.0$).

---

**Next**: [[Génétique animale et traits|fr_fr-Animal-Genetics-and-Trait-Inheritance]] | [[Règles GameRules dynamiques|fr_fr-Dynamic-GameRules-Reference]]