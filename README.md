# otel

An [OpenTelemetry](https://opentelemetry.io) implementation for
[Jolt](https://github.com/jolt-lang/jolt) — the API instrumentation is written
against, and the SDK that records and exports it.

All three signals are implemented — traces, metrics and logs — with OTLP/HTTP
export over http and https, W3C context propagation, runtime metrics read
straight off Chez Scheme's collector, and a `clojure.tools.logging` bridge that
correlates log lines with the span they were written inside.

## Dependencies

| Library | Why |
| --- | --- |
| [jolt-lang/http-client](https://github.com/jolt-lang/http-client) | OTLP transport, including TLS |
| [jolt-lang/crypto](https://github.com/jolt-lang/crypto) | the OpenSSL (`libssl`/`libcrypto`) declarations TLS needs |
| [jolt-lang/logging](https://github.com/jolt-lang/logging) | `clojure.tools.logging`, for the logs bridge |
| [clojure/data.json](https://github.com/clojure/data.json) | reading OTLP/JSON, in `otel.otlp.decode` |
| [jolt-lang/time](https://github.com/jolt-lang/time) | the `java.time` formatter classes data.json loads |

All of these are git coordinates in `deps.edn`; https also needs the system OpenSSL
(`brew install openssl@3` on macOS, the distro `libssl3` on Linux).

## Requirements

jolt v0.5.17 or newer, for the `jolt.host` telemetry primitives (`wall-nanos`,
`mono-nanos`, the gc and memory counters).

The SDK checks at startup and says so plainly if the primitives are missing. It
will not silently fall back to a millisecond clock: that is the exact defect the
two-clock design exists to avoid, and a quiet degradation would make every span
duration wrong in a way nothing downstream could detect.

## Install

```clojure
;; deps.edn
{:deps {io.github.jolt-lang/otel {:git/tag "v0.3.1" :git/sha "26dadb2"}}}
```

A `:git/sha` must be the full 40-character sha, or a prefix alongside a
`:git/tag` as above — jolt rejects a bare abbreviated sha.

## Use

```clojure
(require '[otel.sdk :as sdk]
         '[otel.trace :as trace]
         '[otel.metrics :as metrics])

;; Once, at startup. Reads the standard OTEL_* environment variables.
(def otel (sdk/init! {:service-name "checkout"}))

(def tracer (sdk/tracer "checkout.http"))

(trace/with-span [sp tracer "GET /cart" {:kind :server}]
  (trace/set-attribute! sp :http.route "/cart")
  (trace/add-event! sp "cache.miss" {:key "user:42"})
  (handle-request))

;; Before the process exits — a batch processor is still holding spans.
(sdk/shutdown! otel)
```

`with-span` makes the span current for the body, ends it on the way out, and on
a throw records the exception and sets the span's status to `:error` before
rethrowing. A span started inside another automatically becomes its child.

Metrics work the same way:

```clojure
(def meter (sdk/meter "checkout"))
(def requests (metrics/counter meter "http.server.requests" {:unit "{request}"}))
(def latency  (metrics/histogram meter "http.server.duration" {:unit "ms"}))

(metrics/add! requests 1 {:route "/cart"})
(metrics/record! latency 42.0 {:route "/cart"})
```

Synchronous measurements made inside a sampled span may carry a bounded
exemplar linking that metric point back to the trace and span. The default
TraceBased filter records only sampled contexts; configure
`OTEL_METRICS_EXEMPLAR_FILTER=always_on`, `always_off`, or `trace_based`, or pass
the corresponding `:exemplar-filter` keyword to `sdk/init!`.

Explicit-bucket histograms retain at most one exemplar per bucket. Other
aggregations use a uniformly sampled fixed-size reservoir per timeseries
(default one slot, configurable with `:exemplar-reservoir-size`). Reservoirs
reset on every collection cycle while cumulative metric totals remain
cumulative. AlwaysOff bypasses context, timestamp, reservoir, and random-sample
work entirely.

Attributes removed from a future metric view may appear as exemplar filtered
attributes. Treat exemplar sampling as another telemetry export path for
sensitive data; use AlwaysOff if that is not acceptable.

`otel.otlp.decode/metrics-request` reads an OTLP/JSON metrics request back into
the same canonical shape, exemplars included, for a receiver or a test. It is
strict: a malformed id or timestamp, a missing or doubled numeric arm, or a
duplicate attribute key throws `ex-info` rather than being dropped. Unknown
fields are ignored, as the OTLP spec requires.

### Without an SDK

Every API operation has a working no-op, so a library can instrument itself
unconditionally. `(sdk/tracer "my.lib")` returns a no-op tracer when no SDK has
been installed, and `with-span` around it costs a protocol dispatch. A library
should never call `init!` — that is the application's decision.

## Distributed tracing

Inject the active context into outgoing requests and extract it from incoming
ones. The wire format is W3C Trace Context, so traces join up across services in
any language.

```clojure
(require '[otel.propagation :as propagation])

;; outgoing
(http-post url {:headers (propagation/inject-current {})})

;; incoming
(let [ctx (propagation/extract-context (:headers request))]
  (trace/with-span [sp tracer "GET /cart" {:kind :server :parent ctx}]
    ...))
```

`otel.baggage` carries application key/value pairs along the same path. Baggage
crosses trust boundaries in a plain header — every hop can read and modify it,
so nothing sensitive belongs in it.

## Configuration

`init!` options, each falling back to the standard environment variable:

| Option | Environment variable | Default |
| --- | --- | --- |
| `:service-name` | `OTEL_SERVICE_NAME` | `unknown_service:jolt` |
| `:sampler` | `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG` | parent-based, always on |
| `:endpoint` | `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4318` |
| `:headers` | `OTEL_EXPORTER_OTLP_HEADERS` | none |
| `:exporter` | — | `:otlp` (also `:console`, `:json`, `:none`, or an exporter instance) |
| `:processor` | — | `:batch` (also `:simple`) |
| `:metrics?` / `:runtime-metrics?` | — | true |
| `:metric-interval-ms` | — | 60000 |
| `:exemplar-filter` | `OTEL_METRICS_EXEMPLAR_FILTER` | `:trace-based` |
| `:exemplar-reservoir-size` | — | 1 |
| `:logs?` / `:bridge-logging?` | — | false / true |
| `:insecure?` | — | false (skip TLS verification) |
| — | `OTEL_SDK_DISABLED=true` | installs nothing |
| — | `OTEL_RESOURCE_ATTRIBUTES` | merged into the resource |

An `:exporter` may also be an exporter instance, which is used for whichever
signals it implements — handing `init!` a `memory/exporter` collects spans in a
test without metrics reaching the network. An unrecognised value is an error
rather than a silent fall back to OTLP.

Samplers, processors and exporters can also be built directly and passed to
`otel.sdk.tracer/tracer-provider` when `init!` is too opinionated.

## Runtime metrics

Chez Scheme already tracks everything worth reporting about the running process.
`otel.instrument.runtime` maps it onto OpenTelemetry instruments, registered by
default:

| Instrument | Kind | Unit | Monotonic | Source | Status |
| --- | --- | --- | --- | --- | --- |
| `jolt.memory.used` | up/down counter | `By` | no | `bytes-allocated` | custom runtime |
| `jolt.memory.committed` | up/down counter | `By` | no | `current-memory-bytes` | custom runtime |
| `jolt.memory.committed.peak` | gauge | `By` | n/a | `maximum-memory-bytes` | custom runtime |
| `jolt.gc.count` | counter | `{collection}` | yes | `gc-count` | custom runtime |
| `jolt.gc.wall.time` | counter | `s` | yes | `gc-real-nanos` | custom runtime |
| `jolt.gc.cpu.time` | counter | `s` | yes | `gc-cpu-nanos` | custom runtime |
| `jolt.gc.memory.reclaimed` | counter | `By` | yes | `gc-bytes` | custom runtime |
| `jolt.cpu.time` | counter | `s` | yes | `cpu-nanos` | custom runtime |
| `process.uptime` | gauge | `s` | n/a | `real-nanos` | standard process |
| `jolt.cpu.count` | up/down counter | `{cpu}` | no | `available-processors` | custom runtime |

These are asynchronous instruments: their callbacks run once per collection, on
the reader's thread, so nothing is tracked on the application's hot path.

The `jolt.*` names are runtime-specific. In particular, Chez exposes total CPU
time but not the `cpu.mode` dimension required by standard `process.cpu.time`,
and its allocator totals are not operating-system RSS or virtual-memory values.
`process.uptime` is used where the source matches the standard definition;
runtime-visible processor count remains `jolt.cpu.count` rather than claiming
the host-level `system.cpu.logical.count` definition. This naming replaces the earlier
`process.runtime.jolt.*` instruments; dual emission would double series and
make dashboards silently count the same measurement twice.

The standard process metrics for RSS, virtual memory, CPU split by `cpu.mode`,
threads, file descriptors, and disk/network I/O are intentionally not
approximated from Chez allocator or aggregate CPU counters. They can be added
when Jolt exposes portable primitives with those exact meanings. Runtime
identity remains separate resource metadata under `process.runtime.name`,
`process.runtime.version`, and `process.runtime.description`.

The primitives behind them are exposed by jolt as `jolt.host/wall-nanos`,
`mono-nanos`, `cpu-nanos`, `real-nanos`, `gc-count`, `gc-cpu-nanos`,
`gc-real-nanos`, `gc-bytes`, `bytes-allocated`, `current-memory-bytes`,
`maximum-memory-bytes`, `thread-id`, `scheme-version` and `machine-type`.
`available-processors` supplies the runtime-visible CPU count.

The reproducible collection-overhead harness is:

```sh
jolt bench/otel/runtime_metrics_benchmark.clj
```

## Clocks

Spans need two clocks and neither one alone will do. `wall-nanos` (Chez's
`time-utc`) is the only clock a collector can interpret, but ntp can step it
backwards; `mono-nanos` (`time-monotonic`) never steps but has an arbitrary
origin. The SDK anchors one to the other at startup and derives every timestamp
as `anchor-wall + (mono-now - anchor-mono)`, so timestamps stay epoch-based while
durations come entirely from the monotonic clock. A clock adjustment in the
middle of a span cannot make it end before it started.

## Logs

Logs are the one signal you do not normally emit by hand. Turn the signal on and
keep using `clojure.tools.logging`:

```clojure
(sdk/init! {:service-name "checkout" :logs? true})

(trace/with-span [sp tracer "GET /cart"]
  (log/info "handling the cart request"))
```

The bridge is **additive** — it wraps whatever logger factory was already
installed, so stderr (or anything else configured) keeps working exactly as
before, and `shutdown!` puts the original back. Set `:bridge-logging? false` to
enable the signal without touching the application's logging.

What OpenTelemetry adds over the line you were already writing is correlation:
a record emitted inside a span carries that span's trace and span ids, so a
backend can show a request's logs beside that same request's trace. Levels map
onto the spec's severity ranges (`:trace` 1, `:debug` 5, `:info` 9, `:warn` 13,
`:error` 17, `:fatal` 21), and a throwable passed to `log/error` becomes
`exception.type` / `exception.message` / `exception.data` attributes.

`otel.logs/emit!` is there for a bridge from another logging library, or for
emitting structured records directly. A non-empty `:event-name` distinguishes a
semantically named OpenTelemetry Event from an ordinary log record while
retaining the same active-span correlation:

```clojure
(logs/emit! logger
  {:event-name "durable.operation.completed"
   :body {:outcome "ok" :bytes 4096}
   :severity :info})
```

Event names identify a stable event type; request IDs, object keys, and other
high-cardinality values belong in sanitized attributes or the structured body.

## Export

The exporter speaks **OTLP/HTTP with the JSON Protobuf encoding**, which is a
first-class encoding in the OTLP spec and interoperates with the OpenTelemetry
Collector and every backend that accepts OTLP/HTTP. Traces go to `/v1/traces`,
metrics to `/v1/metrics`, logs to `/v1/logs`.

Transport is [jolt-lang/http-client](https://github.com/jolt-lang/http-client),
so **https endpoints work** — TLS comes from the system OpenSSL. `:insecure?`
skips certificate verification for a collector with a self-signed cert; do not
use it across an untrusted network.

**gRPC is not implemented** — it needs HTTP/2 and binary protobuf, neither of
which exists on this host. A non-http(s) endpoint is rejected at construction
rather than being posted to as if it were HTTP.

## Namespaces

**API** — what instrumentation uses, and safe without an SDK:

- `otel.trace` — span contexts, the Span/Tracer protocols, `with-span`
- `otel.metrics` — meters and instruments
- `otel.logs` — loggers and log records
- `otel.context` — the propagation context and the active-context slot
- `otel.baggage`, `otel.propagation` — W3C Baggage and Trace Context
- `otel.attributes`, `otel.resource` — the common data model

**SDK** — what an application configures:

- `otel.sdk` — `init!`, `shutdown!`, and the global tracer/meter registry
- `otel.sdk.tracer`, `otel.sdk.span`, `otel.sdk.sampler`, `otel.sdk.export`
- `otel.sdk.metrics`, `otel.sdk.logs`, `otel.sdk.clock`, `otel.id`
- `otel.bridge.tools-logging` — the clojure.tools.logging appender

**Exporters** — `otel.exporter.otlp`, `otel.exporter.stdout`,
`otel.exporter.memory` (for tests).

## Testing your instrumentation

`otel.exporter.memory` records spans in memory so a test can assert on what
instrumentation produced:

```clojure
(let [exporter (memory/exporter)
      provider (sdk-tracer/tracer-provider
                 {:processors [(export/simple-processor exporter)]})]
  (trace/with-span [sp (sdk-tracer/get-tracer provider {:name "t"}) "op"]
    (do-the-work))
  (is (= ["op"] (map :name (memory/spans exporter)))))
```

`memory/metric-exporter` and `memory/log-exporter` do the same for the other two
signals, and `otel.sdk.clock/fake-clock` drives time explicitly for assertions on
durations.

## Tests

```bash
jolt test                                  # everything
jolt -M:test -m otel.test-runner trace     # one suite
```

## Releasing

`CHANGELOG.md` lists changes under `## [Unreleased]` as they merge. To cut a
release:

1. In a PR, move those entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading,
   leave `## [Unreleased]` empty above it, and merge.
2. Tag the merge commit on main and push the tag:
   `git tag -a vX.Y.Z -m vX.Y.Z <sha> && git push origin vX.Y.Z`.

The tag runs `.github/workflows/release.yml`: the checks run against the
tagged commit, the tag is checked to be on main, and a GitHub release is
published with that version's changelog section as its notes. The
[cascade](https://github.com/jolt-lang/ci-builds) also tags this repo when it
moves a jolt-lang pin; a tag with no changelog section gets GitHub's generated
notes instead. A tag that fails makes no release. Fix forward and tag the next
version.

## License

Apache 2.0. See [LICENSE](LICENSE).
