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
```
@PropertySource(value="classpath:person.properties")
@Component
@ConfigurationProperties(prefix="person")
public class Person {

	private String lastName;
	private Integer age;
	private Boolean boss;
	private Date birth;
	
	private Map<String, Object> map;
	private List<Object> lists;
	private Dog dog;

* person.properties:
person.lastName=\u5F20\u4E09
person.age=18
person.boss=false
person.birth=2020/06/19
person.map.k1=v1
person.map.k2=12
person.lists=lisi,wangwu,zhaoliu
person.dog.name=little dog
person.dog.age=2
```
* @ImportResource: import spring config files

