# Memory Consolidation System - Operational Guide

**Version**: 8.23.0+ | **Last Updated**: 2025-11-11 | **Status**: Production Ready

## Quick Reference

### System Status Check
```bash
# Check scheduler status
curl http://127.0.0.1:8000/api/consolidation/status

# Verify HTTP server running
systemctl --user status mcp-memory-http.service
```

### Manual Trigger (HTTP API)
```bash
curl -X POST http://127.0.0.1:8000/api/consolidation/trigger \
  -H "Content-Type: application/json" \
  -d '{"time_horizon": "weekly", "immediate": true}'
```

## Real-World Proof of Concept (v8.50.1 Production Results) 🎯

**Date**: December 14, 2025 at 02:00 AM (scheduled daily consolidation)
**Environment**: Production deployment with 5,308 total memories, Hybrid backend

### What Happened

The consolidation system automatically ran its scheduled daily job and created **349 new memories in ~5 minutes**:

- **343 Association Discoveries** - Semantic connections between existing memories
- **6 Cluster Summaries** - Compressed groups of redundant information

### Association Discovery Breakdown

The system found high-quality semantic relationships:

| Association Type | Count | Meaning |
|-----------------|-------|---------|
| Temporal proximity | 125 | Memories created in same work session |
| Temporal + shared concepts + structure | 53 | Related work with similar patterns |
| Temporal + concepts + structure + complementary | 41 | Memories that enhance each other |
| Temporal + shared concepts | 36 | Similar timeframe, related topics |
| Temporal + similar structure | 19 | Same information type (bugs, features, etc.) |
| Other combinations | 69 | Various semantic relationships |

**Total**: 343 associations discovered automatically

### Cluster Compression Results

The system identified and compressed redundant information:

- **Cluster 1**: 8 memories about chart layout bugs → 1 summary
- **Cluster 2**: 399 memories about MCP Memory Service architecture → 1 summary
- **Remaining**: 4 additional topic clusters

**Compression ratio**: ~81:1 for the largest cluster (399 memories → 1)

### Performance Metrics

- **Processing Time**: ~5 minutes for 5,308 memory corpus
- **Memory Growth**: 349 new associations (6.6% increase)
- **Storage Impact**: Minimal (associations are metadata-only)
- **User Impact**: Zero (runs at 02:00 AM, fully automated)
- **CPU Load**: Non-blocking background process

### Business Value Demonstrated

**1. Knowledge Graph Enhancement**
- Discovered 343 previously unknown connections
- Improved memory retrieval through association scoring
- Created navigable relationships between related information

