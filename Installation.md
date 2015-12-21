> [Wiki](Home) ▸ **Installation**

The library is made available in two ways, as a normal Maven-style dependency and as a Spark Package.

## Managed Dependency
### Using cookie-datasets in your Apache Maven build
To build with [Apache Maven](http://maven.apache.org/), add the dependencies listed below to your `pom.xml` file.
```
<dependencies>
  <dependency>
    <groupId>ai.cookie</groupId>
    <artifactId>cookie-datasets_2.10</artifactId>
    <version>0.1.0</version>
  </dependency>
</dependencies>
```

### Using cookie-datasets in your Gradle build
To build with [Gradle](https://docs.gradle.org/), add the dependencies listed below to your `build.gradle` file.
```
dependencies {
  compile group: 'ai.cookie', name: 'cookie-datasets_2.10', version: '0.1.0'
}
```

### Using cookie-datasets in your sbt build
To build with [sbt](http://www.scala-sbt.org/), add the dependencies listed below to your `build.sbt` file.
```
libraryDependencies += "ai.cookie" % "cookie-datasets_2.10" % "0.1.0"
```

## Spark Package
_Coming Soon_
