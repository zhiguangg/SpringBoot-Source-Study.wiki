# Welcome to the SpringBoot-SourceStudy wiki!

## Environment:
* Mac OS El Capitan
* Java version: 1.8.0_251, vendor: Oracle Corporation
* Apache Maven 3.6.3 (cecedd343002696d0abb50b32b541b8a6ba2883f)
* Eclipse 2020-06 for Mac
* Spring Tools 4 (aka Spring Tool Suite 4) 4.6.2.RELEASE
* Spring Boot 1.5.9

### Maven:
  Preference -> Maven -> Installation, unchecked embedded maven, add stand alone maven installed on the machine, also edit 
 ```
  Settings.xml profiles add: 
  <profile>
    <id>jdk-1.8<id>
    <activation>
       <activeByDefault>true</activeByDefault>
       <jdk>1.8</jdk>
    </activation>
    <properties>
      <maven.compiler.source>1.8</maven.compiler.source>
      <maven.compiler.target>1.8</maven.compiler.target>
      <maven.compiler.compilerVersion>1.8</maven.compiler.compilerVerson>
    </properties>
  </profile>
 ```

 ### Eclipse (2020-06):
      Missing side menu bar in Preferences, install: Help -> Install New Software, search for wtp, 
      expand Web Tools Platform (WTP), choose Eclipse Web Developer tools and install

## Configuration
* @ConfigurationProperties(prefix ="")
* @Value
* @PropertySource(value="{classpath:person.properties"}): used to separate config into smaller groups of files


