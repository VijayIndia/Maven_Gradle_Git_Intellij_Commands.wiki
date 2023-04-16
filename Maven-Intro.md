**Modules of Maven :**

                       i)Plugin 

                      ii)Dependency -External classes to the project.

                     iii)Packaging

                      iv)Inheritance in pom.xml - Difference between Parent and child pom.xml

                       v)Resolving Dependency issues

**Plugin:**
      
      -Customizing the Maven build -I/p and O/p files,format can be customized using these plugin.
      -By Default Maven can generate a file in the required format  i.e jar,war without any external plugin.But if we want to customize the input or output files to be included in the project.Then we can customize them using the appropriate plugin.

            plugin come under the following 
                  i)plugins -Grouping multiple plugin together. 
                  ii)pluginManagement -plugins grouped here can be reused in a different project (i.e parent or different child).


       
**Dependency:**

        They are external class files,i.e jars created by internal or external teams.The files added to the Dependency can be accessed by project files even at runtime.

**Packaging:**

The output format can be customized by using Packaging parameter

**Creating War Project:**

    <packaging>war</packaging>

Reference:
https://stackoverflow.com/questions/17164896/how-to-create-war-file-using-maven

**Renaming War Name:**

`<build>`

  `<finalName>newWarName</finalName>`

`</build>`

Reference:
https://stackoverflow.com/questions/14488509/maven-how-to-rename-the-war-file-for-the-project/14488676

**Resolving Dependency issues:**

There are 2 ways in which the dependencies can be resolved, They are

            i)mvn dependency:tree

            ii)Verbose

  Method 1:
         if we use mvn dependency:tree, we will know all the sub jars which are present in the parent jar. So if same  child jar is present in multiple parent jars with different version numbers, then its gonna create confusion to the project.It can resolved by adding exclusion.

  Method 2:
          if we are using mvn project, then we can see what classes are loaded from the application using 

https://stackoverflow.com/questions/59575142/incompatible-class-change-error-org-eclipse-jetty-annotations-annotationparser/59714777#59714777 
 

**Multi-Module Project:**<br>
 &emsp;&emsp;In a multi-module project,Don't try to run individual projects first,Try to run the parent pom.xml first<br>             