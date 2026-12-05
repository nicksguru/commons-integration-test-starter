# WireMockConfig

`guru.nicks.commons.test.WireMockConfig` — module `integration-test-starter`.

Spring `@Component` that, on `@PostConstruct`, rewrites the URL-holding properties listed in
`PROPERTIES_TO_STUB_WITH_WIREMOCK` to `http://localhost:<wiremock port>`, so the application under test sends its
HTTP calls to the WireMock server. WireMock must already be running when this bean initializes — e.g. started by
`org.wiremock.spring`'s `@EnableWireMock(@ConfigureWireMock)` (default: dynamic port, property `wiremock.server.port`).

## Overview

- Overrides properties with `TestPropertyValues` on the injected `ConfigurableApplicationContext` — highest
  precedence, so production URLs (e.g. static discovery-client entries) are replaced test-wide.
- Property list constant `PROPERTIES_TO_STUB_WITH_WIREMOCK` currently contains one entry:
  `WIREMOCK_SELF_TEST_PROPERTY` = `spring.cloud.discovery.client.simple.instances.wiremock-self-test.uri[0]` — a
  dummy property for testing the stubbing mechanism as such.
- `WIREMOCK_URL_PREFIX` = `http://localhost:` — prefix combined with the port read from `wiremock.server.port`.
- Fails fast with `IllegalStateException("Wiremock server not initialized")` when the port is `0`/missing, i.e.
  WireMock did not start.
- Extend coverage by adding entries in the form
  `spring.cloud.discovery.client.simple.instances.<service-name>.uri[0]` — for the static service discovery client
  each service holds a *list* of URIs, hence the `[0]` index.

## Quick Start

```java
import guru.nicks.commons.test.WireMockConfig;

import org.springframework.boot.test.context.SpringBootTest;
import org.wiremock.spring.ConfigureWireMock;
import org.wiremock.spring.EnableWireMock;

import static org.springframework.boot.test.context.SpringBootTest.WebEnvironment.NONE;

@SpringBootTest(classes = WireMockConfig.class, webEnvironment = NONE)
@EnableWireMock(@ConfigureWireMock) // default port = 0 (dynamic), exposes 'wiremock.server.port'
class DiscoveryClientIT {

    @org.springframework.beans.factory.annotation.Value(
            "${" + WireMockConfig.WIREMOCK_SELF_TEST_PROPERTY + "}")
    private String endpoint; // now http://localhost:<random wiremock port>

}
```

This mirrors the module's own Cucumber bootstrap, which lists `WireMockConfig.class` among the context classes
alongside `@EnableWireMock(@ConfigureWireMock)`.

## Examples

### Reading the rewritten URL in a test

After the context is up, the mocked property resolves to the WireMock endpoint — request it with any HTTP client and
assert against stubs built with [WireMockCommand](WireMockCommand.md):

```java
import guru.nicks.commons.test.WireMockConfig;

import org.springframework.beans.factory.annotation.Value;

public class MockedEndpointClient {

    @Value("${" + WireMockConfig.WIREMOCK_SELF_TEST_PROPERTY + "}")
    private String endpoint;

    public String getEndpoint() {
        return endpoint; // e.g. http://localhost:43751
    }

}
```

## Notes

- **Ordering matters:** the bean overrides properties in `@PostConstruct` — WireMock must have bound its port
  before the context containing `WireMockConfig` refreshes (that is why `wiremock.server.port` must already
  resolve; `@EnableWireMock` provides it).
- **The list is immutable:** `PROPERTIES_TO_STUB_WITH_WIREMOCK` is `List.of(...)` — extend it by editing the
  constant's source (the Javadoc explicitly invites adding more URL-holding properties there), not at runtime.
- **`init()` is private:** the override happens automatically at bean construction; there is no public method to
  re-run it.
- The property rewrite affects the *whole* test context, including production configuration that points at real
  services — keep the list minimal.

## See Also

- [WireMockCommand](WireMockCommand.md) — define the stubs the mocked endpoints serve
- [Module README](../../../../../README.md)
- Cucumber tests: [WireMockCommand.feature](../../../../../src/test/resources/cucumber/WireMockCommand.feature)
