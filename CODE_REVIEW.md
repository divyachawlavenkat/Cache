Code Review – SimpleCache

Overview
The implementation uses ConcurrentHashMap but is not production-ready for a high
concurrency cache. The review below identifies the major issues, their production impact
and suggested improvements.
1. Expired entries are never removed
Issue: Expired items return null but remain in memory, causing memory leaks.
Recommendation: Remove expired entries on access and/or run background cleanup.
2. size() is inaccurate
Issue: Expired entries are counted, misleading monitoring.
Recommendation: Track only active entries or evict expired items.
3. No background eviction
Issue: Unused expired entries accumulate forever.
Recommendation: Use ScheduledExecutorService or similar cleanup.
4. Compound operations are not atomic
Issue: Read-check-return sequence can observe stale values.
Recommendation: Use compute(), computeIfPresent() and atomic map APIs.
5. Uses System.currentTimeMillis()
Issue: Wall clock changes can break TTL calculations.
Recommendation: Use System.nanoTime() for elapsed time.
6. Fixed TTL
Issue: All entries expire after one minute.
Recommendation: Allow configurable/per-entry TTL.
7. No maximum size
Issue: Cache can grow without bounds.
Recommendation: Implement LRU/LFU or maximum capacity.
8. No expire-after-access
Issue: Frequently used items still expire.
Recommendation: Refresh timestamp on reads if required.
9. Missing cache API
Issue: No remove(), clear(), replace(), contains().
Recommendation: Provide a complete cache interface.
10. No metrics
Issue: Cannot measure hit rate or evictions.
Recommendation: Expose cache statistics.
11. Cache stampede
Issue: Many threads reload same expired key.
Recommendation: Use computeIfAbsent() or per-key locking.
12. ConcurrentHashMap misconception
Issue: Map is thread-safe but compound logic is not.
Recommendation: Design atomic workflows.
Strengths
- Uses ConcurrentHashMap
- Generic implementation
- O(1) average get/put
- Simple TTL concept

- 
Conclusion
This implementation is suitable as a proof of concept but should not be deployed to
production without addressing memory management, eviction, atomicity, observability,
bounded growth and concurrency concerns. In production, a mature cache such as Caffeine
would generally be preferred.
