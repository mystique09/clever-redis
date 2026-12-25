# clever-redis

A pure-CleverLang Redis RESP2 & RESP3 client library with **`0 unsafe`**, **`0 extern`**, and zero third-party I/O capabilities (`caps = []` on all dependencies).

## Features

- **Connection URLs (`src/config.clvr`)**: IANA `redis://` and `rediss://` (TLS 1.3) parser supporting `[user]:password@host:port/db`, IPv6 (`[::1]:6379`), percent-decoding, `protocol=3`, timeouts, client name, and CA trust anchors.
- **RESP2 & RESP3 Codec (`src/resp.clvr`)**:
  - Zero-copy command encoder (`encodeCommand`, `encodeCommandStr`, `appendCommand`, `encodeInline`) and full `RespValue` serializer.
  - Streaming incremental frame decoder supporting all RESP2/RESP3 types: `SimpleString`, `SimpleError` (+ blob errors `!`), `Integer`, `Null` (`_`, `$-1`, `*-1`), `BulkString` (+ verbatim strings `=`), `Array`, `Boolean`, `Double` (including `inf`, `-inf`, `nan`), `BigNumber`, `Map`, `Set`, `Push`, and transparent RESP3 attribute skipping (`|`).
  - Binary-safe (arbitrary `\r\n` and `\0` payloads) with bounded nesting depth and guaranteed incomplete-prefix safety.
- **Transport (`src/transport.clvr`)**: Plain TCP over CleverLang's `Net` capability plus direct **TLS 1.3** (`rediss://`) powered by `tls13` (`caps = []`), with buffered streaming frame reads.
- **High-Level Client (`src/client.clvr`)**:
  - Connection & session setup: `redisConnect`, `redisConnectUrl`, `redisConnectAt`, `auth` (password-only or ACL `user`+`password`), optional `hello` (`HELLO 3`), `selectDb`, `ping`, `clientId`, `close`.
  - Raw & batched execution: `cmd`, `cmdStr`, `cmdRaw`, single-round-trip `pipeline`.
  - Strings & Keys: `get`, `getStr`, `set`, `setStr`, `setEx`, `setNx`, `del`, `delMany`, `exists`, `incr`, `incrBy`, `decr`, `expire`, `ttl`.
  - Hashes: `hget`, `hgetStr`, `hset`, `hdel`, `hgetAll` (RESP2 flat array & RESP3 `Map`).
  - Lists: `lpush`, `rpush`, `lpop`, `rpop`, `lrange`, `llen`.
  - Sets: `sadd`, `srem`, `smembers` (RESP2 `Array` & RESP3 `Set`), `sismember`.
  - Sorted Sets (leaderboards): `zadd`, `zincrBy`, `zscore`, `zrange`, `zrevRange`, `zrevRangeWithScores`, `zcard`, `zrem`.
  - Rate Limiting: `checkRateLimit(key, limit, windowSecs)` returning `RateLimitResult(allowed, count, remaining, retryAfterSecs)`.
  - Pub/Sub: `publish`, `subscribe`, `unsubscribe`, `readPush`.
- **Connection Pool (`src/pool.clvr`)**: `RedisPool` with `redisPoolNew`, `redisPoolFromUrl`, `maxSize`, warm LIFO connection reuse, optional `testOnAcquire` (`PING`) health checks, automatic eviction of broken or Pub/Sub connections, and `closeAll`.
- **Specification Laws (`src/laws.clvr`)**: Property-based & deterministic laws for all RESP2/RESP3 types, nested arrays, incomplete prefix safety, binary CRLF/NUL preservation, command encoding, and URL parsing.

## Quickstart

```clever
import clever_redis.*

fun run(net: &mut Net, rng: &mut Rng): Result<Bool, RedisError> {
  var client = redisConnectUrl(net, rng, "redis://:clever_secret@127.0.0.1:6379/0")?

  client.setEx(net, "session:42", 300u64, b"active")?
  val value = client.getStr(net, "session:42")?

  // Leaderboard with Sorted Sets
  client.zincrBy(net, "leaderboard", 50.0, b"alice")?
  val top = client.zrevRangeWithScores(net, "leaderboard", 0i64, 9i64)?

  // Fixed-window rate limiter (100 req / 60s)
  val rl = client.checkRateLimit(net, "rl:api:user42", 100i64, 60u64)?

  client.close(net)
  Ok(rl.allowed)
}
```

### Connection Pooling

```clever
var pool = redisPoolFromUrl("redis://:clever_secret@127.0.0.1:6379/0", 16u64)?
var conn = pool.acquire(net, rng)?
val ok = conn.ping(net)?
pool.release(net, conn)
pool.closeAll(net)
```

## Layout

| File | Responsibility |
| --- | --- |
| `src/clever_redis.clvr` | Package root header & module overview |
| `src/config.clvr` | `RedisConfig` & `parseRedisUrl` (`redis://`, `rediss://`) |
| `src/resp.clvr` | RESP2/RESP3 wire encoder & streaming incremental decoder |
| `src/transport.clvr` | `RedisStream` (plain TCP + TLS 1.3 via `tls13`) |
| `src/client.clvr` | `RedisClient` commands, pipelining, rate limiter, Pub/Sub |
| `src/pool.clvr` | `RedisPool` connection pool |
| `src/laws.clvr` | Property-based & protocol laws |
| `examples/integration_test.clvr` | Live end-to-end Redis integration test suite |

## Checking & Testing

```bash
# Lock store dependencies
clever lock --accept

# Type-check and effect-check the library and integration example
clever check src/pool.clvr
clever check examples/integration_test.clvr

# Run property-based & protocol laws
clever test src/laws.clvr --n 100

# Build native executable (Linux/macOS with CleverLang's POSIX Net runtime)
clever c examples/integration_test.clvr --exe --via-c -o redis_itest
```

### Windows / Linux Notes

- **Linux / macOS**: `clever c examples/integration_test.clvr --exe --via-c -o redis_itest` links directly against CleverLang's bundled POSIX `Net` runtime.
- **Windows**: Set `$env:CLEVER_CACHE = "$env:USERPROFILE\.clever"` when calling `clever`. CleverLang 0.4.3's bundled `runtime/clever_io.c` targets POSIX sockets, so `clever check`, `clever test`, and `clever c --caps=host` run natively on Windows; to run a native Windows binary using `Net`, compile the `--caps=host` C output with a Winsock2 host harness (linked with `-lws2_32 -lbcrypt`).
