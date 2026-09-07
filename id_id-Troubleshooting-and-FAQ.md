# ❓ Pemecahan Masalah & Pertanyaan Umum (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Pernyataan Sumber Repositori**: Dokumentasi di Wiki ini mencerminkan **kondisi kode sumber terkini di repositori**, yang mungkin memuat komit atau fitur pengembangan yang belum dirilis di CurseForge atau Modrinth.

## ❓ Tanya Jawab Sering Diajukan

### Q1: Why are bats not spawning in my world?
1. Check the active GameRule value using `/gamerule better-bats:bat_spawn_weight`. If set to `0`, spawning is completely disabled.
2. Remember that surface spawning requires nighttime or dark forest overhangs (`Sky Light <= 7`) over valid spawn blocks (`#minecraft:bats_spawnable_on`).

### Q2: Why are changes in `better-bats.json` not taking effect in my existing world?
Config file options provide default values for **newly created worlds**. In existing worlds, GameRules take precedence. Use `/gamerule` or the in-game World Edit GameRules screen to update settings on an active world.

### Q3: Why do bats scatter suddenly in caves?
Bats possess acoustic sensitivity. Sprinting without sneaking, exploding TNT, or mining blocks nearby triggers the panic scattering response (`BatPanicGoal`).

> ☕ *Catatan Pengembang Solo*: Jika Anda menyukai kawanan kelelawar 3D BOIDs yang realistis dan pemupukan tanaman otomatis dengan guano, dukung karya saya di [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

**Guides**: [[Tabel GameRules Dinamis|id_id-Dynamic-GameRules-Reference]] | [[Diagnostik HUD & Menu Klien|id_id-HUD-Diagnostics-and-Config-Screens]]