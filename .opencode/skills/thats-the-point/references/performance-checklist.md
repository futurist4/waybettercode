# Performance & Caching Verification Checklist

## Web & UI Targets

| Metric | Good | Needs Work | Poor |
|---|---|---|---|
| LCP | <= 2.5s | <= 4.0s | > 4.0s |
| INP | <= 200ms | <= 500ms | > 500ms |
| CLS | <= 0.1 | <= 0.25 | > 0.25 |

- Profile TTFB (> 800ms): isolate DNS, TCP/TLS, vs backend time before guessing optimizations.
- Size images with explicit `width`/`height`, use WebP/AVIF, lazy-load below-the-fold media (`fetchpriority="high"` on hero/LCP only).
- Self-host `.woff2` fonts (`font-display: swap`), subset glyphs, and keep weights minimal to avoid CLS and third-party round-trips.
- Keep initial JS under ~200 KB gzipped, break up tasks > 50ms (`scheduler.yield()`), use compositor-only animations (`transform`, `opacity`), virtualize long lists, and preserve bfcache (no `unload`, no `Cache-Control: no-store` on HTML).

## Backend, Database & Query Plans

- Eliminate N+1 queries with joins or batched loads; paginate every list endpoint (no unbounded `SELECT *`).
- Capture `EXPLAIN ANALYZE` **before** and after adding any index; revert indexes that do not improve the query plan.
- Order composite indexes with equality columns before range/sort columns; use partial indexes for rare-value filters, expression indexes for transformed columns (`lower(email)`), and measure write overhead on insert-heavy tables.
- Keep one DB connection pool per process with `instances * pool_max < max_connections` and fail-fast `connectionTimeoutMillis`.
- Keep API handlers non-blocking (p95 < 200ms) with response compression (`gzip` / `brotli`).

## Caching Patterns & Stampede Protection

| Pattern | Behavior | Watch Out For |
|---|---|---|
| Cache-aside | Read cache; load origin on miss | Cold-miss stampedes on hot keys |
| Read-through | Cache layer fetches origin | Slow origin looks like slow cache |
| Write-through | Synchronous write to cache + origin | Adds latency to every write |
| Write-behind | Async origin flush after cache write | Data-loss window on cache crash |

- Include every variance dimension in cache keys (tenant, user/viewer, locale, role/permissions, feature flags).
- Protect hot keys from concurrent thundering herds via in-flight coalescing:

```typescript
const inFlight = new Map<string, Promise<unknown>>();

function loadOnce<T>(key: string, fetcher: () => Promise<T>): Promise<T> {
  const existing = inFlight.get(key) as Promise<T> | undefined;
  if (existing) return existing;
  const promise = fetcher().finally(() => inFlight.delete(key));
  inFlight.set(key, promise);
  return promise;
}
```

- Cache explicit missing results with shorter negative TTLs, never cache origin errors, enforce eviction and memory ceilings, and never cache correctness-critical balances or permissions past acceptable staleness.
