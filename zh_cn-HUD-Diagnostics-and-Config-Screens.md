# 🖥️ HUD 诊断与客户端配置界面

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **代码仓库源码免责声明**：本维基文档反映了**仓库当前的源代码状态**，可能包含领先于 CurseForge 与 Modrinth 上公开发布版本的最新开发提交或未发布功能。

| Parameter | Specification Details |
|---|---|
| **Config File Location** | `.minecraft/config/better-bats.json` |
| **Config Version** | `1` (`public int configVersion = VERSION`) |
| **Config Helper API** | `net.dasik.social.api.config.ConfigHelper` |
| **ModMenu Entrypoint Class** | `net.vanillaoutsider.betterbats.config.ModMenuIntegration` |
| **Optional Screen Builder** | `net.vanillaoutsider.betterbats.config.ClothConfigScreenHelper` |

> ☕ *独立开发者寄语*：如果你喜欢蝙蝠逼真的三维群飞和鸟粪为庄稼施肥的生态体验，欢迎在 [Ko-fi](https://ko-fi.com/dasikigaijin) 上支持我的独立开发！

---

## ⚙️ 配置文件格式 (`better-bats.json`)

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

## 🎮 ModMenu 与 GUI 配置

If **Cloth Config** or **YACL v3** is installed alongside **ModMenu**, pressing the Settings icon in ModMenu opens a graphical configuration screen allowing instant slider adjustments with live tooltips.

---

**Next**: [[动态游戏规则参考表|zh_cn-Dynamic-GameRules-Reference]] | [[疑难解答与常见问题|zh_cn-Troubleshooting-and-FAQ]]