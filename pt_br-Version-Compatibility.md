# 📦 Matriz de compatibilidade de versões e carregadores

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre o Código-Fonte do Repositório**: A documentação desta Wiki reflete o **estado atual do código-fonte no repositório**, podendo incluir commits recentes ou recursos em desenvolvimento não lançados no CurseForge ou Modrinth.

| Minecraft Target | Mod Version | Build JAR Name | DasikLibrary Version | Compatibility Status |
|---|---|---|---|---|
| **MC 26.3** (Modern Lead) | `1.1.39+26.3` | `better-bats-1.1.39+26.3.jar` | `>=1.8.39` | 🟢 Active Mainline Release |
| **MC 26.2** (Modern Predecessor) | `1.1.28+26.2` | `better-bats-1.1.28+26.2.jar` | `>=1.8.9` | 🟢 Active Mainline Release |
| **MC 26.1.2** (Legacy Anchor) | `1.1.20-26.1.2` | `better-bats-1.1.20-26.1.2.jar` | `>=1.8.0` | 🟡 Maintained Legacy Branch |

> ☕ *Nota do desenvolvedor*: Se você gosta dos morcegos em revoadas 3D realistas e fertilizando plantações com guano, apoie meu trabalho solo no [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🔒 Princípio 1 Jar 1 Version e limites estritos

Better Bats strictly enforces the **1 Jar 1 Version** architectural mandate:
- **`fabric.mod.json` Bounds**: Each compiled artifact declares strict upper and lower version bounds (`"minecraft": ">=26.2 <26.3"`), preventing illegal multi-version classloading failures.
- **`ModVersionGuard`**: An automatic security check validates the running Minecraft environment on initialization. If loaded on an unsupported minor version, it halts gracefully with descriptive telemetry rather than crashing bytecode pipelines.

---

## 🧭 Dependências arquitetônicas

- [[Guia técnico do MC 26.2|pt_br-Minecraft-26.2-Guide]]
- [[Setup dev e compilação|pt_br-Developer-Setup-and-Building]]
- [[Guia de integração para mods|pt_br-Consumer-Mods-Integration-Guide]]