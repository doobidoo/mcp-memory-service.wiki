# MCP Memory Service - Complete Hybrid Setup Configuration

**Backend**: Hybrid (SQLite-vec + Cloudflare)
**Components**: Claude Code, Claude Desktop, Memory Hooks, HTTP Dashboard
**Multi-Machine**: ✅ Multiple machines pointing at the same Cloudflare D1 + Vectorize index will sync bidirectionally — this is the canonical multi-machine sync solution as of v6.13.7+.

---

## 🎯 Quick Overview

This configuration sets up **Hybrid Memory Service** across all four components:

1. ✅ **Claude Code MCP** - Fast local SQLite-vec with background Cloudflare sync
2. ✅ **Claude Desktop MCP** - Same hybrid configuration for consistency
3. ✅ **Memory Awareness Hooks** - Intelligent context injection for Claude Code
4. ✅ **HTTP Dashboard** - Web interface at https://localhost:8443

**Key Benefits:**
- 5 ms read/write performance (SQLite-vec speed)
- Background cloud sync every 5 minutes
- Bidirectional multi-machine memory synchronization
- Zero user-facing latency
- Zero database locks with auto-configured SQLite pragmas for concurrent access (v8.9.0+)

> **Need to provision Cloudflare resources first?** The D1 + Vectorize + API token setup steps are documented in [Cloudflare-Backup-Sync-Setup](./Cloudflare-Backup-Sync-Setup) (Steps 1–2). Skip the cron sync sections — hybrid mode handles sync automatically.

---

## 📋 Prerequisites

**Required Cloudflare Resources:**

```bash
# Install wrangler CLI
npm install -g wrangler

# Login and create resources
wrangler login
wrangler vectorize create mcp-memory-index --dimensions=768 --metric=cosine
wrangler d1 create mcp-memory-db

# Note the IDs from outputs
```

**Required Information to Replace:**

- `YOUR_CLOUDFLARE_API_TOKEN` - Get from: https://dash.cloudflare.com/profile/api-tokens

  > **IPv6 Warning:** If you use Client IP Address Filtering on your API token, you **must** include your IPv6 /64 network — not just IPv4! Python prefers IPv6 and will get `403 Forbidden` if only IPv4 is allowed. Safest option: disable IP filtering entirely. See [Troubleshooting](07-TROUBLESHOOTING) for details.
- `YOUR_CLOUDFLARE_ACCOUNT_ID` - Find in: Dashboard → Account ID (right sidebar)
- `YOUR_D1_DATABASE_ID` - From `wrangler d1 list` or creation output
- `YOUR_VECTORIZE_INDEX` - Default: `mcp-memory-index`
- `YOUR_USERNAME` - System username for paths
- `YOUR_PROJECT_PATH` - Full path to mcp-memory-service repository

---

## 1️⃣ Component 1: Claude Code MCP Configuration

### Step 1A: Create Project Environment File

**Location**: `YOUR_PROJECT_PATH/.env`

