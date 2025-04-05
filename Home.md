# **Welcome to the Princ wiki!**

[![CurseForge](https://img.shields.io/badge/CurseForge-0?style=for-the-badge&logo=curseforge&color=black)](https://www.curseforge.com/minecraft/mc-mods/princ)
[![MyProfile](https://img.shields.io/badge/My%20Profile-0?style=for-the-badge&logo=modrinth&color=teal)](https://modrinth.com/user/PrinceParshia)
[![Organization](https://img.shields.io/badge/Organization-0?style=for-the-badge&logo=modrinth&color=grey)](https://modrinth.com/organization/cre8to-team)
[![Donate@CupOfCoffee](https://img.shields.io/badge/donate%20a%20cup%20of%20coffee-0?style=for-the-badge&logo=patreon&color=black)](https://patreon.com/PrinceParshia)<img src="https://raw.githubusercontent.com/PrinceParshia/Idk/refs/heads/main/coffee.gif" width="36" height="36">

---
## 📗 DESCRIPTION

A cursed and simple modding library used in my mods to make codes look polished and smaller. Only for me I guess? or if you can understand you can use it for sure! Ah, another thing... i used mojamps (Official Mojang Mappings) to make it.

## 📜 HOW TO USE?

In the build.gradle file:

```
repositories {
    // ...
    maven {
        url = "https://api.modrinth.com/maven"
    }
}
```

Check versions to get the correct version.

```
dependencies {
    modImplementation "maven.modrinth:princ:version"
}
```

## 📝 TUTORIAL

I dont wanna explain so understand all yourself.


<details>
<summary>⌨️ Key Binding Registry</summary>

Register a new keybinding:

```
@Override
public void onInitialize() {
    PrincKeyMappingHelper.registerKeyMapping(
            "key.name",
            InputConstants.Type.KEYSYM/SCANCODE/MOUSE,
            GLFW.GLFW_KEY_RIGHT_SHIFT,
            "category.mymod",
            (client, thisKey) -> {
                if (thisKey.consumeClick()){
                    // ...
                }
            }
    );
}
```

Register an existing keybinding:

```
@Override
public void onInitialize() {
    KeyMapping myKey = new KeyMapping(
            "key.name",
            InputConstants.Type.KEYSYM/SCANCODE/MOUSE,
            GLFW.GLFW_KEY_RIGHT_SHIFT,
            "category.mymod"
    );

    PrincKeyMappingHelper.registerExternalKeyMapping(myKey, client -> {
        if (myKey.consumeClick()) {
            // ...
        }
    });
}
```

Check a key press universally (While in any screen):

```
if (PrincKeyMappingHelper.isKeyDown(myKey)) {
    // ...
}
```

</details>