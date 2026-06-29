# Yusuf Aslan

Systems / Rust — high-performance networking

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pikyusufaslan/miraclews/main/logo/logo-wordmark-dark.png">
  <img src="https://raw.githubusercontent.com/pikyusufaslan/miraclews/main/logo/logo-wordmark-light.png" alt="MiracleWS" width="420">
</picture>

**miraclews** is a proprietary, dependency-minimal WebSocket server core written from scratch in Rust. Built around a sharded epoll reactor (with an optional io_uring buf-ring backend), it targets workloads with millions of mostly-idle, long-lived connections — real-time fleet telemetry, multiplayer state sync, IoT device hubs — where per-connection memory cost and tail latency matter more than raw throughput.

| Metric | Value |
|---|---|
| Idle memory per connection (epoll) | ~85 B |
| Concurrent connections, single box | 300 k |
| Runtime dependencies | 1 (`libc`) |
| RFC 6455 conformance (Autobahn) | 239 OK / 0 FAILED |

- Showcase: [github.com/pikyusufaslan/miraclews](https://github.com/pikyusufaslan/miraclews)
- Documentation & benchmarks: [pikyusufaslan.github.io/miraclews](https://pikyusufaslan.github.io/miraclews)

---

## What I work on

Distributed systems and real-time infrastructure in Rust — message routing, geo-dispatch pipelines, and fleet telemetry at scale. I write close to the metal when it matters: custom I/O reactors, lock-free state, careful allocator hygiene. Most production work lives in private repos; the public surface is here through showcases and open benchmarks.

---

## Contact

Reach me via GitHub Issues on my projects.
