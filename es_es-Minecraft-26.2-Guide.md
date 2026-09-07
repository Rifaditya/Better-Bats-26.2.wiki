# 📦 Guía técnica y de instalación de Minecraft 26.2

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes o características en desarrollo no disponibles aún en CurseForge o Modrinth.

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

> ☕ *Nota del desarrollador*: Si disfrutas de los murciélagos en bandadas 3D realistas y fertilizando cultivos con guano, ¡apoya mi trabajo en [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 📖 Especificaciones técnicas centrales

Minecraft 26.2 serves as the primary modern platform anchor for Better Bats. All AI goal stacks, spatial vector physics, and custom GameRules are compiled directly against the updated Mojang mappings and Fabric API toolchain.

---

## 🛠️ Instalación y configuración

1. Place `better-bats-1.1.28+26.2.jar` and `dasik-library-1.8.9.jar` into your server or client `mods/` folder.
2. Ensure **Fabric Loader 0.19.1+** and **Fabric API** are present.
3. Launch Minecraft. On first startup, `better-bats.json` is generated under `.minecraft/config/`.

---

**Links**: [[Compatibilidad de versiones|es_es-Version-Compatibility]] | [[Tabla de reglas GameRules|es_es-Dynamic-GameRules-Reference]]