**2. Zero Manual Effort**
- Fully automated, runs on schedule
- No user intervention required
- Incremental processing (doesn't re-analyze old data)

**3. Smart Memory Management**
- Reduced duplication (e.g., 399 memories → 1 cluster summary)
- Association-based quality boost (v8.47.0+): Well-connected memories (≥5 connections) get 20% quality boost
- Temporal analysis captures work session context

### Key Insight

**The system doesn't just store memories - it learns relationships.**

When you search for a topic, consolidation ensures:
- Related memories surface together (via associations)
- Redundant information is compressed (via clusters)
- High-quality, well-connected memories rank higher (via quality boost)

### View Your Consolidation Results

```bash
# Check last consolidation run
curl http://127.0.0.1:8000/api/consolidation/status

# View discovered associations
curl -X POST http://127.0.0.1:8000/api/search/by-tag \
  -H "Content-Type: application/json" \
  -d '{"tags": ["association", "discovered"]}'

# View cluster summaries
curl -X POST http://127.0.0.1:8000/api/search/by-tag \
  -H "Content-Type: application/json" \
  -d '{"tags": ["cluster", "compressed"]}'
```

### Configuration for This Result

```bash
# .env file
export MCP_CONSOLIDATION_ENABLED=true
export MCP_CONSOLIDATION_QUALITY_BOOST_ENABLED=true  # v8.47.0+
export MCP_CONSOLIDATION_MIN_CONNECTIONS_FOR_BOOST=5
export MCP_CONSOLIDATION_QUALITY_BOOST_FACTOR=1.2    # 20% boost for well-connected memories

# Schedule (config.py)
CONSOLIDATION_SCHEDULE = {
    'daily': '02:00',      # ← This ran
    'weekly': 'SUN 03:00',
    'monthly': '01 04:00'
}
```

---

## Real-World Performance (v8.23.1 Test Results)

**Test Environment**: 2,495 memories, Hybrid backend (SQLite-vec + Cloudflare)

| Backend | First Run | Why |
|---------|-----------|-----|
| **SQLite-Vec** | 5-25s | Local-only, fast |
| **Cloudflare** | 2-4min | Network-dependent |
| **Hybrid** | **4-6min** | Local (~5ms) + Cloud sync (~150ms/update) |

**Key Finding**: Hybrid backend takes longer but provides multi-device data persistence - recommended for production.

## Report Generation Behavior ⚠️

**IMPORTANT**: Reports are only generated when consolidation **COMPLETES**.

### Report Location
```bash
~/.local/share/mcp-memory-service/consolidation/reports/
```

### When Reports Are Created
✅ **After successful consolidation completion**
- Directory is created automatically on first completed consolidation
- Report naming: `consolidation_{horizon}_{timestamp}.json`

❌ **NOT created when**:
- Consolidation is interrupted (killed curl, server restart)
- Consolidation fails
- Consolidation is still running
- No consolidations have run yet

### Verify Reports
```bash
# Check if any consolidations have completed
curl http://127.0.0.1:8000/api/consolidation/status | jq '.jobs_executed'

# If jobs_executed > 0, reports should exist:
ls -lh ~/.local/share/mcp-memory-service/consolidation/reports/
```

**Example**:
- `jobs_executed: 0` = No reports yet (waiting for first scheduled run)
- `jobs_executed: 3` = 3 reports should exist in directory

## Automatic Scheduling

| When | Next Run |
|------|----------|
| **Daily** 02:00 | Processes recent memories |
| **Weekly** Sun 03:00 | Pattern discovery, associations |
| **Monthly** 1st 04:00 | Long-term consolidation, archival |

### Monitor First Scheduled Run
```bash
# Watch logs after first scheduled consolidation (2025-11-12 02:00)
journalctl --user -u mcp-memory-http.service --since "2025-11-12 01:55:00" | grep consolidation

# Then check for reports
ls -lh ~/.local/share/mcp-memory-service/consolidation/reports/
```

## Three Manual Trigger Methods

### 1. HTTP API (Fastest)
```bash
curl -X POST http://127.0.0.1:8000/api/consolidation/trigger \
  -H "Content-Type: application/json" \
  -d '{"time_horizon": "daily", "immediate": true}'
```

### 2. MCP Tools
```python
mcp__memory__memory_consolidate(action="run", time_horizon="daily", immediate=True)
```

### 3. Code Execution API (Most Token-Efficient)
```python
from mcp_memory_service.api import consolidate
consolidate('daily')  # 90% token reduction vs MCP tools
```

**Tip**: Use `daily` for faster test runs (fewer memories to process).

## Monitoring Consolidation

### Real-Time Progress
```bash
journalctl --user -u mcp-memory-http.service -f | grep consolidation
```

### Expected Log Patterns (Hybrid Backend)
```
INFO - Starting weekly consolidation...
INFO - Processing 2495 memories...
INFO - Successfully updated memory metadata: 735d2920...
INFO - HTTP Request: POST https://api.cloudflare.com/.../query "200 OK"
... (repeats for each memory)
INFO - Weekly consolidation completed in 245.3 seconds
INFO - Report saved: consolidation_weekly_2025-11-12_02-00-00.json
```

### Check Completion
```bash
# Method 1: Check jobs_executed counter
curl http://127.0.0.1:8000/api/consolidation/status | jq '.jobs_executed'

# Method 2: Check for report files
ls -lt ~/.local/share/mcp-memory-service/consolidation/reports/ | head -5
```

## Troubleshooting

### No Reports Generated

**Check 1**: Has any consolidation completed?
```bash
curl http://127.0.0.1:8000/api/consolidation/status | jq '.jobs_executed, .jobs_failed'
```

**If `jobs_executed: 0`**:
- No consolidations have completed yet
- Directory won't exist until first completion
- Wait for scheduled run or manually trigger shorter test

**If `jobs_failed > 0`**:
- Check server logs for errors:
```bash
journalctl --user -u mcp-memory-http.service | grep -i "consolidation.*error\|consolidation.*fail"
```

### Consolidation Takes Too Long

**Expected behavior with Hybrid backend**:
- First run: 4-6 minutes (2,495 memories)
- Cloudflare sync adds ~150ms per memory update
- This is normal - provides multi-device persistence

**To speed up**:
- Switch to SQLite-only backend (loses cloud sync)
- Use `daily` time horizon for testing (fewer memories)

### Test Consolidation Completion

**Quick test** (processes fewer memories):
```bash
# Trigger daily consolidation (faster)
curl -X POST http://127.0.0.1:8000/api/consolidation/trigger \
  -H "Content-Type: application/json" \
  -d '{"time_horizon": "daily", "immediate": true}'

# Wait for completion (watch logs)
journalctl --user -u mcp-memory-http.service -f | grep "consolidation completed"

# Verify report created
ls -lh ~/.local/share/mcp-memory-service/consolidation/reports/
```

## Configuration

### Enable/Disable (.env)
```bash
MCP_CONSOLIDATION_ENABLED=true
MCP_HTTP_ENABLED=true
```

### Schedule (config.py)
```python
CONSOLIDATION_SCHEDULE = {
    'daily': '02:00',
    'weekly': 'SUN 03:00',
    'monthly': '01 04:00',
    'quarterly': 'disabled',
    'yearly': 'disabled'
}
```

## Summary

- ✅ Consolidation runs automatically (no manual intervention needed)
- ✅ Reports generated only after SUCCESSFUL completion
- ✅ Hybrid backend: 4-6 min first run (normal, provides multi-device sync)
- ✅ `jobs_executed: 0` until first consolidation completes
- ✅ Directory created automatically on first report
- ✅ Monitor scheduled runs via logs and status endpoint

---

**Related**: [Code Execution API](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/api/code-execution-interface.md) | [Memory Maintenance](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/maintenance/memory-maintenance.md) | [HTTP Server Management](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/http-server-management.md)
