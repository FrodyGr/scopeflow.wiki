<p align="center">
  <img src="https://raw.githubusercontent.com/FrodyGr/scopeflow/main/docs/scopeflow-logo.jpg" alt="ScopeFlow Architecture" width="650"/>
</p>

# ScopeFlow Reference Documentation

ScopeFlow is a high-throughput context propagation and correlation library designed for Java 21+ applications running on standard thread pools, reactive runtimes, and Project Loom virtual threads.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/FrodyGr/scopeflow/blob/main/LICENSE)
[![Java](https://img.shields.io/badge/Java-21%2B-orange.svg)](https://openjdk.org/jeps/444)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.frodygr/scopeflow-bom.svg?label=Maven%20Central)](https://central.sonatype.com/artifact/io.github.frodygr/scopeflow-bom)
[![Build Status](https://github.com/FrodyGr/scopeflow/actions/workflows/publish.yml/badge.svg)](https://github.com/FrodyGr/scopeflow/actions)

---

## Technical Overview

Context propagation in distributed Java microservices has historically relied on `java.lang.ThreadLocal` storage, primarily exposed through logging frameworks via SLF4J's Mapped Diagnostic Context (MDC). While sufficient for synchronous, single-threaded execution models, this paradigm introduces significant failure modes in modern architectures:

1. **Context Loss Across Async Boundaries**: Tasks submitted to `ExecutorService`, `ForkJoinPool`, or `CompletableFuture` execute on worker threads that do not inherit the calling thread's `ThreadLocal` state unless explicitly instrumented.
2. **Virtual Thread Memory Overhead**: Allocating heavy `ThreadLocal` structures across millions of ephemeral virtual threads degrades carrier-thread scheduling performance and increases garbage collection pressure.
3. **Trace Fragmenting**: Bridging technical logging IDs (e.g., correlation IDs) with distributed telemetry (OpenTelemetry `Baggage` or W3C Trace Context) often requires disjointed interceptors and boilerplate instrumentation.

ScopeFlow resolves these issues by introducing an immutable, stack-based context abstraction (`ScopeContext`) governed by deterministic `AutoCloseable` scopes.

---

## Architectural Workflow

The following diagram illustrates how incoming technical and business metadata is captured by ScopeFlow, encapsulated into an immutable context, and dispatched to underlying logging, tracing, and async subsystems:

```mermaid
flowchart TD
    subgraph Ingress["Ingress Layer"]
        REQ["Inbound Request (HTTP, gRPC, Messaging)"]
    end

    subgraph CoreEngine["ScopeFlow Core Runtime"]
        SF["ScopeFlow.open(scopeName, contextMap)"]
        STACK["Thread-Bound Scoped Stack"]
        CTX[("Immutable ScopeContext")]
        SF --> STACK
        STACK --> CTX
    end

    subgraph Bridges["Configured Propagator Bridges"]
        MDC["SLF4J MDC Bridge (Log Correlation)"]
        OTEL["OpenTelemetry Baggage Bridge"]
        MICRO["Micrometer Context Bridge"]
        SCOPED["Java 23 ScopedValue Bridge"]
    end

    subgraph Execution["Target Execution Concurrency"]
        VT["Virtual Threads (Project Loom)"]
        TP["Platform Thread Pools (Executors)"]
        RX["Reactive Streams (Project Reactor)"]
    end

    REQ --> SF
    CTX --> MDC
    CTX --> OTEL
    CTX --> MICRO
    CTX --> SCOPED

    MDC & OTEL & MICRO & SCOPED -.->|Context Restored on Execution| Execution
```

---

## Design Principles

* **Deterministic Lifecycle**: Every context boundary implements `AutoCloseable`. Exiting a `try-with-resources` block guarantees that the enclosing scope is restored, preventing thread-local leakage in pooled environments.
* **Immutability by Default**: `ScopeContext` is unmodifiable. Child scopes inherit parent attributes while isolating modifications to their immediate execution frame.
* **Zero Overhead**: In synchronous paths, ScopeFlow avoids unnecessary map allocations, maintaining sub-microsecond latency.
* **Pluggable Architecture**: Integrations with SLF4J, OpenTelemetry, Micrometer, and Spring Boot are isolated into standalone modules. Applications only depend on the adapters they actively utilize.

---

## Module Matrix

ScopeFlow is distributed as modular artifacts available on Maven Central under the `io.github.frodygr` group:

| Artifact ID | Description | Primary Dependencies |
| :--- | :--- | :--- |
| `scopeflow-bom` | Bill of Materials for version alignment across all modules | *None* |
| `scopeflow-core` | Core API, scope lifecycle, immutable context, and task wrappers | Java 21+ |
| `scopeflow-mdc` | SLF4J MDC adapter with save/restore stack and key filtering policies | SLF4J API |
| `scopeflow-spring-boot-starter` | Production starter with automatic configuration and Web MVC interceptor | Spring Boot 3.2+ |
| `scopeflow-spring-boot-autoconfigure` | Auto-configuration classes and conditional bean definitions | Spring Boot 3.2+ |
| `scopeflow-otel` | OpenTelemetry Baggage bridge for distributed trace correlation | OpenTelemetry API |
| `scopeflow-micrometer` | Micrometer Context Propagation adapter for Project Reactor | Micrometer Context |
| `scopeflow-scoped` | ScopedValue and StructuredTaskScope integration (Java 23 preview) | Java 23 (Preview) |

---

## Quickstart

### 1. Maven Dependency

Declare the Spring Boot starter in your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.frodygr</groupId>
    <artifactId>scopeflow-spring-boot-starter</artifactId>
    <version>1.0.2</version>
</dependency>
```

### 2. Basic Usage

```java
@Service
public class OrderProcessingService {

    private static final Logger log = LoggerFactory.getLogger(OrderProcessingService.class);
    private final ScopeFlow scopeFlow;
    private final ExecutorService executor;

    public OrderProcessingService(ScopeFlow scopeFlow) {
        this.scopeFlow = scopeFlow;
        this.executor = Executors.newVirtualThreadPerTaskExecutor();
    }

    public void processOrder(String orderId, String customerId) {
        // Bind business context for the duration of this execution block
        try (Scope scope = scopeFlow.open("order.process", Map.of(
                "order.id", orderId,
                "customer.id", customerId
        ))) {
            log.info("Starting order validation");
            // Logs include [order.id=ORD-101 customer.id=C-55]

            // Propagate context seamlessly to asynchronous virtual threads
            executor.submit(scopeFlow.wrap(() -> {
                log.info("Executing asynchronous payment settlement");
                // Context is fully intact inside the worker thread
            }));

            executeInternalSteps();
        }
        // Scope exited: previous thread context is automatically restored
    }
}
```

---

## Documentation Roadmap

* **[Getting Started](Getting-Started)**: Step-by-step setup guide for Maven, Gradle, and standalone Java runtimes.
* **[Core Concepts](Core-Concepts)**: Detailed specification of `Scope`, `ScopeContext`, `Snapshot`, and stack unwinding.
* **[Spring Boot Integration](Spring-Boot-Integration)**: Configuring auto-configuration, HTTP request interception, and `@Async` decorators.
* **[Context Propagation](Context-Propagation)**: Patterns for executors, schedulers, and reactive pipelines.
* **[MDC Logging](MDC-Logging)**: SLF4J MDC bridging, allowlist policies, and Logback formatting patterns.
* **[OpenTelemetry Integration](OpenTelemetry-Integration)**: Mapping business attributes to distributed W3C Baggage headers.
* **[Micrometer Integration](Micrometer-Integration)**: Integrating with Micrometer Context Propagation and Project Reactor.
* **[ScopedValue Preview](ScopedValue-Preview)**: Benchmarks and usage patterns for Java 23 `ScopedValue` and `StructuredTaskScope`.
* **[Configuration Reference](Configuration-Reference)**: Complete reference of all `application.yml` properties.
* **[Production Guidelines](Best-Practices)**: Concurrency patterns, memory management, and security considerations.
