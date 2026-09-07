# 📦 Matriz de compatibilidad de versiones y cargadores

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes o características en desarrollo no disponibles aún en CurseForge o Modrinth.

| Minecraft Target | Mod Version | Build JAR Name | DasikLibrary Version | Compatibility Status |
|---|---|---|---|---|
| **MC 26.3** (Modern Lead) | `1.1.39+26.3` | `better-bats-1.1.39+26.3.jar` | `>=1.8.39` | 🟢 Active Mainline Release |
| **MC 26.2** (Modern Predecessor) | `1.1.28+26.2` | `better-bats-1.1.28+26.2.jar` | `>=1.8.9` | 🟢 Active Mainline Release |
| **MC 26.1.2** (Legacy Anchor) | `1.1.20-26.1.2` | `better-bats-1.1.20-26.1.2.jar` | `>=1.8.0` | 🟡 Maintained Legacy Branch |

> ☕ *Nota del desarrollador*: Si disfrutas de los murciélagos en bandadas 3D realistas y fertilizando cultivos con guano, ¡apoya mi trabajo en [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🔒 Principio 1 Jar 1 Version y límites estrictos

Better Bats strictly enforces the **1 Jar 1 Version** architectural mandate:
- **`fabric.mod.json` Bounds**: Each compiled artifact declares strict upper and lower version bounds (`"minecraft": ">=26.2 <26.3"`), preventing illegal multi-version classloading failures.
- **`ModVersionGuard`**: An automatic security check validates the running Minecraft environment on initialization. If loaded on an unsupported minor version, it halts gracefully with descriptive telemetry rather than crashing bytecode pipelines.

---

## 🧭 Dependencias arquitectónicas

- [[Guía técnica de MC 26.2|es_es-Minecraft-26.2-Guide]]
- [[Compilación y desarrollo|es_es-Developer-Setup-and-Building]]
- [[Integración para otros mods|es_es-Consumer-Mods-Integration-Guide]]