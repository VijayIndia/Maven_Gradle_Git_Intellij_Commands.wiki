**Jar Usage:**<br>

|Jar  Name|Jar Usage|Notes|
|---------|----------|---|
|[slf4j-api](https://mvnrepository.com/artifact/org.slf4j/slf4j-api)|Mandatory Logging jar Requirement for Spring|Either slf4j or common-logging.jar among which slf4j is easy to use|
|[spring-beans](https://mvnrepository.com/artifact/org.springframework/spring-beans)|Loading beans defined in context.xml||
|[spring-context](https://mvnrepository.com/artifact/org.springframework/spring-context)|Its required for defining Application Context||
|[spring-core](https://mvnrepository.com/artifact/org.springframework/spring-core)|Its used for main Spring functionalities||
|[spring-orm](https://mvnrepository.com/artifact/org.springframework/spring-orm)|Hibernate Template or Jdbc template support||
|[lombok]()|For removing Constructors,getters and Setters||

**Maven Build Plugin Usage:**<br>

Maven doesn’t know how to compile the code or even to make a JAR file.<br>
All work of Maven is delegated to using plugins.<br>
Maven Plugin is a collection of goals. i.e A single plugin can have more than 1 goal.<br>

|Plugin Name|Plugin Usage||
|-----------|------------|-----|
|spring-boot-maven-plugin|For Packaging Executable jar||
|maven-enforcer-plugin|For Banned Dependencies check||
|jacoco-maven-plugin|For TestCoverage Report||
|maven-release-plugin|Releasing build after tagging||
|maven-javadoc-plugin|Releasing javadoc plugin||
|maven-compiler-plugin|Its necessary to use this plugin as to overwrite default Java compiler source and target versions 1.5 ||

**Maven Commands :**

|Running Command|Action|
|-----|-|
|Clean|Deletes the Existing Target folder |
|Compile|Compiles the Maven Project |
|test|Test the Existing build|
|install|Moves the war/jar file to .m2 directory|
|release:prepare|Releasing the Jar/war , renaming the version without snapshot version|
|release:perform|Uploading the Jar/War to Nexus|
|release:clean|Cleaning up failed build releases|
|release:update-version|It performs Normal Version update to the project like release:perform but without making changes such as tagging|

**Maven Release flow:**<br>
![Mvn_Release](https://user-images.githubusercontent.com/15185122/209479794-c1d4fc8c-c67e-4461-b4a9-92a5493e6d0f.jpeg)

