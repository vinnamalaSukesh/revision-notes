---
title: Caching
subject: Backend
order: 1
---

**Caching**: keeping a copy of data in a faster or closer place, so a slow DB query, network call or computation isn't repeated.

**Layers**: browser → CDN → reverse proxy → in-process (one server's memory) → distributed (Redis, shared by all servers) → DB buffer pool.

**Cache-aside**: read from the cache; on a miss, read from the DB and set the cache. On a write, update the DB and delete the key.

**Read-through**: like cache-aside, but the cache itself loads from the DB on a miss.

**Write-through**: write to the cache and the DB together, so the cache is always fresh but writes are slower.

**Write-back**: write to the cache only and flush to the DB later. Fast, but data is lost if the cache crashes first.

**Write-around**: write only to the DB and skip the cache, for data that is rarely read back.

**Delete, don't update, on write**: concurrent updates can reach the cache out of order and leave a stale value cached.

**Eviction**: LRU removes the least recently used key, LFU the least frequently used, FIFO the oldest.

**Stampede**: a hot key expires and every request hits the DB at once. Fix with a lock or refresh early.

**Penetration**: keys that don't exist always miss and hit the DB. Fix by caching null or with a Bloom filter.

**Avalanche**: many keys expire together, or the cache goes down. Fix with TTL jitter and replicas.

**Hot key**: one key overloads one node. Fix by copying it under several keys or adding a local cache.

**no-cache vs no-store**: no-cache means check with the server before using the copy; no-store means never store it.

**ETag**: the browser sends the version it has (If-None-Match); if it's unchanged, the server replies 304 with no body.

**Hit ratio**: hits ÷ (hits + misses).
