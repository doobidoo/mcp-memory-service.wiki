# Installation & Setup Guide

**Version**: 8.9.0+
**Last Updated**: 2025-10-27
**Supports**: Hybrid (recommended), SQLite-vec, Cloudflare backends

This guide consolidates all installation methods for MCP Memory Service across all platforms and use cases.

> **🆕 v8.9.0 Highlights**: Zero database locks with auto-configured SQLite pragmas, PyPI installation support. **Default backend is SQLite-Vec** (out-of-box, no credentials needed). Hybrid backend is recommended for production deployments with Cloudflare credentials configured.

## 🚀 Quick Start (Recommended)

### Option 1: PyPI Installation (Simplest)

The fastest way to get started - install from PyPI and configure manually:

```bash
# Install from PyPI
pip install mcp-memory-service

# Or with uv (faster)
uv pip install mcp-memory-service

# Then configure Claude Desktop (see Claude Desktop Integration section below)
```

### Option 2: Universal Installer (All Platforms)

Full interactive installer with automatic platform detection and configuration:

```bash
# Clone the repository
git clone https://github.com/doobidoo/mcp-memory-service.git
cd mcp-memory-service

# Run the universal installer
python install.py
```

**What this does:**
- ✅ Detects your operating system and hardware
- ✅ Installs optimal dependencies for your system
- ✅ Configures the best storage backend (SQLite-vec recommended)
- ✅ Sets up environment variables
- ✅ Generates secure API key
- ✅ Optionally installs as system service

---

## 📋 Prerequisites

### System Requirements
- **Python**: 3.10 or newer (3.11+ recommended)
- **Memory**: 4GB RAM minimum (8GB+ recommended)
- **Storage**: 2GB free space
- **OS**: Windows 10+, macOS 10.15+, or Linux (Ubuntu 18.04+)

### Hardware Optimization

**🖥️ Legacy Hardware (2013-2017 Intel Macs, older systems)**
```bash
python install.py --legacy-hardware
```
- Uses SQLite-vec backend (lightweight)
- CPU-only inference optimization
- Reduced memory footprint

**🚀 Modern Hardware (M1/M2/M3 Macs, GPU systems)**
```bash
python install.py
```
- Uses optimal backend for your system
- GPU acceleration when available
- Full feature set enabled

---

## 🎯 Installation by Use Case

### 1. Claude Desktop Integration (Most Common)

For using MCP Memory Service with Claude Desktop:

```bash
# Install with MCP protocol support
python install.py --claude-desktop

# Follow the output instructions to update your Claude Desktop config
# Typically adds this to ~/.claude/config.json:
```

```json
{
  "mcpServers": {
    "memory": {
      "command": "uv",
      "args": ["--directory", "/path/to/mcp-memory-service", "run", "memory", "server"],
      "env": {
        "MCP_MEMORY_STORAGE_BACKEND": "sqlite_vec"
      }
    }
  }
}
```

### 2. Claude Code Integration (Developers)

For Claude Code with memory awareness:

```bash
# Install with Claude Code hooks
python install.py --claude-code

# Install memory awareness hooks
python scripts/install_claude_hooks.py
```

See our **[Claude Code Commands Wiki](./Claude-Code-Commands-Wiki)** for complete setup.

### 3. HTTP API / Web Dashboard

For REST API access and web interface:

```bash
# Install with HTTP API enabled
python install.py --http-api

# Start the web server
uv run memory server --http
```

Access at: `https://localhost:8000`

### 4. System Service (Auto-start)

For always-on background operation:

```bash
# Install as system service
python install.py --service

# Or install manually after regular installation:
python scripts/install_service.py
```

---

## 🖥️ Platform-Specific Instructions

### macOS

#### Intel Macs (2015-2020)
```bash
# For older Intel Macs - optimized for compatibility
python install.py --legacy-hardware

# If using Homebrew Python (recommended for older systems)
python install.py --legacy-hardware --homebrew-torch
```

#### Apple Silicon Macs (M1/M2/M3)
```bash
# Standard installation with MPS acceleration
python install.py

# Verify MPS acceleration is working
python -c "import torch; print('MPS available:', torch.backends.mps.is_available())"
```

