					     Index:   
                                                1.DataSource Jar
                                                2.Mssql Jar
                                                3.Hibernate Jar

**DataSource Jar:**

		There are 2 jars available 

1.[Apache commons DBCP](https://mvnrepository.com/artifact/commons-dbcp/commons-dbcp)

2.[Spring jdbc DriverManagerDataSource](https://mvnrepository.com/artifact/org.springframework/spring-jdbc)


<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Apache Commons</b></th>
    <th class="tg-yw4l"><b>Spring JDBC</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Connection Pooling is used</td>
    <td class="tg-yw4l">Establishes a new connection every time</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Its more stable</td>
    <td class="tg-yw4l"></td>
  </tr>
</table>

We need to **choose** **"Apache DBCP"** because it supports connection pooling.

**References:**

[Apache DBCP Vs Spring DriverManagerSource](https://stackoverflow.com/questions/17945137/spring-drivermanagerdatasource-vs-apache-basicdatasource)

[Stability of DBCP](https://www.mkyong.com/hibernate/how-to-configure-dbcp-connection-pool-in-hibernate/)

**2.Mssql Jar:**

          There are 2 jars available
1.[Sourceforge jtds](https://mvnrepository.com/artifact/net.sourceforge.jtds/jtds) 

2.[Mssql-jdbc](https://mvnrepository.com/artifact/com.microsoft.sqlserver/mssql-jdbc)

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Sourceforge jtds</b></th>
    <th class="tg-yw4l"><b>Mssql-jdbc</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Production-ready JDBC driver for SQL Server</td>
    <td class="tg-yw4l">Requires customization,Microsoft owned JDBC driver for SQL Server</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Common choice for Enterprise level applications</td>
    <td class="tg-yw4l">Settings needs to be configured for each project</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Opensource Community is big,fixing bugs are fast</td>
    <td class="tg-yw4l">Commercial,Fixing bugs takes time</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Better Performance</td>
    <td class="tg-yw4l">Comparitively less performance</td>
  </tr>
</table>

**Reference:**

[JTDS Vs Microsoft Jdbc Driver](https://stackoverflow.com/questions/4393766/differences-between-ms-sql-microsofts-jdbc-drivers-and-jtdss-driver)
 
[JTDS](http://jtds.sourceforge.net)

[Steps to Connect to JTDS ](http://www.javaonlinelessons.com/jdbc/connect-mssql-server-using-jtds-driver)

**3.Hibernate Jar**

      Hibernate Core Jar is used to use hibernate directly/indirectly.(i.e Even if we use HibernateTemplate from Springframework it access Hibernate Core jar internally)

[Hibernate Jar](https://mvnrepository.com/artifact/org.hibernate/hibernate-core) uses proxy classes from [Javassist](https://mvnrepository.com/artifact/org.javassist/javassist) .So its mandatory to include javassist jar along with Hibernate Core jar.

**References:**

[Javassist Usage for Hibernate](https://stackoverflow.com/questions/7297565/javassist-what-is-the-main-idea-and-where-real-use)

[Issue Javassist fixes](https://stackoverflow.com/questions/8891154/unable-to-instantiate-default-tuplizer-org-hibernate-tuple-entity-pojoentitytup)
