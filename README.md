# clever-redis (`v0.2.0`)

> [!WARNING]
> **Experimental — Not Production-Ready.** This library targets CleverLang `0.4` (beta) and implements a custom pure-CleverLang RESP2/RESP3 client over a pure-CleverLang TLS 1.3 stack that has not undergone a formal security audit. CleverLang's native `Net` runtime is currently POSIX-only (Linux/macOS), and APIs may change before `1.0`. Use for experimentation, learning, and prototyping rather than production workloads.

A pure-CleverLang Redis RESP2 & RESP3 client library (**v0.2.0**) with **`0 unsafe`**, **`0 extern`**, and zero third-party I/O capabilities (`caps = []` on all dependencies).

## Features

- **Connection URLs & Fluent Config Builder (`src/config.clvr`)**:
  - IANA `redis://` and `rediss://` (TLS 1.3) URL parser supporting `[user]:password@host:port/db`, IPv6 (`[::1]:6379`), percent-decoding, `protocol=3`, timeouts, client name, and CA trust anchors.
  - Fluent `RedisConfigBuilder`: `redisConfig().host(...).port(...).username(...).password(...).db(...).resp3(true).tls(true).connect(net, rng)`.
- **Fluent `RedisPipeline` Builder (`src/pipeline.clvr`)**:
  - Chainable zero-boilerplate pipeline builder (`redisPipeline().set(...).incr(...).get(...).exec(client, net)`) with `.ping`, `.get`, `.set`, `.setStr`, `.setWith`, `.setEx`, `.setNx`, `.del`, `.exists`, `.incr`, `.incrBy`, `.decr`, `.expire`, `.ttl`, `.hset`, `.hget`, `.hdel`, `.lpush`, `.rpush`, `.sadd`, `.zadd`, `.zincrBy`, `.zrevRange`, and `.raw`.
  - Typed `RedisPipelineResult` accessors via `.execTyped(client, net)`: `.getStr(idx)`, `.getInt(idx)`, `.getOptStr(idx)`, `.getBytes(idx)`, `.getFloat(idx)`, `.getBool(idx)`.
- **RESP2 & RESP3 Codec (`src/resp.clvr`)**:
  - Zero-copy command encoder (`encodeCommand`, `encodeCommandStr`, `appendCommand`, `encodeInline`) and full `RespValue` serializer.
  - Streaming incremental frame decoder supporting all RESP2/RESP3 types (`SimpleString`, `SimpleError` + blob errors `!`, `Integer`, `Null`, `BulkString` + verbatim `=`, `Array`, `Boolean`, `Double`, `BigNumber`, `Map`, `Set`, `Push`, and transparent RESP3 attribute skipping `|`).
  - Binary-safe (`\r\n` and `\0` payloads) with bounded nesting depth and guaranteed incomplete-prefix safety.
- **Transport (`src/transport.clvr`)**: Plain TCP over CleverLang's `Net` capability plus direct **TLS 1.3** (`rediss://`) powered by `tls13` (`caps = []`), with buffered streaming frame reads.
- **High-Level Client (`src/client.clvr`)**:
  - Connection & session setup: `redisConnect`, `redisConnectUrl`, `redisConnectAt`, `RedisConfigBuilder.connect`, `auth`, `hello` (`HELLO 3`), `selectDb`, `ping`, `clientId`, `close`.
  - Strings, Multi-Key & Options: `get`, `getStr`, `set`, `setStr`, `setEx`, `setNx`, fluent `setWith(net, key, val, setOpts().ex(60u64).nx())`, `mget`, `mset`, `del`, `delMany`, `exists`, `incr`, `incrBy`, `decr`, `expire`, `ttl`.
  - Cursor Iteration: `scan` (`RedisScanPage`), `hscan` (`RedisHScanPage`), `zscan` (`RedisZScanPage`), `sscan`.
  - Lua Scripting: `eval`, `scriptLoad`, `evalSha`.
  - Hashes, Lists, Sets, Sorted Sets (leaderboards), Fixed-Window Rate Limiter (`checkRateLimit`), and Pub/Sub (`publish`, `subscribe`, `unsubscribe`, `readPush`).
- **Connection Pool & Builder (`src/pool.clvr`)**: `RedisPool` + fluent `redisPoolBuilder(cfg)` / `redisPoolBuilderFromUrl(url)` with `.maxSize(16u64)`, `.testOnAcquire(true)`, warm LIFO reuse, and automatic eviction of broken or Pub/Sub connections.
- **`suspend` Async Transport & Client (`src/async_client.clvr`)**:
  - M:N non-blocking async I/O over CleverLang's `Net.connectAsync` / `Net.recvAsync` / `Net.sendAllAsync` (supporting both TCP and TLS 1.3): `redisConnectAsync`, `redisConnectUrlAsync`, `RedisConfigBuilder.connectAsync`, `RedisClient.cmdAsync`, `getAsync`, `setAsync`, `setWithAsync`, `RedisPipeline.execAsync`, `RedisPipeline.execTypedAsync`, `closeAsync`.
