<p align="center">
  <img src="https://raw.githubusercontent.com/FrodyGr/scopeflow/main/docs/scopeflow-logo.jpg" alt="ScopeFlow Banner" width="650"/>
</p>

# Welcome to the ScopeFlow Wiki

**The modern context propagation, structured logging, and distributed tracing bridge for Java 21+, Spring Boot, and Virtual Threads (Project Loom).**

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/FrodyGr/scopeflow/blob/main/LICENSE)
[![Java](https://img.shields.io/badge/Java-21%2B-orange.svg)](https://openjdk.org/jeps/444)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.frodygr/scopeflow-bom.svg?label=Maven%20Central)](https://central.sonatype.com/artifact/io.github.frodygr/scopeflow-bom)
[![CI/CD](https://github.com/FrodyGr/scopeflow/actions/workflows/publish.yml/badge.svg)](https://github.com/FrodyGr/scopeflow/actions)

---

## 🎯 What is ScopeFlow?

Modern Java applications increasingly rely on **asynchronous execution**, **reactive streams**, and lightweight **virtual threads (Project Loom)**. 

However, traditional context propagation mechanisms like `ThreadLocal` and SLF4J's `MDC` fail as soon as an asynchronous task or thread boundary is crossed:

```java
// Traditional MDC issue:
MDC.put("order.id", "ORD-9988");
executor.submit(() -> {
    // 💥 Context lost! MDC.get("order.id") returns null!
    log.info("Processing order"); 
});
```

**ScopeFlow completely eliminates this problem.** It acts as a unified context broker that automatically propagates technical and business metadata across:
- 🧵 **Platform & Virtual Threads** (Executors, CompletableFutures, ForkJoinPool)
- 📝 **SLF4J MDC Logging** (correlated logs in Logback/Log4j2 with automatic cleanups)
- 🔭 **OpenTelemetry Baggage** (propagates across microservices via distributed tracing headers)
- 📊 **Micrometer Context Propagation** (Project Reactor & WebFlux reactive chains)
- ⚡ **Java 23+ ScopedValue & StructuredTaskScope** (structured concurrency support)

---

## 📐 Architecture Diagram

```mermaid
flowchart TD
    subgraph Client["Incoming Request"]
        HTTP["HTTP / REST / gRPC Request"]
    end

    subgraph ScopeFlow["ScopeFlow Context Manager"]
        SF["ScopeFlow.open('scope.name', contextMap)"]
        CTX[("Immutable ScopeContext")]
        SF --> CTX
    end

    subgraph Propagators["Active Bridges & Propagators"]
        MDC["SLF4J MDC Propagator<br/>(Logs & Correlation ID)"]
        OTEL["OpenTelemetry Propagator<br/>(Trace Baggage)"]
        MICRO["Micrometer Propagator<br/>(Reactor & Metrics)"]
        SCOPED["ScopedValue Propagator<br/>(Java 21/23 Loom)"]
    end

    subgraph Execution["Async & Cross-Thread Boundaries"]
        VT["Virtual Threads (Loom)"]
        EX["ThreadPoolTaskExecutor / Async"]
        CF["CompletableFuture / ForkJoinPool"]
    end

    HTTP --> SF
    CTX --> MDC
    CTX --> OTEL
    CTX --> MICRO
    CTX --> SCOPED

    MDC & OTEL & MICRO & SCOPED -->|Automatic Context Restore| Execution
```

---

## 📚 Complete Documentation Index

Use the navigation sidebar on the right or explore the chapters below:

### 1. [🚀 Getting Started](Getting-Started)
Everything you need to install ScopeFlow via Maven Central or Gradle, configure your first scope, and integrate it in under 5 minutes.

### 2. [🧠 Core Concepts](Core-Concepts)
Deep dive into the architectural design: `Scope`, `ScopeContext`, `Propagator`, snapshots, nesting scopes, and deterministic resource lifecycle.

### 3. [🍃 Spring Boot Integration](Spring-Boot-Integration)
Learn about the `scopeflow-spring-boot-starter`: auto-configuration, `ScopeFlowWebMvcInterceptor`, automatic request ID generation, and `@Async` integration.

### 4. [🔄 Context Propagation](Context-Propagation)
Explore wrappers (`wrap(Runnable)`, `wrap(Callable)`), decorator executors (`ScopeFlowTaskDecorator`), and seamless virtual thread handoffs.

### 5. [📝 MDC Logging](MDC-Logging)
How ScopeFlow handles SLF4J MDC without memory leaks: push/pop stack handling, MDC key policies (allow/deny lists, prefix filters), and Logback configuration.

### 6. [🔭 OpenTelemetry Integration](OpenTelemetry-Integration)
Propagate business context into OpenTelemetry `Baggage` and correlate traces across microservices automatically.

### 7. [📊 Micrometer Integration](Micrometer-Integration)
Bridge Spring Boot 3's Micrometer Context Propagation to support Project Reactor, WebFlux, and reactive pipelines.

### 8. [⚡ ScopedValue & StructuredTaskScope](ScopedValue-Preview)
Modern Java 21/23 preview features: benchmarked ScopedValue performance and concurrent branching with `StructuredTaskScope.ShutdownOnFailure`.

### 9. [⚙️ Configuration Reference](Configuration-Reference)
Comprehensive reference table of all `application.yml` properties, defaults, and programmatic `ScopeFlowBuilder` options.

### 10. [💡 Best Practices & FAQ](Best-Practices)
Essential recommendations, production tips, security considerations, and common pitfalls to avoid.

---

## 📦 Maven Installation

Add the starter to your Spring Boot project (Java 21+):

```xml
<dependency>
    <groupId>io.github.frodygr</groupId>
    <artifactId>scopeflow-spring-boot-starter</artifactId>
    <version>1.0.2</version>
</dependency>
```

Or for standalone (no Spring) projects:

```xml
<dependency>
    <groupId>io.github.frodygr</groupId>
    <artifactId>scopeflow-core</artifactId>
    <version>1.0.2</version>
</dependency>
<dependency>
    <groupId>io.github.frodygr</groupId>
    <artifactId>scopeflow-mdc</artifactId>
    <version>1.0.2</version>
</dependency>
```

---

## ⚡ Quick 30-Second Example

```java
@RestController
public class PaymentController {

    @Autowired
    private ScopeFlow scopeFlow;

    @PostMapping("/checkout")
    public PaymentResponse checkout(@RequestBody CheckoutRequest request) {
        // Automatically injects customer & transaction metadata into current thread, logs, and telemetry
        try (Scope scope = scopeFlow.open("payment.process", Map.of(
                "customer.id", request.customerId(),
                "order.amount", request.amount()
        ))) {
            log.info("Processing checkout"); 
            // Logback: [req=4f92] [customer.id=CUST-10] [order.amount=99.50] Processing checkout

            // Context safely propagates to background virtual threads:
            Thread.startVirtualThread(scopeFlow.wrap(() -> {
                log.info("Auditing transaction asynchronously");
                // Context is still preserved!
            }));

            return paymentService.process(request);
        } // Exiting the try-with-resources safely restores previous context!
    }
}
```

---

<p align="center">
  <sub>Have questions or need help? Check out our <a href="Best-Practices">Best Practices</a> or visit the <a href="https://github.com/FrodyGr/scopeflow">GitHub Repository</a>.</sub>
</p>
