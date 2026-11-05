# Development Reference

Current setup note (v12.6.0, 2026-11-05). Python 3.11+ is required. [Development and current MCP tool names](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/MIGRATION.md) is maintained in the repository. Version-labelled examples and benchmarks below describe their original releases. Deprecated MCP tool aliases were removed in v11; use the [migration mapping](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/MIGRATION.md) for older examples.

Comprehensive reference for developers using MCP Memory Service with Claude Code and other development tools.

## Table of Contents
- [Claude Code Integration](#claude-code-integration)
- [Memory Awareness Hooks](#memory-awareness-hooks)
- [Development Patterns](#development-patterns)
- [API Reference](#api-reference)
- [Debugging & Troubleshooting](#debugging--troubleshooting)

## Claude Code Integration

### Quick Start Setup

#### Prerequisites Checklist
```bash
✅ MCP Memory Service running (local/remote)
✅ Claude Code CLI installed
✅ Hook system downloaded and configured
✅ Memory service API key configured
```

#### Basic Configuration
```json
// claude-hooks/config.json
{
  "memoryService": {
    "endpoint": "https://localhost:8443",
    "apiKey": "your-secure-key",
    "defaultTags": ["claude-code", "auto-generated"],
    "maxMemoriesPerSession": 8,
    "enableSessionConsolidation": true
  },
  "projectDetection": {
    "gitRepository": true,
    "packageFiles": ["package.json", "pyproject.toml", "Cargo.toml"],
    "frameworkDetection": true,
    "languageDetection": true,
    "confidenceThreshold": 0.3
  }
}
```

#### Installation Process
1. **Download Hooks System**:
   ```bash
   git clone https://github.com/doobidoo/mcp-memory-service.git
   cd mcp-memory-service/claude-hooks
   ```

2. **Configure Settings**:
   ```bash
   cp config.template.json config.json
   # Edit config.json with your settings
   ```

3. **Test Installation**:
   ```bash
   node test-hooks.js
   # Should show: "Hook system initialized successfully"
   ```

### Memory Awareness System

#### Two-Phase Intelligence

**Phase 1: Session Memory Injection**
- Automatic project detection when Claude Code starts
- Memory scoring and ranking (4-factor algorithm)
- Top 8 relevant memories injected as context
- Session outcomes captured automatically

**Phase 2: Dynamic Context Updates** *(Advanced)*
- Real-time conversation analysis
- Automatic memory updates during sessions
- Cross-session intelligence and pattern recognition
- Proactive context loading based on topics

#### Memory Scoring Algorithm
```javascript
const scoringWeights = {
    timeDecay: 0.25,        // Recent memories weighted higher
    tagRelevance: 0.35,     // Project/language tag matches
    contentRelevance: 0.15, // Semantic content similarity
    conversationRelevance: 0.25 // Context from ongoing conversation
};
```

### Development Workflow Optimization

#### Daily Patterns

**Morning Session Start**:
1. Claude Code auto-detects project context
2. Loads 8 most relevant memories from previous work
3. Provides immediate context about recent decisions/issues
4. Ready to continue exactly where you left off

**During Development**:
1. Store decisions: "Remember that we use JWT with 24-hour expiration for auth"
2. Document solutions: "The CORS issue was fixed by adding credentials: true"
3. Track progress: "Completed user authentication module, next is email verification"

**Session End**:
1. Automatic session summary creation
2. Key outcomes stored as searchable memories
3. Decision points and next steps captured
4. Context preserved for future sessions

#### Advanced Usage Patterns

**Project Onboarding**:
```bash
# Store architecture decisions
"Remember: We use PostgreSQL for main DB, Redis for caching, and S3 for file storage"

# Document conventions
"Code style: ESLint + Prettier, React functional components with hooks, TypeScript strict mode"

# Track dependencies
"Key dependencies: React 18, Express 4.18, PostgreSQL 14, Jest for testing"
```

**Bug Investigation**:
```bash
# Document investigation process
"Bug in user registration: Email validation fails for .io domains due to regex pattern"

# Store solutions
"Fixed by updating email regex to include all valid TLD formats: /^[^\s@]+@[^\s@]+\.[^\s@]+$/"

# Prevent regression
"Added test cases for .io, .co.uk, and .museum domains to prevent future email validation issues"
```

**Feature Development**:
```bash
# Planning
"Feature: Real-time notifications using WebSocket, fallback to polling for older browsers"

# Implementation notes
"WebSocket connection established in useWebSocket hook, handles reconnection and heartbeat"

# Testing strategy
"Test plan: Unit tests for hooks, integration tests for WebSocket connection, E2E for notifications"
```

## Memory Awareness Hooks

### Hook Configuration

#### Basic Hook Setup
```json
{
  "hooks": {
    "sessionStart": {
      "enabled": true,
      "timeout": 10000,
      "priority": "high"
    },
    "sessionEnd": {
      "enabled": true, 
      "timeout": 15000,
      "priority": "normal"
    },
    "topicChange": {
      "enabled": true,
      "timeout": 5000,
      "priority": "low",
      "minSignificanceScore": 0.3
    }
  }
}
```

#### Advanced Features
```json
{
  "conversationAnalysis": {
    "enableTopicDetection": true,
    "enableEntityExtraction": true,
    "enableIntentDetection": true,
    "minTopicConfidence": 0.3,
    "maxTopicsPerAnalysis": 10
  },
  "crossSessionIntelligence": {
    "enabled": true,
    "maxPreviousSessions": 3,
    "maxDaysBack": 7,
    "enableRecurringTopicDetection": true
  }
}
```

### Testing Your Installation

#### Verification Steps
```bash
# 1. Test hook system
node test-hooks.js

# 2. Test memory service connection
curl -k https://localhost:8443/api/health

# 3. Test Claude Code integration
claude --version
```

#### Expected Behavior
1. **Session Start**: Context automatically loaded
2. **During Session**: Relevant memories accessible
3. **Session End**: Outcomes automatically stored
4. **Next Session**: Previous context restored

### Debugging & Troubleshooting

#### Common Issues

**Hook System Not Loading**:
```bash
# Check configuration
cat claude-hooks/config.json | jq .

# Check permissions
ls -la claude-hooks/

# Test connection
curl -k https://localhost:8443/api/health
```

**Memory Service Connection Failed**:
```bash
# Check service status
systemctl status mcp-memory-service

# Check port availability
netstat -tlnp | grep 8443

# Check API key
echo $MCP_API_KEY
```

**Context Not Loading**:
```bash
# Check project detection
node -e "console.log(require('./claude-hooks/project-detection.js').detectProject('.'))"

# Check memory count
curl -k "https://localhost:8443/api/memories/count"

# Enable debug logging
export MCP_LOG_LEVEL=debug
```

#### Debug Configuration
```json
{
  "logging": {
    "level": "debug",
    "enableDebug": true,
    "logToFile": true,
    "logFilePath": "./claude-hooks.log"
  }
}
```

## Development Patterns

### Common Commands

#### Memory Management
```bash
# Store important decision
"Remember that we decided to use React Query for data fetching instead of Redux"

# Store technical solution
"The infinite scroll issue was fixed by implementing virtual scrolling with react-window"

# Store configuration
"Production config: Database pool size 20, Redis TTL 3600, CDN cache 24h"
```

#### Information Retrieval
```bash
# Recent context
"What did we discuss about authentication yesterday?"

# Technical details
"How did we implement caching in this project?"

# Project decisions
"What framework choices did we make for this project?"
```

### Integration Patterns

#### Git Integration
```bash
# Store commit summaries
git log -1 --pretty=format:"Commit: %s | Author: %an | Files: $(git diff-tree --no-commit-id --name-only -r %H | tr '\n' ', ')"
```

#### Testing Integration
```javascript
// Store test results
const testResults = await runTests();
await storeMemory(`Test run: ${testResults.passed}/${testResults.total} passed, Coverage: ${testResults.coverage}%`);
```

#### Deployment Integration
```bash
# Store deployment info
echo "Deployed v${VERSION} to production at $(date), commit: $COMMIT_SHA" | memory-store --tags "deployment,production"
```

## API Reference

### Memory Storage
```javascript
// Store memory with tags
await memoryService.store({
  content: "Your memory content here",
  tags: ["tag1", "tag2", "tag3"],
  metadata: {
    source: "manual",
    priority: "high"
  }
});
```

### Memory Retrieval
```javascript
// Search memories
const results = await memoryService.search("authentication JWT");

// Get by tags
const tagged = await memoryService.searchByTags(["python", "error"]);

// Time-based recall
const recent = await memoryService.recall("last week");
```

### Session Management
```javascript
// Get session history
const sessions = await getSessionHistory(projectId, limit=10);

// Get conversation threads
const threads = await getConversationThreads(projectId);

// Session statistics
const stats = await getSessionStats(projectId);
```

## Best Practices

### Memory Content Guidelines
- **Be specific**: Include exact error messages, file names, line numbers
- **Add context**: Explain why decisions were made, not just what was done
- **Use consistent tagging**: Establish project-specific tag conventions
- **Include timestamps**: For time-sensitive decisions and bug fixes

### Hook Configuration
- **Start simple**: Enable basic session hooks first
- **Gradual enhancement**: Add advanced features after basic setup works
- **Monitor performance**: Check hook execution times and memory usage
- **Regular updates**: Keep hook system updated with latest features

### Security Considerations
- **API keys**: Store securely, rotate regularly
- **Content filtering**: Avoid storing sensitive information
- **Access control**: Use appropriate permissions for hook files
- **Network security**: Use HTTPS endpoints for production

This reference covers the essential development patterns and integration methods for maximizing productivity with MCP Memory Service.
---

**[MCP Memory Service](https://github.com/doobidoo/mcp-memory-service)** • [🏠 Home](./Home) • [📚 Docs](./01-Installation-Guide) • [🔧 Troubleshooting](./07-TROUBLESHOOTING) • [💬 Discussions](https://github.com/doobidoo/mcp-memory-service/discussions) • [⭐ Star](https://github.com/doobidoo/mcp-memory-service)
