# ONNX Quality Evaluation Deep Dive

> **📌 Navigation**: [Home](Home) | [Quality System](14-Memory-Quality-System-Guide) | [Metadata Compression](16-Metadata-Compression-System) | [Features](10-Complete-Feature-List)
> **Version**: 8.48.0+ (ONNX improvements in v8.47.1)
> **Status**: ✅ Production Ready
> **Last Updated**: December 7, 2025

---

## Table of Contents

- [Overview](#overview)
- [Cross-Encoder Architecture](#cross-encoder-architecture)
- [Critical Understanding: Self-Match Bug](#critical-understanding-self-match-bug)
- [Model Details](#model-details)
- [Query Generation Strategy](#query-generation-strategy)
- [Association Pollution Fix](#association-pollution-fix)
- [Model Export and Loading](#model-export-and-loading)
- [Bulk Evaluation](#bulk-evaluation)
- [Reset and Recovery](#reset-and-recovery)
- [Performance Optimization](#performance-optimization)
- [Platform-Specific Configuration](#platform-specific-configuration)
- [Troubleshooting](#troubleshooting)

---

## Overview

The **ONNX Quality Evaluator** is the Tier 1 (primary) quality scoring provider in MCP Memory Service. It uses a local cross-encoder model (`ms-marco-MiniLM-L-6-v2`) converted to ONNX format for fast, privacy-preserving quality evaluation.

### Key Characteristics

- **Model**: ms-marco-MiniLM-L-6-v2 (23MB, cross-encoder architecture)
- **Cost**: $0 (runs entirely locally)
- **Privacy**: 100% (no external API calls)
- **Latency**: 7-16ms CPU, 10-20ms GPU
- **Offline**: Full support for air-gapped environments
- **Platforms**: Windows (CUDA/DirectML), macOS (MPS), Linux (CUDA/ROCm)

### What It Scores

**Important**: The cross-encoder scores **query-memory relevance**, NOT absolute quality.

- **Input**: `[CLS] query [SEP] memory_content [SEP]`
- **Output**: Relevance score 0.0-1.0 (how well memory answers the query)
- **Query Source**: Generated from memory tags/metadata (v8.47.1+)

This distinction is critical - see [Critical Understanding](#critical-understanding-self-match-bug) below.

---

## Cross-Encoder Architecture

### What is a Cross-Encoder?

A **cross-encoder** processes query + document together in a single forward pass:

```
Input: [CLS] query [SEP] document [SEP]
       ↓
   BERT Encoder (12 layers)
       ↓
  Classification Head
       ↓
  Relevance Score (0.0-1.0)
```

### vs Bi-Encoder (Embedding Models)

| Feature | Cross-Encoder (ONNX) | Bi-Encoder (Embeddings) |
|---------|---------------------|------------------------|
| **Architecture** | Query + Doc together | Query and Doc separate |
| **Scoring** | Single forward pass | Cosine similarity |
| **Accuracy** | Higher (captures interactions) | Lower (independent) |
| **Speed** | Slower (~16ms) | Faster (~1ms) |
| **Use Case** | Reranking top-k | Initial retrieval |

### Why Cross-Encoder for Quality?

1. **Attention Mechanism**: Can model query-document interactions (e.g., "What is X?" + "X is a Y" → high relevance)
2. **Context-Aware**: Understands semantic relationships between query and memory
3. **Trained on MS MARCO**: 8.8M query-passage pairs from Bing search logs (real-world relevance data)

### Limitation: Not Absolute Quality

Cross-encoders score **how well document answers query**, not **intrinsic quality**.

**Example**:
```python
query = "What is Python?"
memory1 = "Python is a programming language."  # High relevance ✅
memory2 = "Python is a snake."                # Low relevance (wrong context)

# But if query is "What is a python (animal)?"
memory1 = Low relevance
memory2 = High relevance ✅
```

**Implication**: Query formulation is critical. See [Query Generation Strategy](#query-generation-strategy).

---

## Critical Understanding: Self-Match Bug

### The Bug (Pre-v8.47.1)

**Problem**: Using memory content as its own query produced artificially inflated scores.

```python
# BAD (pre-v8.47.1)
query = memory.content  # "Python is a programming language."
score = cross_encoder(query, memory.content)  # ~1.0 (perfect self-match!)
```

**Why This Happens**:
- Cross-encoder sees identical text in both query and document slots
- Attention mechanism recognizes perfect overlap
- Outputs maximum relevance score (~1.0) regardless of actual quality

**Impact**:
- 100% of memories scored ~1.0 (unrealistic)
- No differentiation between high/medium/low quality
- Quality system became useless for ranking

### The Fix (v8.47.1+)

**Solution**: Generate queries from memory tags/metadata (what memory is *about*), not content.

```python
# GOOD (v8.47.1+)
tags = ["python", "programming", "language"]
query = f"What is {', '.join(tags)}?"  # "What is python, programming, language?"
score = cross_encoder(query, memory.content)  # 0.3-0.9 (realistic!)
```

**Query Generation Strategy**:
1. Extract tags from memory metadata
2. If tags exist: Generate question-style query ("What is X?", "How to Y?", "Explain Z")
3. If no tags: Use first 100 characters of content as fallback
4. Cross-encode generated query against full memory content

**Result**:
- Realistic quality distribution: 42.9% high, 3.2% medium, 53.9% low
- Average score: 0.468 (down from 1.000)
- Meaningful differentiation for ranking and retention

### Verification

Check if you're affected by self-match bug:

```bash
# Check quality distribution
curl http://127.0.0.1:8000/api/quality/distribution | jq '.average_score'

# If average_score > 0.9: Likely self-match bug (upgrade to v8.47.1+)
# If average_score 0.4-0.6: Healthy distribution (v8.47.1+ or good queries)
```

### Why Tags Work Better

**Tags represent semantic categories**, not full content:

```python
# Memory content (verbose):
"Python is a high-level, interpreted programming language with dynamic typing..."

# Tags (concise categories):
["python", "programming", "language"]

# Query from tags:
"What is python, programming, language?"

# Cross-encoder evaluation:
# - Query mentions core concepts (python, programming, language)
# - Memory elaborates on these concepts
# - Score reflects how well memory explains the tagged concepts
# - More realistic than self-matching full content
```

---

## Model Details

### ms-marco-MiniLM-L-6-v2

**Official HuggingFace**: `cross-encoder/ms-marco-MiniLM-L-6-v2`

**Architecture**:
- Base: MiniLM-L6-H384-uncased (BERT variant)
- Layers: 6 transformer blocks
- Hidden size: 384
- Parameters: ~22.7M
- Max sequence length: 512 tokens

**Training**:
- Dataset: MS MARCO Passage Ranking (8.8M query-passage pairs)
- Task: Predict relevance of passage to query
- Objective: Binary cross-entropy (relevant vs non-relevant)
- Evaluation: MRR@10, Recall@1000 on MS MARCO dev set

**Performance** (MS MARCO Passage Ranking):
- MRR@10: 0.335
- Recall@1000: 0.98
- Latency: ~15ms CPU (batch size 1)

**License**: Apache 2.0

### ONNX Conversion

**Why ONNX?**
1. **Portability**: Runs on any platform (Windows/Mac/Linux)
2. **Performance**: Optimized inference (~20% faster than PyTorch)
3. **Small Footprint**: No PyTorch dependency needed at runtime (only for export)
4. **Hardware Acceleration**: Native support for CUDA, DirectML, MPS, ROCm

**Export Process** (automatic, v8.45.3+):
```python
from transformers import AutoModelForSequenceClassification
import torch.onnx

# Load PyTorch model
model = AutoModelForSequenceClassification.from_pretrained(
    'cross-encoder/ms-marco-MiniLM-L-6-v2'
)

# Export to ONNX
torch.onnx.export(
    model,
    dummy_input,
    "~/.cache/mcp_memory/onnx_models/ms-marco-MiniLM-L-6-v2/model.onnx",
    input_names=['input_ids', 'attention_mask'],
    output_names=['output'],
    dynamic_axes={'input_ids': {0: 'batch', 1: 'sequence'},
                  'attention_mask': {0: 'batch', 1: 'sequence'}}
)
```

**Exported Files**:
- `model.onnx` (23MB) - ONNX model
- `tokenizer.json` - Fast tokenizer
- `config.json` - Model configuration

---

## Query Generation Strategy

### Implemented in v8.47.1+

**Goal**: Generate queries that elicit meaningful relevance scores, avoiding self-match bias.

### Strategy Tiers

**Tier 1: Tag-Based Query** (preferred)
```python
if memory.tags:
    tag_list = ", ".join(memory.tags[:5])  # Max 5 tags
    query = f"What is {tag_list}?"

# Example:
tags = ["python", "fastapi", "async"]
query = "What is python, fastapi, async?"
# → Cross-encoder evaluates how well memory explains these concepts
```

**Tier 2: Metadata-Based Query** (fallback)
```python
if memory.metadata.get('topic'):
    query = f"Explain {memory.metadata['topic']}"

# Example:
metadata = {"topic": "database indexing"}
query = "Explain database indexing"
```

**Tier 3: Content Prefix** (last resort)
```python
# Only if no tags and no metadata
query = memory.content[:100]  # First 100 chars
```

### Query Templates

**Question Templates**:
- "What is {tags}?"
- "How to {tags}?"
- "Explain {tags}"
- "What are the main points about {tags}?"

**Rationale**:
- Mimics real user queries (MS MARCO training data)
- Forces cross-encoder to evaluate explanatory quality
- Avoids self-match (tags ≠ full content)

### Implementation Details

```python
# Location: src/mcp_memory_service/quality/onnx_ranker.py

def generate_query_from_memory(memory: Memory) -> str:
    """Generate query from memory metadata/tags."""

    # Tier 1: Tags
    if memory.tags:
        tags_str = ", ".join(memory.tags[:5])
        return f"What is {tags_str}?"

    # Tier 2: Metadata topic
    if memory.metadata.get('topic'):
        return f"Explain {memory.metadata['topic']}"

    # Tier 3: Content prefix (fallback)
    return memory.content[:100]
```

---

## Association Pollution Fix

### The Problem (Pre-v8.47.1)

**System-generated memories** were being evaluated for quality:

1. **Associations** (`type='association'`): Connections between memories
2. **Compressed Clusters** (`type='compressed_cluster'`): Consolidated groups

**Why This Is Wrong**:
- These memories are **structural**, not content
- They don't contain user-facing information
- Quality scores don't make sense (what's "quality" of a link?)

**Example Association**:
```json
{
  "content": "memory_a associated with memory_b (similarity: 0.72)",
  "type": "association",
  "metadata": {
    "source_memory_hashes": ["abc123", "def456"],
    "similarity": 0.72
  }
}
```

**Impact**:
- 948 system-generated memories evaluated unnecessarily
- Skewed quality distribution (associations scored ~1.0)
- Wasted computation (~15s per bulk evaluation)

### The Fix (v8.47.1+)

**Filter Criteria**:
```python
# Exclude system-generated memories from quality evaluation

# Filter 1: Type-based exclusion
if memory.type in ['association', 'compressed_cluster']:
    skip()  # Don't evaluate

# Filter 2: Metadata-based exclusion (belt-and-suspenders)
if 'source_memory_hashes' in memory.metadata:
    skip()  # Definitely a system-generated memory
```

**Implementation**:
```python
# Location: scripts/quality/bulk_evaluate_onnx.py

def should_evaluate_memory(memory: Memory) -> bool:
    """Determine if memory should receive quality evaluation."""

    # Exclude system-generated types
    if memory.type in ['association', 'compressed_cluster']:
        return False

    # Exclude memories with source_memory_hashes (associations/clusters)
    if memory.metadata.get('source_memory_hashes'):
        return False

    return True
```

**Result**:
- 948 memories excluded from evaluation
- Realistic quality distribution
- 15% faster bulk evaluation

---

## Model Export and Loading

### First-Time Setup (v8.45.3+)

**Automatic Export on First Use**:

1. Check if model exists: `~/.cache/mcp_memory/onnx_models/ms-marco-MiniLM-L-6-v2/model.onnx`
2. If not found:
   - Download PyTorch model from HuggingFace
   - Export to ONNX format
   - Save to cache directory
3. Load ONNX model for inference

**Requirements**:
- `transformers` package (for export)
- `torch` package (for export)
- `onnxruntime` package (for inference)

**Installation**:
```bash
pip install transformers torch onnxruntime

# For GPU (optional):
pip install onnxruntime-gpu  # NVIDIA CUDA
pip install onnxruntime-directml  # Windows AMD/Intel
pip install onnxruntime-rocm  # Linux AMD
```

### Offline / Air-Gapped Environments

**Pre-cache on Internet-Connected Machine**:
```bash
# Download and export model
python -c "
from transformers import AutoModelForSequenceClassification, AutoTokenizer
model_name = 'cross-encoder/ms-marco-MiniLM-L-6-v2'
AutoTokenizer.from_pretrained(model_name)
AutoModelForSequenceClassification.from_pretrained(model_name)
"

# Trigger ONNX export (first inference)
# ... (run MCP Memory Service once to export model)

# Copy cache to air-gapped machine
tar -czf mcp-onnx-model.tar.gz ~/.cache/mcp_memory/onnx_models/
tar -czf huggingface-cache.tar.gz ~/.cache/huggingface/
```

**On Air-Gapped Machine**:
```bash
# Extract caches
tar -xzf mcp-onnx-model.tar.gz -C ~/
tar -xzf huggingface-cache.tar.gz -C ~/

# Configure offline mode
export HF_HOME=~/.cache/huggingface
# System automatically tries local_files_only=True first
```

### Model Loading Process

```python
# Location: src/mcp_memory_service/quality/onnx_ranker.py

import onnxruntime as ort

def load_onnx_model(device='auto'):
    """Load ONNX model with hardware acceleration."""

    model_path = "~/.cache/mcp_memory/onnx_models/ms-marco-MiniLM-L-6-v2/model.onnx"

    # Determine execution provider (GPU acceleration)
    if device == 'auto':
        providers = ort.get_available_providers()
        # Priority: CUDA > DirectML > CoreML > CPU
    elif device == 'cuda':
        providers = ['CUDAExecutionProvider', 'CPUExecutionProvider']
    elif device == 'directml':
        providers = ['DmlExecutionProvider', 'CPUExecutionProvider']
    elif device == 'mps':
        providers = ['CoreMLExecutionProvider', 'CPUExecutionProvider']
    else:
        providers = ['CPUExecutionProvider']

    # Create inference session
    session = ort.InferenceSession(model_path, providers=providers)

    return session
```

---

## Bulk Evaluation

### Overview

**Bulk evaluation** scores all existing memories in a single operation (useful for initial setup or recovery from bugs).

### Script: `scripts/quality/bulk_evaluate_onnx.py`

**Features**:
- Association filtering (skip system-generated memories)
- Sync monitoring with queue size reporting
- Progress reporting every 100 memories
- Pause/resume hybrid backend sync
- Wait for sync completion before exit

**Usage**:
```bash
# Evaluate all memories
python scripts/quality/bulk_evaluate_onnx.py

# Example output:
# === ONNX Bulk Quality Evaluation ===
#
# Found 4,703 total memories
# Filtering: 948 system-generated memories excluded
# Evaluating: 3,755 content memories
#
# Progress: 100/3755 (2.7%) | Sync queue: 47/2000 | ETA: 45s
# Progress: 200/3755 (5.3%) | Sync queue: 94/2000 | ETA: 40s
# ...
# Progress: 3755/3755 (100%) | Sync queue: 0/2000 | ✅ Complete
#
# Waiting for sync completion...
# Sync queue empty. All operations synced successfully.
#
# === Results ===
# Total evaluated: 3,755
# Average score: 0.468
# High quality (≥0.7): 1,611 (42.9%)
# Medium quality (0.5-0.7): 121 (3.2%)
# Low quality (<0.5): 2,023 (53.9%)
#
# Time elapsed: 62s
# Average per memory: 16.5ms
```

### Sync Monitoring (v8.47.1+)

**Problem**: Bulk evaluation can overwhelm sync queue, causing failures.

**Solution**: Monitor queue size and wait for completion.

```python
# Enhanced bulk evaluation with sync monitoring

from mcp_memory_service.storage import get_storage
storage = get_storage()

# Pause sync during bulk operation (optional)
if hasattr(storage, 'pause_sync'):
    storage.pause_sync()

try:
    for i, memory in enumerate(memories):
        # Evaluate quality
        score = onnx_ranker.evaluate(memory)

        # Update memory
        storage.update_memory_metadata(
            memory.content_hash,
            {'quality_score': score, 'quality_provider': 'onnx_local'}
        )

        # Report progress
        if i % 100 == 0:
            queue_size = storage.get_sync_queue_size() if hasattr(storage, 'get_sync_queue_size') else 'N/A'
            print(f"Progress: {i}/{total} | Queue: {queue_size}/2000")

finally:
    # Resume sync
    if hasattr(storage, 'resume_sync'):
        storage.resume_sync()

    # Wait for sync completion
    if hasattr(storage, 'wait_for_sync_completion'):
        print("Waiting for sync...")
        storage.wait_for_sync_completion(timeout=300)  # 5 min
```

---

## Reset and Recovery

### When to Reset Quality Scores

**Scenarios**:
1. Self-match bug affected scores (pre-v8.47.1)
2. Wrong query generation strategy used
3. Association pollution (pre-v8.47.1)
4. Testing different query formulations

### Script: `scripts/quality/reset_onnx_scores.py`

**What It Does**:
- Resets all ONNX quality scores to implicit defaults (0.5)
- Preserves timestamps (doesn't change `created_at`/`updated_at`)
- Pauses hybrid backend sync during reset
- Resumes sync after completion
- Progress reporting every 500 memories

**Usage**:
```bash
# Reset all ONNX quality scores
python scripts/quality/reset_onnx_scores.py

# Example output:
# === Reset ONNX Quality Scores ===
#
# This will reset all memories with quality_provider='onnx_local'
# to the implicit default (quality_score=0.5).
#
# Found 3,755 memories to reset
#
# Pausing hybrid backend sync...
#
# Progress: 500/3755 (13.3%)
# Progress: 1000/3755 (26.6%)
# ...
# Progress: 3755/3755 (100%) ✅
#
# Resuming hybrid backend sync...
#
# === Complete ===
# Reset 3,755 quality scores to 0.5
# Time elapsed: 18s
```

**Implementation**:
```python
# Reset logic

def reset_onnx_scores():
    storage = get_storage()

    # Find all ONNX-scored memories
    memories = storage.search_all_memories()
    onnx_memories = [m for m in memories if m.quality_provider == 'onnx_local']

    # Pause sync
    if hasattr(storage, 'pause_sync'):
        storage.pause_sync()

    try:
        for i, memory in enumerate(onnx_memories):
            # Reset to implicit default
            storage.update_memory_metadata(
                memory.content_hash,
                {
                    'quality_score': 0.5,
                    'quality_provider': 'implicit',
                    'quality_calculated_at': None
                },
                preserve_timestamps=True  # Don't change created_at/updated_at
            )

            # Progress report
            if i % 500 == 0:
                print(f"Progress: {i}/{len(onnx_memories)} ({i/len(onnx_memories)*100:.1f}%)")

    finally:
        # Resume sync
        if hasattr(storage, 'resume_sync'):
            storage.resume_sync()
```

---

## Performance Optimization

### CPU Optimization

**Batch Processing**:
```python
# Process multiple memories in single batch (not yet implemented)
# Potential 3-5× speedup for bulk operations

queries = [generate_query(m) for m in memories]
contents = [m.content for m in memories]

# Batch inference
scores = onnx_ranker.evaluate_batch(queries, contents)  # TODO
```

**Current**: Sequential evaluation (16ms per memory)
**Potential**: Batch evaluation (~5ms per memory with batch size 32)

### GPU Acceleration

**NVIDIA CUDA**:
```bash
pip install onnxruntime-gpu

export MCP_QUALITY_LOCAL_DEVICE=cuda
# Auto-detected if CUDA available
```

**Performance**: 10-20ms per evaluation (2-8× faster than CPU)

**Apple Silicon (MPS)**:
```bash
# Built-in with onnxruntime
export MCP_QUALITY_LOCAL_DEVICE=mps
# Auto-detected on macOS with Apple Silicon
```

**Performance**: 10-15ms per evaluation (4-6× faster than CPU)

**DirectML (Windows AMD/Intel)**:
```bash
pip install onnxruntime-directml

export MCP_QUALITY_LOCAL_DEVICE=directml
```

**Performance**: 15-25ms per evaluation (3-5× faster than CPU)

### Memory Optimization

**Model Caching**:
- Model loaded once per process (lazy loading)
- ~100MB RAM when active
- Unloaded when idle >5 minutes (not yet implemented)

**Tokenizer Caching**:
- Tokenizer cached globally
- ~10MB RAM overhead

---

## Platform-Specific Configuration

### Windows

**DirectML (Recommended for AMD/Intel GPUs)**:
```bash
pip install onnxruntime-directml
set MCP_QUALITY_LOCAL_DEVICE=directml
```

**CUDA (NVIDIA GPUs)**:
```bash
pip install onnxruntime-gpu
set MCP_QUALITY_LOCAL_DEVICE=cuda
```

### macOS

**Apple Silicon (M1/M2/M3)**:
```bash
# MPS auto-detected
export MCP_QUALITY_LOCAL_DEVICE=auto  # Will use MPS
```

**Intel Macs**:
```bash
export MCP_QUALITY_LOCAL_DEVICE=cpu  # No GPU acceleration available
```

### Linux

**NVIDIA (CUDA)**:
```bash
pip install onnxruntime-gpu
export MCP_QUALITY_LOCAL_DEVICE=cuda
```

**AMD (ROCm)**:
```bash
pip install onnxruntime-rocm
export MCP_QUALITY_LOCAL_DEVICE=rocm
```

**CPU-Only**:
```bash
pip install onnxruntime  # Already included
export MCP_QUALITY_LOCAL_DEVICE=cpu
```

---

## Troubleshooting

### Model Export Fails

**Symptom**: "Failed to export ONNX model" error

**Fixes**:
1. Install required packages:
   ```bash
   pip install transformers torch onnx
   ```

2. Check HuggingFace connectivity:
   ```bash
   python -c "from transformers import AutoModelForSequenceClassification; \
     AutoModelForSequenceClassification.from_pretrained('cross-encoder/ms-marco-MiniLM-L-6-v2')"
   ```

3. Manual export:
   ```bash
   python scripts/quality/export_onnx_model.py  # If script exists
   ```

### GPU Not Detected

**Symptom**: Using CPUExecutionProvider despite having GPU

**Fixes**:
1. Verify GPU runtime installed:
   ```bash
   # NVIDIA
   pip show onnxruntime-gpu

   # DirectML
   pip show onnxruntime-directml

   # ROCm
   pip show onnxruntime-rocm
   ```

2. Check GPU availability:
   ```bash
   # NVIDIA
   nvidia-smi

   # AMD (Linux)
   rocm-smi

   # Apple Silicon
   system_profiler SPDisplaysDataType | grep "Chipset Model"
   ```

3. Force device:
   ```bash
   export MCP_QUALITY_LOCAL_DEVICE=cuda  # or mps, directml, rocm
   ```

### Scores Still Artificially High

**Symptom**: Average quality score >0.9 after v8.47.1 upgrade

**Cause**: Old scores not reset

**Fix**:
```bash
# Reset all ONNX scores
python scripts/quality/reset_onnx_scores.py

# Re-evaluate with fixed query generation
python scripts/quality/bulk_evaluate_onnx.py
```

### Slow Bulk Evaluation

**Symptom**: >30ms per memory evaluation

**Optimizations**:
1. Enable GPU acceleration (see platform-specific config)
2. Close other applications (free RAM/VRAM)
3. Use smaller batch sizes (reduce memory contention)
4. Check CPU/GPU temperature (thermal throttling?)

### Tokenization Errors

**Symptom**: "Token sequence too long" or truncation warnings

**Cause**: Memory content >512 tokens (BERT max sequence length)

**Fix**: Content automatically truncated to 512 tokens. No action needed.

```python
# Automatic truncation in tokenizer
tokens = tokenizer(
    query,
    memory.content,
    max_length=512,
    truncation='only_second',  # Truncate memory content, preserve query
    return_tensors='np'
)
```

---

## Related Documentation

- **[Memory Quality System Guide](14-Memory-Quality-System-Guide)** - Overview, configuration, usage examples
- **[Metadata Compression System](16-Metadata-Compression-System)** - CSV compression for quality metadata sync
- **[Quality + Hooks Integration](17-Quality-Hooks-Integration)** - Session-end quality evaluation triggers
- **[Hybrid Backend Guide](Hybrid_Setup_Configuration)** - Sync queue configuration, pause/resume

**External Resources**:
- [ms-marco-MiniLM-L-6-v2 on HuggingFace](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L-6-v2)
- [ONNX Runtime Documentation](https://onnxruntime.ai/docs/)
- [MS MARCO Dataset](https://microsoft.github.io/msmarco/)

---

## Changelog

**v8.47.1** (2025-12-07):
- Fixed ONNX self-match bug (query generation from tags/metadata)
- Added association pollution filter (948 system memories excluded)
- Enhanced bulk evaluation with sync monitoring
- Added wait_for_sync_completion() for reliable bulk operations
- Realistic quality distribution: 42.9% high, 3.2% medium, 53.9% low

**v8.45.3** (2025-12-06):
- Fixed ONNX model export (dynamic export from transformers)
- Added offline mode support (local_files_only=True)
- Fixed tokenizer loading (pretrained files vs broken archive)

**v8.45.0** (2025-12-05):
- Initial ONNX quality evaluator implementation
- Multi-tier provider system (local SLM as Tier 1)
- Cross-platform GPU acceleration support

---

**Need help?** Open an issue at https://github.com/doobidoo/mcp-memory-service/issues
