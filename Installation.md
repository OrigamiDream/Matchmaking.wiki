### Maven
Add repository
```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```
Add to dependencies
```xml
	<dependency>
	    <groupId>com.github.OrigamiDream</groupId>
	    <artifactId>Matchmaking</artifactId>
	    <version>-SNAPSHOT</version>
	</dependency>
```

### Gradle
Add repository
```gradle
	allprojects {
		repositories {
			maven { url 'https://jitpack.io' }
		}
	}
```
Add dependency
```gradle
	dependencies {
	        implementation 'com.github.OrigamiDream:Matchmaking:-SNAPSHOT'
	}
```