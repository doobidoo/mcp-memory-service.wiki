# Claude Code Memory Awareness - Quick Reference

## 🚀 Quick Start Checklist

### Prerequisites Setup
```bash
✅ MCP Memory Service running (local/remote)
✅ Claude Code CLI installed
✅ Hook system downloaded and configured
✅ Memory service API key configured
```

### First-Time Configuration
```json
// claude-hooks/config.json
{
  "memoryService": {
    "endpoint": "https://your-service:8443",
    "apiKey": "your-secure-key",
    "maxMemoriesPerSession": 8
  },
  "dynamicContextUpdate": {
    "enabled": true,
    "updateThreshold": 0.3,
    "maxMemoriesPerUpdate": 3
  }
}
```

---

## 🧠 Phase 1: Session Memory Injection

### What Happens Automatically
1. **Project Detection** → Identifies language, framework, git repo
2. **Memory Scoring** → Ranks memories by relevance (4-factor algorithm)
3. **Context Injection** → Loads top 8 memories as markdown
4. **Session Capture** → Stores outcomes when session ends

### Memory Scoring Weights
- **Time Decay (30%)** → Recent memories prioritized
- **Tag Relevance (40%)** → Project/tech tag matching
- **Content Relevance (20%)** → Keyword similarity  
- **Type Bonus (10%)** → Decisions/insights preferred

---

## 🚀 Phase 2: Intelligent Context Updates

### Dynamic Intelligence Features
- **Real-time Topic Detection** → 15+ technical categories
- **Conversation Analysis** → Intent, entities, code context
- **Dynamic Memory Loading** → Context appears when relevant
- **Cross-Session Threading** → Links related conversations

### Enhanced Memory Scoring (5-Factor)
- **Time Decay (25%)**
- **Tag Relevance (35%)**  
- **Content Relevance (15%)**
- **Conversation Relevance (25%)** ← NEW!
- **Type Bonus**

### Performance Targets
- **<500ms** response time for context updates
- **>80%** memory relevance accuracy
- **100%** cross-session threading active

---

## 💻 Daily Workflow

### Morning: Context Revival
```
🌅 Start Claude Code session
✅ Automatic project context loading
✅ Yesterday's progress summary
✅ Key decisions reminder
✅ Blocking issues highlighted
```

### During Work: Dynamic Intelligence  
```
💡 Topic change detected: "database performance"
🧠 Relevant memories injected automatically:
   • Database indexing strategies
   • Query optimization patterns  
   • Performance monitoring tools
```

### Evening: Automatic Capture
```
🌅 Session ends automatically
✅ Key decisions stored
✅ Progress outcomes captured
✅ Next session context prepared
```

---

## 🔧 Essential Commands

### Memory Service Health
```bash
# Check service status
curl -k https://your-service:8443/api/health

# View memory statistics  
curl -k https://your-service:8443/api/stats
```

### Hook System Debug
```bash
# Test project detection
node claude-hooks/utilities/project-detector.js

# Debug hook configuration
node claude-hooks/utilities/debug-hooks.js

# Test conversation analysis
node claude-hooks/utilities/test-analyzer.js "your conversation text"
```

### Memory Management
```bash
# Store important decision
"Remember: We chose PostgreSQL for ACID compliance"

# Query specific context
"What decisions did we make about authentication?"

# Search by time range
"What did we discuss about the API yesterday?"
```

---

## ⚙️ Configuration Tuning

### Adjust Memory Relevance
```json
{
  "memoryScoring": {
    "minRelevanceScore": 0.4,  // Higher = more selective
    "weights": {
      "tagRelevance": 0.45,    // Increase tag importance
      "conversationRelevance": 0.35  // Increase conversation context
    }
  }
}
```

### Dynamic Update Settings
```json
{
  "dynamicContextUpdate": {
    "updateThreshold": 0.25,     // Lower = more sensitive
    "updateCooldownMs": 30000,   // 30sec between updates
    "maxUpdatesPerSession": 10   // Limit per session
  }
}
```

