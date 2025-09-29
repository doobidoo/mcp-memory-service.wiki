# Claude Code v7.1.3+ Enhanced Memory Awareness Hooks

**Version**: 7.1.3+
**Last Updated**: 2024-09-28
**Status**: Latest Development Features
**Prerequisites**: mcp-memory-service v7.1.3+, Claude Code with hooks support

This guide covers the latest memory awareness hooks with **Natural Memory Triggers**, **Mid-conversation hooks**, and **Performance Profiles** introduced in v7.1.3. These features are ahead of the automated installers and require manual setup from the latest repository.

---

## 🆕 What's New in v7.1.3

### **Natural Memory Triggers**
- **Automatic Detection**: Intelligent pattern recognition for when memory retrieval would be helpful
- **Real-time Analysis**: Analyzes conversation context to trigger relevant memory injection
- **Performance-aware**: Configurable performance profiles balance latency vs. memory awareness

### **Mid-conversation Hooks**
- **Live Memory Injection**: Dynamic memory retrieval during ongoing conversations
- **Context-aware Updates**: Automatically inject relevant memories as topics evolve
- **Seamless Integration**: Works alongside existing session-start/end hooks

### **Performance Profiles**
- **speed_focused**: Minimal latency, basic memory awareness
- **balanced**: Moderate latency, smart memory triggers (default)
- **memory_aware**: Full memory awareness, accept higher latency
- **adaptive**: Auto-adjust based on performance and user preferences

### **Enhanced Architecture**
- **Dual Protocol Support**: MCP primary with HTTP API fallback
- **Tiered Processing**: Instant, fast, and intensive processing tiers
- **Adaptive Learning**: Pattern detector learns from conversation patterns
- **Git-aware Context**: Enhanced git analysis with commit context

---

## 🚀 Installation from Latest Repository

### Prerequisites
```bash
# Ensure you have the latest version
cd mcp-memory-service
git pull origin main
# Should show v7.1.3 or later
grep "version" pyproject.toml
```

### Step 1: Update Repository to Latest
```bash
# Pull the very latest changes
git pull origin main

# Verify you have v7.1.3+ features
ls claude-hooks/core/mid-conversation.js
ls claude-hooks/utilities/adaptive-pattern-detector.js
```

### Step 2: Backup Current Configuration
```bash
# Backup existing hooks configuration
cp ~/.claude/hooks/config.json ~/.claude/hooks/config.json.backup
```

### Step 3: Install Enhanced Configuration
```bash
# Copy enhanced configuration with v7.1.3 features
cp claude-hooks/config.json ~/.claude/hooks/config.json

# Update working directory path for your system
# Linux:
sed -i 's|/Users/hkr/Documents/GitHub/mcp-memory-service|'$(pwd)'|g' ~/.claude/hooks/config.json
# macOS:
sed -i '' 's|/Users/hkr/Documents/GitHub/mcp-memory-service|'$(pwd)'|g' ~/.claude/hooks/config.json
```

### Step 4: Install Enhanced Hook Files
```bash
# Copy enhanced core hooks
cp claude-hooks/core/session-start.js ~/.claude/hooks/core/
cp claude-hooks/core/mid-conversation.js ~/.claude/hooks/core/

# Copy new utilities
cp claude-hooks/utilities/adaptive-pattern-detector.js ~/.claude/hooks/utilities/
cp claude-hooks/utilities/tiered-conversation-monitor.js ~/.claude/hooks/utilities/
cp claude-hooks/utilities/performance-manager.js ~/.claude/hooks/utilities/
cp claude-hooks/utilities/mcp-client.js ~/.claude/hooks/utilities/
cp claude-hooks/utilities/memory-client.js ~/.claude/hooks/utilities/
```

### Step 5: Environment Configuration
```bash
# Update Cloudflare token if needed
echo "CLOUDFLARE_API_TOKEN=your-new-token" >> .env

# Export environment variables for immediate use
export MCP_MEMORY_STORAGE_BACKEND=cloudflare
export CLOUDFLARE_API_TOKEN="your-token"
export CLOUDFLARE_ACCOUNT_ID="your-account-id"
export CLOUDFLARE_D1_DATABASE_ID="your-d1-id"
export CLOUDFLARE_VECTORIZE_INDEX="mcp-memory-index"
```

---

## ⚙️ Configuration Guide

### Natural Triggers Configuration
```json
{
  "naturalTriggers": {
    "enabled": true,
    "triggerThreshold": 0.6,
    "cooldownPeriod": 30000,
    "maxMemoriesPerTrigger": 5
  }
}
```

