# VK CHAT

Плагин соединяет чат майнкрафта и вк.

Тема на [rubukkit](http://rubukkit.org/threads/chat-vkchat-v2-0-svjazhi-chat-minecraft-i-vk-com.161915/)


## Ceriel compatibility patch (3.0.5-vkru)

- VK API endpoint moved to `api.vk.ru`.
- OAuth endpoint moved to `oauth.vk.ru`.
- Generated clickable VK links now use `vk.ru`.
- VK API version bumped from 5.101 to 5.199.
- Bukkit API compile baseline raised to 1.21.4; plugin metadata minimum set to 1.20.
- Build/test status: source changes made, Gradle build could not be run in this environment because Gradle is not installed and external downloads are unavailable.


### Build (Java 21 / Gradle 8.14+)

Run `gradle createFatJar`. The combined plugin JAR is written to `jars/VkChat.jar`.

The VK API/OAuth host changes are included in this patched source. This archive has not been
compiled in this environment: Gradle is unavailable and outbound DNS/network access is blocked.
