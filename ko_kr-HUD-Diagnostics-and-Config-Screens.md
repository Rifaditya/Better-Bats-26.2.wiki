# 🖥️ HUD 진단 및 클라이언트 설정 화면

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **저장소 소스 코드 면책 조항**: 본 위키 문서는 **저장소의 현재 소스 코드 상태**를 반영하며, CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 미출시 커밋이나 개발 중인 기능을 포함할 수 있습니다.

| Parameter | Specification Details |
|---|---|
| **Config File Location** | `.minecraft/config/better-bats.json` |
| **Config Version** | `1` (`public int configVersion = VERSION`) |
| **Config Helper API** | `net.dasik.social.api.config.ConfigHelper` |
| **ModMenu Entrypoint Class** | `net.vanillaoutsider.betterbats.config.ModMenuIntegration` |
| **Optional Screen Builder** | `net.vanillaoutsider.betterbats.config.ClothConfigScreenHelper` |

> ☕ *1인 개발자 노트*: 사실적인 3D BOIDs 군집 비행과 농작물을 비옥하게 만드는 구아노 시비 시스템이 마음에 드셨다면, [Ko-fi](https://ko-fi.com/dasikigaijin)에서 개발자를 후원해 주세요!

---

## ⚙️ 설정 파일 형식 (`better-bats.json`)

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

## 🎮 ModMenu 및 GUI 설정

If **Cloth Config** or **YACL v3** is installed alongside **ModMenu**, pressing the Settings icon in ModMenu opens a graphical configuration screen allowing instant slider adjustments with live tooltips.

---

**Next**: [[동적 게임 규칙(GameRules) 목록|ko_kr-Dynamic-GameRules-Reference]] | [[문제 해결 및 자주 묻는 질문(FAQ)|ko_kr-Troubleshooting-and-FAQ]]