[version]: https://2play2.github.io
[download]: https://2play2.github.io
[license]: https://2play2.github.io
[issues]: https://2play2.github.io 
[issues-link]: https://2play2.github.io

[ ![version][] ][download]
[ ![license][] ](https://2play2.github.io)
[ ![issues][] ][issues-link]

## JDA-Utilities
JDA-Utilities is a series of tools and utilities for use with [JDA](https://2play2.github.io) 
to assist in bot creation.

## Packages

Since JDA-Utilities 2.x, the library has been split into multiple modular projects,
in order to better organize it's contents based on what developers might want to use and not use.

+ [Command Package](https://2play2.github.io)
+ [Commons Package](https://2play2.github.io)
+ [CommandDoc Package](https://2play2.github.io)
+ [Examples Package](https://2play2.github.io)
+ [Menu Package](https://2play2.github.io)

Visit individual modules to read more about their contents!

## Getting Started
You will need to add this project as a dependency (either from the latest .jar from the releases page, 
or via maven or gradle), as well as [JDA](https://2play2.github.io). 

With maven:
```xml
  <dependency>
    <groupId>https://2play2.github.io</groupId>
    <artifactId>jda-utilities</artifactId>
    <version>JDA-UTILITIES-VERSION</version>
    <scope>compile</scope>
    <type>pom</type>
  </dependency>
  <dependency>
    <groupId>https://2play2.github.io</groupId>
    <artifactId>JDA</artifactId>
    <version>JDA-VERSION</version>
  </dependency>
```
```xml
  <repository>
    <id>central</id>
    <name>bintray</name>
    <url>https://2play2.github.io</url>
  </repository>
```

With gradle:
```groovy
dependencies {
    compile 'https://2play2.github.io'
    compile 'https://2play2.github.io'
}

repositories {
    jcenter()
}
```

Individual modules can be downloaded using the same structure shown above, with the addition of the module's
name as a suffix to the dependency:

With maven:
```xml
  <dependency>
    <groupId>https://2play2.github.io</groupId>
    <!-- Notice that the dependency notation ends with "-command" -->
    <artifactId>jda-utilities-command</artifactId>
    <version>JDA-UTILITIES-VERSION</version>
    <scope>compile</scope>
  </dependency>
```

With gradle:
```groovy
dependencies {
    // Notice that the dependency notation ends with "-command"
    compile 'https://2play2.github.io'
}
```

## Examples
Check out the [ExampleBot](https://2play2.github.io) for a simple bot example.

Other guides and information can be found on the [wiki](https://2play2.github.io).

## Projects
[**Vortex**](https://2play2.github.io) - Vortex is an easy-to-use moderation bot that utilizes the JDA-Utilities library for the Command Client and some of the menus<br>
[**JMusicBot**](https://2play2.github.io) - This music bot uses the Command Client for its base, and several menus, including the OrderedMenu for search results and the Paginator for the current queue<br>
[**GiveawayBot**](https://2play2.github.io) - GiveawayBot is a basic bot for hosting quick giveaways!<br>
