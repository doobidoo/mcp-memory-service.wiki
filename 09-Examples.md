# Examples

For current REST examples, start with the [agent integration guides](https://github.com/doobidoo/mcp-memory-service/tree/main/docs/agents) and the running server's `/api/docs`. Examples below include older client wrappers; use [the migration mapping](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/MIGRATION.md) for MCP names removed in v11.

Practical examples and code snippets for common MCP Memory Service use cases.

## Table of Contents
- [Basic Operations](#basic-operations)
- [Development Workflows](#development-workflows)
- [Integration Examples](#integration-examples)
- [Web Dashboard Examples](#web-dashboard-examples)
- [Advanced Patterns](#advanced-patterns)

## Basic Operations

### Storing Memories

#### Simple Memory Storage
```python
# Store a basic memory
await memory_service.store(
    content="Fixed authentication timeout by increasing JWT expiration to 24 hours",
    tags=["bug-fix", "authentication", "jwt"]
)
```

#### Structured Memory Storage
```python
# Store detailed information
memory_content = """
# Database Migration - User Profiles
Date: 2025-08-23
Status: Completed

## Changes:
- Added `profile_image_url` column
- Added `bio` text field (max 500 chars)
- Created index on `updated_at`

## Impact:
- Affects user registration flow
- Requires frontend updates
- Migration took 2.3 seconds
"""

await memory_service.store(
    content=memory_content,
    tags=["database", "migration", "user-profiles", "completed"]
)
```

### Searching Memories

#### Text Search
```python
# Find memories about authentication
results = await memory_service.search("authentication JWT token")

# Find recent bug fixes
results = await memory_service.search("bug fix", limit=10)
```

#### Tag-Based Search
```python
# Find all Python-related memories
python_memories = await memory_service.search_by_tags(["python"])

# Find completed database work
db_work = await memory_service.search_by_tags(["database", "completed"])
```

#### Time-Based Search
```python
# Get yesterday's work
yesterday = await memory_service.recall("yesterday")

# Get this week's decisions
week_decisions = await memory_service.recall("this week decisions")

# Get last month's bug fixes
bugs = await memory_service.recall("last month bug-fix")
```

## Development Workflows

### Bug Investigation & Resolution

```python
# 1. Document the bug
await memory_service.store(
    content="""
Bug Report: Login fails with 500 error
- Occurs with email addresses containing '+' symbol
- Error: "Invalid email format" from validation regex
- Affects ~5% of user registrations
    """,
    tags=["bug", "login", "email-validation", "investigating"]
)

# 2. Track investigation progress
await memory_service.store(
    content="Investigation: Email regex doesn't handle '+' in local part correctly",
    tags=["bug", "login", "email-validation", "root-cause-found"]
)

# 3. Document the solution
await memory_service.store(
    content="""
Fix: Updated email validation regex
- Changed from: /^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/
- To: /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/
- Added unit tests for emails with '+', '_', and '%' characters
    """,
    tags=["bug", "login", "email-validation", "fixed", "tested"]
)
```

### Feature Development Tracking

```python
# Planning phase
await memory_service.store(
    content="""
Feature Planning: Real-time Notifications
- Use WebSocket for live updates
- Fallback to Server-Sent Events for older browsers
- Store notifications in Redis (TTL: 30 days)
- UI: Toast notifications + notification center
    """,
    tags=["feature", "notifications", "planning", "websocket"]
)

# Implementation milestones
await memory_service.store(
    content="WebSocket connection manager implemented with auto-reconnect",
    tags=["feature", "notifications", "websocket", "completed"]
)

await memory_service.store(
    content="Notification UI components created and tested",
    tags=["feature", "notifications", "ui", "completed"]
)
```

### Code Review Insights

```python
# Store code review feedback
await memory_service.store(
    content="""
Code Review: User Authentication Module
Feedback:
- Add input validation for password strength
- Implement rate limiting for login attempts
- Consider using bcrypt rounds = 12 for production
- Add logging for failed authentication attempts
    """,
    tags=["code-review", "authentication", "security", "feedback"]
)
```

## Integration Examples

### Git Hook Integration

```bash
#!/bin/bash
# .git/hooks/post-commit

COMMIT_MSG=$(git log -1 --pretty=%B)
BRANCH=$(git branch --show-current)
FILES=$(git diff-tree --no-commit-id --name-only -r HEAD | head -5 | tr '\n' ', ')

# Store commit info in memory service
curl -X POST "https://localhost:8443/api/memories" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MCP_API_KEY" \
  -d "{
    \"content\": \"Commit on $BRANCH: $COMMIT_MSG\\nFiles: $FILES\",
    \"tags\": [\"git\", \"commit\", \"$BRANCH\"]
  }"
```

### CI/CD Integration

```yaml
# .github/workflows/deploy.yml
- name: Store Deployment Memory
  run: |
    MEMORY="Deployment to ${{ github.event.inputs.environment }}
    - Version: ${{ github.sha }}
    - Status: ${{ job.status }}
    - Duration: ${{ steps.deploy.outputs.duration }}
    - Timestamp: $(date -u +'%Y-%m-%dT%H:%M:%SZ')"
    
    curl -X POST "https://your-memory-service:8443/api/memories" \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer ${{ secrets.MEMORY_API_KEY }}" \
      -d "{
        \"content\": \"$MEMORY\",
        \"tags\": [\"deployment\", \"${{ github.event.inputs.environment }}\", \"automated\"]
      }"
```

### VS Code Extension Integration

```javascript
// Store code snippets from VS Code
const vscode = require('vscode');

const storeCodeSnippet = async () => {
  const editor = vscode.window.activeTextEditor;
  if (!editor) return;
  
  const selection = editor.document.getText(editor.selection);
  const language = editor.document.languageId;
  const fileName = path.basename(editor.document.fileName);
  
  const memory = {
    content: `Code snippet from ${fileName}:\n\`\`\`${language}\n${selection}\n\`\`\``,
    tags: ['code-snippet', language, 'vscode', fileName]
  };
  
  await fetch('https://localhost:8443/api/memories', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${apiKey}`
    },
    body: JSON.stringify(memory)
  });
};
```

## Web Dashboard Examples

### Using the Interactive Dashboard

**Access Dashboard:**
```bash
# Start HTTP server
uv run memory server --http

# Open in browser
open http://127.0.0.1:8000/
```

### Example 1: Document Upload Workflow

**Scenario:** Upload project documentation for AI access

```bash
# Navigate to Documents tab in dashboard
# Or use API directly:

curl -X POST http://127.0.0.1:8000/api/documents/upload \
  -F "file=@api-spec.pdf" \
  -F "tags=documentation,api,v2" | jq
```

**Result:**
- Document automatically chunked (1000 char chunks, 200 overlap)
- Multiple memories created (one per chunk)
- Searchable immediately via semantic search

### Example 2: Visual Search Workflow

**Scenario:** Find all authentication-related decisions

**Via Dashboard:**
1. Navigate to **Search** tab
2. Select "Semantic Search"
3. Enter: `"authentication decisions"`
4. Review results with relevance scores
5. Click any result for detailed view

**Via API:**
```bash
curl -X POST http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "authentication decisions",
    "limit": 10
  }' | jq
```

### Example 3: Tag-Based Exploration

**Scenario:** Explore project memories by category

**Via Dashboard:**
1. Navigate to **Browse** tab
2. See tag cloud visualization
3. Click on `bugfix` tag (size indicates 156 memories)
4. View all bug fix memories
5. Refine by clicking additional tags (`authentication`, `production`)

**Via API:**
```bash
# Get all tags
curl http://127.0.0.1:8000/api/tags | jq

# Search by specific tags
curl -X POST http://127.0.0.1:8000/api/search/by-tag \
  -H "Content-Type: application/json" \
  -d '{
    "tags": ["bugfix", "authentication"],
    "limit": 20
  }' | jq
```

### Example 4: Bulk Cleanup Workflow

**Scenario:** Remove old test data

**Via Dashboard:**
1. Navigate to **Manage** tab
2. Scroll to "Delete by Date"
3. Select date: `2025-01-01` (delete before)
4. Preview impact: "Will delete 892 memories"
5. Confirm deletion

**Via API:**
```bash
# Delete memories before specific date
curl -X POST http://127.0.0.1:8000/api/manage/delete-by-date \
  -H "Content-Type: application/json" \
  -d '{
    "before_date": "2025-01-01"
  }' | jq
```

**Tag-Specific Cleanup:**
```bash
# Delete all memories with "test" tag
curl -X POST http://127.0.0.1:8000/api/manage/delete-by-tag \
  -H "Content-Type: application/json" \
  -d '{
    "tags": ["test"]
  }' | jq
```

### Example 5: Analytics Review

**Scenario:** Review project activity and trends

**Via Dashboard:**
1. Navigate to **Analytics** tab
2. View **Memory Growth Chart** - See creation trend over time
3. View **Tag Usage Distribution** - Top 10 most-used tags
4. View **Activity Heatmap** - When you're most productive
5. Export data for external analysis

**Via API:**
```bash
# Get overview metrics
curl http://127.0.0.1:8000/api/analytics/overview | jq

# Get growth data
curl http://127.0.0.1:8000/api/analytics/growth | jq

# Get tag usage stats
curl http://127.0.0.1:8000/api/analytics/tag-usage | jq
```

### Example 6: Real-Time Collaboration

**Scenario:** Multiple team members using shared memory

**Setup:**
```bash
# Team member 1: Start server with hybrid backend
export MCP_MEMORY_STORAGE_BACKEND=hybrid
export CLOUDFLARE_API_TOKEN="token"
export CLOUDFLARE_ACCOUNT_ID="account"
uv run memory server --http
```

**Workflow:**
- **Member 1**: Adds memory via dashboard → Syncs to Cloudflare in background
- **Member 2**: Opens dashboard → SSE automatically updates with new memory
- **Member 3**: Searches via API → Finds memory immediately (< 30s sync delay)

**Real-Time Updates:**
```javascript
// Dashboard automatically connects to SSE
const eventSource = new EventSource('/api/events');

eventSource.onmessage = (event) => {
  const data = JSON.parse(event.data);

  if (data.type === 'memory_created') {
    console.log('New memory:', data.content);
    // Dashboard auto-updates UI
  }

  if (data.type === 'sync_complete') {
    console.log('Synced to cloud:', data.memories_synced);
  }
};
```

### Example 7: Time-Based Search

**Scenario:** Review last week's work

**Via Dashboard:**
1. Navigate to **Search** tab
2. Select "Time-Based Search"
3. Enter: `"last week"`
4. Results show all memories from past 7 days
5. Sort by date or relevance

**Via API:**
```bash
# Natural language time queries
curl -X POST http://127.0.0.1:8000/api/search/by-time \
  -H "Content-Type: application/json" \
  -d '{
    "query": "last week",
    "n_results": 20
  }' | jq

# Specific date range
curl -X POST http://127.0.0.1:8000/api/search/by-time \
  -H "Content-Type: application/json" \
  -d '{
    "query": "October 2025",
    "n_results": 50
  }' | jq
```

**Supported Time Expressions:**
- `yesterday`, `today`, `tomorrow`
- `last week`, `this week`, `next week`
- `last month`, `this month`
- `2 days ago`, `3 weeks ago`
- `October 2025`, `last January`

### Example 8: Document Batch Upload

**Scenario:** Upload entire project documentation folder

**Via Dashboard:**
1. Navigate to **Documents** tab
2. Select multiple files (Cmd/Ctrl+Click or drag-and-drop folder)
3. Choose processing mode: "Batch" (all at once)
4. Add common tags: `documentation`, `project-alpha`
5. Click "Upload & Process"
6. Monitor progress bar and status

**Via API (Script):**
```bash
#!/bin/bash
# upload_docs.sh - Batch upload all PDFs in directory

DOCS_DIR="./documentation"
ENDPOINT="http://127.0.0.1:8000/api/documents/upload"
TAGS="documentation,project-alpha"

for file in "$DOCS_DIR"/*.pdf; do
  echo "Uploading: $file"
  curl -X POST "$ENDPOINT" \
    -F "file=@$file" \
    -F "tags=$TAGS" | jq -r '.message'

  # Delay between uploads to avoid overwhelming server
  sleep 0.5
done

echo "Batch upload complete!"
```

### Example 9: Memory Export & Backup

**Scenario:** Create backup of all memories

**Via Dashboard:**
1. Navigate to **Dashboard** tab
2. Click "Export Data" in Quick Actions
3. Select format: JSON (includes all metadata)
4. Downloads: `memories-backup-2025-10-28.json`

**Via API:**
```bash
# Export all memories
curl http://127.0.0.1:8000/api/export | jq > backup.json

# Export with specific tags
curl -X POST http://127.0.0.1:8000/api/search/by-tag \
  -H "Content-Type: application/json" \
  -d '{"tags": ["important"], "limit": 10000}' | jq > important-backup.json
```

**Import Workflow:**
```bash
# Import memories from backup
while IFS= read -r memory; do
  echo "$memory" | curl -X POST http://127.0.0.1:8000/api/memories \
    -H "Content-Type: application/json" \
    -d @-
  sleep 0.1  # Rate limiting
done < backup.json
```

### Example 10: Tag Management

**Scenario:** Rename inconsistent tags

**Via Dashboard:**
1. Navigate to **Manage** tab
2. Find "Tag Management" section
3. Select tag to rename: `bug-fix`
4. Enter new name: `bugfix`
5. Preview impact: "Updates 156 memories"
6. Click "Rename Tag"

**Via API:**
```bash
# Rename tag
curl -X POST http://127.0.0.1:8000/api/manage/rename-tag \
  -H "Content-Type: application/json" \
  -d '{
    "old_tag": "bug-fix",
    "new_tag": "bugfix"
  }' | jq
```

**Merge Similar Tags:**
```bash
# Merge documentation-related tags into one
curl -X POST http://127.0.0.1:8000/api/manage/merge-tags \
  -H "Content-Type: application/json" \
  -d '{
    "source_tags": ["docs", "documentation", "wiki"],
    "target_tag": "documentation"
  }' | jq
```

---

**Complete Dashboard Guide:** For comprehensive documentation, troubleshooting, and advanced features, see **[Web Dashboard Guide](./Web-Dashboard-Guide)**.

## Advanced Patterns

### Daily Summary Automation

```python
import schedule
import asyncio
from datetime import datetime, timedelta

async def generate_daily_summary():
    today = datetime.now().date()
    memories = await memory_service.recall("today")
    
    # Categorize memories
    bugs_fixed = [m for m in memories if 'bug-fix' in m.tags and 'completed' in m.tags]
    features_worked = [m for m in memories if 'feature' in m.tags]
    decisions_made = [m for m in memories if 'decision' in m.tags]
    
    summary = f"""Daily Summary - {today}
Total activities: {len(memories)}

🐛 Bugs Fixed: {len(bugs_fixed)}
{chr(10).join(f"- {bug.content[:100]}..." for bug in bugs_fixed[:3])}

🚀 Feature Work: {len(features_worked)}
{chr(10).join(f"- {feat.content[:100]}..." for feat in features_worked[:3])}

📋 Decisions Made: {len(decisions_made)}
{chr(10).join(f"- {dec.content[:100]}..." for dec in decisions_made[:3])}
    """
    
    await memory_service.store(
        content=summary,
        tags=['daily-summary', str(today), 'automated']
    )

# Schedule daily at 6 PM
schedule.every().day.at("18:00").do(lambda: asyncio.run(generate_daily_summary()))
```

### Team Knowledge Sharing

```python
class TeamMemorySharing:
    def __init__(self, memory_service, team_members):
        self.memory = memory_service
        self.team = team_members
    
    async def share_learning(self, content, topic, urgency='normal'):
        # Store the learning
        memory = await self.memory.store(
            content=f"Team Learning: {content}",
            tags=['team-learning', topic, urgency, 'shared']
        )
        
        # Notify team based on urgency
        if urgency == 'urgent':
            await self.notify_all_immediately(content, memory.id)
        else:
            await self.add_to_daily_digest(content, memory.id)
    
    async def find_expert(self, topic):
        # Find team member with most experience in topic
        memories = await self.memory.search_by_tags([topic, 'team-learning'])
        
        expert_scores = {}
        for memory in memories:
            author = memory.metadata.get('author')
            if author in self.team:
                expert_scores[author] = expert_scores.get(author, 0) + 1
        
        return max(expert_scores.items(), key=lambda x: x[1]) if expert_scores else None
```

### Project Documentation Generator

```python
async def generate_project_docs(project_name):
    # Get all project-related memories
    memories = await memory_service.search_by_tags([project_name])
    
    # Categorize by type
    docs = {
        'architecture': [],
        'decisions': [], 
        'bugs': [],
        'features': [],
        'deployment': []
    }
    
    for memory in memories:
        if 'architecture' in memory.tags:
            docs['architecture'].append(memory)
        elif 'decision' in memory.tags:
            docs['decisions'].append(memory)
        elif 'bug' in memory.tags or 'bug-fix' in memory.tags:
            docs['bugs'].append(memory)
        elif 'feature' in memory.tags:
            docs['features'].append(memory)
        elif 'deployment' in memory.tags:
            docs['deployment'].append(memory)
    
    # Generate markdown documentation
    doc_content = f"""# {project_name.title()} Project Documentation

## Architecture Decisions
{chr(10).join(f"- {mem.content}" for mem in docs['architecture'])}

## Key Features
{chr(10).join(f"- {mem.content}" for mem in docs['features'])}

## Bug Fixes & Issues
{chr(10).join(f"- {mem.content}" for mem in docs['bugs'])}

## Deployment History
{chr(10).join(f"- {mem.content}" for mem in docs['deployment'])}
    """
    
    return doc_content
```

### Memory Analytics & Insights

```python
async def analyze_development_patterns():
    # Get last month's memories
    memories = await memory_service.recall("last month")
    
    # Analyze patterns
    tag_frequency = {}
    daily_activity = {}
    
    for memory in memories:
        # Tag analysis
        for tag in memory.tags:
            tag_frequency[tag] = tag_frequency.get(tag, 0) + 1
        
        # Daily activity
        day = memory.created_at.date()
        daily_activity[day] = daily_activity.get(day, 0) + 1
    
    # Generate insights
    top_tags = sorted(tag_frequency.items(), key=lambda x: x[1], reverse=True)[:10]
    most_active_day = max(daily_activity.items(), key=lambda x: x[1])
    
    insights = f"""Development Patterns Analysis
    
Top Technologies: {', '.join(tag for tag, count in top_tags[:5])}
Most Active Day: {most_active_day[0]} ({most_active_day[1]} activities)
Total Memories: {len(memories)}
Average per day: {len(memories) / 30:.1f}
    """
    
    await memory_service.store(
        content=insights,
        tags=['analytics', 'insights', 'monthly-report']
    )
```

These examples demonstrate the versatility of MCP Memory Service across different development scenarios and workflows. Adapt them to your specific needs and use cases.
---

**[MCP Memory Service](https://github.com/doobidoo/mcp-memory-service)** • [🏠 Home](./Home) • [📚 Docs](./01-Installation-Guide) • [🔧 Troubleshooting](./07-TROUBLESHOOTING) • [💬 Discussions](https://github.com/doobidoo/mcp-memory-service/discussions) • [⭐ Star](https://github.com/doobidoo/mcp-memory-service)
