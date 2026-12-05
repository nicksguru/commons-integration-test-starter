# CommonsTestAutoConfiguration

`guru.nicks.commons.test.config.CommonsTestAutoConfiguration` — module `integration-test-starter`.

Spring Boot auto-configuration that pre-registers the Testcontainers-based runners as beans — MongoDB, MySQL,
PostgreSQL (TimescaleDB-HA), Redis, and the TimescaleDB provider — so they are injectable without manual
`@Bean` methods. It is registered through
`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` and activates automatically when
the starter is on the test classpath.

## Overview

- Five beans, each guarded by `@ConditionalOnMissingBean` + `@ConditionalOnClass`: define your own bean of the same
  type to override, and a runner type missing from the classpath is silently skipped.
- Registered beans (bean method name → type):
  - `mongoContainerRunner()` → `MongoContainerRunner`
  - `mySqlContainerRunner()` → `MySqlContainerRunner`
  - `postgreSqlContainerRunner()` → `PostgreSqlContainerRunner`
  - `redisContainerRunner()` → `RedisContainerRunner`
  - `timescaleDbContainerProvider()` → `TimescaleDbContainerProvider`
- `KafkaContainerRunner` is deliberately **not** registered here — it has no bean method in this configuration.
- The runner beans are *not* started by this configuration: containers boot only when a runner is used as an
  `ApplicationContextInitializer`.

## Quick Start

Inject any runner — the auto-configuration provides it:

```java
import guru.nicks.commons.test.MongoContainerRunner;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class RunnersPresentIT {

    @Autowired
    private MongoContainerRunner mongoContainerRunner;

}
```

Using a runner as a context initializer (the actual way to start containers) needs no bean at all:

```java
import guru.nicks.commons.test.PostgreSqlContainerRunner;

import org.springframework.test.context.ContextConfiguration;

@ContextConfiguration(initializers = PostgreSqlContainerRunner.class)
class RepositoryIT {
}
```

## Examples

### Overriding a runner bean

`@ConditionalOnMissingBean` means your own definition wins — useful for customizing the container image:

```java
import guru.nicks.commons.test.MySqlContainerRunner;

import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.context.annotation.Bean;

@TestConfiguration
public class CustomMySqlConfig {

    @Bean
    public MySqlContainerRunner mySqlContainerRunner() {
        return new MySqlContainerRunner(); // replace with a customized subclass in real code
    }

}
```

## Notes

- **No property prefixes:** this configuration reads no `*.properties` — customization happens by overriding beans
  or by subclassing the runners.
- **`@ConditionalOnClass` per bean:** e.g. if Testcontainers MongoDB is not on the classpath, only the
  `mongoContainerRunner` bean is skipped; the rest still register.
- Each bean method logs at debug level when it creates its runner.

## See Also

- [MongoContainerRunner](../MongoContainerRunner.md), [MySqlContainerRunner](../MySqlContainerRunner.md),
  [PostgreSqlContainerRunner](../PostgreSqlContainerRunner.md), [RedisContainerRunner](../RedisContainerRunner.md),
  [TimescaleDbContainerProvider](../TimescaleDbContainerProvider.md) — the beans registered here
- [KafkaContainerRunner](../KafkaContainerRunner.md) — same pattern, but not auto-registered
- [Module README](../../../../../../README.md)
