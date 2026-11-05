# Advanced Configuration

Current setup note (v12.6.0, 2026-11-05). Python 3.11+ is required. [Configuration](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/mastery/configuration-guide.md) is maintained in the repository. Version-labelled examples and benchmarks below describe their original releases. Deprecated MCP tool aliases were removed in v11; use the [migration mapping](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/MIGRATION.md) for older examples.

Comprehensive guide for advanced MCP Memory Service configuration, integration patterns, and best practices.

## Table of Contents
- [Best Practices](#best-practices)
- [Integration Patterns](#integration-patterns)
- [Performance Optimization](#performance-optimization)
- [Security Configuration](#security-configuration)

## Best Practices

### Memory Storage Guidelines

#### Write Clear, Searchable Content
```
❌ Bad: "Fixed the thing with the API"
✅ Good: "Fixed authentication timeout issue in /api/users endpoint by increasing JWT expiration to 24 hours"
```

#### Include Context and Specifics
```
❌ Bad: "Use this configuration"
✅ Good: "PostgreSQL connection pool configuration for production - handles 1000 concurrent connections"

❌ Bad: "Updated recently"  
✅ Good: "Updated Python to 3.11.4 on 2025-07-20 to fix asyncio performance issue"
```

#### Structure Long Content
```markdown
# Meeting Notes - API Design Review
Date: 2025-07-20
Attendees: Team Lead, Backend Team

## Decisions:
- RESTful design for public API
- GraphQL for internal services

## Action Items:
- [ ] Create OpenAPI spec
- [ ] Set up API gateway
```

### Tagging Strategy

#### Hierarchical Tagging
Use consistent hierarchies:
```
project: project-alpha
component: project-alpha-frontend
specific: project-alpha-frontend-auth
```

#### Standard Tag Categories
1. **Project/Product**: `project-name`, `product-x`
2. **Technology**: `python`, `react`, `postgres`
3. **Type**: `bug-fix`, `feature`, `documentation`
4. **Status**: `completed`, `in-progress`, `blocked`
5. **Priority**: `urgent`, `high`, `normal`, `low`

#### Tag Naming Rules
- Use lowercase: `python` not `Python`
- Use hyphens: `bug-fix` not `bug_fix`
- Be consistent: `postgresql` not `postgres/pg/psql`
- Avoid versions in tags: `python` not `python3.11`

### Search Optimization

#### Use Natural Language
```
✅ "What did we decide about authentication last week?"
✅ "Show me all Python debugging sessions"
✅ "Find memories about database optimization"
```

#### Combine Search Strategies
```python
# Text search for broad matching
general_results = await memory.search("authentication")

# Tag search for precise filtering
tagged_results = await memory.search_by_tag(["auth", "security"])

# Time-based for recent context
recent_results = await memory.recall("last week")
```

### Maintenance Routines

#### Daily (5 minutes)
```
Morning:
- Review yesterday's memories
- Tag any untagged entries
- Quick search test

Evening:
- Store key decisions/learnings
- Update task progress
```

#### Weekly (30 minutes)
1. Run tag consolidation
2. Archive completed project memories
3. Review and improve poor tags
4. Delete test/temporary memories
5. Generate weekly summary

#### Monthly (1 hour)
1. Analyze tag usage statistics
2. Merge redundant tags
3. Update tagging guidelines
4. Performance optimization check
5. Backup important memories

## Integration Patterns

### Development Tool Integrations

#### Git Hooks Integration
Automatically store commit information:

```bash
#!/bin/bash
# .git/hooks/post-commit

COMMIT_MSG=$(git log -1 --pretty=%B)
BRANCH=$(git branch --show-current)
FILES=$(git diff-tree --no-commit-id --name-only -r HEAD)

# Store in memory service
echo "Store commit memory: Branch: $BRANCH, Message: $COMMIT_MSG, Files: $FILES" | \
  mcp-memory-cli store --tags "git,commit,$BRANCH"
```

#### VS Code Extension Pattern
Create a command to store code snippets:

```javascript
// extension.js
vscode.commands.registerCommand('mcp.storeSnippet', async () => {
    const editor = vscode.window.activeTextEditor;
    const selection = editor.document.getText(editor.selection);
    const language = editor.document.languageId;
    
    await mcpClient.storeMemory({
        content: `Code snippet:
\`\`\`${language}
${selection}
\`\`\``,
        tags: ['code-snippet', language, 'vscode']
    });
});
```

#### CI/CD Pipeline Integration
Store deployment information:

```yaml
# .github/workflows/deploy.yml
- name: Store Deployment Memory
  run: |
    MEMORY="Deployment to ${{ github.event.inputs.environment }}
    Version: ${{ github.sha }}
    Status: ${{ job.status }}
    Timestamp: $(date -u +"%Y-%m-%dT%H:%M:%SZ")"
    
    curl -X POST http://localhost:8080/memory/store \
      -H "Content-Type: application/json" \
      -d "{\"content\": \"$MEMORY\", \"tags\": [\"deployment\", \"${{ github.event.inputs.environment }}\"]}"
