# MCP Memory Service Wiki

**Transform development workflows with dual-layer memory intelligence.**

MCP Memory Service delivers bulletproof memory management for AI assistants like Claude. Combine AI-based Natural Memory Triggers (85%+ accuracy) with rule-based Context-Provider patterns (100% guaranteed coverage) for comprehensive, reliable memory that eliminates context switching and ensures critical knowledge is never lost.

---

## 🚀 Quick Start

New to MCP Memory Service? Get up and running in minutes:

### 1. Install & Setup

**Option A: PyPI (Simplest)**
```bash
# Install from PyPI
pip install mcp-memory-service

# Or with uv (faster)
uv pip install mcp-memory-service

# Start the service
memory server
```

**Option B: From Source**
```bash
# Clone and install
git clone https://github.com/doobidoo/mcp-memory-service.git
cd mcp-memory-service
python install.py

# Start the service
uv run memory server
```

### 2. Access Web Dashboard
```bash
# Start HTTP server (enables web interface)
uv run memory server --http

# Open dashboard in browser
open http://127.0.0.1:8000/
```

**Features:** Interactive search, document upload, analytics, bulk operations
**Guide:** [Web Dashboard Guide](./Web-Dashboard-Guide)

### 3. Basic Usage
```bash
# Store important information
"Remember that we use JWT tokens with 24-hour expiration for authentication"

# Search your memories
"What did we decide about the database schema yesterday?"

# Recall by time
"Show me what we worked on last week"
```

### 4. Advanced Memory Management (Recommended)
```bash
# Install Dual-Layer Memory Intelligence
cd claude-hooks
python install_hooks.py --natural-triggers

# Verify both systems active
node memory-mode-controller.js status  # Natural Memory Triggers: 85%+ AI accuracy
# Context-Provider Integration: 100% guaranteed patterns (automatic)

# Optimize for your workflow
node memory-mode-controller.js profile balanced  # or: speed_focused, memory_aware
```

**🚀 Result**: 100% guaranteed coverage for critical patterns + 85%+ AI enhancement = zero knowledge gaps!

---

## 🎯 Why Advanced Memory Management?

### The Problem with Traditional AI Memory
| Challenge | Impact | Business Cost |
|-----------|--------|---------------|
| **Inconsistent Retrieval** | 15% of critical patterns missed | 5-10 minutes searching per issue |
| **Manual Standards** | Team inconsistency | Code review overhead |
| **Generic Patterns** | Domain knowledge lost | Repeated problem-solving |
| **Context Switching** | Developer interruption | 30% productivity loss |

### The Dual-Layer Solution
```
🧠 Natural Memory Triggers (AI-Based)          🎯 Context-Provider (Rule-Based)
├── 85%+ accuracy for semantic detection       ├── 100% guaranteed pattern matching
├── Multi-tier performance optimization        ├── Project-specific intelligence
├── Adaptive learning from usage               ├── Automatic standards enforcement
└── Contextual understanding                   └── Zero-configuration operation
                              ↓
                    🚀 Complete Coverage with Zero Gaps
```

### Quantified Benefits
| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| **Pattern Detection** | 85% AI accuracy | 100% guaranteed + AI | **15% increase** |
| **Context Switching** | 5-10 minutes | < 30 seconds | **90% reduction** |
| **Commit Compliance** | ~60% adherence | 100% automatic | **40% improvement** |
| **Onboarding Speed** | 2-3 days | Immediate access | **60% faster** |

> **💡 Bottom Line**: Stop hunting for information. Start building with complete confidence that critical knowledge is always accessible.

---

## 📚 Documentation

### Core Guides
Essential guides to get you productive quickly:

| Guide | Description |
|-------|-------------|
| **[Installation Guide](./01-Installation-Guide)** | Complete setup for all platforms and backends |
| **[Platform Setup Guide](./02-Platform-Setup-Guide)** | Windows, macOS, Linux optimization |
| **[Integration Guide](./03-Integration-Guide)** | Claude Desktop, Claude Code, VS Code + 13 tools |
| **[Claude.ai Remote MCP Integration](./Claude-AI-Remote-MCP-Integration)** | Connect to claude.ai via HTTPS (Streamable HTTP + OAuth) |
| **[Web Dashboard Guide](./Web-Dashboard-Guide)** | 🆕 Interactive web interface, search, analytics, **Quality tab** (v9.3.0) |
| **[Memory Quality System Guide](./14-Memory-Quality-System-Guide)** | ✨ AI-powered quality scoring, local SLM, smart consolidation (v8.45.0+) |
| **[Memory Hooks & Natural Triggers](./Memory-Hooks-Complete-Guide)** | Complete guide to all memory hooks (v7.1.4) |
| **[Claude Code Commands](./Claude-Code-Commands-Wiki)** | Conversational memory commands for Claude Code |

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
| **[Troubleshooting](./07-TROUBLESHOOTING)** | Common issues and solutions ⭐ **NEW: Backend Configuration Issues** |
| **[FAQ](./08-FAQ)** | Frequently asked questions |
| **[Examples](./09-Examples)** | Practical code examples and workflows |
| **[Complete Feature List](./10-Complete-Feature-List)** | 🆕 All 33 features with examples and use cases |
| **[Agent Integrations Guide](./11-Agent-Integrations-Guide)** | 🆕 Workflow automation with Groq, Gemini, Amp CLI |
| **[Using Agents in Other Repositories](./12-Using-Agents-in-Other-Repositories)** | 🆕 Portable agent setup for Python, Node.js, Rust, Go |

