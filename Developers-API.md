## Setup the API

### JAR
In case you want to manually add the API jar, you can download it here: [releases](https://github.com/xtomyserrax/StaffFacilities/releases)

### Maven Repository
If you are using Maven you can use this to download the dependency:

```xml
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>

<dependency>
  <groupId>com.github.xtomyserrax</groupId>
  <artifactId>StaffFacilities</artifactId>
  <version>5.0.6.0</version> // The latest TAG
</dependency>
```

### Gradle Repository
If you are using Gradle you can use this to download the dependency:

```xml
allprojects {
	repositories {
		maven { url 'https://jitpack.io' }
	}
}

dependencies {
	implementation 'com.github.xtomyserrax:StaffFacilities:5.0.6.0'
}
```

## API
Once you have already added the API to your build path, you can start using our API. Remember to add StaffFacilities as a depend or soft-depend on your plugin.yml file!

### Events

### Methods