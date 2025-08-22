# Claude Code Hooks Installation & Testing Guide

## 🚀 Complete Setup Guide for Memory Awareness Hooks

This guide walks you through the complete installation and testing process for Claude Code Memory Awareness hooks, based on the built-in hooks system in the MCP Memory Service repository.

## 📋 Table of Contents
- [Prerequisites](#prerequisites)
- [Installation Process](#installation-process)
- [Testing Your Installation](#testing-your-installation)
- [Configuration](#configuration)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Components
1. **MCP Memory Service** running locally or remotely
   ```bash
   # Verify service is running
   curl -k https://localhost:8443/api/health
   # or your remote server:
   curl -k https://your-server:8443/api/health
   ```

2. **Claude Code CLI** installed
   ```bash
   # Verify Claude Code CLI
   claude --version
   which claude
   ```

3. **Node.js** (for testing hooks)
   ```bash
   # Verify Node.js
   node --version  # Should be v18+ 
   ```

---

## Installation Process

### Step 1: Navigate to Hooks Directory
```bash
cd /path/to/mcp-memory-service/claude-hooks
```

### Step 2: Run Installation Script
```bash
./install.sh
```

**Expected Output:**
```
🚀 Claude Code Memory Awareness Hooks Installation
=================================================

[INFO] Claude Code CLI found: /opt/homebrew/bin/claude
[INFO] Claude Code hooks directory exists: /Users/username/.claude-code/hooks
[INFO] Backing up existing hooks to: /Users/username/.claude-code/hooks-backup-TIMESTAMP
[INFO] Installing memory awareness hooks...
[INFO] ✅ Installed core hooks (session-start, session-end)
[INFO] ✅ Installed utility modules (project-detector, memory-scorer, context-formatter)
[INFO] ✅ Installed test suite
[INFO] ✅ Configuration file already exists - not overwriting
```

### What Gets Installed
The installation creates these files in `~/.claude-code/hooks/`:

**Core Hooks:**
- `core/session-start.js` - Automatic memory injection at session start
- `core/session-end.js` - Session consolidation and outcome storage

**Utility Modules:**
- `utilities/project-detector.js` - Multi-language project detection
- `utilities/memory-scorer.js` - Advanced relevance scoring algorithms
- `utilities/context-formatter.js` - Memory presentation formatting

**Configuration:**
- `config.json` - Hook settings and memory service endpoint
- `config.template.json` - Template for new configurations

**Testing:**
- `tests/integration-test.js` - Complete test suite
- `tests/phase2-integration-test.js` - Advanced testing
- Various test data files

---

## Testing Your Installation

### Automated Testing
The installation automatically runs integration tests. You should see:

```
🚀 Claude Code Memory Awareness - Integration Tests
Testing Phase 1 Implementation

🧪 Testing: Project Detection
✅ PASS: Project Detection

🧪 Testing: Memory Relevance Scoring
✅ PASS: Memory Relevance Scoring

🧪 Testing: Context Formatting
✅ PASS: Context Formatting

🧪 Testing: Session Start Hook Structure
✅ PASS: Session Start Hook Structure

🧪 Testing: Session End Hook Structure
✅ PASS: Session End Hook Structure

🧪 Testing: Configuration Loading
✅ PASS: Configuration Loading

🧪 Testing: File Structure Validation
✅ PASS: File Structure Validation

🧪 Testing: Mock Session Start Hook
✅ PASS: Mock Session Start Hook

🧪 Testing: Package Dependencies Check
✅ PASS: Package Dependencies Check

🧪 Testing: Memory Service Protocol Compatibility
✅ PASS: Memory Service Protocol Compatibility

============================================================
🎯 TEST SUMMARY
============================================================
Total Tests: 10
✅ Passed: 10
❌ Failed: 0
Success Rate: 100.0%
============================================================

🎉 ALL TESTS PASSED! Phase 1 implementation is ready.
```

### Manual Testing
```bash
# Navigate to hooks directory
cd ~/.claude-code/hooks

# Run tests manually
node tests/integration-test.js
```

---

## Configuration

### Basic Configuration
Edit `~/.claude-code/hooks/config.json`:

```json
{
  "memoryService": {
    "endpoint": "https://your-server:8443",
    "apiKey": "your-api-key",
    "maxMemoriesPerSession": 8
  },
  "projectDetection": {
    "gitRepository": true,
    "packageFiles": ["package.json", "pyproject.toml", "Cargo.toml"],
    "frameworkDetection": true,
    "confidenceThreshold": 0.3
  }
}
```

### Key Configuration Options

**Memory Service:**
- `endpoint`: Your MCP Memory Service URL
- `apiKey`: Authentication key for your memory service
- `maxMemoriesPerSession`: Maximum memories to inject per session (default: 8)

**Project Detection:**
- `gitRepository`: Enable git repository detection
- `packageFiles`: Files that indicate project types
- `confidenceThreshold`: Minimum confidence for project detection (0.0-1.0)

**Memory Scoring:**
- `timeDecay`: Weight for recency (default: 0.25)
- `tagRelevance`: Weight for tag matching (default: 0.35)
- `contentRelevance`: Weight for content similarity (default: 0.15)
- `conversationRelevance`: Weight for conversation context (default: 0.25)

---

## Verification Steps

### 1. File Structure Check
```bash
ls -la ~/.claude-code/hooks/
```
Should show:
- `core/` directory with session hooks
- `utilities/` directory with helper modules  
- `tests/` directory with test files
- `config.json` configuration file

### 2. Project Detection Test
```bash
cd your-project-directory
node ~/.claude-code/hooks/utilities/project-detector.js
```

Expected output:
```
[Project Detector] Analyzing directory: /path/to/your-project
[Project Detector] Project: your-project (Language), Confidence: XX.X%
```

### 3. Memory Service Connection
```bash
# Test memory service connection
curl -k -H "Authorization: Bearer your-api-key" \
     https://your-server:8443/api/health
```

### 4. Hook Integration Test
```bash
# Full integration test
cd ~/.claude-code/hooks
node tests/integration-test.js
```

---

## Troubleshooting

### Installation Issues

**Problem: Command not found**
```
-bash: ./install.sh: No such file or directory
```
**Solution:** Ensure you're in the correct directory:
```bash
cd /path/to/mcp-memory-service/claude-hooks
pwd  # Should show: .../mcp-memory-service/claude-hooks
```

**Problem: Permission denied**
```
-bash: ./install.sh: Permission denied
```
**Solution:** Make the script executable:
```bash
chmod +x install.sh
./install.sh
```

### Testing Issues

**Problem: Tests fail with connection errors**
```
[ERROR] Memory service not accessible
```
**Solution:** Check your memory service:
```bash
# Test connection
curl -k https://your-server:8443/api/health

# Check service status
systemctl status mcp-memory-service  # Linux
ps aux | grep memory-service         # Process check
```

**Problem: Project detection fails**
```
[Project Detector] Project: unknown (Unknown), Confidence: 0.0%
```
**Solution:** Ensure you're in a valid project directory:
```bash
# Test in a git repository
cd your-git-repo
node ~/.claude-code/hooks/utilities/project-detector.js

# Or create test files
touch package.json  # For Node.js projects
touch pyproject.toml  # For Python projects
```

### Configuration Issues

**Problem: Wrong endpoint in config**
```json
{
  "memoryService": {
    "endpoint": "https://localhost:8443",  // Wrong if using remote server
    "apiKey": "test-key-123"  // Wrong if using real API key
  }
}
```

**Solution:** Update configuration:
```bash
# Edit configuration
nano ~/.claude-code/hooks/config.json

# Test new configuration
node ~/.claude-code/hooks/tests/integration-test.js
```

---

## Success Indicators

When everything is working correctly, you should see:

1. **Installation Success:**
   - All files copied to `~/.claude-code/hooks/`
   - Integration tests pass with 100% success rate
   - No error messages during installation

2. **Project Detection Working:**
   - Project type correctly identified
   - Confidence score > 50% for clear project types
   - Relevant memories retrieved

3. **Memory Service Connection:**
   - Health endpoint returns success
   - API authentication works
   - Memory retrieval functions properly

4. **Hook Integration:**
   - Session start hook loads relevant memories
   - Memory scoring produces reasonable relevance scores
   - Context formatting generates clean, readable output

---

## Next Steps

Once installation is complete and verified:

1. **Start using Claude Code** - Hooks activate automatically
2. **Monitor memory injection** - Check that relevant context appears
3. **Store important decisions** - Use `claude /memory-store` for key insights
4. **Review session consolidation** - Check that session outcomes are captured

For advanced usage patterns and optimization, see:
- [Claude Code Memory Awareness Guide](Claude-Code-Memory-Awareness-Guide.md)
- [Integration Patterns](Integration-Patterns.md)
- [Best Practices](Best-Practices.md)

---

## Summary

The Claude Code Memory Awareness hooks system provides:
- ✅ **Automatic memory injection** at session start
- ✅ **Intelligent project detection** across multiple languages
- ✅ **Advanced memory scoring** with 4-factor relevance algorithm
- ✅ **Session consolidation** for continuous learning
- ✅ **Comprehensive testing** to ensure reliability

With this installation complete, Claude Code becomes a memory-aware development partner that maintains perfect context across all your coding sessions.