# Exposing MCP Memory Service with ngrok

This guide explains how to securely expose your local MCP Memory Service to external clients using ngrok with authentication.

## Prerequisites
- MCP Memory Service running locally (default: https://localhost:8443)
- ngrok account (free tier works)
- ngrok CLI installed

## Setup Steps

### 1. Install and Configure ngrok
```bash
# Install ngrok (if not already installed)
# macOS: brew install ngrok
# Linux: snap install ngrok

# Add your authtoken
ngrok config add-authtoken YOUR_AUTHTOKEN
```

### 2. Start ngrok with Basic Authentication
```bash
ngrok http --url=YOUR-SUBDOMAIN.ngrok-free.app \
  --basic-auth="username:password" \
  https://localhost:8443 \
  --host-header=localhost
```

Replace:
- `YOUR-SUBDOMAIN` with your ngrok subdomain
- `username:password` with secure credentials
- `localhost:8443` with your service address

### 3. Configure MCP Clients

#### Option A: URL with Credentials
```
https://username:password@YOUR-SUBDOMAIN.ngrok-free.app
```

#### Option B: Authorization Header
```javascript
headers: {
  'Authorization': 'Basic ' + btoa('username:password')
}
```

## Troubleshooting

### DNS Resolution Issues
If using hostnames that don't resolve publicly, use IP addresses:
```bash
ngrok http --url=YOUR-SUBDOMAIN.ngrok-free.app \
  --basic-auth="username:password" \
  https://192.168.1.100:8443 \
  --host-header=original-hostname
```

### Persistent Configuration
Create `ngrok.yml`:
```yaml
version: 3
agent:
  authtoken: YOUR_AUTHTOKEN
tunnels:
  mcp-memory:
    proto: http
    addr: https://localhost:8443
    hostname: YOUR-SUBDOMAIN.ngrok-free.app
    host_header: localhost
```

Run with: `ngrok start mcp-memory --config ngrok.yml`

## Security Notes
- Always use strong passwords
- Consider IP whitelisting for additional security
- Monitor access logs at http://127.0.0.1:4040
- Rotate credentials regularly

## Example Session
```bash
# Start service with authentication
ngrok http --url=my-mcp.ngrok-free.app \
  --basic-auth="mcp:SecurePass123!" \
  https://localhost:8443

# Test connection
curl https://mcp:SecurePass123!@my-mcp.ngrok-free.app/api/health
```