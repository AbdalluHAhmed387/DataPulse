# Performance optimization

Use when a measured runtime, memory, or page-performance bottleneck exists.

1. Establish workload and baseline.
2. Profile the narrow path.
3. Prefer vectorization, bounded/chunked reads, correct caching, and smaller payloads.
4. Preserve semantics and numerical correctness.
5. Compare before/after using the same workload.

Do not add dependencies or infrastructure for speculative gains.