# 📦 Guia técnico e de instalação do Minecraft 26.2

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre o Código-Fonte do Repositório**: A documentação desta Wiki reflete o **estado atual do código-fonte no repositório**, podendo incluir commits recentes ou recursos em desenvolvimento não lançados no CurseForge ou Modrinth.

| Parameter | Specification Details |
|---|---|
| **Target Version** | Minecraft 26.2 (Stable) / 26.3 |
| **Java JDK** | Java 25 (Adoptium HotSpot `jdk-25.0.3.9-hotspot`) |
| **Fabric Loader** | `>=0.19.1` |
| **Fabric API** | `0.150.1+26.2` |
| **DasikLibrary Dependency** | `>=1.8.9` |
| **Mod Version** | `1.1.28+26.2` |
| **Jar File Naming** | `better-bats-1.1.28+26.2.jar` |
| **Main Entrypoint** | `net.vanillaoutsider.betterbats.BetterBatsFabric` |
| **Client Entrypoint** | `net.vanillaoutsider.betterbats.BetterBatsFabricClient` |
| **ModMenu Entrypoint** | `net.vanillaoutsider.betterbats.config.ModMenuIntegration` |

> ☕ *Nota do desenvolvedor*: Se você gosta dos morcegos em revoadas 3D realistas e fertilizando plantações com guano, apoie meu trabalho solo no [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 📖 Visão geral das especificações técnicas

Minecraft 26.2 serves as the primary modern platform anchor for Better Bats. All AI goal stacks, spatial vector physics, and custom GameRules are compiled directly against the updated Mojang mappings and Fabric API toolchain.

---

## 🛠️ Instalação e configuração

1. Place `better-bats-1.1.28+26.2.jar` and `dasik-library-1.8.9.jar` into your server or client `mods/` folder.
2. Ensure **Fabric Loader 0.19.1+** and **Fabric API** are present.
3. Launch Minecraft. On first startup, `better-bats.json` is generated under `.minecraft/config/`.

---

**Links**: [[Matriz de compatibilidade|pt_br-Version-Compatibility]] | [[Tabela de GameRules dinâmicas|pt_br-Dynamic-GameRules-Reference]]