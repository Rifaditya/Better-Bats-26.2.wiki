# 🤖 行動プロファイル、Goalフラグと状態アクセサ

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **リポジトリソースコードに関する免責事項**: 本Wikiドキュメントは**リポジトリの最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されているリリース版に含まれない開発中機能を含む場合があります。

## 📊 AI Goal 優先順位マトリクス

All custom goals set move flags (`this.setFlags(EnumSet.of(Goal.Flag.MOVE))`) to prevent conflicting movement vector calculations:

| Priority Level | Goal Class | Activation Condition | Behavior Summary |
|---|---|---|---|
| **Priority 1** | `BatPanicGoal` | Acoustic vibration detected (`distSq < 256.0`) | Instant flock dispersion, rapid fleeing away from disturbance |
| **Priority 2** | `BatSleepGoal` | Daytime (`world.isDay()`) or darkness retreat | Seeks dark ceilings, stalactites, lanterns; hangs inverted |
| **Priority 3** | `BatHuntLightGoal` | Nighttime & artificial light within `10 blocks` | Approaches lantern/torch, transitions into circular banking orbit |
| **Priority 4** | `BatDiveBombGoal` | Silverfish / Endermite within `8 blocks` | Ascends, locks target, delivers high-speed dive-bomb impact |
| **Priority 5** | `BatFlightHelper` / Flocking | Airborne, no high-priority interrupts | Continuous 3D BOIDs cohesion, alignment, separation flight |

> ☕ *個人開発者ノート*: 3D BOIDsによるコウモリのリアルな群飛やグアノによる作物施肥を気に入っていただけたら、ぜひ [Ko-fi](https://ko-fi.com/dasikigaijin) でのご支援をお願いします！

---

## 🔌 BatStateAccessor インターフェース

`BatStateAccessor` allows external mods or internal mixins to inspect live bat state without reflection:
```java
public interface BatStateAccessor {
    boolean betterbats$isPanicking();
    boolean betterbats$isHuntingLight();
    BlockPos betterbats$getTargetLightPos();
}
```

---

**See also**: [[アーキテクチャとパッケージ|ja_jp-Architecture-and-Package-Layout]] | [[他Mod向け連携ガイド|ja_jp-Consumer-Mods-Integration-Guide]]