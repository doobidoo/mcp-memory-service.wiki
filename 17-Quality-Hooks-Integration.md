# Quality + Hooks Integration Guide

> **📌 Navigation**: [Home](Home) | [Quality System](14-Memory-Quality-System-Guide) | [Memory Hooks](Memory-Hooks-Complete-Guide) | [Features](10-Complete-Feature-List)
> **Version**: 8.46.0+
> **Status**: ✅ Production Ready
> **Last Updated**: December 7, 2025

---

## Overview

The **Quality + Hooks Integration** (v8.46.0) brings AI-driven quality scoring into Claude Code's memory awareness hooks, enabling smarter memory selection during coding sessions.

### 3-Phase Integration

| Phase | Feature | Weight | Status |
|-------|---------|--------|--------|
| **1** | **Read Quality from Metadata** | **20%** | **✅ v8.46.0** |
| **2** | **Trigger Quality Evaluation** | **N/A** | **✅ v8.46.0** |
| **3** | **Quality-Boosted Search** | **30%** | **✅ v8.46.0** |

---

## Phase 1: Backend Quality in Scoring

### Hooks Scoring Weights (v8.46.0+)

```javascript
// Updated weights in memory-scorer.js
const SCORING_WEIGHTS = {
    timeDecay: 0.20,           // 20% - How recent the memory is
    tagRelevance: 0.30,        // 30% - Tag overlap with project
    contentRelevance: 0.10,    // 10% - Semantic similarity
    contentQuality: 0.20,      // 20% - Local heuristics (length, code, etc.)
    backendQuality: 0.20       // 20% - AI-driven quality score (NEW!)
};
```

### Implementation

```javascript
// Location: ~/.claude/hooks/utilities/memory-scorer.js

function calculateBackendQuality(memory) {
    // Extract quality_score from memory metadata
    const qualityScore = memory.metadata?.quality_score || 0.5;  // Default: 0.5 (neutral)
    
    // Normalize to 0-1 range (already normalized by backend)
    return qualityScore;
}

function scoreMemory(memory, context) {
    const scores = {
        timeDecay: calculateTimeDecay(memory),
        tagRelevance: calculateTagRelevance(memory, context),
        contentRelevance: calculateContentRelevance(memory, context),
        contentQuality: calculateContentQuality(memory),
        backendQuality: calculateBackendQuality(memory)  // Phase 1!
    };
    
    // Weighted composite score
    const finalScore = Object.entries(scores).reduce((total, [key, value]) => {
        return total + (value * SCORING_WEIGHTS[key]);
    }, 0);
    
    return {
        finalScore,
        components: scores
    };
}
```

### Example

```json
// Memory retrieved with quality metadata
{
  "content": "FastAPI async endpoint best practices...",
  "tags": ["fastapi", "python", "async"],
  "metadata": {
    "quality_score": 0.85,           // ← Backend quality
    "quality_provider": "onnx_local",
    "access_count": 12,
    "last_accessed_at": "2025-12-06T10:30:00Z"
  }
}

// Hooks scoring breakdown
{
  "timeDecay": 0.95,        // 20% × 0.95 = 0.19
  "tagRelevance": 0.80,     // 30% × 0.80 = 0.24
  "contentRelevance": 0.60, // 10% × 0.60 = 0.06
  "contentQuality": 0.70,   // 20% × 0.70 = 0.14
  "backendQuality": 0.85,   // 20% × 0.85 = 0.17  ← Phase 1 contribution
  "finalScore": 0.80        // Total: 0.80
}
```

---

## Phase 2: Async Quality Evaluation Trigger

### Session-End Hook Enhancement

**When**: User types `/exit` or closes terminal
**Action**: Trigger async quality evaluation for newly created memories

```javascript
// Location: ~/.claude/hooks/session-end.js

async function triggerQualityEvaluation(memory) {
    try {
        const response = await fetch(
            `http://127.0.0.1:8000/api/quality/memories/${memory.content_hash}/evaluate`,
            {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                timeout: 10000  // 10s timeout
            }
        );
        
        if (response.ok) {
            const result = await response.json();
            console.log(`✅ Quality evaluated: ${result.quality_score.toFixed(2)} (${result.quality_provider})`);
        }
    } catch (error) {
        // Graceful fallback - don't block session end
        console.warn('⚠️ Quality evaluation failed (non-blocking):', error.message);
    }
}

// Trigger for new memories created during session
async function onSessionEnd(session) {
    const newMemories = session.memories.filter(m => m.created_in_session);
    
    // Non-blocking parallel evaluation
    const evaluations = newMemories.map(m => triggerQualityEvaluation(m));
    await Promise.allSettled(evaluations);  // Don't wait for completion
}
```

### Endpoint Performance

| Metric | Value | Notes |
|--------|-------|-------|
| **Latency** | ~355ms | ONNX ranker (CPU) |
| **Timeout** | 10s | Graceful failure |
| **Blocking** | No | Async background evaluation |

---

## Phase 3: Quality-Boosted Search

### Integration with Memory Client

```javascript
// Location: ~/.claude/hooks/utilities/memory-client.js