**macOS-Specific Notes:**
- Uses MPS acceleration on Apple Silicon
- Automatically handles Homebrew PyTorch if needed
- LaunchAgent service integration for auto-start

### Windows

#### Windows 10/11
```bash
# Standard Windows installation
python install.py

# For service installation (requires Administrator):
python install.py --service
```

**Windows-Specific Features:**
- Windows Service integration
- DirectML acceleration support (where available)
- PowerShell automation scripts included

### Linux (Ubuntu/Debian)

#### Standard Installation
```bash
# Install dependencies first
sudo apt update
sudo apt install python3.10 python3.10-venv python3-pip git

# Run installer
python3 install.py

# For system service
sudo python3 install.py --service
```

#### Advanced Linux Setup
```bash
# For CUDA acceleration (if available)
python install.py --cuda

# For ROCm acceleration (AMD GPUs)
python install.py --rocm
```

**Linux-Specific Features:**
- Systemd service integration
- CUDA/ROCm GPU acceleration
- Multi-user service configuration

---

## 🐳 Docker Installation

### Quick Docker Setup

**For MCP Protocol (Claude Desktop, VS Code):**
```bash
docker-compose up -d
```

**For HTTP API (REST API, Web Dashboard):**
```bash
docker-compose -f docker-compose.http.yml up -d
curl http://localhost:8000/api/health
```

### Docker Configuration

Create `.env` file for customization:
```bash
# Storage backend
MCP_MEMORY_STORAGE_BACKEND=sqlite_vec

# HTTP API settings  
MCP_HTTP_ENABLED=true
MCP_HTTP_PORT=8000

# Security
MCP_API_KEY=your-secure-api-key-here
```

---

## 📁 Storage Backend Configuration

### SQLite-vec (Recommended)
- **Best for**: Single-user, local development, high performance
- **Performance**: ~5ms query time
- **Setup**: Default in v6.3.0+

```bash
export MCP_MEMORY_STORAGE_BACKEND=sqlite_vec
```

### Milvus (Multi-client / Enterprise)
- **Best for**: Team collaboration, large-scale deployments, multiple clients
- **Performance**: ~10-20ms query time
- **Setup**: Requires Milvus server (see [Advanced Configuration](./04-Advanced-Configuration))

```bash
export MCP_MEMORY_STORAGE_BACKEND=milvus
```

### Cloudflare (Production)
- **Best for**: Production deployments, global scale
- **Performance**: Network dependent
- **Setup**: Requires API tokens

```bash
export MCP_MEMORY_STORAGE_BACKEND=cloudflare
export CLOUDFLARE_API_TOKEN="your-token"
export CLOUDFLARE_ACCOUNT_ID="your-account"
```

---

## 🔧 Service Installation (Auto-Start)

### Cross-Platform Service Installer

```bash
# Automatic platform detection
python scripts/install_service.py

# Service management commands
python scripts/install_service.py --status   # Check status
python scripts/install_service.py --start    # Start service
python scripts/install_service.py --stop     # Stop service  
python scripts/install_service.py --restart  # Restart service
```

### Platform-Specific Service Management

**Windows:**
```powershell
net start MCPMemoryService
net stop MCPMemoryService
sc query MCPMemoryService
```

**macOS:**
```bash
launchctl load ~/Library/LaunchAgents/com.mcp.memory-service.plist
launchctl unload ~/Library/LaunchAgents/com.mcp.memory-service.plist
launchctl list | grep com.mcp.memory-service
```

**Linux:**
```bash
systemctl --user start mcp-memory
systemctl --user stop mcp-memory
systemctl --user status mcp-memory
```

---

## ⚙️ Configuration

### Environment Variables

Essential configuration options:

```bash
# Storage Backend
export MCP_MEMORY_STORAGE_BACKEND=sqlite_vec  # sqlite_vec, cloudflare, hybrid, or milvus

# HTTP API
export MCP_HTTP_ENABLED=true
export MCP_HTTP_PORT=8000
export MCP_HTTPS_ENABLED=true

# Security  
export MCP_API_KEY="$(openssl rand -base64 32)"

# Service Discovery
export MCP_MDNS_ENABLED=true
export MCP_MDNS_SERVICE_NAME=memory

# Performance
export MAX_RESULTS_PER_QUERY=10
export SIMILARITY_THRESHOLD=0.7
```

