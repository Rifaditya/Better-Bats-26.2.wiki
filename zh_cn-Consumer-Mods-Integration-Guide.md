# 🔌 第三方模组集成指南

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **代码仓库源码免责声明**：本维基文档反映了**仓库当前的源代码状态**，可能包含领先于 CurseForge 与 Modrinth 上公开发布版本的最新开发提交或未发布功能。

## 📦 Gradle 依赖配置

Add DasikLibrary and Better Bats to your `build.gradle`:
```groovy
repositories {
    maven { url = 'https://api.modrinth.com/maven' }
}

dependencies {
    modImplementation 'maven.modrinth:dasik-library:1.8.9'
    modImplementation 'maven.modrinth:vo-better-bats:1.1.28+26.2'
}
```

> ☕ *独立开发者寄语*：如果你喜欢蝙蝠逼真的三维群飞和鸟粪为庄稼施肥的生态体验，欢迎在 [Ko-fi](https://ko-fi.com/dasikigaijin) 上支持我的独立开发！

---

## 🧬 读取蝙蝠遗传学属性

Query individual bat genetics using `DasikAnimalGeneticsAPI`:
```java
import net.dasik.api.genetics.DasikAnimalGeneticsAPI;
import net.minecraft.world.entity.ambient.Bat;

public class MyBatAddon {
    public static void inspectBat(Bat bat) {
        float wingspan = DasikAnimalGeneticsAPI.getTrait(bat, "scale", 1.0f);
        float speedBonus = DasikAnimalGeneticsAPI.getTrait(bat, "movement_speed", 0.0f);
        float attackDamage = DasikAnimalGeneticsAPI.getTrait(bat, "attack_damage", 1.0f);
    }
}
```

---

**Next**: [[动物遗传学与性状继承|zh_cn-Animal-Genetics-and-Trait-Inheritance]] | [[系统架构与包结构|zh_cn-Architecture-and-Package-Layout]]