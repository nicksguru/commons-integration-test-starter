# RedisContainerRunner

`guru.nicks.commons.test.RedisContainerRunner` — module `integration-test-starter`.

`ApplicationContextInitializer` that runs Redis (`redis:8.10.2-alpine`) via Testcontainers and fills the
`spring.redis.*` properties (host, port, scheme, pool sizing, empty password) with the container's dynamic values.
Reach for it in tests of caches, rate limiters, or Redisson-backed services that must talk to a real Redis.

## Overview

- JVM-wide singleton: one container per JVM, reused by context restarts; registered as a bean with `stop()` destroy
  method so it stops with the context.
- Properties applied: `spring.redis.scheme=redis`, `spring.redis.trustAnyCertificate=true`,
  `spring.redis.connectionMinimumIdleSize=3`, `spring.redis.database=0`, `spring.redis.host=<container host>`,
  `spring.redis.port=<mapped port>`, `spring.redis.password=` (empty).
- `getRedisUri()` returns the full connection URI (e.g. `redis://localhost:32768`) for custom clients; throws
  `IllegalStateException` before start.
- `IMAGE_TAG` constant (`redis:8.10.2-alpine`) pins the image version.
- Auto-registered as a `redisContainerRunner` bean by [CommonsTestAutoConfiguration](config/CommonsTestAutoConfiguration.md)
  when absent.

## Quick Start

```java
import guru.nicks.commons.test.RedisContainerRunner;

import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ContextConfiguration;

@SpringBootTest
@ContextConfiguration(initializers = RedisContainerRunner.class)
class CacheServiceIT {
}
```

## Examples

### Connecting a custom client

```java
import guru.nicks.commons.test.RedisContainerRunner;

String redisUri = RedisContainerRunner.getRedisUri();
// e.g. redis://localhost:32768 — feed it to any client that accepts a URI
```

## Notes

- **Property set targets Redisson-style configuration** (`scheme`, `trustAnyCertificate`, `connectionMinimumIdleSize`
  are not standard Boot datasource keys) — they match what the project's Redis starter expects; adjust locally if
  your client needs different keys.
- **No password:** `spring.redis.password=` is set empty, matching the unprotected container.
- **Host/port are dynamic:** Testcontainers maps the Redis port to a random free port; always read them from the
  properties or `getRedisUri()`.
- `getRedisUri()` fails with `IllegalStateException: Redis container is not started yet` before the first context
  initialized with this runner has booted.

## See Also

- [PostgreSqlContainerRunner](PostgreSqlContainerRunner.md), [MySqlContainerRunner](MySqlContainerRunner.md),
  [MongoContainerRunner](MongoContainerRunner.md), [KafkaContainerRunner](KafkaContainerRunner.md) — sibling runners
- [CommonsTestAutoConfiguration](config/CommonsTestAutoConfiguration.md) — registers the `redisContainerRunner` bean
- [Module README](../../../../../README.md)
