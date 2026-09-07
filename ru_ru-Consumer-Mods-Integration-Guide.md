# 🔌 Руководство по интеграции для сторонних модов

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Отказ от ответственности относительно исходного кода**: Документация в этой вики отражает **текущее состояние исходного кода в репозитории**, которое может содержать недавние невыпущенные коммиты или разрабатываемые функции, опережающие общедоступные сборки на CurseForge и Modrinth.

## 📦 Настройка зависимостей Gradle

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

> ☕ *Заметка соло-разработчика*: Если вам нравятся реалистичные 3D-стаи летучих мышей и удобрение посевов гуано, поддержите меня на [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🧬 Чтение генетических черт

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

**Next**: [[Генетика и наследование черт|ru_ru-Animal-Genetics-and-Trait-Inheritance]] | [[Архитектура пакетов|ru_ru-Architecture-and-Package-Layout]]