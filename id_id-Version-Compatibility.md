# 📦 Matriks Kompatibilitas Versi & Modloader

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Pernyataan Sumber Repositori**: Dokumentasi di Wiki ini mencerminkan **kondisi kode sumber terkini di repositori**, yang mungkin memuat komit atau fitur pengembangan yang belum dirilis di CurseForge atau Modrinth.

| Minecraft Target | Mod Version | Build JAR Name | DasikLibrary Version | Compatibility Status |
|---|---|---|---|---|
| **MC 26.3** (Modern Lead) | `1.1.39+26.3` | `better-bats-1.1.39+26.3.jar` | `>=1.8.39` | 🟢 Active Mainline Release |
| **MC 26.2** (Modern Predecessor) | `1.1.28+26.2` | `better-bats-1.1.28+26.2.jar` | `>=1.8.9` | 🟢 Active Mainline Release |
| **MC 26.1.2** (Legacy Anchor) | `1.1.20-26.1.2` | `better-bats-1.1.20-26.1.2.jar` | `>=1.8.0` | 🟡 Maintained Legacy Branch |

> ☕ *Catatan Pengembang Solo*: Jika Anda menyukai kawanan kelelawar 3D BOIDs yang realistis dan pemupukan tanaman otomatis dengan guano, dukung karya saya di [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🔒 Prinsip 1 Jar 1 Version & Batasan Ketat

Better Bats strictly enforces the **1 Jar 1 Version** architectural mandate:
- **`fabric.mod.json` Bounds**: Each compiled artifact declares strict upper and lower version bounds (`"minecraft": ">=26.2 <26.3"`), preventing illegal multi-version classloading failures.
- **`ModVersionGuard`**: An automatic security check validates the running Minecraft environment on initialization. If loaded on an unsupported minor version, it halts gracefully with descriptive telemetry rather than crashing bytecode pipelines.

---

## 🧭 Dependensi Arsitektural

- [[Panduan Teknis MC 26.2|id_id-Minecraft-26.2-Guide]]
- [[Setup Pengembang & Build|id_id-Developer-Setup-and-Building]]
- [[Panduan Integrasi Mod Luar|id_id-Consumer-Mods-Integration-Guide]]