**Parameters:**
- `enabled`: Enable/disable natural trigger detection
- `triggerThreshold`: Sensitivity (0.0-1.0, higher = more selective)
- `cooldownPeriod`: Minimum time between triggers (milliseconds)
- `maxMemoriesPerTrigger`: Maximum memories to retrieve per trigger

### Performance Profiles Configuration
```json
{
  "performance": {
    "defaultProfile": "balanced",
    "enableMonitoring": true,
    "autoAdjust": true,
    "profiles": {
      "speed_focused": {
        "maxLatency": 100,
        "enabledTiers": ["instant"],
        "backgroundProcessing": false,
        "description": "Fastest response, minimal memory awareness"
      },
      "balanced": {
        "maxLatency": 200,
        "enabledTiers": ["instant", "fast"],
        "backgroundProcessing": true,
        "description": "Moderate latency, smart memory triggers"
      },
      "memory_aware": {
        "maxLatency": 500,
        "enabledTiers": ["instant", "fast", "intensive"],
        "backgroundProcessing": true,
        "description": "Full memory awareness, accept higher latency"
      }
    }
  }
}
```

### Mid-conversation Hook Configuration
```json
{
  "hooks": {
    "midConversation": {
      "timeout": 8000,
      "priority": "high"
    }
  }
}
```

### Memory Service Dual Protocol
```json
{
  "memoryService": {
    "protocol": "auto",
    "preferredProtocol": "mcp",
    "fallbackEnabled": true,
    "http": {
      "endpoint": "https://localhost:8443",
      "apiKey": "your-api-key",
      "healthCheckTimeout": 3000
    },
    "mcp": {
      "serverCommand": ["uv", "run", "memory", "server", "-s", "cloudflare"],
      "serverWorkingDir": "/path/to/mcp-memory-service",
      "connectionTimeout": 5000,
      "toolCallTimeout": 10000
    }
  }
}
```

---

## 🧪 Testing & Verification

### Test Natural Triggers
```bash
cd ~/.claude/hooks
node test-natural-triggers.js
```

**Expected Output:**
```
🧪 Natural Memory Triggers - Comprehensive Test Suite
════════════════════════════════════════════════════════════

📂 Performance Management
────────────────────────────────────────
  ✅ Performance Manager Initialization (0ms)
  ✅ Timing Operations (51ms)
  ✅ Profile Switching (1ms)
  ✅ Adaptive Learning (0ms)

📊 Test Summary
══════════════════════════════════════════════════
Total Tests: 18
Passed: 18 ✅
Failed: 0
Success Rate: 100.0%
```

### Test MCP Connection
```bash
cd ~/.claude/hooks
node test-mcp-hook.js
```

**Expected Output:**
```
🔧 Testing MCP Memory Hook...
[36m🧠 Memory Hook[0m [2m→[0m Initializing session awareness...
[36m💾 Storage[0m [2m→[0m ☁️ [1mCloudflare Vector (Config)[0m
✅ Hook failed gracefully as expected when MCP server unavailable
```

### Verify Configuration
```bash
# Check configuration is valid JSON
cat ~/.claude/hooks/config.json | jq .naturalTriggers

# Verify hook files exist
ls -la ~/.claude/hooks/core/mid-conversation.js
ls -la ~/.claude/hooks/utilities/adaptive-pattern-detector.js

# Test memory service health
claude /memory-health
```

---

## 🎯 Usage Examples

### Automatic Natural Triggers
Natural triggers activate automatically during conversations. Look for these patterns in Claude Code:

**Trigger Patterns:**
- "What did we decide about..."
- "Show me previous implementations of..."
- "How did we handle this before..."
- "What was the architecture discussion..."

**Visual Indicators:**
```
[34m🎯 Natural Trigger[0m [2m→[0m [90mDetected memory-relevant pattern[0m
[34m📊 Memory Search[0m [2m→[0m [90mRetrieving 3 relevant memories[0m
```

### Performance Profile Switching
The system automatically adjusts performance based on context:

```
[Performance] Switched to profile: speed_focused (for quick queries)
[Performance] Switched to profile: memory_aware (for complex discussions)
```

### Git-aware Context
Enhanced git analysis provides commit context:
```
[36m📊 Git Analysis[0m [2m→[0m Analyzing repository context...
[36m📊 Git Context[0m [2m→[0m 10 commits, 3 changelog entries
```

---

## 🔧 Advanced Configuration

