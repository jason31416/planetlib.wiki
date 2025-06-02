## Installation (Maven)

Add the following repository and dependency to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.jason31416</groupId>
        <artifactId>planetlib</artifactId>
        <version>[RELEASE VERSION]</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

You should also shade the lib into another location to avoid conflicts via the maven-shade-plugin:
```xml
<relocations>
    <relocation>
        <pattern>cn.jason31416.planetlib</pattern>
        <shadedPattern>[YOUR OWN PATH].planetlib</shadedPattern>
    </relocation>
</relocations>
```