```

### Automation Patterns

#### Scheduled Memory Collection
Daily summary automation:

```python
# daily_summary.py
import schedule
import asyncio
from datetime import datetime, timedelta

async def daily_memory_summary():
    # Collect today's memories
    today = datetime.now().date()
    memories = await memory_service.recall(f"today")
    
    # Generate summary
    summary = f"Daily Summary for {today}:\n"
    summary += f"- Total memories: {len(memories)}\n"
    summary += f"- Key topics: {extract_topics(memories)}\n"
    summary += f"- Completed tasks: {count_completed(memories)}\n"
    
    # Store summary
    await memory_service.store(
        content=summary,
        tags=["daily-summary", str(today)]
    )

# Schedule for 6 PM daily
schedule.every().day.at("18:00").do(lambda: asyncio.run(daily_memory_summary()))
```

#### Event-Driven Memory Creation
Automatically capture important events:

```javascript
// error_logger.js
class MemoryErrorLogger {
    constructor(memoryService) {
        this.memory = memoryService;
    }
    
    async logError(error, context) {
        // Store error details
        await this.memory.store({
            content: `Error: ${error.message}
Stack: ${error.stack}
Context: ${JSON.stringify(context)}`,
            tags: ['error', 'automated', context.service]
        });
        
        // Check for similar errors
        const similar = await this.memory.search(`error ${error.message.split(' ')[0]}`);
        if (similar.length > 0) {
            console.log('Similar errors found:', similar.length);
        }
    }
}
```

### API Integration

#### REST API Wrapper
Simple HTTP interface for memory operations:

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/memory/store', methods=['POST'])
async def store_memory():
    data = request.json
    result = await memory_service.store(
        content=data['content'],
        tags=data.get('tags', [])
    )
    return jsonify({"id": result.id})

@app.route('/memory/search', methods=['GET'])
async def search_memories():
    query = request.args.get('q')
    results = await memory_service.search(query)
    return jsonify([r.to_dict() for r in results])
```

#### Webhook Integration
Trigger memory storage from external services:

```javascript
// webhook_handler.js
app.post('/webhook/github', async (req, res) => {
    const { action, pull_request, repository } = req.body;
    
    if (action === 'closed' && pull_request.merged) {
        await memoryService.store({
            content: `PR Merged: ${pull_request.title}
Repo: ${repository.name}
Files changed: ${pull_request.changed_files}`,
            tags: ['github', 'pr-merged', repository.name]
        });
    }
    
    res.status(200).send('OK');
});
```

### Workflow Examples

#### Documentation Workflow
Automatically document decisions:

```python
class DecisionLogger:
    def __init__(self, memory_service):
        self.memory = memory_service
    
    async def log_decision(self, decision_type, title, rationale, alternatives):
        content = f"""
        Decision: {title}
        Type: {decision_type}
        Date: {datetime.now().isoformat()}
        
        Rationale: {rationale}
        
        Alternatives Considered:
        {chr(10).join(f'- {alt}' for alt in alternatives)}
        """
        
        await self.memory.store(
            content=content,
            tags=['decision', decision_type, 'architecture']
        )
```

#### Team Knowledge Sharing
Broadcast important updates:

```python
async def share_team_update(update_type, content, team_members):
    # Store in memory with team visibility
    memory = await memory_service.store(
        content=f"Team Update ({update_type}): {content}",
        tags=['team-update', update_type, 'shared']
    )
    
    # Notify team members (example with Slack)
    for member in team_members:
        await notify_slack(
            channel=member.slack_id,
            message=f"New {update_type} update stored: {memory.id}"
        )
```

## Performance Optimization

### Natural Memory Triggers v7.1.0 Performance

**Multi-Tier Performance Configuration:**

Configure performance profiles for different workflows:

