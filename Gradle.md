**Uses:**<br>
     &nbsp;&nbsp;&nbsp;&nbsp;i)Build Deployment Artifacts<br>
     &nbsp;&nbsp;&nbsp;&nbsp;ii)Manages Dependencies<br>

**Maven Vs Gradle:**<br>

|Maven|Gradle|
|-----|------|
|It uses **Xml** format|It uses **Groovy** format & uses **Graph** DataStructure|
|||

**Features of Gradle:**<br>

&nbsp;&nbsp;&nbsp;&nbsp;i)**Build File**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->Default file name is **build.gradle**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->Declarative & Programmitic<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->It supports both Domain Specific Language(DSL) - High Level Way of Describing build and Groovy -Low Level way of Describing &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;build & more detail<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->It also supports Alternative JVM languages like Kotlin<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)**Constructs a DAG of Tasks(Directed Acyclic Graph)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->Tasks are detailed build steps<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->Each Task configured in build.gradle will be added to Graph<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->As per DAG,one Task will be executed only once<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii)**Execution of Tasks:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->Tasks present in Graph is executed by the Gradle<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv)**Managing Dependencies:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->Just like Maven it manages Dependencies<br>
&nbsp;&nbsp;&nbsp;&nbsp;v)**User Repositories:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->Storehouse of External or Internal Company Dependencies<br>
&nbsp;&nbsp;&nbsp;&nbsp;vi)**Self-Updating:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->Auto Upgrade of Dependencies<br>

**Gradle Java Plugin**:<br>

|Plugin|Usage|
|------|-----|
|apply plugin: 'java'|Mark the project as Java Project -Mandatory plugin|
|apply plugin: 'project-report'|To View the Dependency Tree in Html format, run "gradle htmlDependencyReport"|

**Tasks associated with Java Plugin:**<br>

|Task Name|Uses|
|---------|----|
|Clean|Clean the build|
|Compile|Compiling the build|
|Assemble|Take the byte code and |
|Test||


**Gradle Dependencies**:<br>

&nbsp;&nbsp;&nbsp;&nbsp; dependencies{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;compile 'com.google.code.gson:gson:2.8.0'//groupId:ArtifactId:version<br>
&nbsp;&nbsp;&nbsp;&nbsp; }<br>

**Gradle Repositories**:<br>

&nbsp;&nbsp;&nbsp;&nbsp;repositories{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mavenCentral()//It will look for Maven Central Repository<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>

**Steps to Create a Gradle Project:**<br><br>
|Steps|Description|Example|
|-----|-----------|-------|
|**Step 1:**| Create a build.gradle file||
|**Step 2:**| Add necessary Plugin to build.gradle file.|apply plugin: 'java'|
|**Step 3:**| Add Source Code locations in build.gradle file|sourceSets&nbsp;{<br>&nbsp;&nbsp;main&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.srcDirs = ['src']<br>&nbsp;&nbsp;}<br>}|
|**Step 4:**| Add External Library Dependency|dependencies {<br>&nbsp;&nbsp;&nbsp;&nbsp; compile 'com.google.code.gson:gson:2.8.0'<br> }|
|**Step 5:**| Add Repository Location to download that dependency|repositories {<br>&nbsp;&nbsp;&nbsp;&nbsp;  mavenCentral()<br>}|

**Groovy Script:**

i)To test a groovy script in Intellij (Tools->Groovy Console)<br>
ii)All java syntax can be directly used in Groovy Script.Also Groovy Script provides easier syntax

|Java|Groovy|
|---|---|
|System.out.println("Hello World")|println "Hello World" |
|class MyClass{<br>&nbsp;&nbsp;public void doSomething(Consumer<Date> p){<br>&nbsp;&nbsp;}<br>&nbsp;&nbsp;public static void main(String []args){<br>&nbsp;&nbsp;&nbsp;&nbsp;MyClass obj=new MyClass();<br>&nbsp;&nbsp;&nbsp;&nbsp;Consumer<Date> dateConsumer=p->System.out.println(p);//Passing Function from outside<br>&nbsp;&nbsp;&nbsp;&nbsp;obj.doSomething(dateConsumer);<br>&nbsp;&nbsp;&nbsp;dateConsumer.accept(new Date());<br>&nbsp;&nbsp;}<br>}|class MyClass {<br>&nbsp;void doSomething(Closure closure){<br>&nbsp;&nbsp;&nbsp;&nbsp;closure.call()<br>&nbsp;&nbsp;}<br>}<br> obj=new MyClass()<br> obj.doSomething(){<br>&nbsp;&nbsp;&nbsp;&nbsp; println new Date()<br>}<br>|

 
**Groovy POM:(Project Object Model)**<br>
**Actions:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Actions are **functions** performed by Gradle <br>
&nbsp;&nbsp;&nbsp;&nbsp;Actions has 1-1 relationship with Tasks,each task will perform only 1 Action<br> 
**Task:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Task is a collection of **Actions**<br>
**Project:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)Project is a collection of **Tasks** Ex:Compiler,Create Jar File<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)Project Object has One-to-One relationship with build.gradle<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii)Project object is assigned to a **"project"** reference variable<br>


|Command|Usage|Maven Equivalent|
|-------|-----|----------------|
|gradle properties|To list all the properties||
|gradle tasks|To list the tasks available in the project||
|gradle projects|To view the list of projects||
|gradle dependencies|To View the dependencies for the project|mvn dependency:tree|
|gradle dependencies --configuration |To view the dependencies of a particular scope.<br>**Ex:** gradle dependencies --configuration compile||
|gradle htmlDependencyReport|To view the Dependency Tree in Html format<br>Add the 'project-report' plugin|
  