# WireMockCommand

`guru.nicks.commons.test.WireMockCommand` — module `integration-test-starter`.

Fluent builder that creates a WireMock stub in one chained call: request (HTTP method + URL path) → response
(status, headers, body) → `mock()`. Neither request variables nor body are matched — any request with the same URL
and HTTP method gets the same response. Pair it with [WireMockConfig](WireMockConfig.md), which routes the
application's outgoing URLs to the WireMock server.

## Overview

- Recommended chain: `builder().request()....and().response()....and().mock()` — `and()` returns to the parent
  builder (nested-builder pattern, see [NestedBuilder](NestedBuilder.md)); `WireMockCommandBuilder.mock()` builds
  and registers the stub in one step.
- HTTP methods recognized: GET, POST, PUT, DELETE, PATCH, OPTIONS, HEAD (anything else → `NotImplementedException`
  from `mock()`).
- Response defaults: status `HttpStatus.OK`; a `Content-Type: application/json` header is appended when the response
  does not set one; a `null` body is sent as an empty string (WireMock rejects `null` bodies).
- `bodyFromClasspath(path)` loads the response body from the classpath (`classpath:` prepended automatically).
- `toBuilder()` derives a new command from an existing stub; mocking the same method + URL again overwrites the
  previous stub (standard WireMock semantics).

## Quick Start

```java
import guru.nicks.commons.test.WireMockCommand;

import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;

WireMockCommand command = WireMockCommand.builder()
        .request()
        .httpMethod(HttpMethod.GET).path("/orders/42")
        //
        .and().response()
        .httpStatus(HttpStatus.OK)
        .body("{\"orderId\":\"42\"}")
        //
        .and().mock();
```

## Examples

### Minimal stub (defaults only)

Only method and path are mandatory; the response defaults to HTTP 200 with `Content-Type: application/json` and an
empty body:

```java
import guru.nicks.commons.test.WireMockCommand;

import org.springframework.http.HttpMethod;

WireMockCommand.builder()
        .request()
        .httpMethod(HttpMethod.HEAD).path("/health")
        .and().mock();
```

### Headers and body

`header(...)` is the `@Singular` accessor for the response header list — call it repeatedly; explicit headers
suppress the default `Content-Type` if you set that header yourself:

```java
import com.github.tomakehurst.wiremock.http.HttpHeader;
import guru.nicks.commons.test.WireMockCommand;

import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;

WireMockCommand.builder()
        .request()
        .httpMethod(HttpMethod.POST).path("/orders")
        //
        .and().response()
        .httpStatus(HttpStatus.CREATED)
        .header(new HttpHeader(HttpHeaders.CONTENT_TYPE, "application/json"))
        .header(new HttpHeader(HttpHeaders.ETAG, "\"v1\""))
        .body("{\"orderId\":\"42\"}")
        //
        .and().mock();
```

### Body from a classpath resource

```java
import guru.nicks.commons.test.WireMockCommand;

import org.springframework.http.HttpMethod;

WireMockCommand.builder()
        .request()
        .httpMethod(HttpMethod.GET).path("/orders/42")
        //
        .and().response()
        .bodyFromClasspath("mocks/order-42.json") // reads classpath:mocks/order-42.json as UTF-8
        .and().mock();
```

### Repeated request/response sections

`request()` and `response()` return the existing builder when called again, so later sections overwrite earlier
values — handy for templating a stub:

```java
import guru.nicks.commons.test.WireMockCommand;

import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;

WireMockCommand.builder()
        .request()
        .httpMethod(HttpMethod.GET)
        //
        .and().request()
        .path("/orders/42")
        //
        .and().response()
        .httpStatus(HttpStatus.OK)
        //
        .and().response()
        .httpStatus(HttpStatus.ACCEPTED) // overwrites OK
        .and().mock();
```

### Re-mocking with `toBuilder()`

Change the response for an already mocked URL — the new stub replaces the old one:

```java
import guru.nicks.commons.test.WireMockCommand;

import org.springframework.http.HttpStatus;

command = command.toBuilder()
        .response()
        .httpStatus(HttpStatus.SERVICE_UNAVAILABLE)
        .and().mock();
```

## Notes

- **No request matching:** only URL path and HTTP method select the stub — different request bodies or query
  strings receive the same response; WireMock's richer matchers (`EqualToJsonPattern` etc.) are intentionally not
  used because comparison logic differs per content type.
- **`mock()` validates eagerly:** null request, HTTP method, path, response, or status each fail with a
  descriptive `NullPointerException` message before anything is registered.
- **Builder plumbing:** Lombok's build method is renamed to `_build`; the public `build()` first assembles the
  nested `Request`/`Response` objects. The nested `Request.builder(...)` / `Response.builder(...)` no-arg variants
  throw `NotImplementedException` — always go through `WireMockCommand.builder()`.
- **I/O errors in `bodyFromClasspath`:** a missing/unreadable resource surfaces as `IllegalArgumentException`.

## See Also

- [WireMockConfig](WireMockConfig.md) — points the app's configured URLs at the WireMock server
- [NestedBuilder](NestedBuilder.md) — the `and()` mechanics behind the chain
- [Module README](../../../../../README.md)
- Cucumber tests: [WireMockCommand.feature](../../../../../src/test/resources/cucumber/WireMockCommand.feature)
