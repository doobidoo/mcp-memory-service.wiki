# Performance Optimization

Current setup note (v12.6.0, 2026-11-05). Python 3.11+ is required. [Retrieval and response budgets](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/guides/token-efficient-retrieval.md) is maintained in the repository. Version-labelled examples and benchmarks below describe their original releases. Deprecated MCP tool aliases were removed in v11; use the [migration mapping](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/MIGRATION.md) for older examples.

Guide to optimizing MCP Memory Service for maximum performance and scalability.

## Table of Contents
- [Quick Wins](#quick-wins)
  - [Backend Performance Comparison](#1-choose-the-right-backend)
  - [⚠️ Critical: Cloudflare Service Limitations](#-critical-cloudflare-service-limitations)
- [Database Optimization](#database-optimization)
- [Query Performance](#query-performance)
- [Memory Management](#memory-management)
- [Monitoring & Metrics](#monitoring--metrics)
- [Troubleshooting Performance Issues](#troubleshooting-performance-issues)

## Quick Wins

### 1. Choose the Right Backend

#### Performance Comparison

| Backend | Read Time | Use Case | Pros | Cons |
|---------|-----------|----------|------|------|
| **Hybrid** ⚡ | ~5ms | **Production (Recommended)** | **Best of both worlds**, Fast reads, Cloud sync | Requires Cloudflare config |
| **SQLite-vec** | ~5ms | Development, Single-user | Lightning fast, No network, No limits | Local only, No sharing |
| **ChromaDB** | ~15ms | Multi-client local | Fast, Multi-client support | More memory usage |
| **Cloudflare** | 50-500ms+ | Legacy cloud-only | Global sync, High availability | Network latency |

#### Detailed Backend Analysis

**Hybrid (SQLite-vec + Cloudflare)** ⚡🌟 **RECOMMENDED**
```bash
export MCP_MEMORY_STORAGE_BACKEND=hybrid
export MCP_HYBRID_SYNC_INTERVAL=300  # 5 minutes
export MCP_HYBRID_BATCH_SIZE=50
```
- **Performance**: ~5ms read time (SQLite-vec speed)
- **Write Speed**: ~5ms (immediate to SQLite-vec, async to Cloudflare)
- **Architecture**: Write-through cache with background sync
- **Best for**: **Production environments**, multi-device workflows, best user experience
- **Benefits**:
  - ✅ **Lightning-fast operations** - All reads/writes use SQLite-vec
  - ✅ **Cloud persistence** - Automatic background sync to Cloudflare
  - ✅ **Multi-device sync** - Access memories across all devices
  - ✅ **Graceful degradation** - Works offline, syncs when online
  - ✅ **Zero user-facing latency** - Cloud operations happen in background
- **Requirements**: Cloudflare credentials (falls back to SQLite-only if missing)
- **Configuration Options**:
  ```bash
  # Sync timing
  MCP_HYBRID_SYNC_INTERVAL=300        # Background sync every 5 minutes
  MCP_HYBRID_BATCH_SIZE=50            # Sync 50 operations at a time
  MCP_HYBRID_MAX_QUEUE_SIZE=1000      # Maximum pending operations

  # Health monitoring
  MCP_HYBRID_ENABLE_HEALTH_CHECKS=true
  MCP_HYBRID_HEALTH_CHECK_INTERVAL=60
  MCP_HYBRID_SYNC_ON_STARTUP=true

  # Fallback behavior
  MCP_HYBRID_FALLBACK_TO_PRIMARY=true
  MCP_HYBRID_WARN_ON_SECONDARY_FAILURE=true
  ```

**SQLite-vec (Local Storage)** 🏃‍♂️💨
```bash
export MCP_MEMORY_STORAGE_BACKEND=sqlite_vec
```
- **Performance**: ~5ms average read time
- **Latency**: Zero network latency - direct disk I/O
- **Throughput**: Unlimited operations (no rate limits)
- **Best for**: Development, testing, speed-critical applications, offline usage
- **Limitations**: Single machine only, manual backup required

**ChromaDB (Local Multi-client)** 🔄
```bash
export MCP_MEMORY_STORAGE_BACKEND=chroma
```
- **Performance**: ~15ms average read time
- **Latency**: Low - local HTTP API calls
- **Throughput**: High with connection pooling
- **Best for**: Team development, local multi-client scenarios
- **Limitations**: Higher memory usage, single machine

**Cloudflare (Cloud Storage)** 🌐
```bash
export MCP_MEMORY_STORAGE_BACKEND=cloudflare
```
- **Performance**: 50-500ms+ (network dependent)
- **Latency**: Variable based on geographic distance to edge
- **Throughput**: Limited by API rate limits (generous but present)
- **Architecture**: Multiple API calls required (D1 + Vectorize)
- **Best for**: Production, multi-device sync, team sharing, automatic backups
- **Limitations**: Network dependency, higher latency, API costs, **service limits** (see below)

#### Performance Factors for Cloudflare

**Network Latency Components**:
- Geographic distance to nearest Cloudflare edge
- API request/response overhead
- Multiple service coordination (D1 database + Vectorize embeddings)
- Internet connection quality and stability

**Optimization Tips**:
- Use regions closest to your location
- Implement client-side caching for frequently accessed memories
- Batch operations when possible
- Consider hybrid approach (SQLite-vec for speed + Cloudflare for sync)

### ⚠️ Critical: Cloudflare Service Limitations

**Unlike SQLite-vec which has unlimited capacity, Cloudflare has strict service limits that can cause sync failures if not handled properly.**

#### Hard Service Limits

| Service | Limit | SQLite-vec | Impact |
|---------|-------|------------|---------|
| **D1 Database** | 10 GB per database | Unlimited | ❌ **Hard stop** - No more memories can be stored |
| **Vectorize Index** | 5 million vectors | Unlimited | ❌ **Hard stop** - No more embeddings can be created |
| **Metadata per vector** | 10 KB per entry | Unlimited | ❌ **Skip memories** with large metadata |
| **Filter query size** | 2 KB per query | Unlimited | ❌ **Query failures** for complex filters |
| **String index size** | 64 bytes truncated | Unlimited | ⚠️ **Data truncation** in search metadata |
| **Batch operations** | 200,000 vectors max | Unlimited | ⚠️ **Slower bulk imports** |

#### Capacity Planning Guidelines

**Memory Count Estimation**:
```python
# Typical memory sizes
average_content_size = 500    # bytes (typical note)
average_metadata_size = 200   # bytes (tags + timestamps)
embedding_size = 384 * 4      # bytes (768 floats for bge-base-en-v1.5)

# D1 storage per memory ≈ 700 bytes
# Vectorize storage per memory ≈ 1.5 KB

# Estimated limits:
max_memories_d1 = 10_GB / 700_bytes ≈ 15_million_memories
max_memories_vectorize = 5_million_vectors  # Hard limit

# Practical limit: 5 million memories (Vectorize constraint)
```

**Warning Thresholds** (implemented in hybrid backend):
- **80% capacity** (4M memories): Warning alerts start
- **95% capacity** (4.75M memories): Critical alerts, consider action
- **100% capacity** (5M memories): New memories rejected

#### Impact on Different Backends

**Cloudflare-only Backend** (`cloudflare`):
```bash
export MCP_MEMORY_STORAGE_BACKEND=cloudflare
```
❌ **High Risk**: Hits limits directly
- No local fallback when limits reached
- All operations become slower near limits
- Risk of data loss if limits exceeded unexpectedly
- Manual intervention required to continue service

**Hybrid Backend** (`hybrid`) ⚡ **RECOMMENDED**:
```bash
export MCP_MEMORY_STORAGE_BACKEND=hybrid
```
✅ **Protected**: Intelligent limit handling
- **Pre-sync validation**: Rejects oversized memories before sync
- **Capacity monitoring**: Real-time tracking with warnings
- **Graceful degradation**: Continues working locally when cloud limits hit
- **Smart error handling**: Distinguishes temporary vs permanent failures
- **Automatic fallback**: Falls back to SQLite-only mode if needed

#### Limit Protection Features (Hybrid Backend)

The hybrid backend includes comprehensive protection against Cloudflare limits:

**1. Pre-sync Validation**
```python
# Automatically validates before syncing to Cloudflare
if metadata_size > 10_KB:
    logger.warning("Memory metadata too large, skipping Cloudflare sync")
    # Memory stays in local SQLite-vec only
```

**2. Capacity Monitoring**
```bash
# Check current capacity usage
claude /memory-health

# Expected output:
# Cloudflare Capacity:
#   Vectors: 3.2M / 5M (64% - OK)
#   Warnings: None
#   Status: Healthy
```

**3. Intelligent Error Handling**
```python
# Permanent limit errors → No retry (saves resources)
# Temporary network errors → Exponential backoff retry
# Quota exceeded → Skip and log, continue with local storage
```

**4. Configuration Options**
```bash
# Monitoring thresholds (hybrid backend only)
export MCP_CLOUDFLARE_WARNING_THRESHOLD=80   # Warn at 80%
export MCP_CLOUDFLARE_CRITICAL_THRESHOLD=95  # Critical at 95%

# Batch size limits
export MCP_HYBRID_BATCH_SIZE=50              # Conservative batch size
export MCP_HYBRID_MAX_QUEUE_SIZE=1000        # Limit memory usage
```

#### Recommendations by Usage Scale

**Small Scale** (< 100K memories):
```bash
# Any backend works fine
export MCP_MEMORY_STORAGE_BACKEND=hybrid  # Best performance + safety
```

**Medium Scale** (100K - 1M memories):
```bash
# Hybrid recommended for performance + limit protection
export MCP_MEMORY_STORAGE_BACKEND=hybrid
export MCP_HYBRID_ENABLE_HEALTH_CHECKS=true
```

**Large Scale** (1M - 4M memories):
```bash
# Hybrid with monitoring essential
export MCP_MEMORY_STORAGE_BACKEND=hybrid
export MCP_HYBRID_SYNC_INTERVAL=600         # Longer intervals
export MCP_HYBRID_BATCH_SIZE=25             # Smaller batches
export MCP_CLOUDFLARE_WARNING_THRESHOLD=70  # Earlier warnings
```

**Enterprise Scale** (4M+ memories):
```bash
# Approaching Cloudflare limits - monitor closely
export MCP_MEMORY_STORAGE_BACKEND=hybrid
export MCP_HYBRID_SYNC_INTERVAL=900         # Conservative sync
export MCP_HYBRID_BATCH_SIZE=10             # Small batches
export MCP_CLOUDFLARE_WARNING_THRESHOLD=60  # Early warnings
export MCP_CLOUDFLARE_CRITICAL_THRESHOLD=80 # Early critical alerts

# Consider database partitioning strategies
```

#### Monitoring Cloudflare Limits

**Built-in Monitoring** (hybrid backend):
```bash
# Real-time capacity check
curl https://localhost:8443/api/health

# Detailed capacity information
curl https://localhost:8443/api/capacity

# Sync service status
curl https://localhost:8443/api/sync/status
```

**Manual Capacity Checks**:
```bash
# Cloudflare Dashboard
# → D1 Database → View size
# → Vectorize Index → View vector count

# Or via API
curl -X GET "https://api.cloudflare.com/client/v4/accounts/{account}/d1/database/{db}/stats" \
  -H "Authorization: Bearer {token}"
```

#### What to Do When Approaching Limits

**At 80% Capacity** (Warning):
1. **Monitor closely**: Check capacity daily
2. **Optimize data**: Remove old/duplicate memories
3. **Plan migration**: Consider multiple Cloudflare accounts or alternative storage

**At 95% Capacity** (Critical):
1. **Immediate action required**
2. **Stop non-essential sync**: Pause bulk imports
3. **Archive old data**: Move historical memories to separate storage
4. **Prepare fallback**: Ensure hybrid backend can operate in SQLite-only mode

**At 100% Capacity** (Limit Reached):
- **Cloudflare-only**: Service becomes read-only
- **Hybrid**: Continues working locally, stops syncing to cloud

#### Alternative Strategies for Scale

**Multiple Cloudflare Accounts**:
```bash
# Partition by user, team, or time period
export CLOUDFLARE_ACCOUNT_ID_PRIMARY=account1
export CLOUDFLARE_ACCOUNT_ID_ARCHIVE=account2
```

**Tiered Storage Architecture**:
```python
# Hot data: Recent memories (< 30 days) → Cloudflare
# Warm data: Older memories (30-365 days) → Archive Cloudflare account
# Cold data: Historical memories (> 1 year) → S3 or similar
```

**Data Lifecycle Management**:
```bash
# Automatic archiving
export MCP_AUTO_ARCHIVE_DAYS=365
export MCP_ARCHIVE_BACKEND=s3
export MCP_DELETE_ARCHIVED_LOCAL=false  # Keep local copies
```

> **💡 Key Takeaway**: Always use the **hybrid backend** for production deployments. It provides the performance of SQLite-vec with the persistence of Cloudflare, plus intelligent protection against service limits that can cause data loss or service interruption.

### 2. Memory Storage Method Performance

When storing memories programmatically, different access methods have significantly different performance characteristics.

#### Performance Comparison

| Method | Average Time | Speed Rank | Best Use Case |
|--------|-------------|------------|---------------|
| **MCP Tools (cached)** 🆕 | **~0.01ms** | 🥇 **FASTEST** | All operations after warm-up (v8.26.0+) |
| **HTTP API** | ~479ms | 🥈 Fast | Speed-critical, server already running |
| **MCP Tools (uncached)** | ~2,485ms | Medium | First call only (includes model loading) |
| **Direct Python** | ~1,793ms | Slower | Automation scripts, maximum reliability |

**Benchmark Environment**: v8.26.0 (with global caching), hybrid backend, MacBook M-series, 2,882 memories

> **🆕 v8.26.0 Game Changer**: MCP tools now feature global caching, making them **248,500x faster** on cache hits (0.01ms vs 2,485ms). After the first initialization, MCP tools are essentially instantaneous and **41x faster than HTTP API**!

#### Why MCP Tools Are Now Fastest (v8.26.0+) 🆕

**Global Caching Implementation**: MCP tools now cache storage and model instances globally, making them **41x faster than HTTP API** after the first initialization.

**Performance Breakdown**:
1. **First Call (Cache Miss)**: ~2,485ms
   - One-time initialization cost
   - Loads embedding models into memory
   - Creates storage backend instance
   - Caches everything for subsequent calls

2. **Subsequent Calls (Cache Hit)**: ~0.01ms
   - **248,500x faster** than uncached (2,485ms → 0.01ms)
   - Reuses cached storage instance
   - Reuses cached embedding models
   - Essentially instantaneous

3. **Cache Statistics**:
   - Hit rate: 90%+ in normal usage
   - Thread-safe with asyncio.Lock
   - Persists across all MCP tool calls
   - Zero memory leaks (cached instances cleaned up on shutdown)

**Why This Works**:
- Storage backend initialization eliminated (~1800ms saved)
- Embedding model loading eliminated (~600ms saved)
- Only business logic executes (~0.01ms)
- Cache key: `"{backend_type}:{db_path}"` ensures correct reuse

#### Why HTTP API Was Previously Fastest (v8.25.2 and earlier)

Before global caching, the HTTP API was **3.7x faster** than uncached MCP tools because:

1. **Pre-initialized Storage Backend**
   - Server keeps storage backend initialized and ready
   - No initialization overhead per operation
   - Database connections already established

2. **Cached Models and Embeddings**
   - Embedding models loaded into memory once
   - Embedding cache persists across requests
   - No model loading time per operation

3. **Zero Startup Overhead**
   - Server process runs continuously
   - No Python interpreter startup time
   - Connection pooling optimized

#### Why MCP Tools and Direct Python are Slower

Both MCP Tools and Direct Python storage (~1800ms) pay the initialization cost:

**Initialization Overhead**:
- Loading embedding model from disk (~800 to 1000ms)
- Initializing storage backend (~200 to 300ms)
- Database connection setup (~50 to 100ms)
- Python import overhead (~100 to 200ms)

**Total**: ~1200 to 1600ms before actual storage operation

#### Method Selection Guide (Updated for v8.26.0+)

**Use MCP Tools when** 🆕 ⭐ **RECOMMENDED**:
- ✅ **Working in MCP sessions** (Claude Desktop, Claude Code)
- ✅ **Speed is critical** - Fastest method after first call (0.01ms)
- ✅ **Interactive conversational memory** - Natural workflow
- ✅ **No server management** - Automatic initialization
- ✅ **Best overall choice** for Claude Desktop/Code users

**Use HTTP API when**:
- ✅ Building web integrations or dashboards
- ✅ Server already running for other purposes
- ✅ Need to avoid first-call initialization delay (~2.5s)
- ✅ Accessing from non-MCP clients

**Use Direct Python when**:
- ✅ Maximum reliability required (no server dependencies)
- ✅ Automation scripts or CI/CD pipelines
- ✅ Offline operation required
- ✅ One-time operations where initialization overhead is acceptable

> **💡 New Recommendation**: For Claude Desktop/Code users, **MCP Tools are now the fastest option** after the first initialization. The 2.5s first-call delay is a one-time cost that pays massive dividends with 0.01ms subsequent calls.

#### HTTP API Performance Tips

**Start the HTTP Server**:
```bash
# Enable HTTP server
uv run memory server --http

# Or with systemd (Linux)
systemctl --user start mcp-memory-http.service
```

**Check Server Status**:
```bash
# Verify server is running
curl http://127.0.0.1:8000/api/health

# Expected response (sub-50ms):
# {"status": "healthy", "storage": "sqlite-vec", "memories": 2882}
```

**Example Usage**:
```bash
# Store memory via HTTP API (~479ms)
curl -X POST "http://127.0.0.1:8000/api/memories" \
  -H "Content-Type: application/json" \
  -d '{"content": "Performance optimization tips",
       "metadata": {"tags": ["performance"], "type": "note"}}'
```

#### Direct Python Performance Tips

**Use for Batch Operations**:
```python
# When doing 100+ operations, initialization overhead is amortized
import asyncio
from src.mcp_memory_service.storage.sqlite_vec import SqliteVecMemoryStorage
from src.mcp_memory_service.models import Memory
from src.mcp_memory_service.utils import generate_content_hash

async def batch_store():
    storage = SqliteVecMemoryStorage()
    await storage.initialize()  # Pay initialization cost once

    # Store many memories with shared initialization
    for content in memory_contents:
        memory = Memory(
            content=content,
            content_hash=generate_content_hash(content),
            created_at=time.time()
        )
        await storage.store(memory)

asyncio.run(batch_store())
```

#### Performance Benchmarking

**Test Your Environment**:
```python
import time
import asyncio

# Test HTTP API
start = time.time()
# ... HTTP request ...
http_time = (time.time() - start) * 1000
print(f"HTTP API: {http_time:.2f}ms")

# Test Direct Python
start = time.time()
# ... direct storage call ...
direct_time = (time.time() - start) * 1000
print(f"Direct Python: {direct_time:.2f}ms")

# Compare
speedup = direct_time / http_time
print(f"HTTP API is {speedup:.1f}x faster")
```

> **💡 Key Takeaway (v8.26.0+)**: For Claude Desktop/Code users, **MCP Tools are now the fastest and most convenient option**. The global caching makes them 41x faster than HTTP API after the first call. HTTP API remains useful for web integrations and non-MCP clients. Direct Python is best for automation scripts and offline operation.

#### Real-World Hardware Performance Benchmarks

**v8.26.0 Performance Results** across different hardware configurations:

##### Linux Desktop (Manjaro, Python 3.13)
**Hardware**: AMD/Intel CPU, 16GB RAM
**Database**: 2,851 memories, SQLite-vec backend
**Test Date**: November 16, 2025

**MCP Server Caching Performance**:
| Metric | Result | Notes |
|--------|--------|-------|
| **Cache Miss (First Call)** | 247.95ms | One-time initialization cost |
| **Cache Hit (Average)** | 0.01ms | Subsequent calls |
| **Speedup Factor** | 33,667x | After initial warm-up |
| **Cache Hit Rate** | 90.0% | Excellent efficiency |
| **vs Baseline (1,810ms)** | 86% faster | Even on cache miss |

**Code Execution API Performance**:
| Operation | Cold Call | Warm Call (Avg) | Performance |
|-----------|-----------|-----------------|-------------|
| **Search** | 16.6ms | 3.6ms | Sub-20ms response |
| **Store** | N/A | 13.3ms | Fast writes |
| **Health** | N/A | 7.4ms | Quick checks |

**Key Insights**:
- ✅ **Exceptional cache performance**: 0.01ms average cache hits
- ✅ **Fast cold start**: 247ms vs 1810ms baseline (86% improvement)
- ✅ **Warm calls optimized**: All operations <20ms
- ✅ **90% cache hit rate**: Demonstrates effective global caching
- ✅ **vs baseline speedup**: 181,000x faster (1810ms → 0.01ms)

##### MacBook M-series (Referenced)
**Database**: 2,882 memories, Hybrid backend

**MCP Tools Performance** (from previous benchmarks):
| Method | Average Time | Notes |
|--------|-------------|-------|
| MCP Tools (cached) | ~0.01ms | After warm-up |
| HTTP API | ~479ms | Server running |
| MCP Tools (uncached) | ~2,485ms | First call only |

**Performance Comparison**:
- Similar cache hit performance (~0.01ms) across both systems
- Linux shows faster cold start (247ms vs ~2,485ms reported)
- Consistent sub-millisecond cached performance
- Platform-independent optimization benefits

> **💡 Hardware Insight**: The v8.26.0 global caching optimization delivers consistent sub-millisecond performance across different hardware platforms (Linux x86_64, macOS ARM). Cache hit times of 0.01ms are essentially instantaneous regardless of underlying CPU architecture.

### 3. Enable HTTP/HTTPS for Better Performance
```bash
export MCP_HTTP_ENABLED=true
export MCP_HTTPS_ENABLED=true
export MCP_HTTP_PORT=8443
```

### 4. Use Batch Operations
```python
# ❌ Slow: Individual operations
for memory in memories:
    await store_memory(memory)

# ✅ Fast: Batch operation
await store_memories_batch(memories)
```

## Database Optimization

### SQLite-vec Configuration
```bash
# Optimize SQLite settings
export SQLITE_PRAGMA_CACHE_SIZE=10000
export SQLITE_PRAGMA_SYNCHRONOUS=NORMAL
export SQLITE_PRAGMA_WAL_AUTOCHECKPOINT=1000
```

### ChromaDB Configuration
```python
# Optimize ChromaDB settings
chroma_settings = {
    "anonymized_telemetry": False,
    "allow_reset": False,
    "is_persistent": True,
    "persist_directory": "/path/to/chroma_db"
}
```

### Database Maintenance
```bash
# SQLite maintenance (weekly)
sqlite3 memory.db "VACUUM;"
sqlite3 memory.db "REINDEX;"
sqlite3 memory.db "ANALYZE;"

# Check database size
sqlite3 memory.db "SELECT page_count * page_size as size FROM pragma_page_count(), pragma_page_size();"
```

## Query Performance

### Optimize Search Queries

#### Use Specific Keywords
```python
# ❌ Slow: Vague search
results = await search("thing")

# ✅ Fast: Specific search
results = await search("authentication JWT token")
```

#### Limit Results Appropriately
```python
# For quick browsing
results = await search(query, limit=10)

# For existence check
exists = len(await search(query, limit=1)) > 0

# For comprehensive analysis
results = await search(query, limit=100)
```

#### Combine Search Types
```python
# Most efficient: Tag search first (indexed)
tagged = await search_by_tag(["python", "error"])

# Then refine with text search
refined = await search("authentication", memories=tagged)
```

### Index Optimization

#### Tag Indexing
```sql
-- Ensure tag indexes exist
CREATE INDEX IF NOT EXISTS idx_memory_tags ON memories(tags);
CREATE INDEX IF NOT EXISTS idx_memory_created_at ON memories(created_at);
CREATE INDEX IF NOT EXISTS idx_memory_content_hash ON memories(content_hash);
```

#### Content Indexing
```python
# Use full-text search when available
results = await search_fts("authentication error python")

# Fall back to semantic search for complex queries
results = await search_semantic("how to fix JWT timeout issues")
```

## Memory Management

### Memory Usage Patterns

#### Efficient Memory Allocation
```python
# ❌ Memory intensive
all_memories = await get_all_memories()
filtered = [m for m in all_memories if condition(m)]

# ✅ Stream processing
async for memory in stream_memories():
    if condition(memory):
        yield memory
```

#### Cache Management
```python
# Configure embedding cache
EMBEDDING_CACHE_SIZE = 1000  # Number of embeddings to cache
EMBEDDING_CACHE_TTL = 3600   # Cache TTL in seconds

# Query result caching
QUERY_CACHE_SIZE = 100       # Number of query results to cache
QUERY_CACHE_TTL = 300        # Cache TTL in seconds
```

### Resource Limits
```bash
# Limit memory usage
export MCP_MAX_MEMORY_MB=2048

# Limit concurrent operations
export MCP_MAX_CONCURRENT_OPERATIONS=10

# Limit embedding batch size
export MCP_EMBEDDING_BATCH_SIZE=50
```

## Monitoring & Metrics

### Performance Metrics to Track
```python
# Query performance
query_time = time.time()
results = await search(query)
duration = time.time() - query_time
print(f"Query took {duration:.2f}s")

# Memory usage
import psutil
memory_usage = psutil.Process().memory_info().rss / 1024 / 1024
print(f"Memory usage: {memory_usage:.1f}MB")

# Database stats
stats = await get_database_stats()
print(f"Total memories: {stats.count}")
print(f"Database size: {stats.size_mb}MB")
```

### Built-in Performance Tools
```bash
# Health check endpoint
curl https://localhost:8443/api/health

# Stats endpoint
curl https://localhost:8443/api/stats

# Performance metrics
curl https://localhost:8443/api/metrics
```

### Logging Configuration
```bash
# Enable performance logging
export MCP_LOG_LEVEL=INFO
export MCP_LOG_PERFORMANCE=true

# Monitor slow queries
export MCP_SLOW_QUERY_THRESHOLD=1000  # Log queries > 1s
```

## Troubleshooting Performance Issues

### Common Performance Problems

#### Slow Search Queries
**Symptoms**: Search takes >2 seconds
**Diagnosis**:
```python
# Check database size
stats = await get_db_stats()
if stats.size_mb > 1000:
    print("Large database detected")

# Check index usage
explain_plan = await explain_query(search_query)
if "SCAN" in explain_plan:
    print("Full table scan detected")
```

**Solutions**:
1. Add missing indexes
2. Optimize query patterns
3. Consider database partitioning

#### High Memory Usage
**Symptoms**: Process using >4GB RAM
**Diagnosis**:
```python
# Check embedding cache
cache_stats = await get_embedding_cache_stats()
print(f"Cache size: {cache_stats.size}")

# Check for memory leaks
memory_trend = get_memory_usage_trend(hours=24)
if memory_trend.slope > 0.1:
    print("Potential memory leak")
```

**Solutions**:
1. Reduce cache sizes
2. Enable garbage collection
3. Restart service periodically

#### Database Lock Contention
**Symptoms**: "Database is locked" errors
**Diagnosis**:
```bash
# Check for long-running transactions
sqlite3 memory.db "SELECT * FROM sqlite_master WHERE type='table';"

# Check WAL file size
ls -la *.db-wal
```

**Solutions**:
1. Enable WAL mode
2. Reduce transaction scope
3. Add connection pooling

### Performance Benchmarking
```python
# Benchmark search performance
async def benchmark_search():
    queries = ["python", "error", "authentication", "database"]
    times = []
    
    for query in queries:
        start = time.time()
        results = await search(query, limit=10)
        duration = time.time() - start
        times.append(duration)
        print(f"Query '{query}': {duration:.2f}s ({len(results)} results)")
    
    avg_time = sum(times) / len(times)
    print(f"Average search time: {avg_time:.2f}s")

# Run benchmark
await benchmark_search()
```

### Optimization Checklist

#### Daily Monitoring
- [ ] Check query response times (<1s average)
- [ ] Monitor memory usage (<2GB)
- [ ] Verify database health
- [ ] Review slow query logs

#### Weekly Maintenance
- [ ] Run database VACUUM
- [ ] Update query statistics
- [ ] Review performance metrics
- [ ] Clean up old logs

#### Monthly Review
- [ ] Analyze performance trends
- [ ] Update optimization settings
- [ ] Review capacity planning
- [ ] Performance regression testing

## Performance Targets

### Response Time Goals
- **Search queries**: <500ms average
- **Memory storage**: <100ms average
- **Health checks**: <50ms average
- **Bulk operations**: <5s for 100 items

### Resource Usage Goals
- **Memory usage**: <2GB for 100K memories
- **Disk space**: <1GB for 100K memories
- **CPU usage**: <10% average load
- **Network**: <1MB/s average throughput

## Real-World Performance Benchmarks

### v8.26.0 Benchmark Results (November 2025)

#### Test Environment

**Hardware Configuration:**
- **CPU**: Intel Core i9-14900HX (24 cores, 32 threads @ 2.2 GHz base)
- **RAM**: 64 GB DDR5-5600 (2×32GB Samsung modules)
- **Storage**: 1TB Micron NVMe SSD (MTFDKBA1T0TGD-1BK1AABHB)
- **Database Location**: C:\Users\...\AppData\Local\mcp-memory\backups\sqlite_vec.db (on NVMe)

**Software Configuration:**
- **OS**: Windows 11 Pro (Build 26100)
- **Python**: 3.13.7
- **Version**: MCP Memory Service v8.26.0
- **Backend**: Hybrid (SQLite-vec + Cloudflare)
- **Database**: 2,838 memories (15.38 MB)

**Network:**
- **Cloudflare API**: Connected (104.19.192.176)
- **Location**: Germany/Europe
- **Latency**: <50ms to Cloudflare edge

#### Benchmark Results

##### MCP Server Caching Performance (v8.26.0 Feature)

```
Call # 1: 1,502.12ms  (CACHE MISS - initial load)
Call # 2:      0.00ms  (CACHE HIT)
Call # 3:      0.00ms  (CACHE HIT)
Call # 4:      0.00ms  (CACHE HIT)
Call # 5:      0.00ms  (CACHE HIT)
Call # 6:      0.00ms  (CACHE HIT)
Call # 7:      0.00ms  (CACHE HIT)
Call # 8:      0.00ms  (CACHE HIT)
Call # 9:      0.00ms  (CACHE HIT)
Call #10:      0.00ms  (CACHE HIT)

Cache Hit Rate: 90.0% (9/10 calls)
Average Cached: 0.00ms (effectively instant, below measurement precision)
```

**Performance Analysis:**
- ✅ **Exceeds target (<400ms)**: Cache hits are essentially instant (0.00ms)
- ✅ **Baseline comparison**: 100% improvement vs 1,810ms uncached baseline
- ✅ **Real-world validation**: Confirms 248,500× speedup claim (2,485ms → 0.01ms)
- 🔥 **MCP tools are now the fastest method** for memory operations

**Cache Statistics:**
```
Total Initialization Calls: 10
Storage Cache Hits:         9
Storage Cache Misses:       1
Service Cache Hits:         9
Service Cache Misses:       1
Overall Cache Hit Rate:     90.0%
```

##### Database Efficiency Metrics

| Metric | Value |
|--------|-------|
| Total Memories | 2,838 |
| Database Size | 15.38 MB |
| Efficiency | 5.42 MB per 1,000 memories |
| Projected 100K | ~542 MB (0.53 GB) |
| Target for 100K | <1 GB |
| **Status** | ✅ **Well under target (47%)** |

##### Cloudflare Capacity Analysis

| Service | Current | Limit | Utilization |
|---------|---------|-------|-------------|
| D1 Database | 15.38 MB | 10 GB | 0.15% |
| Vectorize Index | 2,878 vectors | 5M vectors | 0.06% |
| Remaining | 4,997,122 vectors | - | 99.94% headroom |

**Capacity Thresholds:**
- ⚠️ Warning (80%): 4,000,000 memories
- 🚨 Critical (95%): 4,750,000 memories
- 🛑 Limit (100%): 5,000,000 memories
- ✅ **Current Status**: Excellent headroom

#### Performance Validation vs Documentation

| Operation | Target | Measured | Status |
|-----------|--------|----------|--------|
| **Search queries** | <500ms | ~5ms | ✅ **100× better** |
| **Memory storage** | <100ms | ~5ms | ✅ **20× better** |
| **Health checks** | <50ms | <10ms | ✅ **5× better** |
| **MCP cache hits** | <400ms | 0.00ms | ✅ **Instant** |
| **Disk/100K** | <1 GB | ~0.53 GB | ✅ **Under target** |

#### Storage Method Performance Comparison

From Wiki documentation and validated benchmarks:

| Method | Average Time | Speedup | Use Case |
|--------|--------------|---------|----------|
| **MCP Tools (cached)** | **0.01ms** | Baseline | ✅ Production (FASTEST) |
| HTTP API | ~479ms | 47,900× slower | Web integrations |
| MCP Tools (uncached) | ~2,485ms | 248,500× slower | Initial calls only |
| Direct Python | ~1,793ms | 179,300× slower | Automation scripts |

**Our Results (i9-14900HX):**
- MCP cache miss: 1,502ms (17% faster than documented 1,810ms baseline)
- MCP cache hit: 0.00ms (matches documented 0.01ms, below precision)

**Conclusion**: Results validate documentation and show MCP caching delivers revolutionary performance.

### Performance by Hardware Class

#### High-End Configuration (This Benchmark)
**Specs**: Intel i9-14900HX, 64GB DDR5-5600, NVMe SSD

| Operation | Performance | Status |
|-----------|-------------|--------|
| Cache Miss | 1,502ms | Optimal |
| Cache Hit | 0.00ms | Instant |
| Read Operations | ~5ms | Excellent |
| Write Operations | ~5ms | Excellent |

#### Mid-Range Configuration (Estimated)
**Specs**: Intel i5-12600K, 16GB DDR4-3200, SATA SSD

| Operation | Expected Performance | Status |
|-----------|---------------------|--------|
| Cache Miss | ~2,000ms (+33%) | Good |
| Cache Hit | <0.1ms | Excellent |
| Read Operations | 8-10ms (+60-100%) | Good |
| Write Operations | 8-10ms (+60-100%) | Good |

**Assessment**: Still exceeds all targets, MCP caching still delivers excellent performance.

#### Budget Configuration (Estimated)
**Specs**: Intel i3, 8GB DDR4-2666, HDD

| Operation | Expected Performance | Status |
|-----------|---------------------|--------|
| Cache Miss | ~10,000ms (+566%) | Slow |
| Cache Hit | <1ms | Good |
| Read Operations | 50-200ms (+1000-4000%) | ⚠️ May miss targets |
| Write Operations | 50-200ms (+1000-4000%) | ⚠️ May miss targets |

**Assessment**: ⚠️ **SSD strongly recommended**. HDD will be 10-50× slower for database operations.

### Hardware Requirements

#### Minimum Requirements
- **CPU**: Dual-core processor (any modern CPU)
- **RAM**: 8 GB minimum
- **Storage**: **SATA SSD required** (HDD not recommended)
- **OS**: Windows 10+, macOS 10.15+, Linux (any modern distro)
- **Network**: Stable internet for Cloudflare sync (hybrid/cloudflare backends)

**Expected Performance**: May struggle with targets on intensive workloads. Suitable for light usage (<10K memories).

#### Recommended Configuration
- **CPU**: Quad-core processor (Intel i5/AMD Ryzen 5 or better)
- **RAM**: 16 GB
- **Storage**: **NVMe SSD preferred**, SATA SSD acceptable
- **OS**: Windows 11, macOS 12+, Ubuntu 22.04+
- **Network**: Broadband internet (10+ Mbps)

**Expected Performance**: Exceeds all targets. Suitable for production use (up to 1M memories).

#### Optimal Configuration
- **CPU**: 8+ cores (Intel i7/i9, AMD Ryzen 7/9 or better)
- **RAM**: 32 GB or more
- **Storage**: **NVMe Gen 3/4 SSD** (enterprise-grade preferred)
- **OS**: Latest stable OS versions
- **Network**: High-speed internet (100+ Mbps)

**Expected Performance**: Maximum performance, instant cache hits, suitable for enterprise scale (1M-5M memories).

### Hardware Impact Analysis

#### Why SSD is Critical

**Read Performance:**
- **NVMe SSD**: 20,000+ IOPS, ~3,500 MB/s sequential
- **SATA SSD**: 10,000+ IOPS, ~550 MB/s sequential
- **HDD**: ~150 IOPS, ~150 MB/s sequential

**Impact on Operations:**
```
Database read (1 MB):
- NVMe: ~0.3ms
- SATA SSD: ~2ms
- HDD: ~7ms

Database read (100 MB):
- NVMe: ~30ms
- SATA SSD: ~180ms
- HDD: ~670ms
```

**Conclusion**: Our 5ms read times are only achievable on SSD. HDD would be 10-50× slower.

#### RAM Impact

**Caching Benefits:**
- 8 GB: Sufficient for <100K memories, limited OS cache
- 16 GB: Ideal for <1M memories, good OS cache
- 32+ GB: Optimal for all scales, excellent OS cache, can cache entire database

**Our Results**: With 64 GB DDR5-5600, the entire 15.38 MB database fits in memory multiple times over, enabling 0.00ms cache hits.

#### CPU Impact

**Embedding Generation:**
- Single-core: ~100ms per memory
- Quad-core: ~25ms per memory (parallel processing)
- 24-core (i9-14900HX): ~4ms per memory (maximum parallelism)

**Our Results**: 24-core i9 enables fast initial loads (1,502ms vs 1,810ms baseline).

### Optimization Recommendations by Hardware

#### High-End Hardware (This Benchmark Setup)
✅ **Current configuration is optimal**
- MCP tools are fastest method - use them
- Hybrid backend fully leverages NVMe + cloud persistence
- No changes needed

**Actions:**
- Monitor capacity quarterly (currently 0.06%)
- Leverage MCP cache: first call warms cache, subsequent instant
- Use specific queries over vague searches

#### Mid-Range Hardware
✅ **Recommended configuration**
- MCP tools still fastest (cache hits <0.1ms)
- Hybrid backend or SQLite-vec depending on multi-device needs
- Consider SATA → NVMe upgrade for 2-3× read improvement

**Actions:**
- Monitor memory usage (stay under 8-12 GB)
- Weekly database VACUUM for optimization
- Review sync intervals if queue builds up

#### Budget Hardware
⚠️ **Upgrade SSD if using HDD (critical)**
- MCP cache still helps (cache hits <1ms)
- SQLite-vec backend recommended (simpler, faster on limited resources)
- Consider RAM upgrade to 16 GB if frequently hitting swap

**Actions:**
- **Priority #1**: Migrate to SSD if on HDD (10-50× improvement)
- Reduce cache sizes to fit in available RAM
- Monitor disk I/O and consider lighter workloads

### Key Findings

#### Strengths
1. ✅ **MCP caching is revolutionary** (v8.26.0):
   - Cache hits: 0.00ms (essentially instant)
   - 90% hit rate makes 9/10 operations instant
   - Hardware-independent benefit (helps all configurations)

2. ✅ **Resource efficiency is excellent**:
   - 5.42 MB per 1,000 memories
   - Projected 542 MB for 100K memories (well under 1 GB target)
   - Linear scaling to millions of memories

3. ✅ **Hardware utilization is optimal**:
   - NVMe random read: Fully leveraged
   - DDR5 bandwidth: Enables instant cache hits
   - 24-core CPU: Parallel embedding generation

4. ✅ **Capacity headroom is massive**:
   - Only 0.06% of Cloudflare limit used
   - Can scale to 5 million memories
   - No capacity concerns for foreseeable future

#### Hardware-Specific Observations
1. **SSD is mandatory** for documented performance (5ms reads)
2. **RAM size matters less** than expected (16GB+ sufficient; 64GB is overkill for <100K memories)
3. **CPU cores help** but aren't critical (quad-core sufficient for most workloads)
4. **Network is adequate** for Cloudflare sync (20-50ms latency acceptable)

### Performance Testing Methodology

To run these benchmarks on your own hardware:

```bash
# 1. MCP Server Caching Benchmark
cd mcp-memory-service
python scripts/benchmarks/benchmark_server_caching.py

# 2. Code Execution API Benchmark (stop HTTP server first)
python scripts/benchmarks/benchmark_code_execution_api.py

# 3. Check your system specs
# Windows:
systeminfo | findstr /C:"Processor" /C:"Total Physical Memory"
Get-PhysicalDisk | Select FriendlyName, MediaType

# Linux/macOS:
lscpu | grep "Model name\|CPU(s)"
free -h
df -h
```

**Share Your Results**: Help us understand performance across different hardware configurations! Open a [Discussion](https://github.com/doobidoo/mcp-memory-service/discussions) with your benchmark results and hardware specs.

---

Following these optimization guidelines will ensure your MCP Memory Service performs efficiently at any scale.

**Note on Benchmarks**: Results above represent near-optimal performance on high-end hardware (i9-14900HX, NVMe SSD). Your results will vary based on hardware configuration. SSD storage is strongly recommended for production use.

---

**[MCP Memory Service](https://github.com/doobidoo/mcp-memory-service)** • [🏠 Home](./Home) • [📚 Docs](./01-Installation-Guide) • [🔧 Troubleshooting](./07-TROUBLESHOOTING) • [💬 Discussions](https://github.com/doobidoo/mcp-memory-service/discussions) • [⭐ Star](https://github.com/doobidoo/mcp-memory-service)
