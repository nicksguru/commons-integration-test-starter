# [Nicks.Guru](https://nicks.guru) Commons Integration Test Starter

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/integration-test-starter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/integration-test-starter?label=&color=orange&cacheSeconds=10800)

Starter for running integration tests with TestContainers and WireMock.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 100.* for Spring Boot 3 -->
            <version>400.261119.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
      <groupId>guru.nicks.commons</groupId>
      <artifactId>integration-test-starter</artifactId>
      <scope>test</scope>
  </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-integration-test-starter/apidocs).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.test`

| Class                                                                                        | Purpose                                                                                        |
|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [KafkaContainerRunner](docs/guru/nicks/commons/test/KafkaContainerRunner.md)                 | JVM-singleton Kafka TestContainer wired as the Spring Cloud Stream binder endpoint             |
| [MongoContainerRunner](docs/guru/nicks/commons/test/MongoContainerRunner.md)                 | Mongo replica-set TestContainer; sets `spring.mongodb.uri` and index-creation properties       |
| [MySqlContainerRunner](docs/guru/nicks/commons/test/MySqlContainerRunner.md)                 | MySQL TestContainer; sets `spring.datasource.*` from container-generated credentials           |
| [NestedBuilder](docs/guru/nicks/commons/test/NestedBuilder.md)                               | Package-private base for chained (`and()`) nested builders, as used by `WireMockCommand`       |
| [PostgreSqlContainerRunner](docs/guru/nicks/commons/test/PostgreSqlContainerRunner.md)       | TimescaleDB-HA PostgreSQL TestContainer; sets `spring.datasource.*`                            |
| [RedisContainerRunner](docs/guru/nicks/commons/test/RedisContainerRunner.md)                 | Redis TestContainer; sets `spring.redis.*` (host, port, scheme, pool, empty password)          |
| [TimescaleDbContainerProvider](docs/guru/nicks/commons/test/TimescaleDbContainerProvider.md) | Testcontainers provider for the `timescale/timescaledb-ha` image (plain `postgres` substitute) |
| [WireMockCommand](docs/guru/nicks/commons/test/WireMockCommand.md)                           | Fluent builder that creates WireMock stubs: HTTP method + URL to status/headers/body           |
| [WireMockConfig](docs/guru/nicks/commons/test/WireMockConfig.md)                             | Rewrites discovery-URL properties to the running WireMock's `http://localhost:<port>`          |

#### `guru.nicks.commons.test.config`

| Class                                                                                               | Purpose                                                                                                                       |
|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| [CommonsTestAutoConfiguration](docs/guru/nicks/commons/test/config/CommonsTestAutoConfiguration.md) | Auto-config registering container runner beans (Mongo, MySQL, PostgreSQL/TimescaleDB, Redis), all `@ConditionalOnMissingBean` |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
