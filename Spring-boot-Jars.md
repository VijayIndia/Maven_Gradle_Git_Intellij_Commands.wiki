                                          1.Hot Swap(Spring-Dev tools)
                                          2.Inmemory DB for Testing(H2 Db)


1.Hot Swap:

         <dependency>
	      <groupId>org.springframework.boot</groupId>
	      <artifactId>spring-boot-devtools</artifactId>
	  </dependency> 

2.H2 Db -Inmemory DB:

        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
