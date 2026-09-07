# 🌱 鳥糞生成與農作物施肥

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **代碼倉庫原始碼免責聲明**：本維基文件反映了**倉庫當前的原始碼狀態**，可能包含領先於 CurseForge 與 Modrinth 上公開發布版本的最新開發提交或未發布功能。

| Parameter | Specification Details |
|---|---|
| **NBT Persistence Tag** | `betterbats:guano_ticks` (Integer) |
| **Default Timer Threshold** | `12000 ticks` ($600\text{ seconds} / 10\text{ minutes}$) |
| **Speed GameRule Key** | `better-bats:bat_guano_threshold` |
| **Item Drop GameRule Key** | `better-bats:bat_drop_guano_item` (Default: `false`) |
| **Crop Target Interface** | `net.minecraft.world.level.block.BonemealableBlock` |
| **Farmland Search Depth** | Up to `20 blocks` vertically below roost position |
| **Fertilizer Particles** | `HAPPY_VILLAGER` (Success) / `MYCELIUM` (Soil drop) |
| **Item Entity Drop** | `minecraft:bone_meal` (When item drop enabled) |

> ☕ *獨立開發者寄語*：如果你喜歡蝙蝠逼真的三維群飛和鳥糞為莊稼施肥的生態體驗，歡迎在 [Ko-fi](https://ko-fi.com/dasikigaijin) 上支持我的獨立開發！

---

## ⌛ 鳥糞累積與施肥觸發

While a bat is roosting (`isResting() == true`), each game tick increments its internal `guano_ticks` counter. Once the counter reaches the threshold specified by `better-bats:bat_guano_threshold`:
1. A downward raycast checks up to 20 blocks below the bat's position.
2. If a `BonemealableBlock` (e.g. wheat, carrots, potatoes, beetroots) is detected, bone meal fertilization is applied automatically with green `HAPPY_VILLAGER` sparkles.
3. If `better-bats:bat_drop_guano_item` is `true`, a physical `minecraft:bone_meal` item drops at the ground coordinate.
4. The `guano_ticks` counter resets to `0`.

---

## 🌾 農作物與土壤反應

$$\text{Fertilization Interval} = \frac{T_{\text{threshold}}}{20.0} \quad (\text{seconds})$$

Setting `bat_guano_threshold` to a lower value increases the frequency of automatic crop fertilization.

---

**Next**: [[動態遊戲規則參考表|zh_tw-Dynamic-GameRules-Reference]] | [[蝙蝠生態與日間棲息|zh_tw-Bat-Ecology-and-Photophobia]]