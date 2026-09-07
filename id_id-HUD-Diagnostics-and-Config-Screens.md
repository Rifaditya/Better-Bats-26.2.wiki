# 🖥️ Diagnostik HUD & Layar Konfigurasi Klien

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Pernyataan Sumber Repositori**: Dokumentasi di Wiki ini mencerminkan **kondisi kode sumber terkini di repositori**, yang mungkin memuat komit atau fitur pengembangan yang belum dirilis di CurseForge atau Modrinth.

| Parameter | Specification Details |
|---|---|
| **Config File Location** | `.minecraft/config/better-bats.json` |
| **Config Version** | `1` (`public int configVersion = VERSION`) |
| **Config Helper API** | `net.dasik.social.api.config.ConfigHelper` |
| **ModMenu Entrypoint Class** | `net.vanillaoutsider.betterbats.config.ModMenuIntegration` |
| **Optional Screen Builder** | `net.vanillaoutsider.betterbats.config.ClothConfigScreenHelper` |

> ☕ *Catatan Pengembang Solo*: Jika Anda menyukai kawanan kelelawar 3D BOIDs yang realistis dan pemupukan tanaman otomatis dengan guano, dukung karya saya di [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## ⚙️ Format File Konfigurasi (`better-bats.json`)

```json
{
  "configVersion": 1,
  "batSpawnWeight": 30,
  "batGuanoThreshold": 12000,
  "batDropGuanoItem": false,
  "batPhototaxis": true,
  "batPestControl": true,
  "batPanicVibrations": true,
  "batFlocking": true,
  "batAltitudeCaps": true,
  "batGeneticsEnabled": true
}
```

---

## 🎮 Integrasi ModMenu & GUI

If **Cloth Config** or **YACL v3** is installed alongside **ModMenu**, pressing the Settings icon in ModMenu opens a graphical configuration screen allowing instant slider adjustments with live tooltips.

---

**Next**: [[Tabel GameRules Dinamis|id_id-Dynamic-GameRules-Reference]] | [[Tanya Jawab & Masalah (FAQ)|id_id-Troubleshooting-and-FAQ]]