```bash
# ============================================================================
# MCP Memory Service - Hybrid Backend Configuration
# ============================================================================

# Storage Backend (HYBRID = SQLite-vec + Cloudflare sync)
MCP_MEMORY_STORAGE_BACKEND=hybrid

# ============================================================================
# CLOUDFLARE CONFIGURATION (Required for Hybrid)
# ============================================================================

CLOUDFLARE_API_TOKEN=YOUR_CLOUDFLARE_API_TOKEN
CLOUDFLARE_ACCOUNT_ID=YOUR_CLOUDFLARE_ACCOUNT_ID
CLOUDFLARE_D1_DATABASE_ID=YOUR_D1_DATABASE_ID
CLOUDFLARE_VECTORIZE_INDEX=mcp-memory-index

# Optional Cloudflare Settings
CLOUDFLARE_EMBEDDING_MODEL=@cf/baai/bge-base-en-v1.5
CLOUDFLARE_LARGE_CONTENT_THRESHOLD=1048576
CLOUDFLARE_MAX_RETRIES=3
CLOUDFLARE_BASE_DELAY=1.0

# ============================================================================
# HYBRID BACKEND CONFIGURATION
# ============================================================================

# SQLite Optimization (v8.9.0+ for concurrent access)
# Prevents "database is locked" errors when HTTP + MCP servers run together
MCP_MEMORY_SQLITE_PRAGMAS=busy_timeout=15000,cache_size=20000

# Sync Configuration
MCP_HYBRID_SYNC_INTERVAL=300          # Background sync every 5 minutes
MCP_HYBRID_BATCH_SIZE=50              # Sync 50 operations at a time
MCP_HYBRID_MAX_QUEUE_SIZE=1000        # Maximum pending operations
MCP_HYBRID_MAX_RETRIES=3              # Retry failed syncs 3 times
MCP_HYBRID_SYNC_ON_STARTUP=true       # Initial sync on server start

# Performance Tuning
MCP_HYBRID_ENABLE_HEALTH_CHECKS=true
MCP_HYBRID_HEALTH_CHECK_INTERVAL=60   # Health check every minute
MCP_HYBRID_FALLBACK_TO_PRIMARY=true   # Fallback to SQLite if Cloudflare fails
MCP_HYBRID_WARN_ON_SECONDARY_FAILURE=true

# Initial Sync Optimization (v7.5.4+)
MCP_HYBRID_MAX_EMPTY_BATCHES=20       # Stop after 20 batches without new syncs
MCP_HYBRID_MIN_CHECK_COUNT=1000       # Check at least 1000 memories before early stop

# ============================================================================
# HTTP DASHBOARD CONFIGURATION
# ============================================================================

# HTTP Server
MCP_HTTP_ENABLED=true
MCP_HTTP_PORT=8889
MCP_HTTP_HOST=0.0.0.0
MCP_CORS_ORIGINS=*

# HTTPS Server
MCP_HTTPS_ENABLED=true
MCP_HTTPS_PORT=8443
# MCP_SSL_CERT_FILE=/path/to/cert.pem    # Optional: custom SSL cert
# MCP_SSL_KEY_FILE=/path/to/key.pem      # Optional: custom SSL key

# API Authentication
MCP_API_KEY=VhOGAoUOE5_BMzu-phDORdyXHNMcDRBxvndK_Uop  # Generate new: openssl rand -base64 32

# Server-Sent Events (SSE)
MCP_SSE_HEARTBEAT=30                  # Heartbeat every 30 seconds

# OAuth 2.1 Configuration (Optional)
MCP_OAUTH_ENABLED=false               # Set to true for production OAuth
# MCP_OAUTH_ISSUER=https://localhost:8443  # External URL for reverse proxy
# MCP_OAUTH_ACCESS_TOKEN_EXPIRE_MINUTES=60
# MCP_ALLOW_ANONYMOUS_ACCESS=false

# ============================================================================
# STORAGE PATHS (Platform-Specific)
# ============================================================================

# macOS Paths
# MCP_MEMORY_BASE_DIR=/Users/YOUR_USERNAME/Library/Application Support/mcp-memory
# MCP_MEMORY_SQLITE_PATH=/Users/YOUR_USERNAME/Library/Application Support/mcp-memory/sqlite_vec.db
# MCP_MEMORY_BACKUPS_PATH=/Users/YOUR_USERNAME/Library/Application Support/mcp-memory/backups

# Windows Paths
# MCP_MEMORY_BASE_DIR=C:\Users\YOUR_USERNAME\AppData\Local\mcp-memory
# MCP_MEMORY_SQLITE_PATH=C:\Users\YOUR_USERNAME\AppData\Local\mcp-memory\sqlite_vec.db
# MCP_MEMORY_BACKUPS_PATH=C:\Users\YOUR_USERNAME\AppData\Local\mcp-memory\backups

# Linux Paths
# MCP_MEMORY_BASE_DIR=/home/YOUR_USERNAME/.local/share/mcp-memory
# MCP_MEMORY_SQLITE_PATH=/home/YOUR_USERNAME/.local/share/mcp-memory/sqlite_vec.db
# MCP_MEMORY_BACKUPS_PATH=/home/YOUR_USERNAME/.local/share/mcp-memory/backups

# ============================================================================
# CONTENT LENGTH LIMITS (v7.5.0+)
# ============================================================================

# Backend-specific content length limits
MCP_CLOUDFLARE_MAX_CONTENT_LENGTH=800      # Cloudflare BGE-base limit
MCP_SQLITEVEC_MAX_CONTENT_LENGTH=          # Leave empty for unlimited
MCP_HYBRID_MAX_CONTENT_LENGTH=800          # Match Cloudflare limit
MCP_ENABLE_AUTO_SPLIT=true                 # Auto-split oversized content
MCP_CONTENT_SPLIT_OVERLAP=50               # Character overlap in splits
MCP_CONTENT_PRESERVE_BOUNDARIES=true       # Respect sentence boundaries

# ============================================================================
# DOCUMENT INGESTION (v7.6.0+)
# ============================================================================

# Document chunking
MCP_DOCUMENT_CHUNK_SIZE=1000
MCP_DOCUMENT_CHUNK_OVERLAP=200

# Optional: LlamaParse API for enhanced PDF/DOCX parsing
# LLAMAPARSE_API_KEY=llx-your-api-key

# ============================================================================
# EMBEDDING MODEL
# ============================================================================

MCP_EMBEDDING_MODEL=all-MiniLM-L6-v2
# MCP_MEMORY_USE_ONNX=false              # Set true for ONNX embeddings (no PyTorch)

# ============================================================================
# LOGGING
# ============================================================================

LOG_LEVEL=INFO
```

