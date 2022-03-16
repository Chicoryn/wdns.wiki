## Architecture

![wdns](https://user-images.githubusercontent.com/77159/158700753-2e64585f-2e67-4a5a-a13a-a850bbf700fd.png)

<details>
  <summary>Sequence Diagram Definition</summary>
  <p>

```
title WDns

participantspacing 4
actor Alice
boundary UDPSocket
control Processor
database RocksDB
entity Wasmtime
database External Name Server

activate Alice
Alice -> UDPSocket:

activate UDPSocket
UDPSocket -> Processor:

activate Processor

group check cache
Processor -> RocksDB:
activate RocksDB
RocksDB --> Processor:
deactivate RocksDB
space
destroysilent RocksDB
end

alt if any rule match forward query to local execution engine
Processor -> Wasmtime:
activate Wasmtime
note left of Wasmtime: Respond with a DNS record,\nwhich can be a CNAME or\nNS record for recursive\nprocessing.
Wasmtime --> Processor:
deactivate Wasmtime
space
destroysilent Wasmtime

else forward to external DNS resolver
Processor -> External Name Server:
activate External Name Server
External Name Server --> Processor:
deactivate External Name Server
space
destroysilent External Name Server
end

group process CNAME / NS responses recursively
Processor -> Processor:
activate Processor
Processor --> Processor:
deactivateafter Processor
end

Processor --> UDPSocket:
deactivate Processor

UDPSocket --> Alice:
deactivate UDPSocket
```

  </p>
</details>

## Async / Event-driven architecture `¯\_(ツ)_/¯`

An handwritten event-driven architecture would almost certainly have an edge in terms of performance, but would require careful design to handle timeouts in an elegant way as they would otherwise fill up the pipeline. On the flip-side an async implementation using `tokio` would be significantly simpler and probably [fast enough](https://dwarfhack.com/posts/tech/tokio_pps/) to bottleneck on the network stack.

We should focus on simplicity initially, and then consider a rewrite to an event-driven architecture based on whether there is any actual need.

### Cache

The initial design should not contain a cache as it adds complexity. But for future iterations we should consider adding a key-value cache with support for time-to-live for each record. A popular choice these days is [RocksDB](https://github.com/facebook/rocksdb), which has support for time-to-live using compaction filters, but does not support async natively.

We can avoid blocking behaviour by using the `no_slowdown` switch on read and write operations at the cost of some cache misses.

## Useful links

- [Using WebAssembly from Rust](https://docs.wasmtime.dev/lang-rust.html)
- [RocksDB](https://docs.rs/rocksdb/latest/rocksdb/index.html)
