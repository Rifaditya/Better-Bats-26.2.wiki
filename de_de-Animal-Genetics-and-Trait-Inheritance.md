# 🧬 Tiergenetik & Vererbung von Fledermaus-Merkmalen

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Quellcode-Hinweis**: Die Dokumentation in diesem Wiki gibt den **aktuellen Stand des Quellcodes im Repository** wieder, einschließlich unfertiger Commits und Entwicklungsfunktionen vor der offiziellen Veröffentlichung auf CurseForge und Modrinth.

| Trait Key | Target Attribute | Modifier Operation | Default Base | Min Bound | Max Bound | Mutation Rule |
|---|---|---|---|---|---|---|
| `scale` | `minecraft:generic.scale` | `ADD_VALUE` | `0.0f` | `0.75f` | `1.30f` | `uniform(0.75f, 1.30f)` |
| `movement_speed` | `minecraft:generic.movement_speed` | `ADD_MULTIPLIED_BASE` | `0.0f` | `-0.04f` | `0.08f` | `uniform(-0.04f, 0.08f)` |
| `attack_damage` | `minecraft:generic.attack_damage` | `ADD_VALUE` | `0.0f` | `1.0f` | `4.0f` | `uniform(1.0f, 4.0f)` |

> ☕ *Solo-Entwickler-Notiz*: Wenn dir die realistischen 3D-Fledermausschwärme und die Guano-Düngung deiner Felder gefallen, unterstütze mich gerne auf [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🧬 Genetik-Registrierung über DasikLibrary

Better Bats leverages the standalone genetics engine from `DasikLibrary` (`DasikAnimalGeneticsAPI`). When a bat spawns, individual alleles are generated within continuous Gaussian or uniform intervals. Wingspans visibly vary from tiny micro-bats ($0.75\times$) to giant fruit-bat silhouettes ($1.30\times$), with corresponding flight speed and attack damage attributes scaling proportionately.

---

## 📊 Eigenschaftsbereiche & Mutation

$$\text{Wingspan Scale} = 1.0 + \Delta_{\text{gene}} \quad (\Delta \in [-0.25, +0.30])$$
$$\text{Effective Speed} = V_{\text{base}} \times (1.0 + M_{\text{speed}})$$

---

**Next**: [[Schädlingsjagd & Sturzflug|de_de-Pest-Control-and-Predatory-Combat]] | [[Dynamische GameRules-Tabelle|de_de-Dynamic-GameRules-Reference]]