### Step 1B: Configure Claude Code MCP Server

**Add memory server to Claude Code:**

```bash
# Navigate to project directory
cd YOUR_PROJECT_PATH

# Remove existing memory server (if any)
claude mcp remove memory

# Add memory server with hybrid backend
claude mcp add memory uv \
  --directory YOUR_PROJECT_PATH \
  -e MCP_MEMORY_STORAGE_BACKEND=hybrid \
  -e CLOUDFLARE_API_TOKEN=YOUR_CLOUDFLARE_API_TOKEN \
  -e CLOUDFLARE_ACCOUNT_ID=YOUR_CLOUDFLARE_ACCOUNT_ID \
  -e CLOUDFLARE_D1_DATABASE_ID=YOUR_D1_DATABASE_ID \
  -e CLOUDFLARE_VECTORIZE_INDEX=mcp-memory-index \
  -- run memory server
```

**Verify Configuration:**

```bash
# Check MCP servers
claude mcp list

# Should show:
# memory: uv run memory server - ✓ Connected
```

---

## 2️⃣ Component 2: Claude Desktop MCP Configuration

### Step 2A: Locate Claude Desktop Config

**Config File Locations:**

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

### Step 2B: Update Claude Desktop Config

**Edit the config file** (replace `YOUR_*` placeholders):

```json
{
  "mcpServers": {
    "memory": {
      "command": "uv",
      "args": [
        "--directory",
        "YOUR_PROJECT_PATH",
        "run",
        "memory",
        "server",
        "-s",
        "hybrid"
      ],
      "env": {
        "MCP_MEMORY_STORAGE_BACKEND": "hybrid",
        "CLOUDFLARE_API_TOKEN": "YOUR_CLOUDFLARE_API_TOKEN",
        "CLOUDFLARE_ACCOUNT_ID": "YOUR_CLOUDFLARE_ACCOUNT_ID",
        "CLOUDFLARE_D1_DATABASE_ID": "YOUR_D1_DATABASE_ID",
        "CLOUDFLARE_VECTORIZE_INDEX": "mcp-memory-index",

        "MCP_HYBRID_SYNC_INTERVAL": "300",
        "MCP_HYBRID_BATCH_SIZE": "50",
        "MCP_HYBRID_SYNC_ON_STARTUP": "true",

        "MCP_MEMORY_BACKUPS_PATH": "PLATFORM_SPECIFIC_BACKUP_PATH",
        "MCP_MEMORY_SQLITE_PATH": "PLATFORM_SPECIFIC_SQLITE_PATH"
      }
    }
  }
}
```

**Platform-Specific Paths:**

**macOS:**
```json
"MCP_MEMORY_BACKUPS_PATH": "/Users/YOUR_USERNAME/Library/Application Support/mcp-memory/backups",
"MCP_MEMORY_SQLITE_PATH": "/Users/YOUR_USERNAME/Library/Application Support/mcp-memory/sqlite_vec.db"
```