### Configuration Files

Configuration is stored in:
- **Config**: `~/.mcp_memory_service/service_config.json`
- **Logs**: `~/.mcp_memory_service/logs/`
- **Data**: Platform-specific (see storage backend docs)

---

## ✅ Verification & Testing

### Basic Functionality Test

```bash
# Test the installation
python scripts/verify_environment.py

# Test memory operations
uv run memory store "Test memory for installation verification"
uv run memory recall "test installation"
uv run memory health
```

### API Testing (if HTTP enabled)

```bash
# Health check
curl -k https://localhost:8000/api/health

# Store a memory
curl -k -X POST https://localhost:8000/api/memories \
  -H "Content-Type: application/json" \
  -d '{"content": "API test memory"}'

# Search memories
curl -k -X POST https://localhost:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query": "API test"}'
```

---

## 🚨 Troubleshooting

### Common Issues

**Installation Fails with Permission Errors:**
```bash
# Use virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
# or
venv\Scripts\activate.bat  # Windows
python install.py
```

**Port Already in Use:**
```bash
# Change the port
export MCP_HTTP_PORT=8001
```

**Service Won't Start:**
```bash
# Check logs
tail -f ~/.mcp_memory_service/logs/mcp-memory-service.log

# Verify configuration
python scripts/verify_environment.py
```

**Dependencies Issues:**
```bash
# Reinstall dependencies
pip install --force-reinstall -e .
```

### Platform-Specific Troubleshooting

**macOS:** See [Intel Macs (2015-2020) - Legacy Hardware Setup](./02-Platform-Setup-Guide#intel-macs-2015-2020---legacy-hardware-setup) for older Mac issues

**Windows:** Check Windows Service logs in Event Viewer

**Linux:** Use `journalctl --user -u mcp-memory` for service logs

---

## 📋 Next Steps

After successful installation:

1. **🧠 [Claude Code Integration](./Claude-Code-Commands-Wiki)** - Complete development workflow
2. **⚡ [Quick Reference](./Claude-Code-Commands-Wiki)** - Essential commands  
3. **🏷️ [Tag Management](./04-Advanced-Configuration)** - Organize your memories
4. **🔧 [Troubleshooting](./07-TROUBLESHOOTING)** - Fix common issues
5. **🚀 [Performance Optimization](./05-Performance-Optimization)** - Speed improvements and benchmarks

---

## 🆘 Getting Help

- **🔧 Issues**: [GitHub Issues](https://github.com/doobidoo/mcp-memory-service/issues)
- **💬 Discussions**: [GitHub Discussions](https://github.com/doobidoo/mcp-memory-service/discussions)  
- **📖 Documentation**: [Wiki Home](./Home)
- **🔍 Troubleshooting**: [Troubleshooting Guide](./07-TROUBLESHOOTING)

---

*This guide consolidates information from multiple previous installation guides for a single, comprehensive reference.*
---

## 📚 Documentation | 🚀 Features | 🤖 Automation | 🌟 Community

**Documentation**: [Home](./Home) • [Installation](./01-Installation-Guide) • [Integration](./03-Integration-Guide) • [Troubleshooting](./07-TROUBLESHOOTING)

**Features**: [All 33 Features](./10-Complete-Feature-List) • [Memory Hooks](./Memory-Hooks-Complete-Guide) • [Web Dashboard](./Web-Dashboard-Guide) • [OAuth 2.1](./OAuth-2.1-Setup-Guide)

**Automation**: [Agent Guide](./11-Agent-Integrations-Guide) • [Cross-Repo Setup](./12-Using-Agents-in-Other-Repositories) • [Context Provider](./Context-Provider-Workflow-Automation)

**Community**: [GitHub](https://github.com/doobidoo/mcp-memory-service) • [Discussions](https://github.com/doobidoo/mcp-memory-service/discussions) • [Issues](https://github.com/doobidoo/mcp-memory-service/issues) • [Contribute](https://github.com/doobidoo/mcp-memory-service/blob/main/CONTRIBUTING.md)

---

**MCP Memory Service** • Zero database locks • 5ms reads • 85% accurate memory triggers • [MIT License](https://github.com/doobidoo/mcp-memory-service/blob/main/LICENSE)