### Topic Detection Sensitivity
```json
{
  "conversationAnalysis": {
    "minTopicConfidence": 0.3,   // Lower = more topics detected
    "maxTopicsPerAnalysis": 10,  // Limit simultaneous topics
    "analysisDebounceMs": 2000   // Wait 2sec for topic stability
  }
}
```

---

## 🚨 Common Issues & Quick Fixes

### No Context Loading at Session Start
```bash
# 1. Check memory service
curl -k https://your-service:8443/api/health

# 2. Verify hook configuration
cat claude-hooks/config.json | jq .memoryService

# 3. Test project detection
ls -la package.json pyproject.toml  # Check project files
```

### Dynamic Updates Not Working
```bash
# 1. Check Phase 2 enabled
grep -A5 "dynamicContextUpdate" claude-hooks/config.json

# 2. Verify topic detection
node -e "console.log(require('./claude-hooks/utilities/conversation-analyzer').analyzeConversation('test database performance issue'))"

# 3. Check significance threshold
# Reduce updateThreshold to 0.2 for more sensitivity
```

### Memory Relevance Too Low/High
```bash
# Too many irrelevant memories
# → Increase minRelevanceScore to 0.5
# → Increase tagRelevance weight to 0.5

# Too few relevant memories  
# → Decrease minRelevanceScore to 0.2
# → Increase conversationRelevance weight to 0.4
```

---

## 📊 Performance Monitoring

### Key Metrics to Track
```
✅ Session start context loading: <2 seconds
✅ Dynamic update response time: <500ms  
✅ Memory relevance accuracy: >80%
✅ Cross-session threading: Active
✅ Topic detection confidence: >70%
```

### Health Check Commands
```bash
# Memory service performance
curl -k https://your-service:8443/api/metrics

# Hook system analytics
node claude-hooks/utilities/performance-report.js --days 7

# Database size and growth
curl -k https://your-service:8443/api/database/stats
```

---

## 🎯 Optimization Tips

### Memory Storage Best Practices
1. **Use descriptive content** with technical keywords
2. **Tag consistently** with project, language, framework
3. **Store decisions** with rationale and context
4. **Include code snippets** for technical memories
5. **Clean up regularly** to maintain relevance

### Conversation Optimization
1. **Be specific** about technical issues
2. **Mention technologies** explicitly (React, PostgreSQL, etc.)
3. **State your intent** clearly (debug, learn, implement)
4. **Use consistent terminology** for better topic detection

### Performance Tuning
1. **Monitor response times** and adjust thresholds
2. **Review memory relevance** and tune scoring weights
3. **Clean old memories** to improve search performance
4. **Optimize tag vocabulary** for consistent categorization

---

## 🏆 Success Indicators

### You're Getting Maximum Value When:
- ✅ Relevant context appears automatically at session start
- ✅ Dynamic updates happen exactly when you need them
- ✅ Cross-session conversations build on previous work  
- ✅ You rarely have to re-explain project context
- ✅ Development velocity increases noticeably
- ✅ Knowledge is retained across team member changes

---

## 📞 Need Help?

### Resources
- **[Complete Guide](./Claude-Code-Memory-Awareness-Guide)** - Full workflow documentation
- **[GitHub Issues](https://github.com/doobidoo/mcp-memory-service/issues)** - Bug reports and feature requests
- **[Community Wiki](./Home)** - Additional patterns and examples

### Support Checklist
When reporting issues, include:
1. Memory service version and health status
2. Hook system configuration (sanitized)
3. Project type and structure  
4. Expected vs actual behavior
5. Performance metrics (response times)

---

**Remember**: Claude Code Memory Awareness learns and improves with use. The more you interact naturally with technical conversations, the better it becomes at providing relevant context exactly when you need it! 🚀