**Windows:**
```json
"MCP_MEMORY_BACKUPS_PATH": "C:\\Users\\YOUR_USERNAME\\AppData\\Local\\mcp-memory\\backups",
"MCP_MEMORY_SQLITE_PATH": "C:\\Users\\YOUR_USERNAME\\AppData\\Local\\mcp-memory\\sqlite_vec.db"
```

**Linux:**
```json
"MCP_MEMORY_BACKUPS_PATH": "/home/YOUR_USERNAME/.local/share/mcp-memory/backups",
"MCP_MEMORY_SQLITE_PATH": "/home/YOUR_USERNAME/.local/share/mcp-memory/sqlite_vec.db"
```

### Step 2C: Restart Claude Desktop

Close and restart Claude Desktop to load the new configuration.

---

## 3️⃣ Component 3: Memory Awareness Hooks Configuration

### Step 3A: Install Memory Hooks

```bash
# Clone hooks repository (if not already done)
cd ~/.claude
git clone https://github.com/doobidoo/claude-code-hooks.git hooks

# Or update existing hooks
cd ~/.claude/hooks
git pull
```

### Step 3B: Configure Memory Hooks

**Location**: `~/.claude/hooks/config.json`

```json
{
  "memoryService": {
    "protocol": "auto",
    "preferredProtocol": "http",
    "fallbackEnabled": true,
    "http": {
      "endpoint": "http://127.0.0.1:8889",
      "apiKey": "VhOGAoUOE5_BMzu-phDORdyXHNMcDRBxvndK_Uop",
      "healthCheckTimeout": 3000,
      "useDetailedHealthCheck": true
    },
    "mcp": {
      "serverCommand": [
        "uv",
        "run",
        "memory",
        "server",
        "-s",
        "hybrid"
      ],
      "serverWorkingDir": "YOUR_PROJECT_PATH",
      "connectionTimeout": 2000,
      "toolCallTimeout": 3000
    },
    "defaultTags": [
      "claude-code",
      "auto-generated"
    ],
    "maxMemoriesPerSession": 8,
    "enableSessionConsolidation": true,
    "injectAfterCompacting": false,
    "recentFirstMode": true,
    "recentMemoryRatio": 0.6,
    "recentTimeWindow": "last-month",
    "fallbackTimeWindow": "last-3-months",
    "showStorageSource": true,
    "sourceDisplayMode": "brief"
  },
  "projectDetection": {
    "gitRepository": true,
    "packageFiles": [
      "package.json",
      "pyproject.toml",
      "Cargo.toml",
      "go.mod",
      "pom.xml"
    ],
    "frameworkDetection": true,
    "languageDetection": true,
    "confidenceThreshold": 0.3
  },
  "memoryScoring": {
    "weights": {
      "timeDecay": 0.40,
      "tagRelevance": 0.25,
      "contentRelevance": 0.15,
      "contentQuality": 0.20,
      "conversationRelevance": 0.25
    },
    "minRelevanceScore": 0.4,
    "timeDecayRate": 0.05,
    "enableConversationContext": true
  },
  "contextFormatting": {
    "includeProjectSummary": true,
    "includeRelevanceScores": false,
    "groupByCategory": true,
    "maxContentLength": 500,
    "maxContentLengthCLI": 400,
    "maxContentLengthCategorized": 350,
    "includeTimestamps": true,
    "truncationMode": "smart"
  },
  "sessionAnalysis": {
    "extractTopics": true,
    "extractDecisions": true,
    "extractInsights": true,
    "extractCodeChanges": true,
    "extractNextSteps": true,
    "minSessionLength": 100,
    "minConfidence": 0.1
  },
  "hooks": {
    "sessionStart": {
      "enabled": true,
      "timeout": 10000,
      "priority": "high"
    },
    "midConversation": {
      "timeout": 8000,
      "priority": "high"
    },
    "sessionEnd": {
      "enabled": true,
      "timeout": 15000,
      "priority": "normal"
    },
    "topicChange": {
      "enabled": false,
      "timeout": 5000,
      "priority": "low"
    }
  },
  "gitAnalysis": {
    "enabled": true,
    "commitLookback": 14,
    "maxCommits": 20,
    "includeChangelog": true,
    "maxGitMemories": 3,
    "gitContextWeight": 1.8
  },
  "output": {
    "verbose": true,
    "showMemoryDetails": true,
    "showProjectDetails": true,
    "showScoringDetails": false,
    "showRecencyInfo": true,
    "showPhaseDetails": true,
    "showGitAnalysis": true,
    "cleanMode": false
  },
  "naturalTriggers": {
    "enabled": true,
    "triggerThreshold": 0.6,
    "cooldownPeriod": 30000,
    "maxMemoriesPerTrigger": 5
  },
  "performance": {
    "defaultProfile": "balanced",
    "enableMonitoring": true,
    "autoAdjust": true,
    "profiles": {
      "speed_focused": {
        "maxLatency": 100,
        "enabledTiers": [
          "instant"
        ],
        "backgroundProcessing": false,
        "degradeThreshold": 200,
        "description": "Fastest response, minimal memory awareness"
      },
      "balanced": {
        "maxLatency": 200,
        "enabledTiers": [
          "instant",
          "fast"
        ],
        "backgroundProcessing": true,
        "degradeThreshold": 400,
        "description": "Moderate latency, smart memory triggers"
      },
      "memory_aware": {
        "maxLatency": 500,
        "enabledTiers": [
          "instant",
          "fast",
          "intensive"
        ],
        "backgroundProcessing": true,
        "degradeThreshold": 1000,
        "description": "Full memory awareness, accept higher latency"
      },
      "adaptive": {
        "autoAdjust": true,
        "degradeThreshold": 800,
        "backgroundProcessing": true,
        "description": "Auto-adjust based on performance and user preferences"
      }
    }
  },
  "conversationMonitor": {
    "contextWindow": 10,
    "enableCaching": true,
    "maxCacheSize": 100
  },
  "patternDetector": {
    "sensitivity": 0.7,
    "adaptiveLearning": true,
    "learningRate": 0.05
  },
  "logging": {
    "level": "debug",
    "enableDebug": true,
    "logToFile": true,
    "logFilePath": "./claude-hooks.log"
  }
}
```

