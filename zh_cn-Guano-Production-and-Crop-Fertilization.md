# 🌱 鸟粪生成与农作物施肥

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **代码仓库源码免责声明**：本维基文档反映了**仓库当前的源代码状态**，可能包含领先于 CurseForge 与 Modrinth 上公开发布版本的最新开发提交或未发布功能。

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

> ☕ *独立开发者寄语*：如果你喜欢蝙蝠逼真的三维群飞和鸟粪为庄稼施肥的生态体验，欢迎在 [Ko-fi](https://ko-fi.com/dasikigaijin) 上支持我的独立开发！

---

## ⌛ 鸟粪累积与施肥触发

While a bat is roosting (`isResting() == true`), each game tick increments its internal `guano_ticks` counter. Once the counter reaches the threshold specified by `better-bats:bat_guano_threshold`:
1. A downward raycast checks up to 20 blocks below the bat's position.
2. If a `BonemealableBlock` (e.g. wheat, carrots, potatoes, beetroots) is detected, bone meal fertilization is applied automatically with green `HAPPY_VILLAGER` sparkles.
3. If `better-bats:bat_drop_guano_item` is `true`, a physical `minecraft:bone_meal` item drops at the ground coordinate.
4. The `guano_ticks` counter resets to `0`.

---

## 🌾 农作物与土壤反应

$$\text{Fertilization Interval} = \frac{T_{\text{threshold}}}{20.0} \quad (\text{seconds})$$

Setting `bat_guano_threshold` to a lower value increases the frequency of automatic crop fertilization.

---

**Next**: [[动态游戏规则参考表|zh_cn-Dynamic-GameRules-Reference]] | [[蝙蝠生态与日间栖息|zh_cn-Bat-Ecology-and-Photophobia]]