# MCP Memory Service Troubleshooting Guide

This guide covers common issues encountered during deployment, database management, and system maintenance. Based on real-world troubleshooting scenarios and solutions.

## Table of Contents
- [OAuth 2.1 Authentication Issues](#oauth-21-authentication-issues)
- [Version Synchronization Issues](#version-synchronization-issues)
- [Database and Storage Problems](#database-and-storage-problems)
- [Deployment and Service Management](#deployment-and-service-management)
- [Service Uses Wrong Backend After Port Conflict](#service-uses-wrong-backend-after-port-conflict-sqlite-vec-instead-of-hybrid)
- [Database Cleanup and Maintenance](#database-cleanup-and-maintenance)
- [Configuration Conflicts](#configuration-conflicts)
- [Backend Configuration Issues](#backend-configuration-issues)
- [Remote Server Issues](#remote-server-issues)
- [Security Issues](#security-issues)
- [macOS: Claude Desktop "Operation not permitted" Error](#macos-claude-desktop-operation-not-permitted-error)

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

### Problem: "Database is Locked" Error (✅ Fixed in v8.9.0)
**Symptoms:**
- Error: `sqlite3.OperationalError: database is locked`
- Concurrent HTTP + MCP server access fails
- Memory operations timeout or fail intermittently
- Multiple Claude Code/Desktop sessions cause conflicts

**Root Cause:**
Default SQLite `busy_timeout=5000ms` (5 seconds) is too short when multiple MCP servers and HTTP servers access the same database simultaneously.

**Solution (v8.9.0+):**
Add SQLite pragma configuration to your `.env` file:

```bash
# Add to .env file (v8.9.0+ recommended values)
MCP_MEMORY_SQLITE_PRAGMAS=busy_timeout=15000,cache_size=20000
```

**What These Pragmas Do:**
- `busy_timeout=15000`: Waits up to 15 seconds for lock to clear (vs default 5s)
- `cache_size=20000`: Increases page cache for better concurrent performance

**Verification:**
1. **Check Current Pragmas:**
   ```bash
   sqlite3 "/path/to/sqlite_vec.db" "PRAGMA busy_timeout;"
   sqlite3 "/path/to/sqlite_vec.db" "PRAGMA cache_size;"
   ```

2. **Test Concurrent Access:**
   ```bash
   # Start HTTP server
   uv run python scripts/server/run_http_server.py &

   # Run MCP server (Claude Desktop)
   uv run memory server

   # Both should work without lock errors
   ```

3. **Monitor Server Logs:**
   ```bash
   # Should see:
   # "Custom pragma from env: busy_timeout=15000"
   # "Custom pragma from env: cache_size=20000"
   tail -f /tmp/http_server.log | grep pragma
   ```

**For Existing Installations:**
If upgrading from pre-v8.9.0:
1. Add `MCP_MEMORY_SQLITE_PRAGMAS` to your `.env` file
2. Restart all MCP servers (Claude Desktop: Quit & Restart, Claude Code: `/mcp`)
3. Restart HTTP server if running

**Note**: v8.9.0 installer automatically configures these pragmas for new installations.

---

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


### Problem: Service Uses Wrong Backend After Port Conflict (sqlite-vec instead of hybrid)

**Symptoms:**
- Dashboard or `/api/health/detailed` shows `"backend": "sqlite-vec"` even though `.env` has `MCP_MEMORY_STORAGE_BACKEND=hybrid`
- Hybrid sync not running; `/api/sync/status` returns `"is_hybrid": false`
- Server logs contain: `[Errno 48] error while attempting to bind on address ... address already in use` followed by immediate shutdown

**Root Cause:**
A stale process (e.g., a directly-launched `uvicorn` or a previous server instance) already holds port 8000. The LaunchAgent / systemd service starts the new server, which initializes the hybrid backend successfully, but then fails to bind the port and shuts down immediately. The stale process remains active without the correct environment variables and defaults to `sqlite-vec`.

**Diagnosis:**
1. **Identify which process is actually serving port 8000:**
   ```bash
   ps aux | grep -E "uvicorn|run_http_server" | grep -v grep
   lsof -ti:8000
   ```

2. **Check startup log for the bind error:**
   ```bash
   # macOS (LaunchAgent)
   grep "address already in use" /tmp/mcp-http-server.err

   # Linux (systemd)
   journalctl -u mcp-memory.service | grep "address already in use"
   ```

3. **Verify whether hybrid is truly active (more reliable than the `backend` field):**
   ```bash
   curl -s -H "X-API-Key: $MCP_API_KEY" http://localhost:8000/api/sync/status | python3 -m json.tool
   # is_hybrid: true  →  Hybrid is active
   # is_hybrid: false →  Stale process is serving; hybrid never started
   ```

   > **v11 note:** In v11+, `health/detailed` reports `"backend": "sqlite-vec"` even when hybrid is running (it shows the primary backend type). Use `"storage_backend": "Hybrid (SQLite-vec + Cloudflare)"` or `/api/sync/status` → `is_hybrid` as the authoritative indicator.

**Solution:**
1. **Kill the stale process and let the service manager restart:**
   ```bash
   # Find and kill the process on port 8000
   lsof -ti:8000 | xargs kill

   # LaunchAgent (macOS) will restart automatically (KeepAlive=true)
   # For systemd: sudo systemctl restart mcp-memory.service
   ```

2. **Verify the new instance uses hybrid:**
   ```bash
   sleep 10
   curl -s -H "X-API-Key: $MCP_API_KEY" http://localhost:8000/api/sync/status | python3 -m json.tool
   # Expected: "is_hybrid": true, "status": "synced"
   ```

**Prevention:**
Add a pre-start cleanup to your service configuration to free the port before binding:

```bash
# macOS LaunchAgent — add a short pre-start script or use:
lsof -ti:8000 | xargs kill -9 2>/dev/null; true

# Linux systemd — add to [Service] section:
ExecStartPre=/bin/sh -c "fuser -k 8000/tcp 2>/dev/null; true"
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

## Backend Configuration Issues

### Problem: Missing Memories in Dashboard
**Symptoms:**
- Dashboard shows fewer memories than expected
- Today's memories not visible in dashboard
- Memory count discrepancy between services
- Different memory counts in Claude Code vs Dashboard

**Root Cause:**
Backend mismatch between services - Dashboard querying one backend (e.g., SQLite-vec) while Claude Code stores to another (e.g., Cloudflare).

**Diagnosis Steps:**
1. **Check Backend Configuration:**
   ```bash
   # Check dashboard backend
   curl -s "http://localhost:8889/api/health/detailed" | python3 -c "import sys, json; d=json.load(sys.stdin); print('Backend:', d['storage'].get('backend'))"

   # Check Claude Code MCP config
   cat ~/.claude.json | grep -A10 "memory.*mcp"
   ```

2. **Verify Memory Counts:**
   ```bash
   # SQLite-vec count
   sqlite3 "$MCP_MEMORY_SQLITE_PATH" "SELECT COUNT(*) FROM memories;"

   # Cloudflare count (via API)
   curl -s "http://localhost:8889/api/health/detailed" | python3 -c "import sys, json; d=json.load(sys.stdin); print('Total:', d['storage'].get('total_memories'))"
   ```

3. **Check Last Update Times:**
   ```bash
   # Last memory in SQLite-vec
   sqlite3 "$MCP_MEMORY_SQLITE_PATH" "SELECT datetime(MAX(created_at), 'unixepoch') FROM memories;"

   # Today's memories count
   sqlite3 "$MCP_MEMORY_SQLITE_PATH" "SELECT COUNT(*) FROM memories WHERE date(created_at, 'unixepoch') = date('now');"
   ```

**Solution:**
Use **Hybrid backend** for automatic synchronization:

```bash
# Stop current dashboard
pkill -f "uvicorn.*8889"

# Start with Hybrid backend
MCP_MEMORY_STORAGE_BACKEND=hybrid \
CLOUDFLARE_API_TOKEN=your-token \
CLOUDFLARE_ACCOUNT_ID=your-account-id \
CLOUDFLARE_D1_DATABASE_ID=your-db-id \
CLOUDFLARE_VECTORIZE_INDEX=mcp-memory-index \
MCP_MEMORY_SQLITE_PATH="/path/to/sqlite_vec.db" \
MCP_HTTP_ENABLED=true \
MCP_OAUTH_ENABLED=false \
uv run python -m uvicorn src.mcp_memory_service.web.app:app --host 127.0.0.1 --port 8889

# Monitor sync progress
curl -s "http://localhost:8889/api/health/sync-status"
```

**Prevention:**
- Always use Hybrid backend for production
- Verify `MCP_MEMORY_STORAGE_BACKEND` matches across all services
- Check `/api/health/detailed` shows expected backend before assuming bugs

### Problem: Environment Variables Not Loading
**Symptoms:**
- Service uses SQLite-vec despite Cloudflare configuration in `.env`
- Backend configuration in `.env` file ignored
- CLI defaults override environment settings

**Root Cause:**
CLI default parameters override environment variables (fixed in v6.16.0+).

**Solution:**
1. **Upgrade to v6.16.0 or later:**
   ```bash
   git pull origin main
   git checkout v6.16.0  # or later
   uv sync
   ```

2. **Verify `.env` File Location:**
   ```bash
   # Must be in project root
   ls -la .env
   cat .env | grep MCP_MEMORY_STORAGE_BACKEND
   ```

3. **Use Explicit Environment Variables:**
   ```bash
   # Set explicitly when starting service
   export MCP_MEMORY_STORAGE_BACKEND=cloudflare
   export CLOUDFLARE_API_TOKEN=your-token
   # ... other vars

   uv run memory server
   ```

4. **Validate Configuration:**
   ```bash
   # Check what backend is actually loaded
   uv run python -c "from mcp_memory_service.config import STORAGE_BACKEND; print(f'Backend: {STORAGE_BACKEND}')"
   ```

### Problem: Cloudflare Authentication Failures
**Symptoms:**
- "Invalid API Token" errors
- "Error 9109: Cannot use access token from location"
- API requests return 401 Unauthorized
- Vectorize API fails but D1 works

**Root Causes:**
- Invalid or expired API token
- IP address restrictions (VPN blocking access)
- Insufficient permissions for Vectorize/D1/Workers AI

**Diagnosis:**
```bash
# Test Cloudflare connectivity
python scripts/validation/diagnose_backend_config.py

# Manual token verification
curl -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  https://api.cloudflare.com/client/v4/user/tokens/verify

# Test D1 access
curl -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/d1/database/$CLOUDFLARE_D1_DATABASE_ID/query" \
  -X POST -d '{"sql":"SELECT 1"}'
```

**Solution:**
1. **Regenerate API Token:**
   - Go to Cloudflare Dashboard → Account → API Tokens
   - Delete old token
   - Create new token with permissions:
     - Account:D1:Edit
     - Account:Vectorize:Edit
     - Account:Workers AI:Edit

2. **Configure IP Restrictions (IPv6 Warning!):**

   > **IMPORTANT: IPv6 Privacy Extensions can silently break API access.**
   > Most operating systems (macOS, Windows, Linux) rotate temporary IPv6 addresses every few hours (RFC 4941). Python's httpx/aiohttp **prefer IPv6** when available. If your Cloudflare token uses IP Address Filtering with only IPv4 addresses, API calls from Python will fail with `403 Forbidden` or `"Cannot use the access token from location: <ipv6>"` — even though `curl` works fine (it may default to IPv4).
   >
   > **Symptoms:** Sync not running, `secondary_backend: None`, `sync_enabled: false` in health check.
   >
   > **Solutions (pick one):**
   > - **Recommended:** Remove IP Address Filtering entirely (the token itself is the secret)
   > - Add your IPv6 **/64 network** (e.g., `2a02:xxxx:xxxx:xxxx::/64`) to cover rotating addresses
   > - Add both your IPv4 AND IPv6 /64 network
   >
   > **Diagnostic:**
   > ```bash
   > # See which IP Python actually uses (may be IPv6!)
   > curl -s -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
   >   "https://api.cloudflare.com/client/v4/accounts"
   > # Look for: "Cannot use the access token from location: <ip>"
   >
   > # Check your current public IPs
   > curl -s4 https://ifconfig.me  # IPv4
   > curl -s6 https://ifconfig.me  # IPv6
   > ```

   - Check VPN IP if using VPN: `curl ifconfig.me`

3. **Update Credentials:**
   ```bash
   # Update .env file
   echo "CLOUDFLARE_API_TOKEN=new-token-here" >> .env

   # Update Claude Code config
   # Edit ~/.claude.json memory server env section
   ```

### Problem: Configuration File Conflicts
**Symptoms:**
- Multiple memory servers in `/mcp` command
- Unclear which configuration is active
- Conflicting backends between global and project configs
- Service connects to wrong backend

**Root Cause:**
Conflicting configurations in global (`~/.claude.json`) and project (`.mcp.json`) files.

**Diagnosis:**
```bash
# Check for duplicate configurations
grep -r "memory.*mcp" ~/.claude.json ~/.mcp.json 2>/dev/null

# List MCP servers
claude mcp list

# Verify active backend
curl -s "http://localhost:8889/api/health/detailed" | jq .storage.backend
```

**Solution - Single Source of Truth:**

1. **Use Global Config Only:**
   ```bash
   # Remove project-level memory server config
   # Edit .mcp.json and remove memory server entry

   # Keep only global config in ~/.claude.json
   ```

2. **Configuration Precedence:**
   - **Global**: `~/.claude.json` → Authoritative for MCP servers
   - **Project**: `.env` → Credentials only (no server config)
   - **Shell**: Environment variables → Runtime overrides

3. **Validate Single Instance:**
   ```bash
   # Should show only ONE memory server
   claude mcp list | grep memory

   # Restart Claude Code to apply
   ```

### Problem: Dashboard Connection Failures
**Symptoms:**
- Dashboard returns "401 Unauthorized"
- "Connection refused" errors
- OAuth blocking access to API endpoints
- Wrong port in configuration

**Root Causes:**
- OAuth enabled blocking local access
- Dashboard running on different port than expected
- MCP_HTTP_ENABLED not set
- Firewall blocking connections

**Diagnosis:**
```bash
# Check if dashboard is running
lsof -i :8889
lsof -i :8443

# Test health endpoint
curl -v http://localhost:8889/api/health

# Check OAuth status
curl http://localhost:8889/.well-known/oauth-authorization-server/mcp
```

**Solution:**
1. **Disable OAuth for Local Development:**
   ```bash
   # Add to environment or .env
   export MCP_OAUTH_ENABLED=false
   export MCP_HTTP_ENABLED=true

   # Restart dashboard
   pkill -f "uvicorn.*8889"
   uv run python -m uvicorn src.mcp_memory_service.web.app:app --host 127.0.0.1 --port 8889
   ```

2. **Fix Port Configuration:**
   ```bash
   # Check what port is actually running
   ps aux | grep uvicorn

   # Update hooks config if needed
   # ~/.claude/hooks/config.json
   # Change endpoint from 8443 to actual port
   ```

3. **Enable HTTP Server:**
   ```bash
   # Ensure HTTP server is enabled
   export MCP_HTTP_ENABLED=true

   # Start server with HTTP
   uv run memory server --http
   ```

### Problem: Claude Code Hooks Timeout
**Symptoms:**
- Session-start hooks timeout (>3 seconds)
- Claude Code slow to start
- MCP connection delays
- Hook initialization failures

**Root Cause:**
Cloudflare backend takes 5-10+ seconds to initialize due to network verification (D1 schema check, Vectorize index verification, R2 bucket checks).

**Solution - Use Hybrid Backend:**
```bash
# Update ~/.claude/hooks/config.json
{
  "memoryService": {
    "mcp": {
      "serverCommand": ["uv", "run", "memory", "server", "-s", "hybrid"],
      "serverWorkingDir": "/path/to/mcp-memory-service"
    }
  }
}
```

**Benefits:**
- **~100ms initialization** (vs 5-10s for Cloudflare)
- **Background sync** to Cloudflare
- **Works offline** with graceful degradation
- **Automatic failover** if Cloudflare unavailable

**Verification:**
```bash
# Test hook initialization time
time node ~/.claude/hooks/core/session-start.js

# Should complete in < 2 seconds
# Check for hybrid backend in output
```

### Problem: Duplicate MCP Server Configurations
**Symptoms:**
- Multiple "memory" entries in `/mcp` command
- Old servers pointing to dead remote hosts
- Configuration confusion across projects
- Service connects to wrong backend

**Root Cause:**
Legacy configurations not cleaned up after migration or server changes.

**Solution:**
1. **Identify All Memory Servers:**
   ```bash
   # Global config
   grep -A20 '"memory"' ~/.claude.json

   # Project configs
   find ~ -name ".mcp.json" -exec grep -l "memory" {} \;
   ```

2. **Remove Duplicate Configurations:**
   ```bash
   # Remove old server entries
   claude mcp remove old-memory-server

   # Keep only one authoritative config in ~/.claude.json
   ```

3. **Clean Project Overrides:**
   ```bash
   # Edit each .mcp.json found
   # Remove "memory" or "memory-service" entries
   # Let global config be authoritative
   ```

4. **Verify Single Configuration:**
   ```bash
   # Should show exactly ONE memory server
   claude mcp list

   # Restart Claude Code
   ```

### Configuration Best Practices

**1. Backend Selection:**
- ✅ **Production**: Hybrid backend (fast + cloud sync)
- ✅ **Development**: SQLite-vec (local only)
- ✅ **Team**: Cloudflare (shared cloud storage)
- ❌ **Never**: Mix backends without sync strategy

**2. Configuration Management:**
- ✅ Single global MCP config in `~/.claude.json`
- ✅ Project `.env` for credentials only
- ✅ Explicit environment variables for clarity
- ❌ Duplicate memory server configs in projects

**3. Validation Checklist:**
```bash
# Before reporting bugs, verify:
1. Check backend: curl -s http://localhost:8889/api/health/detailed | jq .storage.backend
2. Verify env vars: env | grep MCP_MEMORY
3. Count memories in each backend
4. Test configuration: python scripts/validation/diagnose_backend_config.py
5. Check service logs for initialization errors
```

**4. Debugging Methodology:**
1. **Don't assume bugs first** - Check configuration
2. **Verify data location** - Where is memory stored vs where is service looking?
3. **Check service configs separately** - Claude Code ≠ Dashboard ≠ CLI
4. **Test assumptions** - Count memories in each backend independently
5. **Follow the data** - Trace memory from storage to retrieval

### Problem: MCP Tool Calls Time Out via stdio (Stale Cloudflare Connection)
**Symptoms:**
- The MCP client (or an aggregating gateway such as MCPlex) lists the memory tools fine, but **every** `tools/call` (`memory_store`, `memory_search`, `memory_list`) times out after ~30s.
- Tool discovery (`list_tools`) works — only the actual calls hang.
- The HTTP server (`run_http_server.py`) on the same machine is healthy (`/api/health` → 200).
- Typically appears after the stdio server has been running for **days**.

**Root Cause:**
With `MCP_MEMORY_STORAGE_BACKEND=hybrid`, the stdio server holds a persistent HTTPS connection to Cloudflare for the secondary store. In a long-lived stdio child this connection can go **stale / half-open** with no client-side timeout, so the first storage operation blocks on it indefinitely and every call hits the client's 30s timeout. `list_tools` touches no storage, so it stays responsive — which masks the problem and makes it look like a config issue rather than a hung socket.

> This is **distinct** from the missing-sync-owner case. `MCP_HYBRID_SYNC_OWNER=http` (so only the HTTP server owns Cloudflare sync) is necessary, but even with it set correctly a multi-day process can still hang on a stale connection. The cure is a restart, not a config change.

**Diagnosis Steps:**
```bash
# 1. Find the stdio memory child and how long it has been up
pgrep -fl mcp_memory_service.server
ps -o pid,etime -p <pid>          # multi-day ELAPSED is the smell

# 2. Confirm the env is already correct (should print http)
ps eww <pid> | tr ' ' '\n' | grep MCP_HYBRID_SYNC_OWNER

# 3. Look for a long-lived outbound HTTPS socket to Cloudflare
#    (Cloudflare ranges: IPv6 2606:4700::/32, IPv4 104.16.0.0/13)
lsof -p <pid> | grep -i https
```

**Fix — restart the process that spawns the stdio child** (gets a fresh connection):
```bash
# Spawned directly by an MCP client → restart that client.

# Spawned by a launchd-managed gateway (e.g. MCPlex):
launchctl kickstart -k gui/$(id -u)/<gateway-label>

# Verify: a NEW child with low ELAPSED, then any call returns instantly
pgrep -fl mcp_memory_service.server
# issue memory_list — should respond immediately, not time out
```

**Prevention:**
- Restart long-lived stdio servers periodically (e.g. a daily launchd job) to avoid stale sockets.
- Keep `MCP_HYBRID_SYNC_OWNER=http` on every non-HTTP consumer of the hybrid backend, so only the HTTP server talks to Cloudflare.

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
   IP Address Filtering: Your IP or None (see IPv6 warning below)
   # WARNING: If you use IP filtering, you MUST include your IPv6 /64 network!
   # Python prefers IPv6 — IPv4-only allowlists will silently fail.
   # Safest option: Remove IP filtering entirely.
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

## macOS: Claude Desktop "Operation not permitted" Error

### Problem: Wrapper Scripts Fail with Permission Error
**Symptoms:**
- Claude Desktop logs show: `/bin/bash: /path/to/script.sh: Operation not permitted`
- MCP server connects briefly then immediately disconnects
- Error persists even with Full Disk Access enabled for Claude.app in System Settings

**Root Cause:**
macOS App Sandbox blocks `exec` syscalls on scripts located in protected directories (`~/Documents`, `~/Desktop`, `~/Downloads`), even when Full Disk Access is granted. This is a security feature independent of FDA.

**Solution 1: Standalone Wrapper in Unprotected Location (Recommended)**

Create a self-contained wrapper outside protected directories:

```bash
mkdir -p ~/bin
cat > ~/bin/mcp-memory-wrapper.sh << 'EOF'
#!/bin/bash
set -e
PROJECT_DIR="$HOME/Documents/GitHub/mcp-memory-service"  # Adjust path

log() { echo "[mcp-memory-wrapper] $1" >&2; }

cleanup_orphans() {
    for pid in $(pgrep -f "mcp-memory-service" 2>/dev/null || true); do
        [ "$pid" = "$$" ] && continue
        ppid=$(ps -o ppid= -p "$pid" 2>/dev/null | tr -d ' ')
        [ "$ppid" = "1" ] && { log "Killing orphan: $pid"; kill -9 "$pid" 2>/dev/null || true; }
    done
}

find_uv() {
    for p in "$HOME/.local/bin/uv" "$HOME/.cargo/bin/uv"; do
        [ -x "$p" ] && echo "$p" && return
    done
    command -v uv 2>/dev/null || { log "ERROR: uv not found"; exit 1; }
}

log "Starting ($(uname -s))"
cleanup_orphans
exec "$(find_uv)" --directory "$PROJECT_DIR" run memory "$@"
EOF
chmod +x ~/bin/mcp-memory-wrapper.sh
```

Configure `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "memory": {
      "command": "/Users/YOUR_USERNAME/bin/mcp-memory-wrapper.sh",
      "args": [],
      "env": {
        "MCP_MEMORY_STORAGE_BACKEND": "hybrid",
        "MCP_MEMORY_SQLITE_PATH": "/Users/YOUR_USERNAME/Library/Application Support/mcp-memory/sqlite_vec.db"
      }
    }
  }
}
```

**Solution 2: Direct `uv` Call (Skip Wrapper)**

If you don't need orphan cleanup, call `uv` directly:
```json
{
  "mcpServers": {
    "memory": {
      "command": "/Users/YOUR_USERNAME/.local/bin/uv",
      "args": [
        "--directory", "/Users/YOUR_USERNAME/Documents/GitHub/mcp-memory-service",
        "run", "memory"
      ],
      "env": { ... }
    }
  }
}
```

**Key Points:**
- This is NOT a Full Disk Access issue—FDA is already granted
- The macOS sandbox blocks `exec` on protected directory scripts
- Moving the wrapper to `~/bin`, `/usr/local/bin`, or similar resolves it
- Using `uv --directory` instead of `cd` + `exec` avoids the restriction

---

This troubleshooting guide should help the community avoid and resolve common issues encountered during MCP Memory Service deployment and maintenance.
---

## 📚 Documentation | 🚀 Features | 🤖 Automation | 🌟 Community

**Documentation**: [Home](./Home) • [Installation](./01-Installation-Guide) • [Integration](./03-Integration-Guide) • [Troubleshooting](./07-TROUBLESHOOTING)

**Features**: [All 33 Features](./10-Complete-Feature-List) • [Memory Hooks](./Memory-Hooks-Complete-Guide) • [Web Dashboard](./Web-Dashboard-Guide) • [OAuth 2.1](./OAuth-2.1-Setup-Guide)

**Automation**: [Agent Guide](./11-Agent-Integrations-Guide) • [Cross-Repo Setup](./12-Using-Agents-in-Other-Repositories) • [Context Provider](./Context-Provider-Workflow-Automation)

**Community**: [GitHub](https://github.com/doobidoo/mcp-memory-service) • [Discussions](https://github.com/doobidoo/mcp-memory-service/discussions) • [Issues](https://github.com/doobidoo/mcp-memory-service/issues) • [Contribute](https://github.com/doobidoo/mcp-memory-service/blob/main/CONTRIBUTING.md)

---

**MCP Memory Service** • Zero database locks • 5ms reads • 85% accurate memory triggers • [MIT License](https://github.com/doobidoo/mcp-memory-service/blob/main/LICENSE)
