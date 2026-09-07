# 🖥️ HUD 診斷與客戶端設定界面

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **代碼倉庫原始碼免責聲明**：本維基文件反映了**倉庫當前的原始碼狀態**，可能包含領先於 CurseForge 與 Modrinth 上公開發布版本的最新開發提交或未發布功能。

| Parameter | Specification Details |
|---|---|
| **Config File Location** | `.minecraft/config/better-bats.json` |
| **Config Version** | `1` (`public int configVersion = VERSION`) |
| **Config Helper API** | `net.dasik.social.api.config.ConfigHelper` |
| **ModMenu Entrypoint Class** | `net.vanillaoutsider.betterbats.config.ModMenuIntegration` |
| **Optional Screen Builder** | `net.vanillaoutsider.betterbats.config.ClothConfigScreenHelper` |

> ☕ *獨立開發者寄語*：如果你喜歡蝙蝠逼真的三維群飛和鳥糞為莊稼施肥的生態體驗，歡迎在 [Ko-fi](https://ko-fi.com/dasikigaijin) 上支持我的獨立開發！

---

## ⚙️ 設定檔格式 (`better-bats.json`)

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

## 🎮 ModMenu 與 GUI 設定

If **Cloth Config** or **YACL v3** is installed alongside **ModMenu**, pressing the Settings icon in ModMenu opens a graphical configuration screen allowing instant slider adjustments with live tooltips.

---

**Next**: [[動態遊戲規則參考表|zh_tw-Dynamic-GameRules-Reference]] | [[疑難解答與常見問題|zh_tw-Troubleshooting-and-FAQ]]