### Custom Performance Profile
```json
{
  "performance": {
    "profiles": {
      "custom_profile": {
        "maxLatency": 300,
        "enabledTiers": ["instant", "fast"],
        "backgroundProcessing": true,
        "degradeThreshold": 600,
        "description": "Custom profile for your workflow"
      }
    }
  }
}
```

### Pattern Detector Sensitivity
```json
{
  "patternDetector": {
    "sensitivity": 0.7,
    "adaptiveLearning": true,
    "learningRate": 0.05
  }
}
```

### Conversation Monitoring
```json
{
  "conversationMonitor": {
    "contextWindow": 10,
    "enableCaching": true,
    "maxCacheSize": 100
  }
}
```

---

## 🐛 Troubleshooting

### Natural Triggers Not Working
```bash
# Verify natural triggers are enabled
cat ~/.claude/hooks/config.json | jq .naturalTriggers.enabled

# Test pattern detector
cd ~/.claude/hooks
node -e "
const detector = require('./utilities/adaptive-pattern-detector');
console.log(detector.analyzeText('What did we decide about the API design?'));
"
```

### Mid-conversation Hook Not Loading
```bash
# Check hook file exists and is executable
ls -la ~/.claude/hooks/core/mid-conversation.js
chmod +x ~/.claude/hooks/core/mid-conversation.js

# Test hook manually
node ~/.claude/hooks/core/mid-conversation.js
```

### Performance Issues
```bash
# Switch to speed-focused profile
cat > ~/.claude/hooks/config.json << 'EOF'
{
  "performance": {
    "defaultProfile": "speed_focused"
  }
}
EOF

# Or disable natural triggers temporarily
jq '.naturalTriggers.enabled = false' ~/.claude/hooks/config.json > temp.json && mv temp.json ~/.claude/hooks/config.json
```

### Memory Service Connection Issues
```bash
# Test Cloudflare credentials
python scripts/validation/diagnose_backend_config.py

# Update API token
export CLOUDFLARE_API_TOKEN="your-new-token"
echo "CLOUDFLARE_API_TOKEN=your-new-token" > .env

# Test connection
claude /memory-health
```

---

## 🚀 Performance Optimization

### For Speed-Critical Workflows
```json
{
  "performance": {
    "defaultProfile": "speed_focused"
  },
  "naturalTriggers": {
    "triggerThreshold": 0.8,
    "cooldownPeriod": 60000
  }
}
```

### For Memory-Rich Workflows
```json
{
  "performance": {
    "defaultProfile": "memory_aware"
  },
  "naturalTriggers": {
    "triggerThreshold": 0.4,
    "maxMemoriesPerTrigger": 10
  }
}
```

### Adaptive Configuration
```json
{
  "performance": {
    "defaultProfile": "adaptive",
    "autoAdjust": true
  }
}
```

---

## 📈 Monitoring & Analytics

### Performance Monitoring
The system tracks performance metrics:
- Average trigger response time
- Memory retrieval success rates
- Profile switching frequency
- User satisfaction patterns

### Debug Logging
```bash
# Enable verbose logging
jq '.logging.level = "debug"' ~/.claude/hooks/config.json > temp.json && mv temp.json ~/.claude/hooks/config.json

# View hook logs
tail -f ~/.claude/hooks/claude-hooks.log
```

---

## 🔄 Migration from Older Versions

### From v6.x Memory Hooks
The v7.1.3 configuration is backward compatible but adds new features:

```bash
# Backup old config
cp ~/.claude/hooks/config.json ~/.claude/hooks/config.v6.backup

# Merge old settings with new features
# Manual: Copy your customizations to the new config.json
```

### Configuration Changes
- Added `naturalTriggers` section
- Added `performance.profiles` configuration
- Added `hooks.midConversation` settings
- Enhanced `memoryService` with dual protocol support

---

## 🤝 Contributing

To contribute improvements to the v7.1.3 hooks system:

1. **Test thoroughly** with the test suite
2. **Follow performance guidelines** (< 200ms for balanced profile)
3. **Document new features** in this wiki
4. **Maintain backward compatibility** where possible

### Development Testing
```bash
# Run full test suite
cd ~/.claude/hooks
node test-natural-triggers.js
node test-mcp-hook.js

# Test integration with Claude Code
claude --debug hooks
```

---

This enhanced setup transforms Claude Code into a truly memory-aware development assistant with intelligent, context-sensitive memory retrieval that adapts to your workflow patterns and performance preferences.