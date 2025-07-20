# Best Practices

Essential guidelines for getting the most out of MCP Memory Service.

## Table of Contents
- [Memory Storage Best Practices](#memory-storage-best-practices)
- [Tagging Strategy](#tagging-strategy)
- [Search Optimization](#search-optimization)
- [Maintenance Routines](#maintenance-routines)
- [Performance Tips](#performance-tips)
- [Security Considerations](#security-considerations)

## Memory Storage Best Practices

### 1. Write Clear, Searchable Content
```
❌ Bad: \"Fixed the thing with the API\"
✅ Good: \"Fixed authentication timeout issue in /api/users endpoint by increasing JWT expiration to 24 hours\"
```

### 2. Include Context
```
❌ Bad: \"Use this configuration\"
✅ Good: \"PostgreSQL connection pool configuration for production - handles 1000 concurrent connections\"
```

### 3. Be Specific About Dates and Versions
```
❌ Bad: \"Updated recently\"
✅ Good: \"Updated Python to 3.11.4 on 2025-07-20 to fix asyncio performance issue\"
```

### 4. Structure Long Content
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

## Tagging Strategy

### Hierarchical Tagging
Use consistent hierarchies:
```
project: project-alpha
component: project-alpha-frontend
specific: project-alpha-frontend-auth
```

### Standard Tag Categories
1. **Project/Product**: `project-name`, `product-x`
2. **Technology**: `python`, `react`, `postgres`
3. **Type**: `bug-fix`, `feature`, `documentation`
4. **Status**: `completed`, `in-progress`, `blocked`
5. **Priority**: `urgent`, `high`, `normal`, `low`

### Tag Naming Rules
- Use lowercase: `python` not `Python`
- Use hyphens: `bug-fix` not `bug_fix`
- Be consistent: `postgresql` not `postgres/pg/psql`
- Avoid versions in tags: `python` not `python3.11`

## Search Optimization

### 1. Use Natural Language
```
✅ \"What did we decide about authentication last week?\"
✅ \"Show me all Python debugging sessions\"
✅ \"Find memories about database optimization\"
```

### 2. Combine Search Strategies
```python
# Text search for broad matching
general_results = await memory.search(\"authentication\")

# Tag search for precise filtering
tagged_results = await memory.search_by_tag([\"auth\", \"security\"])

# Time-based for recent context
recent_results = await memory.recall(\"last week\")
```

### 3. Search Query Tips
- Start broad, then refine
- Use unique keywords
- Include technology names
- Try synonyms if no results

## Maintenance Routines

### Daily (5 minutes)
```
Morning:
- Review yesterday's memories
- Tag any untagged entries
- Quick search test

Evening:
- Store key decisions/learnings
- Update task progress
```

### Weekly (30 minutes)
```
1. Run tag consolidation
2. Archive completed project memories
3. Review and improve poor tags
4. Delete test/temporary memories
5. Generate weekly summary
```

### Monthly (1 hour)
```
1. Analyze tag usage statistics
2. Merge redundant tags
3. Update tagging guidelines
4. Performance optimization check
5. Backup important memories
```

## Performance Tips

### 1. Optimize Search Queries
```python
# ❌ Inefficient: Multiple separate searches
results1 = await search(\"python\")
results2 = await search(\"debugging\")
results3 = await search(\"error\")

# ✅ Efficient: Combined search
results = await search(\"python debugging error\")
```

### 2. Use Appropriate Result Limits
```python
# For browsing
results = await search(query, limit=10)

# For existence check
results = await search(query, limit=1)

# For analysis
results = await search(query, limit=50)
```

### 3. Cache Frequent Searches
```python
# Cache common queries
COMMON_QUERIES = {
    \"daily_tasks\": \"tasks AND today\",
    \"recent_bugs\": \"bug-fix AND last week\",
    \"team_updates\": \"team-update AND unread\"
}
```

### 4. Batch Operations
```python
# ❌ Individual operations
for memory in memories:
    await store_memory(memory)

# ✅ Batch operation
await store_memories_batch(memories)
```

## Security Considerations

### 1. Sensitive Information
```python
# ❌ Don't store
- Passwords or API keys
- Personal identification numbers
- Credit card information
- Private keys

# ✅ Store references instead
\"AWS credentials stored in vault under key 'prod-api-key'\"
```

### 2. Access Control
```python
# Tag sensitive memories
await store_memory(
    content=\"Architecture decision for payment system\",
    tags=[\"architecture\", \"payments\", \"confidential\"]
)
```

### 3. Data Retention
```python
# Set expiration for temporary data
await store_memory(
    content=\"Temporary debug log\",
    tags=[\"debug\", \"temporary\"],
    metadata={\"expires\": \"2025-08-01\"}
)
```

### 4. Backup Strategy
- Regular automated backups
- Encrypted backup storage
- Test restore procedures
- Version control for configurations

## Quick Reference Card

### Essential Commands
```bash
# Store with tags
store \"content\" --tags \"tag1,tag2\"

# Search recent
search \"query\" --time \"last week\"

# Clean up
delete --older-than \"6 months\" --tag \"temporary\"

# Export important
export --tag \"important\" --format json
```

### Common Patterns
```python
# Decision tracking
f\"Decision: {title} | Rationale: {why} | Date: {when}\"

# Error documentation  
f\"Error: {message} | Solution: {fix} | Prevention: {how}\"

# Learning capture
f\"TIL: {concept} | Source: {where} | Application: {how}\"
```

## Conclusion

Following these best practices will help you build a valuable, searchable knowledge base that grows more useful over time. Start with the basics and gradually adopt more advanced practices as your memory collection grows.