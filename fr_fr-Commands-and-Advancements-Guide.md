# 📜 Guide des commandes et progrès

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Clause de non-responsabilité relative au code source** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, incluant d'éventuels commits récents non publiés sur CurseForge ou Modrinth.

| Feature Domain | Implementation Status | Technical Mechanism |
|---|---|---|
| **Custom Brigadier Subtrees** | Not Implemented (By Design) | Integrated directly with vanilla `/gamerule` system |
| **Custom Advancement JSONs** | Not Implemented (By Design) | Leverages vanilla mob triggers and Advancement criteria |
| **GameRule Registration** | Active | `DynamicGameRuleManager.integerRule()` & `booleanRule()` |

> ☕ *Note du développeur*: Si vous appréciez les nuées de chauves-souris en 3D réaliste fertilisant vos cultures avec leur guano, soutenez mon travail sur [Ko-fi](https://ko-fi.com/dasikigaijin) !

---

## 📌 Norme d'authenticité sans commandes fictives

In strict adherence to the **Authentic Branding Standard (Anti-Deception Invariant)**, Better Bats does not register artificial or redundant `/betterbats` subcommands when vanilla Minecraft already provides native infrastructure. All configuration is handled cleanly through vanilla `/gamerule`.

---

## 🎮 Contrôle via les GameRules

Administrators can query and modify bat behaviors directly in chat:
```text
/gamerule better-bats:bat_spawn_weight 45
/gamerule better-bats:bat_guano_threshold 6000
/gamerule better-bats:bat_drop_guano_item true
/gamerule better-bats:bat_pest_control false
```

---

**See full list**: [[Règles GameRules dynamiques|fr_fr-Dynamic-GameRules-Reference]]