# 📜 Guia de comandos e conquistas

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre o Código-Fonte do Repositório**: A documentação desta Wiki reflete o **estado atual do código-fonte no repositório**, podendo incluir commits recentes ou recursos em desenvolvimento não lançados no CurseForge ou Modrinth.

| Feature Domain | Implementation Status | Technical Mechanism |
|---|---|---|
| **Custom Brigadier Subtrees** | Not Implemented (By Design) | Integrated directly with vanilla `/gamerule` system |
| **Custom Advancement JSONs** | Not Implemented (By Design) | Leverages vanilla mob triggers and Advancement criteria |
| **GameRule Registration** | Active | `DynamicGameRuleManager.integerRule()` & `booleanRule()` |

> ☕ *Nota do desenvolvedor*: Se você gosta dos morcegos em revoadas 3D realistas e fertilizando plantações com guano, apoie meu trabalho solo no [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 📌 Padrão autêntico sem comandos fictícios

In strict adherence to the **Authentic Branding Standard (Anti-Deception Invariant)**, Better Bats does not register artificial or redundant `/betterbats` subcommands when vanilla Minecraft already provides native infrastructure. All configuration is handled cleanly through vanilla `/gamerule`.

---

## 🎮 Controle via GameRules

Administrators can query and modify bat behaviors directly in chat:
```text
/gamerule better-bats:bat_spawn_weight 45
/gamerule better-bats:bat_guano_threshold 6000
/gamerule better-bats:bat_drop_guano_item true
/gamerule better-bats:bat_pest_control false
```

---

**See full list**: [[Tabela de GameRules dinâmicas|pt_br-Dynamic-GameRules-Reference]]