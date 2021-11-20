## Overview

doma-spring-boot changed its dependencies in 1.3.0 because [Doma's artifacts were split in two](https://github.com/domaframework/doma/wiki/Migration-Guide-for-Doma-2.30.0).
Therefore, when you upgrade doma-spring-boot to 1.3.0, you need to change pom.xml.

## How to change pom.xml

If you don't added a Doma dependency to pom.xml explicitly, please add a new dependency for the doma-processor as follows.

```xml
<dependency>
    <groupId>org.seasar.doma</groupId>
    <artifactId>doma-processor</artifactId>
    <version>2.30.0</version>
    <optional>true</optional>
</dependency>
```

If you want to use Doma 2.29.0 or lower, remove doma-core from the doma-spring-boot dependencies and add a doma dependency as follows.

```xml
<dependency>
    <groupId>org.seasar.doma.boot</groupId>
    <artifactId>doma-spring-boot-starter</artifactId>
    <version>1.3.0</version>
    <exclusions>
        <exclusion>
            <groupId>org.seasar.doma</groupId>
            <artifactId>doma-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.seasar.doma</groupId>
    <artifactId>doma</artifactId>
    <version>2.29.0</version>
</dependency>
```
