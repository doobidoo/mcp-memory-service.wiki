# MCP Memory Service Wiki

**Transform your AI interactions with persistent, searchable memory.**

MCP Memory Service is a powerful Model Context Protocol server that gives AI assistants like Claude perfect memory of your conversations, decisions, and development work. Build a personal knowledge base that grows smarter over time.

---

## 🚀 Quick Start

New to MCP Memory Service? Get up and running in minutes:

### 1. Install & Setup
```bash
# Clone and install
git clone https://github.com/doobidoo/mcp-memory-service.git
cd mcp-memory-service
python install.py

# Start the service
uv run memory server
```

### 2. Basic Usage
```bash
# Store important information
"Remember that we use JWT tokens with 24-hour expiration for authentication"

# Search your memories
"What did we decide about the database schema yesterday?"

# Recall by time
"Show me what we worked on last week"
```

### 3. Claude Code Integration
```bash
# Enable automatic memory awareness
cd claude-hooks
cp config.template.json config.json
# Edit config.json with your settings
node test-hooks.js
```

**✅ Ready!** Claude Code now has perfect memory of your project context.

---

## 📚 Documentation

### Core Guides
Essential guides to get you productive quickly:

| Guide | Description |
|-------|-------------|
| **[Installation Guide](./01-Installation-Guide)** | Complete setup for all platforms and backends |
| **[Platform Setup Guide](./02-Platform-Setup-Guide)** | Windows, macOS, Linux optimization |
| **[Integration Guide](./03-Integration-Guide)** | Claude Desktop, Claude Code, VS Code + 13 tools |
| **[Claude Code Commands & Hooks](./Claude-Code-Commands-Wiki)** | Complete guide to commands and automatic memory hooks |

### Advanced Topics
For power users and complex deployments:

| Guide | Description |
|-------|-------------|
| **[Advanced Configuration](./04-Advanced-Configuration)** | Integration patterns, best practices, workflows |
| **[Performance Optimization](./05-Performance-Optimization)** | Speed up queries, optimize resources, scaling |
| **[Development Reference](./06-Development-Reference)** | Claude Code hooks, API reference, debugging |

### Help & Reference
When you need answers:

| Resource | Description |
|----------|-------------|
| **[Troubleshooting](./07-TROUBLESHOOTING)** | Common issues and solutions |
| **[FAQ](./08-FAQ)** | Frequently asked questions |
| **[Examples](./09-Examples)** | Practical code examples and workflows |

---

## 🎯 Common Use Cases

### For Developers
- **Project Context**: Never lose track of architectural decisions
- **Bug Tracking**: Remember solutions to similar problems
- **Code Reviews**: Build institutional knowledge
- **Learning**: Track new technologies and patterns

### For Teams
- **Knowledge Sharing**: Distribute expertise across team members
- **Decision History**: Maintain context for future team members
- **Best Practices**: Evolve coding standards organically
- **Onboarding**: Help new members understand project history

### For AI Interactions
- **Persistent Context**: AI remembers your preferences and patterns
- **Better Responses**: More relevant suggestions based on history
- **Project Awareness**: AI understands your specific codebase
- **Continuous Learning**: Build up domain-specific knowledge

---

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   AI Clients    │    │  MCP Memory     │    │  Storage        │
│                 │    │  Service        │    │  Backends       │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ Claude Desktop  │◄──►│ MCP Protocol    │◄──►│ Hybrid (Rec)    │
│ Claude Code     │    │ HTTP/HTTPS API  │    │ SQLite-vec      │
│ VS Code         │    │ OAuth 2.1 Auth  │    │ ChromaDB        │
│ Custom Apps     │    │ Memory Manager  │    │ Cloudflare      │
│                 │    │ Search Engine   │    │ Custom Backend  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

**Key Features:**
- 🧠 **Semantic Search**: Find information by meaning, not just keywords
- 🏷️ **Smart Tagging**: Organize memories with flexible tag systems
- ⚡ **High Performance**: Sub-second search with optimized backends
- 🔐 **Enterprise Security**: OAuth 2.1 + API keys + encryption
- 🔌 **Extensible**: MCP protocol + REST APIs for any integration
- 🚀 **Team Collaboration**: Claude Code HTTP transport with auto-discovery

---

## 🚦 Getting Help

### Quick Support
- **Installation issues?** → [Installation Guide](./01-Installation-Guide)
- **Can't find something?** → [FAQ](./08-FAQ)
- **Service not working?** → [Troubleshooting](./07-TROUBLESHOOTING)
- **Need examples?** → [Examples](./09-Examples)

### Community & Support
- **GitHub Issues**: [Report bugs](https://github.com/doobidoo/mcp-memory-service/issues)
- **Discussions**: [Ask questions](https://github.com/doobidoo/mcp-memory-service/discussions)
- **Contribute**: [Pull requests welcome](https://github.com/doobidoo/mcp-memory-service/pulls)

---

## 📈 What's New

### 🚀 **v7.0.0 Major Release - OAuth 2.1 & Claude Code HTTP Transport**
- ✅ **OAuth 2.1 Dynamic Client Registration**: RFC 7591 & RFC 8414 compliant authentication
- ✅ **Claude Code HTTP Transport**: Zero-configuration team collaboration support
- ✅ **Auto-Discovery Endpoints**: Seamless OAuth client registration and authorization
- ✅ **Enterprise Security**: JWT authentication with RS256 signing and scope validation
- ✅ **Backward Compatibility**: All existing API key workflows continue unchanged

### Recent Features (v6.4.0+)
- ✅ **Documentation Revolution**: Streamlined guides, better navigation
- ✅ **Claude Code Memory Awareness**: Automatic project context loading
- ✅ **Performance Improvements**: Faster search, better resource usage
- ✅ **Hybrid Backend**: SQLite speed with Cloudflare synchronization

### Coming Soon
- 🤖 **AI-Powered Insights**: Automatic pattern recognition and suggestions
- 📊 **Advanced Analytics**: Usage patterns and knowledge mapping
- 🔧 **Enhanced OAuth Scopes**: Fine-grained permission management

---

*Ready to supercharge your AI interactions? Pick a guide above and start building your intelligent memory system today!*