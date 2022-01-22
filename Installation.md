# Installation

![jitpack]

## Maven

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```

```xml
<dependency>
    <groupId>com.github.Zone-Infinity.IBL4J</groupId>
    <artifactId>module-name</artifactId>
    <version>VERSION</version>
</dependency>
```

## Gradle

```gradle
maven { url 'https://jitpack.io' }
```

```gradle
implementation 'com.github.Zone-Infinity.IBL4J:module-name:VERSION'
```

<br>

> **NOTE:** Replace VERSION with the current version and module-name with Module Name from the Table above. <br>
> Make sure to import the Core Library.

| Library   | Module Name   |
|-----------|---------------|
| Core      | ibl4j         |
| JDA       | ibl-jda       |
| Discord4J | ibl-discord4j |
| Javacord  | ibl-javacord  |

<br>

You will also have to import okhttp and jackson-databind because of some jitpack problem.
```xml
<!-- https://github.com/square/okhttp -->
<dependency>
    <groupId>com.squareup.okhttp3</groupId>
    <artifactId>okhttp</artifactId>
    <version>4.9.3</version>
</dependency>

<!-- https://github.com/FasterXML/jackson-databind -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.13.1</version>
</dependency>
```

<br>
<div style="float: left;">

[< Previous<br>Home](Home.md)
</div>
<div style="float: right; text-align: right;">

[Next ><br>Initialization](Initialization.md)
</div>

[jitpack]:https://img.shields.io/jitpack/v/github/Zone-Infinity/IBL4J?style=flat-square