Maven Plugin:

1. Maven doesn’t know how to compile the code or even to make a JAR file.
 
2. All work of Maven is delegated to using plugins.

3. Maven Plugin is a collection of goals. i.e A single plugin can have more than 1 goal.

Ex:archetype:install //archetype-plugin,install-goal



The following are the example of how plugin

**pluginName:goal** Ex:surefire:test //surefire is the plugin,test is a goal

 

**1. Maven Compiler Plugin:** 

We should always use this plugin in all the project and overwrite the compiler and Runtime Java version, because by default maven uses **java 1.5** as default version.

        <!-- https://mvnrepository.com/artifact/org.apache.maven.plugins/maven-compiler-plugin -->
        <plugin>
             <groupId>org.apache.maven.plugins</groupId>
             <artifactId>maven-compiler-plugin</artifactId>
             <version>2.3.2</version>
             <configuration>
                  <source>1.8</source>
                  <target>1.8</target>
             </configuration>
        </plugin>
