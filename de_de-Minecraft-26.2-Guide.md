# 📦 Minecraft 26.2 Installations- & Technischer Leitfaden

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Quellcode-Hinweis**: Die Dokumentation in diesem Wiki gibt den **aktuellen Stand des Quellcodes im Repository** wieder, einschließlich unfertiger Commits und Entwicklungsfunktionen vor der offiziellen Veröffentlichung auf CurseForge und Modrinth.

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

> ☕ *Solo-Entwickler-Notiz*: Wenn dir die realistischen 3D-Fledermausschwärme und die Guano-Düngung deiner Felder gefallen, unterstütze mich gerne auf [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 📖 Technische Spezifikationsübersicht

Minecraft 26.2 serves as the primary modern platform anchor for Better Bats. All AI goal stacks, spatial vector physics, and custom GameRules are compiled directly against the updated Mojang mappings and Fabric API toolchain.

---

## 🛠️ Installation & Setup

1. Place `better-bats-1.1.28+26.2.jar` and `dasik-library-1.8.9.jar` into your server or client `mods/` folder.
2. Ensure **Fabric Loader 0.19.1+** and **Fabric API** are present.
3. Launch Minecraft. On first startup, `better-bats.json` is generated under `.minecraft/config/`.

---

**Links**: [[Versionskompatibilität|de_de-Version-Compatibility]] | [[Dynamische GameRules-Tabelle|de_de-Dynamic-GameRules-Reference]]