### Step 3C: Update Claude Code Settings

**Location**: `~/.claude/settings.json`

**Add hooks configuration:**

```json
{
  "hooks": {
    "user-prompt-submit": "~/.claude/hooks/user-prompt-submit.js",
    "session-start": "~/.claude/hooks/session-start.js",
    "session-end": "~/.claude/hooks/session-end.js"
  }
}
```

---

## 4️⃣ Component 4: HTTP Dashboard Configuration

### Step 4A: Start HTTP Server

**Manual Start:**

```bash
cd YOUR_PROJECT_PATH
uv run memory server -s hybrid --http
```

**Or use the service manager (Linux/macOS):**

```bash
# Start with hybrid backend
scripts/service/memory_service_manager.sh start-hybrid

# Check status
scripts/service/memory_service_manager.sh status
```

### Step 4B: Access Dashboard

**HTTP (Development):**
- URL: http://127.0.0.1:8889/
- API Key: `VhOGAoUOE5_BMzu-phDORdyXHNMcDRBxvndK_Uop`

**HTTPS (Production):**
- URL: https://localhost:8443/
- Self-signed certificate (browser will warn - accept to proceed)

### Step 4C: API Endpoints

**Health Check:**
```bash
curl http://127.0.0.1:8889/api/health
```

**Semantic Search:**
```bash
curl -X POST http://127.0.0.1:8889/api/search \
  -H "Content-Type: application/json" \
  -H "X-API-Key: VhOGAoUOE5_BMzu-phDORdyXHNMcDRBxvndK_Uop" \
  -d '{"query": "your search query", "limit": 10}'
```

**Tag Search:**
```bash
curl -X POST http://127.0.0.1:8889/api/search/by-tag \
  -H "Content-Type: application/json" \
  -H "X-API-Key: VhOGAoUOE5_BMzu-phDORdyXHNMcDRBxvndK_Uop" \
  -d '{"tags": ["important", "reference"], "limit": 10}'
```

**Time-Based Search:**
```bash
curl -X POST http://127.0.0.1:8889/api/search/by-time \
  -H "Content-Type: application/json" \
  -H "X-API-Key: VhOGAoUOE5_BMzu-phDORdyXHNMcDRBxvndK_Uop" \
  -d '{"query": "last week", "n_results": 10}'
```

