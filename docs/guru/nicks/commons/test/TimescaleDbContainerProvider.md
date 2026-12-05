# TimescaleDbContainerProvider

`guru.nicks.commons.test.TimescaleDbContainerProvider` — module `integration-test-starter`.

Testcontainers `JdbcDatabaseContainerProvider` for the **TimescaleDB-HA** image (`timescale/timescaledb-ha`) instead
of the plain TimescaleDB image used by Testcontainers' own provider — copy-pasted from the original and changed only
in `DEFAULT_IMAGE` and `getImageTag()`. Reach for it when a test needs PostgreSQL with TimescaleDB-HA (or when
creating containers through the JDBC URL scheme `jdbc:tc:timescaledb:...`).

## Overview

- `supports("timescaledb")` — the database type this provider handles.
- `newInstance(String tag)` builds a `PostgreSQLContainer` from `DEFAULT_IMAGE.withTag(tag)`, where `DEFAULT_IMAGE`
  is `timescale/timescaledb-ha` declared as a compatible substitute for `postgres`.
- `newInstance()` uses `getImageTag()` → `DEFAULT_IMAGE_TAG` (`pg18.6-ts2.31.0`).
- `newInstance(ConnectionUrl)` honors `user` / `password` URL parameters (`USER_PARAM`, `PASSWORD_PARAM` constants)
  via the parent's `newInstanceFromConnectionUrl(...)`.
- Used by [PostgreSqlContainerRunner](PostgreSqlContainerRunner.md); can also be picked up by Testcontainers' JDBC
  URL machinery.

## Quick Start

```java
import guru.nicks.commons.test.TimescaleDbContainerProvider;

import org.testcontainers.containers.JdbcDatabaseContainer;

JdbcDatabaseContainer<?> container = new TimescaleDbContainerProvider()
        .newInstance(TimescaleDbContainerProvider.DEFAULT_IMAGE_TAG); // pg18.6-ts2.31.0
container.start();
```

## Examples

### Custom image tag

```java
import guru.nicks.commons.test.TimescaleDbContainerProvider;

import org.testcontainers.containers.JdbcDatabaseContainer;

JdbcDatabaseContainer<?> pinned = new TimescaleDbContainerProvider()
        .newInstance("pg18-ts2.17.2"); // any tag of timescale/timescaledb-ha
```

### Via the JDBC URL scheme

Because `supports("timescaledb")` is implemented, Testcontainers resolves this provider for
`jdbc:tc:timescaledb:<tag>://...` URLs, with credentials passed as URL parameters:

```
jdbc:tc:timescaledb:pg18.6-ts2.31.0:///databasename?user=root&password=secret
```

## Notes

- **Why a copy:** Testcontainers' stock `TimescaleDBContainerProvider` uses the regular `timescale/timescaledb`
  image; this provider substitutes the HA build (`timescale/timescaledb-ha`) while keeping full
  `PostgreSQLContainer` behavior.
- **Compatibility declaration:** `DEFAULT_IMAGE` is `DockerImageName.parse("timescale/timescaledb-ha")
  .asCompatibleSubstituteFor("postgres")` — that is what allows the image to drive `PostgreSQLContainer`.
- **Tag must match your local Docker environment** (per the original Testcontainers Javadoc); the default tag is
  `pg18.6-ts2.31.0` (PostgreSQL 18.6, TimescaleDB 2.31.0).
- Subclasses should override `getImageTag()` to change the default tag programmatically.

## See Also

- [PostgreSqlContainerRunner](PostgreSqlContainerRunner.md) — the runner built on this provider
- [CommonsTestAutoConfiguration](config/CommonsTestAutoConfiguration.md) — registers the `timescaleDbContainerProvider`
  bean
- [Module README](../../../../../README.md)