### All Wiki Pages

Complete index of all guides (numbered series 01–19 + supplementary pages):

**Numbered Guides**
- [01 — Installation Guide](./01-Installation-Guide)
- [02 — Platform Setup Guide](./02-Platform-Setup-Guide)
- [03 — Integration Guide](./03-Integration-Guide)
- [04 — Advanced Configuration](./04-Advanced-Configuration)
- [05 — Performance Optimization](./05-Performance-Optimization)
- [06 — Development Reference](./06-Development-Reference)
- [07 — Troubleshooting](./07-TROUBLESHOOTING)
- [08 — FAQ](./08-FAQ)
- [09 — Examples](./09-Examples)
- [10 — Complete Feature List](./10-Complete-Feature-List)
- [11 — Agent Integrations Guide](./11-Agent-Integrations-Guide)
- [12 — Using Agents in Other Repositories](./12-Using-Agents-in-Other-Repositories)
- [13 — Development Roadmap](./13-Development-Roadmap)
- [14 — Contributor Promotion](./14-Contributor-Promotion)
- [14 — Memory Quality System Guide](./14-Memory-Quality-System-Guide)
- [15 — ONNX Quality Evaluation](./15-ONNX-Quality-Evaluation)
- [16 — Metadata Compression System](./16-Metadata-Compression-System)
- [17 — Quality Hooks Integration](./17-Quality-Hooks-Integration)
- [18 — Dashboard UI Guide](./18-Dashboard-UI-Guide)
- [19 — Graph Database Architecture](./19-Graph-Database-Architecture)

**Setup & Configuration**
- [Hybrid Setup Configuration](./Hybrid_Setup_Configuration)
- [Cloudflare Backup Sync Setup](./Cloudflare-Backup-Sync-Setup)
- [Cloudflare-Based Multi-Machine Sync](./Cloudflare-Based-Multi-Machine-Sync)
- [Backend Synchronization Guide](./Backend-Synchronization-Guide)
- [OAuth 2.1 Setup Guide](./OAuth-2.1-Setup-Guide)
- [Windows Hybrid Backend Setup](./Windows-Hybrid-Backend-Setup-Example)
- [Windows Setup Summary](./Windows-Setup-Summary-Example)

**Features & Integrations**
- [Memory Consolidation System Guide](./Memory-Consolidation-System-Guide)
- [Memory Hooks Complete Guide](./Memory-Hooks-Complete-Guide)
- [Natural Memory Triggers v7.1.0](./Natural-Memory-Triggers-v7.1.0)
- [Web Dashboard Guide](./Web-Dashboard-Guide)
- [Claude AI Remote MCP Integration](./Claude-AI-Remote-MCP-Integration)
- [Claude Code Commands Wiki](./Claude-Code-Commands-Wiki)
- [AppleScript Integration](./AppleScript-Integration-with-Memory)
- [Context Provider Workflow Automation](./Context-Provider-Workflow-Automation)
- [Screenshot Automation Guide](./Screenshot-Automation-Guide)

