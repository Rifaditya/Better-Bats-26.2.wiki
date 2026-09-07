# 🔌 Guía de integración para mods de terceros

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes o características en desarrollo no disponibles aún en CurseForge o Modrinth.

## 📦 Configuración de dependencias Gradle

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

> ☕ *Nota del desarrollador*: Si disfrutas de los murciélagos en bandadas 3D realistas y fertilizando cultivos con guano, ¡apoya mi trabajo en [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🧬 Lectura de genética de murciélagos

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

**Next**: [[Genética animal y rasgos|es_es-Animal-Genetics-and-Trait-Inheritance]] | [[Arquitectura y paquetes|es_es-Architecture-and-Package-Layout]]