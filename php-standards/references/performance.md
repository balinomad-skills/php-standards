# Performance

## OPcache

Enable OPcache in production: it is the single biggest PHP performance lever:

```ini
; php.ini
opcache.enable=1
opcache.memory_consumption=256
opcache.interned_strings_buffer=16
opcache.max_accelerated_files=20000
opcache.validate_timestamps=0  ; disable in production (restart to clear)
opcache.save_comments=1        ; keep docblock annotations
opcache.enable_cli=0
```

In development, keep `validate_timestamps=1` so file changes take effect immediately.

Attributes remain available when `opcache.save_comments=0`. Docblock annotations and docblocks require `opcache.save_comments=1`.

## JIT compilation (PHP 8.0+)

JIT benefits CPU-bound workloads (image processing, mathematical computation). For typical web applications (I/O-bound), the gain is marginal:

```ini
opcache.jit_buffer_size=128M
opcache.jit=tracing          ; tracing mode: best for web
```

Benchmark before enabling in production; JIT increases memory usage.

## Application-level caching

Cache results that are expensive to compute and unlikely to change frequently:

```php
// PSR-16 SimpleCache interface
$key = "users.page.$page";
$miss = new \stdClass();
$users = $cache->get($key, $miss);
if ($users === $miss) {
    $users = $this->repository->paginate($page);
    $cache->set($key, $users, 300);
}

// PSR-6 CacheItemPool interface
$item = $pool->getItem("user.$id");
if (!$item->isHit()) {
    $item->set($this->repository->find($id))
         ->expiresAfter(300);
    $pool->save($item);
}
return $item->get();
```

PSR-16 and PSR-6 require support for cache keys of up to 64 characters that contain only letters, digits, `_`, and `.`. Both reserve `{}()/\@:`.

Use `has()` only to inspect or preload the cache outside request handling. Do not use `has()` to decide whether to read or write an entry during a request. Another process can remove the entry between `has()` and the next cache call. Use `get()` with a default value, as in the PSR-16 example above.

Use Redis or Memcached for shared caches in multi-server deployments. APCu caches data on one server. Outside Windows, it uses shared memory across processes. On Windows, it is per-process. APCu is not shared across servers.

## Database query optimization

For connection, transaction, and NULL handling, see `references/database.md`.

- Retrieve only the columns you need. Avoid `SELECT *`.
- Eager-load or batch-load related data to prevent N+1 queries. The rule is one query per relation set, not one query per row; ORM callers use the eager-loading API in the active framework file:

```php
// BAD: one query per user for post counts
$users = $pdo->query('SELECT id, name FROM users')->fetchAll();
foreach ($users as $user) {
    $stmt = $pdo->prepare('SELECT COUNT(*) FROM posts WHERE user_id = ?');
    $stmt->execute([$user['id']]);
    $postCounts[$user['id']] = (int) $stmt->fetchColumn();
}

// GOOD: two queries total
$users = $pdo->query('SELECT id, name FROM users')->fetchAll();
$postCounts = [];
if ($users !== []) {
    $ids = array_column($users, 'id');
    $placeholders = implode(', ', array_fill(0, count($ids), '?'));
    $stmt = $pdo->prepare(
        "SELECT user_id, COUNT(*) AS post_count FROM posts WHERE user_id IN ($placeholders) GROUP BY user_id"
    );
    $stmt->execute($ids);
    $postCounts = $stmt->fetchAll(PDO::FETCH_KEY_PAIR);
}
```

- Add database indexes on columns used in `WHERE`, `JOIN`, and `ORDER BY`.
- Use `EXPLAIN` / `EXPLAIN ANALYZE` to examine slow queries.
- Paginate large result sets; never load unbounded result sets into memory.
- Use chunked processing for large batches. Prefer keyset pagination over large offsets so each batch is bounded and rows are not skipped or repeated:

```php
$lastId = 0;
do {
    $stmt = $pdo->prepare('SELECT id, email FROM users WHERE id > ? ORDER BY id LIMIT 500');
    $stmt->execute([$lastId]);
    $users = $stmt->fetchAll();
    foreach ($users as $user) {
        // Process or enqueue work for this row.
        $lastId = (int) $user['id'];
    }
} while (count($users) === 500);
```

## Memory management

Unset large variables as soon as they are no longer needed:

```php
$largeArray = fetchMillionRows();
process($largeArray);
unset($largeArray); // free memory before the next step
```

Use generators for streaming large datasets instead of loading into an array:

```php
function readCsvRows(string $path): \Generator
{
    $handle = fopen($path, 'r');
    try {
        while (($row = fgetcsv($handle)) !== false) {
            yield $row;
        }
    } finally {
        fclose($handle);
    }
}

foreach (readCsvRows('/data/large.csv') as $row) {
    import($row);
}
```

## HTTP responses

- Return early from controllers rather than nesting conditionals.
- Use HTTP caching headers (`Cache-Control`, `ETag`, `Last-Modified`) for responses that don't change per-user.
- Compress responses: enable gzip/brotli at the web server level.

## Profiling

Use Blackfire or Xdebug + a visualizer to find actual bottlenecks before optimizing:

```bash
php -d xdebug.mode=profile -d xdebug.output_dir=/tmp index.php
# then open cachegrind.* in QCacheGrind / KCacheGrind / Webgrind
```

Optimize based on measured data, not assumptions. The most common bottlenecks are N+1 queries, missing indexes, and un-cached expensive computations, not function call overhead.

For logs, metrics, and traces, see `references/observability.md`.

## Autoloader optimization (production)

```bash
composer dump-autoload --optimize --classmap-authoritative
```

The `--classmap-authoritative` flag builds a complete classmap so Composer never has to scan the filesystem. Only safe when `classmap-authoritative` is appropriate (no runtime class generation).

## Session storage

For multi-server setups, store sessions in Redis or a database, not the filesystem.

```ini
session.save_handler = redis
session.save_path = "tcp://redis:6379"
```

For framework-specific session configuration, see the active framework file.

## Queues and background jobs

Move slow operations (email sending, PDF generation, third-party API calls) to background queues. Return HTTP responses immediately; process asynchronously:

```php
// Enqueue a job and return the response without waiting.
$queue->push(SendWelcomeEmail::class, ['userId' => $user->id]);
```

For framework-specific queue APIs, see the active framework file.

Recommended queue backends for production: Redis or a managed service (AWS SQS, RabbitMQ).