**Server-Sent Events (Real-time Updates):**
```bash
curl -N http://127.0.0.1:8889/api/events \
  -H "X-API-Key: VhOGAoUOE5_BMzu-phDORdyXHNMcDRBxvndK_Uop"
```

---

## ✅ Validation & Testing

### 1. Validate Claude Code MCP

```bash
# List MCP servers
claude mcp list

# Test memory storage
claude
> /memory store "Test memory from Claude Code"

# Test memory retrieval
> /memory recall "test memory"

# Check health
> /memory health
```

**Expected Health Check Output:**
```json
{
  "status": "healthy",
  "backend": "hybrid",
  "storage_type": "HybridStorage",
  "primary_backend": "sqlite-vec",
  "secondary_backend": "cloudflare",
  "sync_status": "active",
  "total_memories": 1000
}
```

### 2. Validate Claude Desktop

1. Open Claude Desktop
2. Start new conversation
3. Ask: "Check memory health"
4. Verify response shows `backend: hybrid`

### 3. Validate Memory Hooks

**Check hook initialization:**

```bash
cd ~/.claude/hooks
node test-natural-triggers.js
```

**Expected Output:**
```
🧠 Memory Hook → Initializing session awareness...
📂 Project Detector → Analyzing mcp-memory-service
🔗 Connection → Using HTTP protocol
💾 Storage → 🪶 sqlite-vec (Connected) • 1310 memories
✅ Memory Hook → Context injected (8 memories)
```

### 4. Validate HTTP Dashboard

**Test health endpoint:**
```bash
curl http://127.0.0.1:8889/api/health
```

**Expected Response:**
```json
{
  "status": "healthy",
  "version": "8.4.0",
  "backend": "hybrid",
  "storage_type": "HybridStorage",
  "total_memories": 1000,
  "uptime": "15m"
}
```

**Access web dashboard:**
1. Open browser: http://127.0.0.1:8889/
2. Verify dashboard loads
3. Test search functionality
4. Check memory statistics

---

## 🔧 Troubleshooting

### Issue 1: "Backend shows sqlite-vec instead of hybrid"

**Cause**: Environment variables not loaded properly

**Solution**:
```bash
# Verify .env file exists
cat YOUR_PROJECT_PATH/.env | grep MCP_MEMORY_STORAGE_BACKEND

# Should show: MCP_MEMORY_STORAGE_BACKEND=hybrid

# Restart services
claude mcp remove memory
claude mcp add memory uv --directory YOUR_PROJECT_PATH -e MCP_MEMORY_STORAGE_BACKEND=hybrid ...
```

### Issue 2: "Cloudflare connection failed"

**Cause**: Invalid credentials or network issue

**Solution**:
```bash
# Test Cloudflare API token
curl -X GET "https://api.cloudflare.com/client/v4/user/tokens/verify" \
  -H "Authorization: Bearer YOUR_CLOUDFLARE_API_TOKEN"

# Should return: { "success": true, ... }

# Test Vectorize index access
curl -X GET "https://api.cloudflare.com/client/v4/accounts/YOUR_CLOUDFLARE_ACCOUNT_ID/vectorize/v2/indexes/mcp-memory-index" \
  -H "Authorization: Bearer YOUR_CLOUDFLARE_API_TOKEN"
```

### Issue 3: "Memory hooks not injecting context"

**Cause**: HTTP server not running or wrong endpoint

**Solution**:
```bash
# Check if HTTP server is running
curl http://127.0.0.1:8889/api/health

# If not running, start server
cd YOUR_PROJECT_PATH
uv run memory server -s hybrid --http

# Verify hooks config has correct endpoint
cat ~/.claude/hooks/config.json | grep endpoint
# Should show: "endpoint": "http://127.0.0.1:8889"
```

### Issue 4: "Different memory counts between environments"

**Cause**: Environments using different backends

**Solution**:
```bash
# Check backend in each environment
# Claude Code:
claude
> /memory health

# Claude Desktop: Ask "Check memory health"

# Both should show:
# - backend: hybrid
# - storage_type: HybridStorage
# - Same memory count

# If different, verify both use same Cloudflare credentials
```

