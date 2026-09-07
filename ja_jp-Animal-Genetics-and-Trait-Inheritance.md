# 🧬 動物遺伝学と翼幅・ステータス遺伝システム

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **リポジトリソースコードに関する免責事項**: 本Wikiドキュメントは**リポジトリの最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されているリリース版に含まれない開発中機能を含む場合があります。

| Trait Key | Target Attribute | Modifier Operation | Default Base | Min Bound | Max Bound | Mutation Rule |
|---|---|---|---|---|---|---|
| `scale` | `minecraft:generic.scale` | `ADD_VALUE` | `0.0f` | `0.75f` | `1.30f` | `uniform(0.75f, 1.30f)` |
| `movement_speed` | `minecraft:generic.movement_speed` | `ADD_MULTIPLIED_BASE` | `0.0f` | `-0.04f` | `0.08f` | `uniform(-0.04f, 0.08f)` |
| `attack_damage` | `minecraft:generic.attack_damage` | `ADD_VALUE` | `0.0f` | `1.0f` | `4.0f` | `uniform(1.0f, 4.0f)` |

> ☕ *個人開発者ノート*: 3D BOIDsによるコウモリのリアルな群飛やグアノによる作物施肥を気に入っていただけたら、ぜひ [Ko-fi](https://ko-fi.com/dasikigaijin) でのご支援をお願いします！

---

## 🧬 DasikLibraryを通じた遺伝子登録

Better Bats leverages the standalone genetics engine from `DasikLibrary` (`DasikAnimalGeneticsAPI`). When a bat spawns, individual alleles are generated within continuous Gaussian or uniform intervals. Wingspans visibly vary from tiny micro-bats ($0.75\times$) to giant fruit-bat silhouettes ($1.30\times$), with corresponding flight speed and attack damage attributes scaling proportionately.

---

## 📊 形質範囲と突然変異ルール

$$\text{Wingspan Scale} = 1.0 + \Delta_{\text{gene}} \quad (\Delta \in [-0.25, +0.30])$$
$$\text{Effective Speed} = V_{\text{base}} \times (1.0 + M_{\text{speed}})$$

---

**Next**: [[害虫駆除と急降下戦闘|ja_jp-Pest-Control-and-Predatory-Combat]] | [[動的ゲームルール一覧表|ja_jp-Dynamic-GameRules-Reference]]