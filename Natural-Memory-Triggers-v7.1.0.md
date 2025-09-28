# Natural Memory Triggers v7.1.0 - Complete Guide

**Intelligent Memory Awareness for Claude Code** - Transform your development sessions with automatic memory retrieval that understands when you need context from your project history.

> **🚀 v7.1.4 Update**: All installation commands in this guide now use the new **unified Python installer** (`python install_hooks.py`) which replaced the legacy shell scripts. This provides enhanced cross-platform compatibility, intelligent configuration merging, and comprehensive safety features.

## Table of Contents
- [Overview](#overview)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Configuration](#configuration)
- [CLI Management](#cli-management)
- [Performance Profiles](#performance-profiles)
- [How It Works](#how-it-works)
- [Advanced Features](#advanced-features)
- [Troubleshooting](#troubleshooting)
- [Migration Guide](#migration-guide)
- [Examples](#examples)

## Overview

Natural Memory Triggers v7.1.0 represents a major evolution from basic memory hooks to an intelligent system that automatically detects when Claude should retrieve relevant memories from your development history.

### 🎯 **Key Benefits**

- **🧠 Intelligent Detection**: 85%+ accuracy in detecting memory-seeking patterns
- **⚡ Lightning Fast**: Multi-tier processing with sub-50ms instant analysis
- **🎮 Easy Management**: CLI controller for real-time configuration
- **🔄 Zero Interruption**: Dynamic installation without Claude Code restart
- **📊 Adaptive Learning**: System improves based on your usage patterns

### 🚀 **What's New in v7.1.0**

| Feature | Basic Memory Hooks | Natural Memory Triggers v7.1.0 |
|---------|-------------------|--------------------------------|
| **Trigger Detection** | Manual commands only | Automatic pattern recognition |
| **Performance** | Single-tier processing | Multi-tier (50ms/150ms/500ms) |
| **Configuration** | Static JSON editing | Dynamic CLI management |
| **Context Awareness** | Basic project detection | Git-integrated semantic analysis |
| **Learning** | Fixed behavior | Adaptive user preference learning |
| **Installation** | Manual setup required | Zero-restart dynamic loading |

## Quick Start

### 1. **Check If Already Installed**
```bash
# Check your Claude Code hooks directory
ls ~/.claude/hooks/core/mid-conversation.js
node ~/.claude/hooks/memory-mode-controller.js status
```

### 2. **Install Natural Memory Triggers**
```bash
# From the MCP Memory Service repository (v7.1.4+ Unified Installer)
cd mcp-memory-service/claude-hooks
python install_hooks.py --natural-triggers

# Or install everything including Natural Memory Triggers
python install_hooks.py --all
```

### 3. **Test Installation**
```bash
cd ~/.claude/hooks
node test-natural-triggers.js
node memory-mode-controller.js status
```

### 4. **Start Using**
Natural Memory Triggers automatically activate when you ask questions like:
- "What approach did we use for authentication?"
- "How did we handle error handling in this project?"
- "What were the main architectural decisions we made?"

## Installation

### Automatic Installation (Recommended)

The latest version includes an automated installer:

```bash
cd mcp-memory-service/claude-hooks
python install_hooks.py --natural-triggers
```

**What the installer does:**
1. ✅ Backs up existing hooks and configuration
2. ✅ Copies all Natural Memory Triggers components
3. ✅ Updates configuration with new sections
4. ✅ Runs comprehensive tests (18 tests)
5. ✅ Tests CLI controller functionality
6. ✅ Validates memory service connectivity

### Manual Installation

For advanced users who prefer manual control:

```bash
# 1. Create directory structure
mkdir -p ~/.claude/hooks/{core,utilities,tests}

# 2. Copy Natural Memory Triggers files
cp claude-hooks/core/mid-conversation.js ~/.claude/hooks/core/
cp claude-hooks/utilities/*.js ~/.claude/hooks/utilities/
cp claude-hooks/memory-mode-controller.js ~/.claude/hooks/
cp claude-hooks/test-natural-triggers.js ~/.claude/hooks/

# 3. Update configuration
cp claude-hooks/config.json ~/.claude/hooks/
# Edit ~/.claude/hooks/config.json with your settings

# 4. Test installation
cd ~/.claude/hooks
node test-natural-triggers.js
```

### Prerequisites

- ✅ Claude Code CLI installed and working (`claude --version`)
- ✅ Node.js 14+ (`node --version`)
- ✅ MCP Memory Service running (`curl -k https://localhost:8443/api/health`)
- ✅ Valid configuration in `~/.claude/hooks/config.json`

## Configuration

Natural Memory Triggers v7.1.0 uses an enhanced configuration format with new sections for intelligent trigger management.

### Core Configuration

Edit `~/.claude/hooks/config.json`:

```json
{
  "memoryService": {
    "endpoint": "https://localhost:8443",
    "apiKey": "your-api-key",
    "defaultTags": ["claude-code", "auto-generated"],
    "maxMemoriesPerSession": 8,
    "enableSessionConsolidation": true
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

### Configuration Options

#### Natural Triggers Settings

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `true` | Enable/disable Natural Memory Triggers |
| `triggerThreshold` | `0.6` | Sensitivity (0.0-1.0, higher = more selective) |
| `cooldownPeriod` | `30000` | Milliseconds between triggers |
| `maxMemoriesPerTrigger` | `5` | Maximum memories retrieved per trigger |

#### Performance Profiles

| Profile | Max Latency | Tiers | Use Case |
|---------|-------------|-------|----------|
| **speed_focused** | 100ms | Instant only | Quick coding sessions |
| **balanced** | 200ms | Instant + Fast | General development (recommended) |
| **memory_aware** | 500ms | All tiers | Complex projects, architectural work |
| **adaptive** | Dynamic | Auto-adjusting | Learns your preferences |

## CLI Management

Natural Memory Triggers v7.1.0 includes a comprehensive CLI controller for real-time management without editing configuration files.

### Status and Information

```bash
# Check current system status
node memory-mode-controller.js status

# List all available profiles
node memory-mode-controller.js profiles

# Show detailed performance metrics
node memory-mode-controller.js metrics
```

### Profile Management

```bash
# Switch to balanced profile (recommended)
node memory-mode-controller.js profile balanced

# Switch to speed-focused for quick sessions
node memory-mode-controller.js profile speed_focused

# Switch to memory-aware for maximum context
node memory-mode-controller.js profile memory_aware

# Enable adaptive learning profile
node memory-mode-controller.js profile adaptive
```

### Sensitivity Control

```bash
# Increase sensitivity (more triggers, more context)
node memory-mode-controller.js sensitivity 0.8

# Decrease sensitivity (fewer triggers, high-confidence only)
node memory-mode-controller.js sensitivity 0.4

# Reset to optimal default
node memory-mode-controller.js sensitivity 0.6
```

### System Management

```bash
# Enable Natural Memory Triggers
node memory-mode-controller.js enable

# Temporarily disable triggers
node memory-mode-controller.js disable

# Reset all settings to defaults
node memory-mode-controller.js reset

# Test trigger detection manually
node memory-mode-controller.js test "What did we decide about authentication?"
```

## Performance Profiles

Choose the right profile for your workflow:

### 🏃 **Speed Focused Profile**
```bash
node memory-mode-controller.js profile speed_focused
```
- **Latency**: < 100ms
- **Processing**: Instant tier only (pattern matching, cache checks)
- **Best For**: Quick coding sessions, pair programming, time-sensitive work
- **Trade-off**: Minimal memory awareness for maximum speed

### ⚖️ **Balanced Profile** (Recommended)
```bash
node memory-mode-controller.js profile balanced
```
- **Latency**: < 200ms
- **Processing**: Instant + Fast tiers (semantic analysis)
- **Best For**: General development work, most productive for daily use
- **Trade-off**: Good balance of speed and context awareness

### 🧠 **Memory Aware Profile**
```bash
node memory-mode-controller.js profile memory_aware
```
- **Latency**: < 500ms
- **Processing**: All tiers (deep semantic understanding)
- **Best For**: Complex projects, architectural decisions, research sessions
- **Trade-off**: Maximum context awareness, higher latency acceptable

### 🤖 **Adaptive Profile**
```bash
node memory-mode-controller.js profile adaptive
```
- **Latency**: Auto-adjusting based on usage patterns
- **Processing**: Dynamic tier selection based on user feedback
- **Best For**: Users who want the system to learn and optimize automatically
- **Trade-off**: Requires learning period but becomes highly personalized

## How It Works

### Multi-Tier Processing Architecture

Natural Memory Triggers uses a sophisticated three-tier analysis system:

#### 🚀 **Tier 1: Instant Analysis (< 50ms)**
```javascript
// Pattern matching and cache checks
- Detects explicit memory-seeking phrases
- Checks semantic cache for previous results
- Extracts obvious technical terms
- 85%+ accuracy for common patterns
```

#### ⚡ **Tier 2: Fast Analysis (< 150ms)**
```javascript
// Lightweight semantic processing
- Tokenizes and analyzes key phrases
- Calculates semantic shift from conversation history
- Detects question patterns and past work references
- Topic complexity assessment
```

#### 🧠 **Tier 3: Intensive Analysis (< 500ms)**
```javascript
// Deep semantic understanding
- Enhanced conversation context analysis
- Git repository integration
- Project relevance calculation
- Advanced trigger probability with context weighting
```

### Intelligent Trigger Detection

The system detects various patterns that indicate memory-seeking behavior:

#### High-Confidence Triggers (80%+)
- "What did we decide about..."
- "How did we implement..."
- "Remember when we..."
- "Similar to what we did..."
- "According to our previous..."

#### Medium-Confidence Triggers (60-80%)
- Questions about technical topics in your memory
- References to past development work
- Requests for implementation approaches
- Debugging similar issues

#### Context-Enhanced Triggers
- **Topic Shifts**: Conversation changes focus to new areas
- **Question Patterns**: Structural analysis of user queries
- **Git Integration**: Recent commit analysis for relevance
- **Project Context**: Current working directory and files

### Git-Aware Context Integration

Natural Memory Triggers analyzes your repository to enhance memory relevance:

```javascript
// Git context analysis
- Recent commit messages and file changes
- Development keywords extraction
- Changelog parsing for version context
- Branch and merge history analysis
```

This creates more relevant search queries:
- `"my-project recent authentication oauth implementation"`
- `"error-handling bugfix similar-patterns api-service"`
- `"architecture decisions database-migration v2.1.0"`

## Advanced Features

### Conversation Analytics

The system maintains sophisticated conversation awareness:

```javascript
// Session tracking
- Topic evolution during conversations
- Semantic similarity calculations
- Context window management (last 10 messages)
- Pattern learning for user preferences
```

### Memory Quality Scoring

Multi-factor relevance algorithm:

| Factor | Weight | Description |
|--------|--------|-------------|
| **Content Relevance** | 15% | Semantic similarity to current context |
| **Tag Relevance** | 35% | Project and topic-specific weighting |
| **Time Decay** | 25% | Recent memories weighted higher |
| **Content Quality** | 25% | Filters out low-value memories |

### Adaptive Learning

The system learns from your usage patterns:

```javascript
// User preference tracking
- Response time tolerance
- Trigger frequency preferences
- Topic area focus
- Session length and complexity patterns
```

### Cache Management

Intelligent caching for performance:

```javascript
// LRU cache with cleanup
- Semantic analysis results cached
- 50 most recent entries preserved
- Last-used timestamp tracking
- Automatic memory management
```

## Troubleshooting

### Common Issues

#### 1. **No Triggers Activating**

**Symptoms**: Natural Memory Triggers seem inactive

**Diagnosis**:
```bash
node memory-mode-controller.js status
# Check: Natural Triggers: enabled/disabled
# Check: Current Profile and sensitivity level
```

**Solutions**:
```bash
# Enable if disabled
node memory-mode-controller.js enable

# Lower sensitivity for more triggers
node memory-mode-controller.js sensitivity 0.4

# Switch to memory-aware profile
node memory-mode-controller.js profile memory_aware

# Test manually
node memory-mode-controller.js test "What did we decide about authentication?"
```

#### 2. **Too Many Triggers**

**Symptoms**: Excessive memory retrievals interrupting flow

**Solutions**:
```bash
# Increase sensitivity threshold (fewer triggers)
node memory-mode-controller.js sensitivity 0.8

# Switch to speed-focused profile
node memory-mode-controller.js profile speed_focused

# Increase cooldown period (edit config.json)
# "cooldownPeriod": 60000  // 1 minute
```

#### 3. **Performance Issues**

**Symptoms**: Slow response times, high latency

**Solutions**:
```bash
# Check current performance
node memory-mode-controller.js metrics

# Switch to faster profile
node memory-mode-controller.js profile speed_focused

# Check memory service health
curl -k https://localhost:8443/api/health

# Reduce max memories per trigger (edit config.json)
# "maxMemoriesPerTrigger": 3
```

#### 4. **CLI Controller Not Found**

**Symptoms**: `memory-mode-controller.js` command fails

**Solutions**:
```bash
# Check file exists
ls ~/.claude/hooks/memory-mode-controller.js

# Re-install Natural Memory Triggers
cd mcp-memory-service/claude-hooks
python install_hooks.py --natural-triggers

# Check Node.js is available
node --version
```

#### 5. **Configuration Errors**

**Symptoms**: JSON parsing errors, invalid configuration

**Solutions**:
```bash
# Validate JSON syntax
cat ~/.claude/hooks/config.json | node -e "console.log(JSON.parse(require('fs').readFileSync(0, 'utf8')))"

# Reset to defaults
node memory-mode-controller.js reset

# Restore from backup
cp ~/.claude/hooks/config.json.backup ~/.claude/hooks/config.json
```

### Debug Mode

Enable detailed logging for troubleshooting:

```bash
# Set debug environment variable
export CLAUDE_HOOKS_DEBUG=true

# Run CLI with verbose output
node memory-mode-controller.js status --verbose

# Test trigger detection with debug info
node memory-mode-controller.js test "debugging question" --debug
```

### Performance Analysis

Analyze system performance:

```bash
# Detailed performance metrics
node memory-mode-controller.js metrics

# Test specific tier performance
node -e "
const { TieredConversationMonitor } = require('./utilities/tiered-conversation-monitor');
const monitor = new TieredConversationMonitor();
monitor.analyzeMessage('test message').then(console.log);
"

# Memory service latency test
time curl -k https://localhost:8443/api/health
```

## Migration Guide

### From Basic Memory Hooks

If you're upgrading from basic memory hooks to Natural Memory Triggers v7.1.0:

#### 1. **Backup Current Setup**
```bash
# Backup existing configuration
cp ~/.claude/hooks/config.json ~/.claude/hooks/config.json.backup

# Backup existing hooks
cp -r ~/.claude/hooks ~/.claude/hooks.backup
```

#### 2. **Install Natural Memory Triggers**
```bash
cd mcp-memory-service/claude-hooks
python install_hooks.py --natural-triggers
```

#### 3. **Migrate Configuration**
The installer preserves your existing settings while adding new sections:

```json
{
  // Your existing settings preserved
  "memoryService": { /* unchanged */ },
  "projectDetection": { /* unchanged */ },

  // New sections added
  "naturalTriggers": {
    "enabled": true,
    "triggerThreshold": 0.6,
    "cooldownPeriod": 30000,
    "maxMemoriesPerTrigger": 5
  },
  "performance": {
    "defaultProfile": "balanced",
    // ... profile definitions
  }
}
```

#### 4. **Test and Optimize**
```bash
# Test the new system
node test-natural-triggers.js

# Start with balanced profile
node memory-mode-controller.js profile balanced

# Adjust sensitivity based on your preference
node memory-mode-controller.js sensitivity 0.6
```

### Configuration Compatibility

| Old Setting | New Equivalent | Notes |
|-------------|----------------|--------|
| Manual `/memory-recall` commands | Automatic trigger detection | Commands still work alongside triggers |
| `hooks.sessionStart.enabled` | `naturalTriggers.enabled` | Granular control over trigger system |
| Static performance | `performance.profiles` | Multiple profiles for different workflows |
| Manual configuration editing | CLI management | Real-time changes without restart |

## Examples

### Example 1: Architectural Decision Retrieval

**Scenario**: You're working on authentication and need to recall previous decisions.

**User Query**: "What approach did we decide to use for user authentication?"

**Natural Memory Triggers Action**:
1. **Instant Tier (40ms)**: Detects "what...decide" pattern → High confidence
2. **Cache Check**: No previous result for this query
3. **Memory Retrieval**: Searches for memories with tags: `["authentication", "decision", "user"]`
4. **Context Injection**: Provides relevant architectural decisions automatically

**Result**: Claude receives context about your previous OAuth 2.1 implementation decisions, JWT token management, and security considerations without you having to manually search.

### Example 2: Bug Pattern Recognition

**User Query**: "I'm getting a connection timeout error in the API service. How did we handle similar issues before?"

**Natural Memory Triggers Action**:
1. **Fast Tier (120ms)**: Analyzes "connection timeout", "API service", "similar issues"
2. **Git Context**: Checks recent commits for error handling patterns
3. **Semantic Search**: `"api-service connection timeout error handling retry logic"`
4. **Relevance Scoring**: Prioritizes recent bug fixes and error handling memories

**Result**: Automatically provides context about previous timeout handling, retry logic, circuit breaker patterns, and monitoring solutions.

### Example 3: Performance Optimization Context

**User Query**: "The database queries are slow. What optimizations have we tried?"

**Natural Memory Triggers Action**:
1. **Intensive Tier (350ms)**: Deep analysis of performance-related language
2. **Project Context**: Analyzes current project's database files and migrations
3. **Memory Scoring**: High weight for `["performance", "database", "optimization"]` tags
4. **Time Relevance**: Recent optimization attempts weighted higher

**Result**: Provides comprehensive context about indexing strategies, query optimization, caching implementations, and performance monitoring you've previously discussed.

### Example 4: CLI Management Workflow

**Daily Development Workflow**:

```bash
# Morning: Start with memory-aware profile for architecture work
node memory-mode-controller.js profile memory_aware
# Status: Natural Triggers enabled, 85% accuracy, 12 memories cached

# Afternoon: Switch to balanced for general development
node memory-mode-controller.js profile balanced
# Status: Faster response times, good context awareness

# Pair Programming: Use speed-focused profile
node memory-mode-controller.js profile speed_focused
# Status: Minimal interruption, pattern matching only

# End of day: Check effectiveness
node memory-mode-controller.js metrics
# Shows: 15 triggers, 89% user satisfaction, avg 145ms response
```

### Example 5: Git-Aware Context in Action

**Repository State**: Recent commits about "oauth implementation", "security review", "token expiration"

**User Query**: "How do we refresh expired tokens?"

**Natural Memory Triggers Analysis**:
1. **Git Integration**: Identifies recent work on oauth and tokens
2. **Enhanced Query**: `"oauth token refresh expiration security implementation"`
3. **Context Weighting**: Recent commit activity increases relevance scores
4. **Result**: Highly relevant memories about your specific token refresh implementation

**Delivered Context**:
- Your OAuth 2.1 token refresh implementation
- Security considerations you discussed
- Error handling for expired tokens
- Recent code review feedback about token management

---

**Natural Memory Triggers v7.1.0** transforms Claude Code into an intelligent development assistant that understands when you need context and provides it automatically, making your development sessions more productive and context-aware! 🚀