### Issue 5: "Sync not working in hybrid mode"

**Cause**: Cloudflare credentials missing or sync disabled

**Solution**:
```bash
# Check sync status
curl http://127.0.0.1:8889/api/health | grep sync_status

# Should show: "sync_status": "active"

# If not active, check logs
tail -f ~/Library/Logs/Claude/mcp-server-memory.log

# Verify environment variables
echo $CLOUDFLARE_API_TOKEN
echo $CLOUDFLARE_ACCOUNT_ID
echo $CLOUDFLARE_D1_DATABASE_ID
echo $CLOUDFLARE_VECTORIZE_INDEX
```

---

## 📚 Additional Resources

**Documentation:**
- Wiki: https://github.com/doobidoo/mcp-memory-service/wiki
- Troubleshooting: https://github.com/doobidoo/mcp-memory-service/wiki/07-TROUBLESHOOTING
- API Reference: http://127.0.0.1:8889/api/docs (when server running)

**Configuration Scripts:**
- Installation: `python scripts/installation/install.py --storage-backend hybrid`
- Validation: `python scripts/validation/validate_configuration_complete.py`
- Backend Diagnosis: `python scripts/validation/diagnose_backend_config.py`

**Sync Utilities:**
- Check sync: `python scripts/sync/sync_memory_backends.py --status`
- Manual sync: `python scripts/sync/sync_memory_backends.py --dry-run`
- Backup to Cloudflare: `python scripts/sync/claude_sync_commands.py backup`
- Restore from SQLite: `python scripts/sync/claude_sync_commands.py restore`

**Service Management (Linux/macOS):**
```bash
scripts/service/memory_service_manager.sh status
scripts/service/memory_service_manager.sh start-hybrid
scripts/service/memory_service_manager.sh stop
scripts/service/memory_service_manager.sh restart
```

---

## 🎯 Success Criteria

All components configured correctly when:

✅ **Claude Code**: `/memory health` shows `backend: hybrid`, `storage_type: HybridStorage`
✅ **Claude Desktop**: Health check shows same backend and memory count as Claude Code
✅ **Memory Hooks**: Session start shows "💾 Storage → 🪶 sqlite-vec (Connected)"
✅ **HTTP Dashboard**: http://127.0.0.1:8889/ loads and shows hybrid configuration
✅ **Sync Active**: Both SQLite-vec and Cloudflare show same memory count (±50 during sync)

**Performance Expectations:**
- Read operations: <5ms (SQLite-vec)
- Write operations: <5ms user-facing (background sync to Cloudflare)
- Sync interval: Every 5 minutes (configurable)
- Memory availability: Immediate from SQLite-vec, background sync to cloud

---

## 📝 Configuration Summary

**Cloudflare Credentials Needed:**
1. API Token: `YOUR_CLOUDFLARE_API_TOKEN`
2. Account ID: `YOUR_CLOUDFLARE_ACCOUNT_ID`
3. D1 Database ID: `YOUR_D1_DATABASE_ID`
4. Vectorize Index: `mcp-memory-index`

**File Locations to Update:**
1. `YOUR_PROJECT_PATH/.env` - Project environment
2. Claude Desktop config (platform-specific path)
3. `~/.claude/hooks/config.json` - Memory hooks
4. `~/.claude/settings.json` - Claude Code settings

**Replace These Placeholders:**
- `YOUR_CLOUDFLARE_API_TOKEN` → Actual Cloudflare API token
- `YOUR_CLOUDFLARE_ACCOUNT_ID` → Actual Cloudflare account ID
- `YOUR_D1_DATABASE_ID` → Actual D1 database ID
- `YOUR_USERNAME` → System username
- `YOUR_PROJECT_PATH` → Full path to mcp-memory-service repository
- `PLATFORM_SPECIFIC_*_PATH` → Platform-specific paths (see sections above)

---

**End of Configuration Guide**

This configuration has been tested and validated on:
- macOS (Darwin 23.4.0)
- Python 3.10+
- Node.js 18+
- MCP Memory Service v8.4.0

For questions or issues, visit: https://github.com/doobidoo/mcp-memory-service/issues
