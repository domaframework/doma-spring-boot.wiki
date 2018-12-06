# Always use Doma with latest patch version

If you always want to use Doma with latest patch version while explicitly indicating major version and minor version, write dependency following:

```xml
<!-- Use Doma 2.19.0 or more and less than 2.20.0 -->
<dependency>
  <groupId>org.seasar.doma</groupId>
  <artifactId>doma</artifactId>
  <version>[2.19.0,2.20.0)</version>
</dependency>
```

cf. https://maven.apache.org/pom.html#Dependency_Version_Requirement_Specification
