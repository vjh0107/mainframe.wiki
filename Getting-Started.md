Making a production plugin with SpringBukkit is strongly recommended because of these reasons:
- Published on MavenCentral, so your plugin will never break due to API breaking issues.
- Plugins have a different Spring application context and different class loaders, there is no (library) conflict issue.
- By exposing `application.config` to the server admins who use the plugin, it provides powerful customization.

So, let's start with adding SpringBukkit dependencies to your project.

![Maven Central](https://img.shields.io/maven-central/v/kr.summitsystems/spring-bukkit-core.svg?label=Maven%20Central)

```kotlin
dependencies {
    implementation("kr.summitsystems:spring-bukkit-starter:<version>")
}
```
If you have any understanding of Gradle scripting, you can use other configurations(api/compileOnly) if needed.