- **Specification Laws (`src/laws.clvr`)**: 27 custom property-based & deterministic laws (`147` total with prelude/std, `0` failed) covering RESP2/RESP3 roundtrips, binary safety, URL parsing, `RedisConfigBuilder`, `RedisPoolBuilder`, `SetOpts`, `RedisPipeline`, `RedisPipelineResult`, and `RedisScanPage` decoding.

## Quickstart

### Fluent Config, `SetOpts`, Pipeline, `MGET`/`MSET`, `SCAN`, & Lua `EVAL`

```clever
import clever_redis.*

fun run(net: &mut Net, rng: &mut Rng): Result<Bool, RedisError> {
  // Fluent connection builder
  var client = redisConfig()
    .host("127.0.0.1")
    .port(6379u64)
    .password("clever_secret")
    .resp3(true)
    .connect(net, rng)?

  // SET with EX + NX via SetOpts
  client.setWith(net, "session:42", b"active", setOpts().ex(300u64).nx())?

  // Single-round-trip fluent pipeline with typed accessors
  val res = redisPipeline()
    .set("counter:hits", b"10")
    .incrBy("counter:hits", 5i64)
    .get("counter:hits")
    .get("missing:key")
    .execTyped(client, net)?

  val hits = res.getInt(1u64)?         // 15
  val missing = res.getOptStr(3u64)?   // null

  // Cursor SCAN iteration
  var cursor = 0u64
  var done = false
  while (!done) {
    val page = client.scan(net, cursor, "session:*", 50u64)?
    cursor = page.cursor
    done = page.isDone()
  }

  // Server-side Lua EVAL
  var keys = Buf<String>(); keys.push("counter:hits")
  var args = Buf<Bytes>(); args.push(b"2")
  val doubled = client.eval(net, "return tonumber(redis.call('GET', KEYS[1])) * tonumber(ARGV[1])", keys, args)?

  client.close(net)
  Ok(hits == 15i64 && missing == null)
}
```

### Fluent Connection Pool

```clever
var pool = redisPoolBuilderFromUrl("redis://:clever_secret@127.0.0.1:6379/0")?
  .maxSize(16u64)
  .testOnAcquire(true)
  .build()

var conn = pool.acquire(net, rng)?
val ok = conn.ping(net)?
pool.release(net, conn)
pool.closeAll(net)
```

### `suspend` Async Client & Async Pipeline

```clever
import clever_redis.*

suspend fun runAsync(net: &mut Net, rng: &mut Rng): Result<String?, RedisError> {
  var client = redisConfig()
    .host("127.0.0.1")
    .port(6379u64)
    .password("clever_secret")
    .connectAsync(net, rng)?

  client.setAsync(net, "async:greeting", b"hello from suspend")?

  val batch = redisPipeline()
    .incr("async:counter")
    .get("async:greeting")
    .execTypedAsync(client, net)?

  val greeting = batch.getOptStr(1u64)?
  client.closeAsync(net)
  Ok(greeting)
}
```

## Layout

| File | Responsibility |
| --- | --- |
| `src/clever_redis.clvr` | Package root header & module overview |
| `src/config.clvr` | `RedisConfig`, `RedisConfigBuilder`, & `parseRedisUrl` (`redis://`, `rediss://`) |
| `src/resp.clvr` | RESP2/RESP3 wire encoder & streaming incremental decoder |
| `src/transport.clvr` | `RedisStream` (plain TCP + TLS 1.3 via `tls13`) |
| `src/client.clvr` | `RedisClient` commands, `SetOpts`, `MGET`/`MSET`, `SCAN`/`HSCAN`/`ZSCAN`, Lua `EVAL`/`EVALSHA`, rate limiter, Pub/Sub |
| `src/pipeline.clvr` | Fluent `RedisPipeline` builder & typed `RedisPipelineResult` |
| `src/pool.clvr` | `RedisPool` connection pool & `RedisPoolBuilder` |
| `src/async_client.clvr` | M:N `suspend` async transport, client commands, & async pipelines |
| `src/laws.clvr` | Property-based & protocol specification laws |
| `examples/integration_test.clvr` | Live end-to-end Redis integration test suite |

## Checking & Testing

```bash
# Lock store dependencies
clever lock --accept

# Type-check and effect-check the library and integration example
clever check src/async_client.clvr
clever check examples/integration_test.clvr

# Run property-based & protocol laws
clever test src/laws.clvr --n 100

# Build native executable (Linux/macOS with CleverLang's POSIX Net runtime)
clever c examples/integration_test.clvr --exe --via-c -o redis_itest
```

### Windows / Linux Notes

- **Linux / macOS**: `clever c examples/integration_test.clvr --exe --via-c -o redis_itest` links directly against CleverLang's bundled POSIX `Net` runtime.
- **Windows**: Set `$env:CLEVER_CACHE = "$HOME\.clever"` when calling `clever`. CleverLang 0.4.3's bundled `runtime/clever_io.c` targets POSIX sockets, so `clever check`, `clever test`, and `clever c --caps=host` run natively on Windows; to run a native Windows binary using `Net`, compile the `--caps=host` C output with a Winsock2 host harness (linked with `-lws2_32 -lbcrypt`).

## License

Licensed under the [MIT License](LICENSE).
