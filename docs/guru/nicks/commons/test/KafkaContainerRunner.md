# KafkaContainerRunner

`guru.nicks.commons.test.KafkaContainerRunner` — module `integration-test-starter`.

`ApplicationContextInitializer` that starts a real Kafka broker (Apache Kafka official image `apache/kafka:4.4.0`) in
a Docker container and points the Spring Cloud Stream Kafka binder at it. Reach for it in `@SpringBootTest` /
Cucumber setups that need actual Kafka (e.g. for Spring Cloud Stream bindings) without managing Testcontainers
lifecycle yourself.

## Overview

- The container is a **JVM-wide singleton**: multiple Spring context (re)starts in one test run reuse the same
  broker; `started` guards double-start.
- Property set on the test context: `spring.cloud.stream.kafka.binder.brokers=<bootstrap servers>`.
- The `KafkaContainer` is registered as a Spring bean with destroy method `stop()`, so the container stops when the
  application context closes.
- `getBootstrapServers()` exposes the broker address (e.g. `localhost:32768`) for raw producers/consumers; throws
  `IllegalStateException` if the container has not been started yet.
- `IMAGE_TAG` constant (`apache/kafka:4.4.0`) documents the image version in use.

## Quick Start

```java
import guru.nicks.commons.test.KafkaContainerRunner;

import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ContextConfiguration;

@SpringBootTest
@ContextConfiguration(initializers = KafkaContainerRunner.class)
class KafkaBindingIT {

    // optional: raw access to the broker
    // String bootstrapServers = KafkaContainerRunner.getBootstrapServers();

}
```

## Examples

### Using the static accessors

Once any test context has triggered `initialize(...)`, the address is available JVM-wide — useful inside helpers or
assertions, not only inside the annotated test class:

```java
import guru.nicks.commons.test.KafkaContainerRunner;

String bootstrapServers = KafkaContainerRunner.getBootstrapServers();
// e.g. send a message with a plain KafkaProducer(bootstrapServers, ...)
```

### Combining with other runners

Initializers compose — list several to provision a whole environment (the same pattern as the Camunda module's
bootstrap, which uses `PostgreSqlContainerRunner`):

```java
import guru.nicks.commons.test.KafkaContainerRunner;
import guru.nicks.commons.test.PostgreSqlContainerRunner;

import org.springframework.test.context.ContextConfiguration;

@ContextConfiguration(initializers = {
        PostgreSqlContainerRunner.class,
        KafkaContainerRunner.class
})
class FullStackIT {
}
```

## Notes

- **Image version is pinned to 4.4.0** because tag 3.9.0 is broken: its entrypoint fails env-based
  `advertised.listeners` setup with `advertised.listeners cannot use the nonroutable meta-address 0.0.0.0`.
- **Only `spring.cloud.stream.kafka.binder.brokers` is set** — unlike the DB runners, no `spring.datasource.*`-style
  properties are touched; configure additional Kafka client properties yourself (using `getBootstrapServers()`).
- **Bean registration is for lifecycle only:** the `KafkaContainer` bean exists so Spring closes the container via
  its `stop()` destroy method; autowire it if you need the Testcontainers object directly.
- `getBootstrapServers()` fails fast (`IllegalStateException: Kafka container is not started yet`) before the first
  initializer has run — e.g. when called from a static field initializer of a test that never loads the context.

## See Also

- [PostgreSqlContainerRunner](PostgreSqlContainerRunner.md), [MySqlContainerRunner](MySqlContainerRunner.md),
  [MongoContainerRunner](MongoContainerRunner.md), [RedisContainerRunner](RedisContainerRunner.md) — sibling runners
  with the same singleton pattern
- [CommonsTestAutoConfiguration](config/CommonsTestAutoConfiguration.md) — note that this runner is *not* auto-registered
  as a bean (no `@ConditionalOnClass` bean method for it)
- [Module README](../../../../../README.md)