async function queryMemories(options = {}) {
    const {
        query,
        n_results = 10,
        qualityBoost = false,  // Phase 3 toggle!
        qualityWeight = 0.3
    } = options;
    
    // HTTP API endpoint with quality boost
    const endpoint = qualityBoost
        ? '/api/search'  // Quality-boosted search
        : '/api/search/semantic';  // Standard semantic search
    
    const response = await fetch(`http://127.0.0.1:8000${endpoint}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            query,
            n_results,
            quality_boost: qualityBoost,
            quality_weight: qualityWeight
        })
    });
    
    const results = await response.json();
    return results.memories;
}

// Usage in hooks
const memories = await queryMemories({
    query: context.currentWork,
    n_results: 5,
    qualityBoost: true,  // Enable Phase 3
    qualityWeight: 0.3   // 30% quality, 70% semantic
});
```

### Reranking Algorithm

**Standard Search**:
```
1. Semantic search (embedding similarity)
2. Return top N by similarity
```

**Quality-Boosted Search** (Phase 3):
```
1. Over-fetch 3× candidates (30 for top 10)
2. Rerank by composite score:
   score = (1 - quality_weight) × semantic + quality_weight × quality
3. Return top N by composite score
```

**Example**:
```json
// Over-fetched candidates (top 30)
[
  {"semantic": 0.95, "quality": 0.60},  // High semantic, medium quality
  {"semantic": 0.90, "quality": 0.85},  // Medium semantic, high quality ← Boosted!
  {"semantic": 0.88, "quality": 0.50},  // Medium semantic, low quality
  ...
]

// Reranked with quality_weight=0.3
[
  {"composite": 0.920},  // 0.7×0.90 + 0.3×0.85 = 0.885 ← Rises to top!
  {"composite": 0.845},  // 0.7×0.95 + 0.3×0.60 = 0.845
  {"composite": 0.766},  // 0.7×0.88 + 0.3×0.50 = 0.766
  ...
]

// Final result: High-quality memory ranks higher despite slightly lower semantic match
```

---

## Configuration

### Environment Variables

```bash
# Quality System (required for hooks integration)
export MCP_QUALITY_SYSTEM_ENABLED=true         # Default: true
export MCP_QUALITY_AI_PROVIDER=local           # local|groq|gemini

# Quality-Boosted Search (hooks can enable per-query)
export MCP_QUALITY_BOOST_ENABLED=false         # Global default
export MCP_QUALITY_BOOST_WEIGHT=0.3            # 30% quality
```

### Hooks Configuration

```json
// ~/.claude/hooks/config.json
{
  "qualityIntegration": {
    "enabled": true,
    "phases": {
      "backendQuality": true,      // Phase 1
      "asyncEvaluation": true,     // Phase 2
      "qualityBoost": false        // Phase 3 (opt-in)
    },
    "weights": {
      "backendQuality": 0.20,      // 20% in final score
      "qualityBoostWeight": 0.30   // For Phase 3 reranking
    },
    "evaluation": {
      "timeout": 10000,            // 10s
      "retries": 0,                // No retries (graceful failure)
      "blockingMode": false        // Non-blocking
    }
  }
}
```

---

## Platform Fixes (v8.46.1-v8.46.3)

### Windows Compatibility

**v8.46.1: Encoding Fix**
```python
# Problem: Windows console (CP1252) can't handle Unicode emojis
# Fix: UTF-8 console configuration

import sys
import codecs

# Set console to UTF-8 (CP65001)
sys.stdout = codecs.getwriter('utf-8')(sys.stdout.buffer, errors='replace')
sys.stderr = codecs.getwriter('utf-8')(sys.stderr.buffer, errors='replace')
```

**v8.46.2: Session-Start Hook Fix**
```javascript
// Problem: Missing queryMemoriesByTagsAndTime() function
// Fix: Implement client-side filtering

async function queryMemoriesByTagsAndTime(tags, startDate, endDate) {
    // Retrieve all memories in time range
    const memories = await queryMemoriesByTime(startDate, endDate);
    
    // Client-side tag filtering
    return memories.filter(m => 
        tags.some(tag => m.tags.includes(tag))
    );
}
```

### Hybrid Backend Quality Persistence

**v8.46.3: Metadata Normalization Fix**
```python
# Problem: Quality scores not persisting to Cloudflare
# Cause: Metadata structure mismatch (top-level vs wrapped)

def _normalize_metadata_for_cloudflare(updates: Dict) -> Dict:
    """Separate Cloudflare-recognized keys from custom metadata."""
    
    # Cloudflare expects these as top-level
    cloudflare_keys = ['metadata', 'memory_type', 'tags', 'created_at', 'updated_at']
    
    # Extract top-level keys
    normalized = {k: v for k, v in updates.items() if k in cloudflare_keys}
    
    # Wrap remaining fields in 'metadata' key
    custom_fields = {k: v for k, v in updates.items() if k not in cloudflare_keys}
    if custom_fields and 'metadata' in normalized:
        normalized['metadata'].update(custom_fields)
    elif custom_fields:
        normalized['metadata'] = custom_fields
    
    return normalized
```

---

## Monitoring

### Quality Integration Metrics

```bash
# Check backendQuality usage
curl http://127.0.0.1:8000/api/quality/distribution | jq '.provider_breakdown'

# Expected: High onnx_local usage
{
  "onnx_local": 3750,
  "groq": 5,
  "gemini": 0,
  "implicit": 100
}

# Monitor async evaluation success rate
tail -f /tmp/mcp-http-server.log | grep "quality/evaluate"

# Expected: 200 OK responses
POST /api/quality/memories/{hash}/evaluate -> 200 (355ms)
```

### Hooks Performance

```javascript
// Memory scoring breakdown
{
  "memory": "FastAPI async patterns...",
  "scoring": {
    "timeDecay": 0.95,
    "tagRelevance": 0.80,
    "contentRelevance": 0.60,
    "contentQuality": 0.70,
    "backendQuality": 0.85,  // ← Quality System contribution
    "finalScore": 0.80
  },
  "quality": {
    "score": 0.85,
    "provider": "onnx_local",
    "evaluatedAt": "2025-12-06T10:30:00Z"
  }
}
```

---

## Troubleshooting

### Quality Scores Not Appearing in Hooks

**Symptom**: `backendQuality` always 0.5 (neutral default)

**Checks**:
1. Verify quality system enabled:
   ```bash
   echo $MCP_QUALITY_SYSTEM_ENABLED  # Should be "true"
   ```

2. Trigger quality evaluation:
   ```bash
   # Retrieve memories to trigger scoring
   claude /memory-recall "test query"
   ```

3. Check quality metadata:
   ```bash
   curl http://127.0.0.1:8000/api/quality/memories/{hash}
   ```

### Async Evaluation Timeout

**Symptom**: Session-end hook hangs or shows warnings

**Fixes**:
1. Increase timeout in config:
   ```json
   "evaluation": {"timeout": 15000}  // 15s
   ```

2. Disable async evaluation:
   ```json
   "phases": {"asyncEvaluation": false}
   ```

3. Check HTTP server running:
   ```bash
   curl http://127.0.0.1:8000/api/health
   ```

### Quality Boost Not Working in Hooks

**Symptom**: Search results don't show quality reranking

**Checks**:
1. Enable in hooks config:
   ```json
   "phases": {"qualityBoost": true}
   ```

2. Verify endpoint used:
   ```javascript
   console.log(endpoint);  // Should be /api/search, not /api/search/semantic
   ```

3. Check quality_weight parameter:
   ```javascript
   console.log(qualityWeight);  // Should be 0.3 (or configured value)
   ```

---

## Best Practices

### 1. Start with Phase 1 Only

Enable backend quality in scoring, observe impact before enabling Phase 3:

```json
{
  "phases": {
    "backendQuality": true,   // Phase 1: Read quality
    "asyncEvaluation": true,  // Phase 2: Async scoring
    "qualityBoost": false     // Phase 3: Wait and observe
  }
}
```

### 2. Gradual Quality Boost Rollout

```json
// Week 1: Collect quality scores
"phases": {"qualityBoost": false}

// Week 2: Low weight test
"phases": {"qualityBoost": true},
"weights": {"qualityBoostWeight": 0.2}  // 20% quality

// Week 3+: Increase if helpful
"weights": {"qualityBoostWeight": 0.3}  // 30% quality (recommended)
```

### 3. Monitor Async Evaluation Impact

```bash
# Session-end timing before/after async evaluation
time claude /exit

# Should add <1s total (non-blocking background evaluation)
```

---

## Related Documentation

- **[Memory Quality System Guide](14-Memory-Quality-System-Guide)** - Quality scoring overview, configuration
- **[Memory Hooks Complete Guide](Memory-Hooks-Complete-Guide)** - Hooks architecture, natural triggers
- **[ONNX Quality Evaluation](15-ONNX-Quality-Evaluation)** - Local SLM details, performance
- **[Web Dashboard Guide](Web-Dashboard-Guide)** - Quality analytics UI

---

## Changelog

**v8.46.0** (2025-12-06):
- Phase 1: Backend quality in hooks scoring (20% weight)
- Phase 2: Session-end async quality evaluation
- Phase 3: Quality-boosted search integration
- HTTP API quality evaluation endpoint
- Memory client quality boost support

**v8.46.1** (2025-12-06):
- Windows hooks installer encoding fix (UTF-8 console)

**v8.46.2** (2025-12-06):
- Session-start hook crash fix (queryMemoriesByTagsAndTime)

**v8.46.3** (2025-12-06):
- Quality score persistence fix (hybrid backend metadata normalization)
- Cloudflare D1 structure handling

---

**Need help?** Open an issue at https://github.com/doobidoo/mcp-memory-service/issues