**Community & Governance**
- [Issue Templates](./Issue-Templates)
- [Pull Request Templates](./Pull-Request-Templates)
- [CONTRIBUTING ↗](https://github.com/doobidoo/mcp-memory-service/blob/main/CONTRIBUTING.md)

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
- **Intelligent Memory Awareness**: Automatic detection of memory-seeking patterns with 85%+ accuracy
- **Context-Aware Assistance**: Multi-tier semantic analysis provides relevant context in <50ms
- **Adaptive Learning**: System learns your preferences and optimizes trigger sensitivity
- **Git-Integrated Context**: Repository history enhances memory relevance and project understanding

---

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   AI Clients    │    │  MCP Memory     │    │ Storage Backend │
│                 │    │  Service v8.9   │    │                 │
│ • Claude Desktop│◄──►│ • MCP Protocol  │◄──►│ • Hybrid 🌟     │
│ • Claude Code   │    │ • HTTP Transport│    │   (5ms local +  │
│   (HTTP/OAuth)  │    │ • OAuth 2.1 Auth│    │    cloud sync)  │
│ • VS Code       │    │ • Memory Store  │    │ • SQLite-vec    │
│ • Cursor        │    │ • Semantic      │    │ • Cloudflare    │
│ • 13+ AI Apps   │    │   Search        │    │                 │
│ • Web Dashboard │    │ • Doc Ingestion │    │ Zero DB Locks ✅│
│   (Port 8888)   │    │ • Zero DB Locks │    │ Auto-Config ✅  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

**Key Features:**
- 🧠 **Intelligent Memory Triggers**: Automatic pattern detection with 85%+ accuracy
- ⚡ **Multi-Tier Performance**: 50ms instant → 150ms fast → 500ms intensive processing
- 🎮 **CLI Management**: Real-time configuration and performance monitoring
- 🏷️ **Git-Aware Context**: Repository integration for enhanced relevance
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
- **Become a code owner**: [Contributor Promotion](./14-Contributor-Promotion) — how trust and CODEOWNERS entries are earned

---

## 📈 What's New

### 🧠 **v7.1.3 - Enhanced Memory Awareness (Latest Release)**
- ✅ **Natural Memory Triggers**: Intelligent automatic memory retrieval during conversations
- ✅ **Mid-conversation Hooks**: Real-time memory injection as topics evolve
- ✅ **Performance Profiles**: Adaptive latency management (speed_focused, balanced, memory_aware)
- ✅ **Dual Protocol Support**: MCP primary with HTTP fallback for maximum reliability
- ✅ **Enhanced Git Analysis**: Automatic commit context and changelog integration

### 🚀 **v7.1.0 - Natural Memory Triggers**
- ✅ **Intelligent Trigger Detection**: Automatic memory retrieval using advanced semantic analysis
- ✅ **Multi-Tier Performance**: 50ms instant → 150ms fast → 500ms intensive processing
- ✅ **CLI Management System**: Real-time configuration with `memory-mode-controller.js`
- ✅ **Adaptive Learning**: 85%+ trigger accuracy with user preference optimization

### 🚀 **v7.0.0 - OAuth 2.1 & Claude Code HTTP Transport**
- ✅ **OAuth 2.1 Dynamic Client Registration**: RFC 7591 & RFC 8414 compliant authentication
- ✅ **Claude Code HTTP Transport**: Zero-configuration team collaboration support
- ✅ **Enterprise Security**: JWT authentication with RS256 signing and scope validation
- ✅ **Hybrid Backend**: SQLite speed with Cloudflare synchronization

### Coming Soon
- 🤖 **Enhanced AI Insights**: Advanced pattern recognition with Natural Memory Triggers data
- 📊 **Usage Analytics**: Memory trigger effectiveness and optimization recommendations
- 🔧 **Team Memory Sharing**: Collaborative memory awareness across development teams

---

*Ready to supercharge your AI interactions? Pick a guide above and start building your intelligent memory system today!*
---

## 📚 Documentation | 🚀 Features | 🤖 Automation | 🌟 Community

**Documentation**: [Home](./Home) • [Installation](./01-Installation-Guide) • [Integration](./03-Integration-Guide) • [Troubleshooting](./07-TROUBLESHOOTING)

**Features**: [All 33 Features](./10-Complete-Feature-List) • [Memory Hooks](./Memory-Hooks-Complete-Guide) • [Web Dashboard](./Web-Dashboard-Guide) • [OAuth 2.1](./OAuth-2.1-Setup-Guide) • [Claude.ai Remote MCP](./Claude-AI-Remote-MCP-Integration)

**Automation**: [Agent Guide](./11-Agent-Integrations-Guide) • [Cross-Repo Setup](./12-Using-Agents-in-Other-Repositories) • [Context Provider](./Context-Provider-Workflow-Automation) • [Screenshot Automation](./Screenshot-Automation-Guide)

**Community**: [GitHub](https://github.com/doobidoo/mcp-memory-service) • [Discussions](https://github.com/doobidoo/mcp-memory-service/discussions) • [Issues](https://github.com/doobidoo/mcp-memory-service/issues) • [Contribute](https://github.com/doobidoo/mcp-memory-service/blob/main/CONTRIBUTING.md)

---

**MCP Memory Service** • Zero database locks • 5ms reads • 85% accurate memory triggers • [MIT License](https://github.com/doobidoo/mcp-memory-service/blob/main/LICENSE)
