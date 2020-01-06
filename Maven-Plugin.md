Maven doesn’t know how to compile the code or even to make a JAR file. All work of Maven is delegated to using plugins.


The following are the different phases of plugin

 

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
