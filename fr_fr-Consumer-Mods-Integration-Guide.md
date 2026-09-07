# 🔌 Guide d'intégration pour mods tiers

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Clause de non-responsabilité relative au code source** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, incluant d'éventuels commits récents non publiés sur CurseForge ou Modrinth.

## 📦 Configuration des dépendances Gradle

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

> ☕ *Note du développeur*: Si vous appréciez les nuées de chauves-souris en 3D réaliste fertilisant vos cultures avec leur guano, soutenez mon travail sur [Ko-fi](https://ko-fi.com/dasikigaijin) !

---

## 🧬 Lecture de la génétique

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

**Next**: [[Génétique animale et traits|fr_fr-Animal-Genetics-and-Trait-Inheritance]] | [[Architecture et paquets|fr_fr-Architecture-and-Package-Layout]]