# Setup
## Adding the mod to 
First, add the repository to your `build.gradle` like this:
```gradle
repositories {
  maven {
    name = "TomTheGeek-mods"
    url = "https://dl.bintray.com/tomthegeek/mods/"
  }
}
```
Then, add the dependency to your mod and `include()` it
```gradle
dependencies {
  // [...] Minecraft, mappings, loader, etc.
  modImplementation() {
    exclude group: "net.fabricmc.fabric-api"
  }
}
```
# Usage
On the client, you can use the `ChatIconsApi` class to add messages with icons, eg.
```java
package me.geek.tom.example.mod;

// [...]
import me.geek.tom.chaticons.api.ChatIconsApi;

public class SomeInterestingClass {
  // [...]
  public void someInterestingMethod() {
    // [...]
    ChatIconsApi.addChatMessageWithIcon(MinecraftClient.getInstance(), new LiteralText("hello, world!"), new Identifier(MOD_ID, "textures/some_texture.png"));
  }
}