```bash
# Speed-focused for quick coding sessions (< 100ms)
node ~/.claude/hooks/memory-mode-controller.js profile speed_focused

# Balanced for general development (< 200ms, recommended)
node ~/.claude/hooks/memory-mode-controller.js profile balanced

# Memory-aware for architecture work (< 500ms)
node ~/.claude/hooks/memory-mode-controller.js profile memory_aware

# Adaptive learning profile
node ~/.claude/hooks/memory-mode-controller.js profile adaptive
```

**Performance Monitoring:**

```bash
# Monitor system performance
node ~/.claude/hooks/memory-mode-controller.js metrics

# Check trigger accuracy and timing
node ~/.claude/hooks/memory-mode-controller.js status --verbose

# Test specific queries
node ~/.claude/hooks/memory-mode-controller.js test "What did we decide about authentication?"
```

**Cache Optimization:**

```bash
# Optimize semantic cache for your usage patterns
node ~/.claude/hooks/memory-mode-controller.js config set performance.cacheSize 75

# Adjust cache cleanup behavior
node ~/.claude/hooks/memory-mode-controller.js config set performance.cacheCleanupThreshold 0.8

# Monitor cache effectiveness
node ~/.claude/hooks/memory-mode-controller.js cache stats
```

**Advanced Performance Tuning:**

```json
{
  "naturalTriggers": {
    "triggerThreshold": 0.6,
    "cooldownPeriod": 30000,
    "maxMemoriesPerTrigger": 5
  },
  "performance": {
    "defaultProfile": "balanced",
    "enableMonitoring": true,
    "autoAdjust": true,
    "profiles": {
      "custom_profile": {
        "maxLatency": 250,
        "enabledTiers": ["instant", "fast"],
        "backgroundProcessing": true,
        "description": "Custom optimized profile"
      }
    }
  }
}
```

### Optimize Search Queries
```python
# ❌ Inefficient: Multiple separate searches
results1 = await search("python")
results2 = await search("debugging")
results3 = await search("error")

# ✅ Efficient: Combined search
results = await search("python debugging error")
```

### Use Appropriate Result Limits
```python
# For browsing
results = await search(query, limit=10)

# For existence check
results = await search(query, limit=1)

# For analysis
results = await search(query, limit=50)
```

### Batch Operations
```python
# ❌ Individual operations
for memory in memories:
    await store_memory(memory)

# ✅ Batch operation
await store_memories_batch(memories)
```

## Consolidation Schedule Configuration

Set these environment variables to enable automatic consolidation. All default to `disabled` (opt-in only) as of v10.47.2.

| Env Var | Format | Example | Notes |
|---------|--------|---------|-------|
| `MCP_SCHEDULE_DAILY` | `HH:MM` | `02:00` | Daily decay scoring |
| `MCP_SCHEDULE_WEEKLY` | `DAY HH:MM` | `SUN 03:00` | Weekly association discovery |
| `MCP_SCHEDULE_MONTHLY` | `DD HH:MM` | `01 04:00` | Monthly compression/clustering |
| `MCP_SCHEDULE_QUARTERLY` | `MM-DD HH:MM` | `01-15 05:00` | Quarterly forgetting review (month is ignored — runs every 3 months from start) |
| `MCP_SCHEDULE_YEARLY` | `MM-DD HH:MM` | `01-01 06:00` | Yearly archive |

Set any to `disabled` to skip that schedule (the default).

```bash
# Example: enable daily + weekly consolidation
export MCP_SCHEDULE_DAILY=02:00
export MCP_SCHEDULE_WEEKLY="SUN 03:00"
# leave others as disabled (default)
```

For manual consolidation without a schedule, use the HTTP API:
```bash
curl -X POST http://127.0.0.1:8000/api/consolidation/trigger \
  -H "Content-Type: application/json" \
  -d '{"time_horizon": "daily", "immediate": true}'
```

See also: [Memory Consolidation System Guide](./Memory-Consolidation-System-Guide)

---

## Security Configuration

### OAuth 2.1 Configuration (v7.0.0+)

**Production OAuth Settings:**
```bash
# Essential OAuth environment variables
export MCP_OAUTH_ENABLED=true
export MCP_OAUTH_SECRET_KEY="your-secure-256-bit-secret-key"
export MCP_OAUTH_ISSUER="https://your-domain.com"
export MCP_OAUTH_ACCESS_TOKEN_EXPIRE_MINUTES=30    # Shorter for security
export MCP_OAUTH_AUTHORIZATION_CODE_EXPIRE_MINUTES=5

# HTTPS enforcement
export MCP_HTTPS_ENABLED=true
export MCP_SSL_CERT_FILE="/path/to/cert.pem"
export MCP_SSL_KEY_FILE="/path/to/key.pem"
```

