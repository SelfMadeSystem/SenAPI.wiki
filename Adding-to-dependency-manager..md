# Adding to dependency manager.
## Gradle

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```

```groovy
dependencies {
    implementation 'com.github.True-cc:SenAPI:version-here'
}
```
## Maven:

```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```
```xml
	<dependency>
	    <groupId>com.github.True-cc</groupId>
	    <artifactId>SenAPI</artifactId>
	    <version>version-here</version>
	</dependency>
```

# Compiling it with your plugin.
## Gradle
```groovy
jar {
    from {
        configurations.runtimeClasspath.collect { it.isDirectory() ? it : zipTree(it) }
    }
}
```
## Maven
Sorry, you'll have to figure out that yourself; I don't use maven, I use gradle.

### Lilliputian
Or you can use [Lilliputian](https://github.com/GoDead/Lilliputian)