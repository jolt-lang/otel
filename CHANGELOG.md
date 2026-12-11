# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.9] - 2026-12-10

### Changed

- time is pinned to v0.0.21.

## [0.3.8] - 2026-12-09

### Changed

- logging is pinned to a newer commit.

## [0.3.7] - 2026-12-06

### Changed

- Moved to crypto 0.6.0 and http-client 0.1.13. This picks up crypto's deflate fix: `uncompress` threw `EOFException` on about one zlib input in 65536 instead of falling back to zlib.

## [0.3.6] - 2026-12-01

### Changed

- time is pinned to v0.0.20.

## [0.3.5] - 2026-11-26

### Changed

- time is pinned to v0.0.19.

## [0.3.4] - 2026-11-17

### Changed

- time is pinned to v0.0.18, which makes `ZoneId/of` return a `ZoneOffset` for offset ids and fixes fixed-zone `normalized` and `isFixedOffset`.

## [0.3.3] - 2026-11-17

### Changed

- time is pinned to v0.0.17, which includes the v0.0.16 fix that keeps `jolt build --tree-shake` working for apps that require `jolt.time.fmt`. time now needs jolt v0.8.24 or newer.

## [0.3.2] - 2026-11-09

### Changed

- time is pinned to v0.0.15, with Locale display names and OffsetTime field access. There is no API change in otel.
- The crypto dependency points at jolt-lang/crypto, the repository's new name, at the same commit.
- Moving time past v0.0.11 fixes an unescaped quote in its `jolt.time.locale-data` ns docstring, which jolt 0.8.25's stricter `ns` rejects.

## [0.3.1] - 2026-10-15

### Changed

- http-client is bumped to v0.1.4, time to v0.0.11 and crypto to a newer commit (#15).

## [0.3.0] - 2026-10-14

```clojure
;; deps.edn
{:deps {io.github.jolt-lang/otel {:git/tag "v0.3.0" :git/sha "716c83c"}}}
```

### Added

- `otel.otlp.decode/metrics-request` reads an OTLP/JSON metrics request back
  into the SDK's canonical shape, exemplars included, so sum, gauge and
  histogram exemplars round-trip through OTLP/JSON. Decoding is strict about
  malformed ids, timestamps, numeric arms and duplicate attribute keys, and
  ignores unknown fields as the OTLP spec requires (#13, closes #6)

### Dependencies

- clojure/data.json v2.5.2, for reading OTLP/JSON
- jolt-lang/time v0.0.10, which provides the `java.time` classes data.json
  loads

### Fixed

- Encoding a histogram point without a `sum` threw; the field is optional in
  the proto and is now omitted (#13)
- `telemetry.sdk.version` reported 0.1.0; it now reports 0.3.0

## [0.2.0] - 2026-10-01

```clojure
;; deps.edn
{:deps {io.github.jolt-lang/otel {:git/tag "v0.2.0" :git/sha "049c039"}}}
```

### Breaking: runtime metric names

The Chez runtime instruments moved from `process.runtime.jolt.*` to `jolt.*`,
and uptime is now the standard `process.uptime` gauge. Live and committed memory
and CPU count are now non-monotonic sums rather than gauges. Old names are not
dual-emitted, so dashboards need updating:

| Previous | Current |
| --- | --- |
| `process.runtime.jolt.memory.heap` | `jolt.memory.used` |
| `process.runtime.jolt.memory.reserved` | `jolt.memory.committed` |
| `process.runtime.jolt.memory.reserved.peak` | `jolt.memory.committed.peak` |
| `process.runtime.jolt.gc.count` | `jolt.gc.count` |
| `process.runtime.jolt.gc.duration` | `jolt.gc.wall.time` |
| `process.runtime.jolt.gc.cpu.time` | `jolt.gc.cpu.time` |
| `process.runtime.jolt.gc.reclaimed` | `jolt.gc.memory.reclaimed` |
| `process.runtime.jolt.cpu.time` | `jolt.cpu.time` |
| `process.runtime.jolt.uptime` | `process.uptime` |
| `system.cpu.logical.count` | `jolt.cpu.count` |

### Added

- Metric exemplars linking synchronous measurements to the active trace and
  span. Trace-based filter by default; `OTEL_METRICS_EXEMPLAR_FILTER` or
  `:exemplar-filter` selects `always_on` / `always_off` (#9)
- `:event-name` on log records, exported as OTLP `eventName` (#8)
- The W3C Level 2 random trace-id flag is preserved through extraction, child
  spans and injection; reserved flag bits are cleared on write (#3)

### Fixed

- The trace-id ratio sampler threw on trace ids whose low 64 bits are at or
  above 2^63, about half of all ids, on current jolt (#11)
- Delta-temporality collection could lose measurements recorded concurrently
  with the reset (#9)

Thanks to @casselc for #3, #8, #9 and #10.

## [0.1.0] - 2026-08-01

First release. All three OpenTelemetry signals on [Jolt](https://github.com/jolt-lang/jolt).

```clojure
;; deps.edn
{:deps {io.github.jolt-lang/otel {:git/tag "v0.1.0" :git/sha "1c71b56"}}}
```

> **Requires [jolt-lang/jolt#514](https://github.com/jolt-lang/jolt/pull/514).**
> The `jolt.host` telemetry primitives this SDK reads its clocks and counters
> from are not in any jolt release yet. Until that PR merges, build jolt from a
> checkout of the branch. The SDK checks at startup and reports it plainly
> rather than degrading to a millisecond clock.

### Traces

Span contexts, the Span/Tracer protocols, `with-span`, samplers (always on/off,
trace-id ratio, parent-based), span limits, and simple + batch processors.
`with-span` ends the span on the way out, and on a throw records the exception
and sets `:error` before rethrowing.

### Metrics

The four synchronous instruments and their asynchronous forms,
explicit-bucket histograms, cumulative and delta temporality, and a periodic
reader. Chez's collector is mapped onto `process.runtime.*` instruments — heap
and OS memory as gauges, gc count/duration/reclaimed and cpu time as monotonic
counters — so a Jolt service reads like a JVM or Go one in a runtime dashboard.

### Logs

The API, SDK, OTLP encoding, and a `clojure.tools.logging` bridge. The bridge is
additive: it wraps whatever logger factory is installed, so existing output keeps
working, and `shutdown!` restores it. A record picks up the active span's ids at
emit time, so a backend can show a request's logs beside that request's trace.

### Propagation

W3C Trace Context and Baggage, so traces join up across services in any language.

### Export

OTLP/HTTP with the spec's JSON Protobuf encoding, over both http and https (TLS
via [jolt-lang/http-client](https://github.com/jolt-lang/http-client) and the
system OpenSSL), plus stdout, JSON and in-memory exporters.

**No gRPC** — it needs HTTP/2 and binary protobuf, neither of which exists on
this host. A non-http(s) endpoint is rejected at construction rather than being
posted to as if it were HTTP.

### Clocks

Timestamps come from `time-utc` and intervals from `time-monotonic`, anchored at
startup, so an ntp step mid-span cannot produce a span that ends before it
started.

---

215 tests, 966 assertions.
