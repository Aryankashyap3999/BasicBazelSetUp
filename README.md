# Set up of basic gradle using cli: 

```commandline
    gradle init --use-defaults --type java-application
```
Above command is for setup basic gradle project

```commandline
    ./gradlew build
```

To prepare a jar which is executable, you need to setup manifest property in `build.gradle` to identify main class to execute

```commandline
jar {
    manifest {
        attributes(
            'Main-Class': 'org.example.Main'
        )
    }
}
```

Above command is to build your project

```commandline
    ./gradlew jar
```
Above command can build new jar file in `build/libs` folder

```commandline
    java -jar build/libs/filename.jar
```
Above code can execute your code