**OAuth + API Key Dual Authentication:**
```bash
# Support both OAuth and legacy API keys
export MCP_OAUTH_ENABLED=true
export MCP_API_KEY="fallback-api-key-for-legacy-clients"

# OAuth takes precedence, API key as fallback
# Useful for gradual migration to OAuth
```

**OAuth Storage Configuration:**
```bash
# OAuth client storage backend (memory = in-process only, sqlite = persistent across restarts)
export MCP_OAUTH_STORAGE_BACKEND=sqlite  # memory|sqlite

# SQLite path for OAuth client registrations (when using sqlite backend)
export MCP_OAUTH_SQLITE_PATH=./data/oauth.db
```

> **Note**: OAuth env var coverage was audited 2026-05-02. The vars listed above are confirmed present in `src/mcp_memory_service/config.py`. `MCP_OAUTH_CLIENT_STORAGE`, `MCP_OAUTH_REGISTRATION_RATE_LIMIT`, and `MCP_OAUTH_AUDIT_LOG` were previously documented but are not currently implemented — they have been removed.

### JWT Token Security

**Token Configuration:**
```bash
# Use RS256 for production (requires key pair)
export MCP_JWT_ALGORITHM="RS256"
export MCP_JWT_PRIVATE_KEY_FILE="/path/to/private.pem"
export MCP_JWT_PUBLIC_KEY_FILE="/path/to/public.pem"

# Token security settings
export MCP_JWT_ISSUER="https://your-memory-service.com"
export MCP_JWT_AUDIENCE="mcp-memory-clients"
```

**Token Validation:**
```python
# Custom JWT validation example
from jose import jwt, JWTError

async def validate_oauth_token(token: str):
    try:
        payload = jwt.decode(
            token,
            settings.oauth_secret_key,
            algorithms=["HS256"],
            audience=settings.jwt_audience,
            issuer=settings.jwt_issuer
        )
        return payload
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")
```

### Sensitive Information Guidelines
```python
# ❌ Don't store
- Passwords or API keys
- Personal identification numbers
- Credit card information
- Private keys
- OAuth client secrets

# ✅ Store references instead
"AWS credentials stored in vault under key 'prod-api-key'"
"OAuth client configured with environment variables"
```

### Access Control
```python
# Tag sensitive memories
await store_memory(
    content="Architecture decision for payment system",
    tags=["architecture", "payments", "confidential"]
)

# OAuth scope-based access
@require_scope("admin")
async def admin_endpoint():
    return sensitive_data
```

### Data Retention
```python
# Set expiration for temporary data
await store_memory(
    content="Temporary debug log",
    tags=["debug", "temporary"],
    metadata={"expires": "2025-08-01"}
)

# OAuth token cleanup is handled automatically by the server
```

### Backup Strategy
- Regular automated backups
- Encrypted backup storage
- Test restore procedures
- Version control for configurations
- **OAuth client backup**: Include client registrations in backups
- **JWT key rotation**: Regular key rotation for production

## Quick Reference

### Essential Commands
```bash
# Store with tags
store "content" --tags "tag1,tag2"

# Search recent
search "query" --time "last week"

# Clean up
delete --older-than "6 months" --tag "temporary"

# Export important
export --tag "important" --format json
```

### Common Patterns
```python
# Decision tracking
f"Decision: {title} | Rationale: {why} | Date: {when}"

# Error documentation  
f"Error: {message} | Solution: {fix} | Prevention: {how}"

# Learning capture
f"TIL: {concept} | Source: {where} | Application: {how}"
```

## Integration Best Practices

1. **Use Consistent Tagging**: Establish tag conventions for automated entries
2. **Rate Limiting**: Implement limits to prevent memory spam
3. **Error Handling**: Always handle memory service failures gracefully
4. **Async Operations**: Use async patterns to avoid blocking
5. **Batch Operations**: Group related memories when possible

These advanced configurations will help you build a powerful, integrated memory system that grows more valuable over time.
---

**[MCP Memory Service](https://github.com/doobidoo/mcp-memory-service)** • [🏠 Home](./Home) • [📚 Docs](./01-Installation-Guide) • [🔧 Troubleshooting](./07-TROUBLESHOOTING) • [💬 Discussions](https://github.com/doobidoo/mcp-memory-service/discussions) • [⭐ Star](https://github.com/doobidoo/mcp-memory-service)
