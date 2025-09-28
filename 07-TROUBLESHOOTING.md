# MCP Memory Service Troubleshooting Guide

This guide covers common issues encountered during deployment, database management, and system maintenance. Based on real-world troubleshooting scenarios and solutions.

## Table of Contents
- [OAuth 2.1 Authentication Issues](#oauth-21-authentication-issues)
- [Version Synchronization Issues](#version-synchronization-issues)
- [Database and Storage Problems](#database-and-storage-problems)
- [Deployment and Service Management](#deployment-and-service-management)
- [Database Cleanup and Maintenance](#database-cleanup-and-maintenance)
- [Configuration Conflicts](#configuration-conflicts)
- [Remote Server Issues](#remote-server-issues)
- [Security Issues](#security-issues)

---

## OAuth 2.1 Authentication Issues

### Problem: Claude Code Cannot Connect via HTTP Transport
**Symptoms:**
- Claude Code shows "Failed to connect" for HTTP transport MCP server
- Server logs show OAuth discovery requests (404 Not Found)
- OAuth endpoints not responding

**Root Cause:**
OAuth 2.1 not enabled or misconfigured.

**Solution:**
1. **Enable OAuth 2.1:**
   ```bash
   # Set OAuth environment variable
   export MCP_OAUTH_ENABLED=true

   # Restart server
   uv run memory server --http
   ```

2. **Verify OAuth Discovery:**
   ```bash
   # Test OAuth discovery endpoint
   curl http://localhost:8000/.well-known/oauth-authorization-server/mcp

   # Expected response should include:
   # - issuer
   # - authorization_endpoint
   # - token_endpoint
   # - registration_endpoint
   ```

3. **Check Server Logs:**
   ```bash
   # Monitor OAuth activity
   tail -f logs/mcp-memory-service.log | grep -i oauth
   ```

### Problem: OAuth Endpoints Return 404
**Symptoms:**
- `/.well-known/oauth-authorization-server/mcp` returns 404
- `/oauth/register` returns 404
- OAuth functionality completely unavailable

**Root Cause:**
`MCP_OAUTH_ENABLED` not set to `true` or server needs restart.

**Solution:**
1. **Check OAuth Status:**
   ```bash
   echo $MCP_OAUTH_ENABLED  # Should output 'true'
   ```

2. **Enable and Restart:**
   ```bash
   export MCP_OAUTH_ENABLED=true

   # Kill existing server
   pkill -f "memory server"

   # Start fresh
   uv run memory server --http
   ```

3. **Verify All OAuth Endpoints:**
   ```bash
   # Discovery endpoint
   curl -v http://localhost:8000/.well-known/oauth-authorization-server/mcp

   # Registration endpoint
   curl -X POST http://localhost:8000/oauth/register \
        -H "Content-Type: application/json" \
        -d '{"client_name": "Test Client"}'
   ```

### Problem: Invalid JWT Token Errors
**Symptoms:**
- API requests fail with "Invalid token" errors
- JWT validation errors in server logs
- Token appears valid but rejected

**Root Cause:**
JWT secret key mismatch or token expiration.

**Solution:**
1. **Check JWT Secret Consistency:**
   ```bash
   # Verify secret key is set
   echo $MCP_OAUTH_SECRET_KEY

   # If empty, set a consistent key
   export MCP_OAUTH_SECRET_KEY="your-secure-256-bit-secret-key"
   ```

2. **Debug Token Validation:**
   ```bash
   # Enable debug logging
   export LOG_LEVEL=DEBUG
   uv run memory server --http --debug

   # Check JWT validation logs
   tail -f logs/mcp-memory-service.log | grep -E "(jwt|token|auth)"
   ```

3. **Re-register Client:**
   ```bash
   # Remove existing Claude Code server
   claude mcp remove memory-service

   # Re-add with fresh OAuth registration
   claude mcp add --transport http memory-service http://localhost:8000/mcp
   ```

### Problem: HTTPS Required for OAuth
**Symptoms:**
- OAuth works on localhost but fails on remote server
- "HTTPS required" errors in production
- OAuth discovery succeeds but authorization fails

**Root Cause:**
OAuth 2.1 requires HTTPS for non-localhost URLs.

**Solution:**
1. **Enable HTTPS:**
   ```bash
   # Production HTTPS setup
   export MCP_HTTPS_ENABLED=true
   export MCP_SSL_CERT_FILE="/path/to/cert.pem"
   export MCP_SSL_KEY_FILE="/path/to/key.pem"
   export MCP_OAUTH_ISSUER="https://your-domain.com"

   uv run memory server --http
   ```

2. **Verify HTTPS Configuration:**
   ```bash
   # Test HTTPS OAuth discovery
   curl https://your-domain.com/.well-known/oauth-authorization-server/mcp

   # Check SSL certificate
   openssl s_client -connect your-domain.com:443
   ```

### Problem: OAuth Client Registration Fails
**Symptoms:**
- Client registration returns 400/500 errors
- "Invalid client metadata" errors
- Registration endpoint works but returns errors

**Root Cause:**
Invalid client registration request or server configuration.

**Solution:**
1. **Test Manual Registration:**
   ```bash
   # Valid registration request
   curl -X POST http://localhost:8000/oauth/register \
        -H "Content-Type: application/json" \
        -d '{
          "client_name": "Test Client",
          "redirect_uris": ["http://localhost:3000/callback"],
          "grant_types": ["authorization_code"],
          "response_types": ["code"]
        }'
   ```

2. **Check Server OAuth Configuration:**
   ```bash
   # Verify OAuth settings
   echo "OAuth Enabled: $MCP_OAUTH_ENABLED"
   echo "OAuth Issuer: $MCP_OAUTH_ISSUER"
   echo "OAuth Secret: ${MCP_OAUTH_SECRET_KEY:0:10}..."
   ```

3. **Review Registration Logs:**
   ```bash
   # Monitor registration attempts
   tail -f logs/mcp-memory-service.log | grep -i "registration\|client"
   ```

### Problem: OAuth Scope Authorization Fails
**Symptoms:**
- Token received but API calls return 403 Forbidden
- "Insufficient scope" errors
- OAuth flow completes but access denied

**Root Cause:**
Token lacks required scopes for API operations.

**Solution:**
1. **Check Token Scopes:**
   ```bash
   # Decode JWT token to check scopes (requires jwt-cli)
   jwt decode your-jwt-token

   # Look for "scope" claim in payload
   ```

2. **Request Proper Scopes:**
   ```bash
   # Registration with full scopes
   curl -X POST http://localhost:8000/oauth/register \
        -H "Content-Type: application/json" \
        -d '{
          "client_name": "Claude Code",
          "scope": "read write admin"
        }'
   ```

3. **Verify Scope Requirements:**
   ```python
   # Check which endpoints require which scopes
   # In server logs, look for scope validation errors
   ```

---

## Version Synchronization Issues

### Problem: API Documentation Shows Wrong Version
**Symptoms:**
- API docs dashboard (`/api/docs`) shows hardcoded version like `1.0.0`
- Main dashboard shows correct current version
- Multiple version numbers inconsistent across application

**Root Cause:**
Hardcoded version strings in multiple files instead of dynamic imports.

**Files Affected:**
- `src/mcp_memory_service/web/app.py` - FastAPI app version
- `src/mcp_memory_service/web/__init__.py` - Web module version  
- `src/mcp_memory_service/config.py` - Server version
- `pyproject.toml` - Main project version
- `src/mcp_memory_service/__init__.py` - Package version

**Solution:**
1. **Update FastAPI App Version:**
   ```python
   # In src/mcp_memory_service/web/app.py
   from .. import __version__
   
   app = FastAPI(
       title="MCP Memory Service",
       description="HTTP REST API and SSE interface for semantic memory storage",
       version=__version__,  # Changed from hardcoded "1.0.0"
       # ... other config
   )
   ```

2. **Consolidate Web Module Version:**
   ```python
   # In src/mcp_memory_service/web/__init__.py
   # Replace: __version__ = "0.2.0"
   # With: Import from main package
   from .. import __version__
   ```

3. **Update Server Version:**
   ```python
   # In src/mcp_memory_service/config.py  
   # Replace: SERVER_VERSION = "0.2.2"
   # With: Dynamic import
   from . import __version__ as SERVER_VERSION
   ```

4. **Version Bump and Tag:**
   ```bash
   # Update both files with new version
   # pyproject.toml: version = "x.y.z"
   # src/mcp_memory_service/__init__.py: __version__ = "x.y.z"
   
   git add pyproject.toml src/mcp_memory_service/__init__.py CHANGELOG.md
   git commit -m "fix: vx.y.z - synchronize version numbers across all components"
   git tag -a vx.y.z -m "Release vx.y.z: Version Synchronization Fix"
   git push origin main && git push origin vx.y.z
   ```

**Verification:**
- Check `/api/health` endpoint shows correct version
- Check `/openapi.json` shows correct version
- Verify `/api/docs` displays current version
- Confirm main dashboard shows same version

---

## Database and Storage Problems

### Problem: "Database Disk Image is Malformed" Error
**Symptoms:**
- MCP memory tools report database corruption
- Claude Desktop works fine with same database
- Direct SQLite access shows healthy database

**Root Cause:**
Configuration mismatch between different tools accessing different database instances.

**Diagnosis Steps:**
1. **Check Database Paths:**
   ```bash
   # Claude Desktop config
   cat ~/.config/claude/claude_desktop_config.json | grep -A5 -B5 "MCP_MEMORY_SQLITE_PATH"
   
   # Default MCP tools path
   python -c "from src.mcp_memory_service.config import SQLITE_VEC_PATH; print('Default:', SQLITE_VEC_PATH)"
   ```

2. **Test Direct Database Access:**
   ```bash
   sqlite3 "/path/to/sqlite_vec.db" "SELECT COUNT(*) FROM memories;"
   sqlite3 "/path/to/sqlite_vec.db" "PRAGMA integrity_check;"
   ```

3. **Compare Memory Counts:**
   ```bash
   # Claude Desktop should show memory count in UI
   # Direct SQLite: sqlite3 "/path/to/db" "SELECT COUNT(*) FROM memories;"
   # MCP tools: Check health endpoint or tools output
   ```

**Solution:**
Ensure all tools use the same database path:
```bash
export MCP_MEMORY_SQLITE_PATH="/Users/username/Library/Application Support/mcp-memory/sqlite_vec.db"
# Or set in environment for consistency
```

### Problem: Memory Count Discrepancies  
**Symptoms:**
- Claude Desktop: 919 memories
- MCP tools: 344 memories
- Remote dashboard: 925 memories

**Root Cause:**
Multiple database instances or sync issues between local and remote.

**Investigation:**
1. **Check File Timestamps:**
   ```bash
   ls -la "/path/to/sqlite_vec.db"
   ls -la "/path/to/sqlite_vec.db-wal"
   ls -la "/path/to/sqlite_vec.db-shm"
   ```

2. **Check Database Sizes:**
   ```bash
   du -sh "/path/to/"*.db
   ```

3. **Identify Active Database:**
   ```bash
   lsof | grep sqlite_vec.db  # See which processes have the file open
   ```

**Solution:**
- Ensure WAL mode is properly closed: `sqlite3 db "PRAGMA wal_checkpoint(FULL);"`
- Restart Claude Desktop to refresh connection
- Verify consistent paths across all configurations

---

## Deployment and Service Management

### Problem: Port Conflicts During Deployment
**Symptoms:**
- Service fails to start: "address already in use"
- Multiple MCP memory service processes running
- systemd service restart loop

**Diagnosis:**
1. **Check Port Usage:**
   ```bash
   ss -tulpn | grep :8443
   netstat -tulpn | grep :8443  # if netstat available
   ```

2. **Find Running Processes:**
   ```bash
   ps aux | grep -E '(run_server|memory)' | grep -v grep
   ```

3. **Check systemd Service:**
   ```bash
   systemctl status mcp-memory.service
   journalctl -u mcp-memory.service --since "10 minutes ago"
   ```

**Solution:**
1. **Clean Process Conflicts:**
   ```bash
   # Stop systemd service
   sudo systemctl stop mcp-memory.service
   
   # Kill conflicting processes
   pkill -f "run_server.py"
   pkill -f "memory"
   
   # Wait for cleanup
   sleep 2
   
   # Start only systemd service
   sudo systemctl start mcp-memory.service
   ```

2. **Update systemd Service Config:**
   ```bash
   sudo systemctl cat mcp-memory.service  # Check current config
   sudo systemctl edit mcp-memory.service --full  # Update if needed
   sudo systemctl daemon-reload
   ```

### Problem: API Key Mismatch After Updates
**Symptoms:**
- systemd service has old API key
- Authentication failures after security updates

**Solution:**
1. **Update systemd Service:**
   ```bash
   sudo systemctl edit mcp-memory.service --full
   # Update Environment=MCP_API_KEY=new-secure-key
   sudo systemctl daemon-reload
   sudo systemctl restart mcp-memory.service
   ```

2. **Verify Key Consistency:**
   ```bash
   # Check service config
   sudo systemctl cat mcp-memory.service | grep MCP_API_KEY
   
   # Test API access
   curl -k -H "Authorization: Bearer new-key" https://server:8443/api/health
   ```

---

## Database Cleanup and Maintenance

### Problem: Multiple Redundant Database Files
**Symptoms:**
- Large disk usage from old database files
- Confusion about which database is active
- Old backup files taking space

**Safe Cleanup Process:**

1. **Identify Active Database:**
   ```bash
   # Check Claude Desktop config for active path
   grep -r "MCP_MEMORY_SQLITE_PATH" ~/.config/claude/
   
   # Verify active database
   sqlite3 "/active/path/sqlite_vec.db" "SELECT COUNT(*) FROM memories;"
   ```

2. **Create Fresh Backup:**
   ```bash
   cp "/active/path/sqlite_vec.db" "/backup/location/sqlite_vec_backup_$(date +%Y%m%d_%H%M%S).db"
   ```

3. **Safe Files to Remove:**
   ```bash
   # Old ChromaDB files (if migrated to SQLite-vec)
   rm -rf "/path/to/chroma_db/"
   rm "/path/to/chroma_export.json"
   
   # Old backup directories (check dates first!)
   rm -rf "/path/to/old_backups_from_months_ago/"
   
   # Staging/temporary databases
   rm "/path/to/sqlite_vec_staging.db"
   
   # Cache directories (will regenerate)
   rm -rf "/path/to/st_cache/"
   
   # Empty directories
   rmdir "/path/to/empty_dirs/"
   ```

4. **Keep These Files:**
   ```bash
   # Active database and WAL files
   sqlite_vec.db          # Main database
   sqlite_vec.db-shm      # Shared memory file
   sqlite_vec.db-wal      # Write-ahead log
   
   # Recent backup
   sqlite_vec_backup_YYYYMMDD_HHMMSS.db
   ```

5. **Verification:**
   ```bash
   # Test database integrity
   sqlite3 "/path/to/sqlite_vec.db" "PRAGMA integrity_check;"
   
   # Verify memory count unchanged
   sqlite3 "/path/to/sqlite_vec.db" "SELECT COUNT(*) FROM memories;"
   
   # Test Claude Desktop still works
   # (Check memory count in UI)
   ```

**Disk Space Savings:**
Typical cleanup can free 100-200MB+ from:
- Old ChromaDB files (10-50MB)
- Sentence transformer caches (50-100MB) 
- Old backup directories (varies)
- Export/staging files (varies)

---

## Configuration Conflicts

### Problem: SSH Access Issues to Remote Server
**Symptoms:**
- `ssh user@hostname.local` fails
- "Permission denied (publickey,password)"

**Solution:**
Use IP address instead of hostname:
```bash
# Instead of: ssh user@hostname.local  
# Use: ssh user@192.168.x.x
ssh hkr@10.0.1.30
```

**Root Cause:** mDNS resolution or SSH key configuration issues.

### Problem: Wrong systemd Service Name
**Symptoms:**
- `systemctl status mcp-memory-service` not found
- Service exists but with different name

**Diagnosis:**
```bash
systemctl list-units --type=service | grep -i mcp
systemctl list-units --type=service | grep -i memory
```

**Common Service Names:**
- `mcp-memory.service`
- `mcp-memory-service.service`  
- `mcp-http-dashboard.service`

---

## Remote Server Issues

### Problem: Service Restarts But Version Doesn't Update
**Symptoms:**
- Git checkout to new tag successful
- Health endpoint shows old version
- systemd restart doesn't pick up changes

**Solution:**
1. **Verify Git State:**
   ```bash
   ssh user@server
   cd /path/to/repo
   git log --oneline -3
   git describe --tags
   ```

2. **Force Clean Restart:**
   ```bash
   # Stop service completely
   sudo systemctl stop mcp-memory.service
   
   # Kill any remaining processes  
   pkill -f "run_server"
   
   # Clear Python cache
   find . -name "*.pyc" -delete
   find . -name "__pycache__" -type d -exec rm -rf {} +
   
   # Start fresh
   sudo systemctl start mcp-memory.service
   ```

3. **Verify Version Update:**
   ```bash
   curl -k https://server:8443/api/health
   curl -k https://server:8443/openapi.json | grep version
   ```

### Problem: Physical Server Restart Concerns
**Symptoms:**
- Manual processes won't auto-start
- Uncertainty about service auto-start

**Prevention:**
1. **Ensure systemd Service is Enabled:**
   ```bash
   sudo systemctl enable mcp-memory.service
   sudo systemctl is-enabled mcp-memory.service  # Should return "enabled"
   ```

2. **Test Service Configuration:**
   ```bash
   sudo systemctl cat mcp-memory.service  # Verify paths and environment
   ```

3. **Simulation Test:**
   ```bash
   # Simulate restart scenario
   sudo systemctl stop mcp-memory.service
   pkill -f "run_server"  # Kill manual processes
   sudo systemctl start mcp-memory.service
   # Verify it starts properly
   ```

---

## Best Practices for Prevention

### Version Management
- **Single Source of Truth:** Maintain version only in `pyproject.toml` and `__init__.py`
- **Dynamic Imports:** Use `from . import __version__` everywhere else
- **Semantic Versioning:** Follow semver for version bumps
- **Tag Releases:** Always tag with `git tag -a vX.Y.Z`

### Database Management  
- **Regular Backups:** Automated backups before major changes
- **Path Consistency:** Same database path across all configurations
- **Health Monitoring:** Regular integrity checks
- **Cleanup Schedule:** Monthly cleanup of old files

### Deployment Practices
- **Single Service Instance:** Avoid multiple processes on same port
- **Environment Consistency:** Same environment variables across tools
- **Gradual Updates:** Test locally before remote deployment
- **Rollback Plan:** Keep previous version tags for quick rollback

### Monitoring and Maintenance
- **Health Endpoints:** Regular checks of `/api/health`
- **Log Monitoring:** Monitor systemd service logs
- **Disk Space:** Monitor database and cache growth
- **Performance:** Track memory counts and query times

---

## Quick Reference Commands

### Health Checks
```bash
# Database integrity
sqlite3 "/path/to/db" "PRAGMA integrity_check;"

# Memory count
sqlite3 "/path/to/db" "SELECT COUNT(*) FROM memories;"

# Service status  
systemctl status mcp-memory.service

# API health
curl -k https://server:8443/api/health
```

### Emergency Recovery
```bash
# Stop all services
sudo systemctl stop mcp-memory.service
pkill -f "run_server"

# Restore from backup
cp backup.db sqlite_vec.db

# Restart clean
sudo systemctl start mcp-memory.service
```

### Version Information
```bash
# Git version
git describe --tags

# API version
curl -k https://server:8443/api/health | jq .version

# Package version  
python -c "from src.mcp_memory_service import __version__; print(__version__)"
```

---

## Security Issues

### Problem: Cloudflare API Tokens Exposed in Git Repository
**Symptoms:**
- API tokens accidentally committed to git repository
- Need to revoke and rotate tokens for security
- Cannot find tokens in Cloudflare dashboard (OAuth account)

**Root Cause:**
Personal configuration files (`.claude/settings.local.json`) containing API tokens were tracked in git.

**Solution:**

1. **Find Account-Level API Tokens:**
   ```
   # For OAuth/Gmail accounts, tokens are at account level, not user profile
   https://dash.cloudflare.com/{account-id}/api-tokens
   # NOT at: https://dash.cloudflare.com/profile/api-tokens
   ```

2. **Revoke Exposed Tokens:**
   - Locate the exposed token in account API tokens section
   - Click "Delete" to revoke immediately
   - Verify token is no longer active

3. **Create New Token:**
   ```
   Token name: MCP-Memory-Service-Secure
   Permissions:
   - Account:D1:Edit
   - Account:Vectorize:Edit
   Account Resources: Include - Your Account
   IP Address Filtering: Your IP (recommended)
   ```

4. **Clean Git History:**
   ```bash
   # Remove sensitive files from git tracking
   git rm --cached .claude/settings.local.json*

   # Remove from entire git history
   git filter-branch --force --index-filter \
     'git rm --cached --ignore-unmatch .claude/settings.local.json*' \
     --prune-empty --tag-name-filter cat -- --all

   # Force push cleaned history
   git push --force origin main
   ```

5. **Prevent Future Exposure:**
   ```bash
   # Add to .gitignore
   echo ".claude/settings.local.json*" >> .gitignore
   echo "scripts/.claude/settings.local.json*" >> .gitignore
   git add .gitignore && git commit -m "protect sensitive configs"
   ```

**Security Notes:**
- IP address restrictions on tokens significantly reduce risk
- Account-level tokens are correct for service applications
- Always complete git history cleanup even if risk seems minimal

---

This troubleshooting guide should help the community avoid and resolve common issues encountered during MCP Memory Service deployment and maintenance.