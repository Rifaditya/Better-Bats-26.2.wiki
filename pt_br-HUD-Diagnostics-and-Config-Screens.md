# 🖥️ Diagnósticos HUD e telas de configuração

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre o Código-Fonte do Repositório**: A documentação desta Wiki reflete o **estado atual do código-fonte no repositório**, podendo incluir commits recentes ou recursos em desenvolvimento não lançados no CurseForge ou Modrinth.

| Parameter | Specification Details |
|---|---|
| **Config File Location** | `.minecraft/config/better-bats.json` |
| **Config Version** | `1` (`public int configVersion = VERSION`) |
| **Config Helper API** | `net.dasik.social.api.config.ConfigHelper` |
| **ModMenu Entrypoint Class** | `net.vanillaoutsider.betterbats.config.ModMenuIntegration` |
| **Optional Screen Builder** | `net.vanillaoutsider.betterbats.config.ClothConfigScreenHelper` |

> ☕ *Nota do desenvolvedor*: Se você gosta dos morcegos em revoadas 3D realistas e fertilizando plantações com guano, apoie meu trabalho solo no [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## ⚙️ Formato de configuração (`better-bats.json`)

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

## 🎮 ModMenu e interface gráfica

If **Cloth Config** or **YACL v3** is installed alongside **ModMenu**, pressing the Settings icon in ModMenu opens a graphical configuration screen allowing instant slider adjustments with live tooltips.

---

**Next**: [[Tabela de GameRules dinâmicas|pt_br-Dynamic-GameRules-Reference]] | [[Perguntas frequentes e FAQ|pt_br-Troubleshooting-and-FAQ]]