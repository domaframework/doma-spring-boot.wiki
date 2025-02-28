By adding the `ConfigAutowireable` annotation to the DAO interface, you can manage the DAO as a Spring component.

```java
@Dao
@ConfigAutowireable
public interface MessageDao {
```