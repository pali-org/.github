# Pali Organization

> **Pali** (from Toki Pona: "to do, work, make") 

Simple, secure, self-hosted task management for developers who want full control over their productivity infrastructure.

## About

Pali is a production-ready todo management ecosystem built entirely in Rust. Unlike cloud-based solutions, Pali gives you complete ownership of your data while providing enterprise-grade security and developer-friendly tooling.

**Perfect for**: Developers, teams, and organizations who value data ownership, terminal-based workflows, and extensible architecture.

## 🏗️ Architecture

Pali consists of three main components working together:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   📱 Terminal    │    │   ☁️  Server     │    │   📦 Types      │
│                 │    │                 │    │                 │
│   CLI & TUI     │◄──►│ Cloudflare      │◄──►│ Shared Data     │
│   Interfaces    │    │ Workers API     │    │ Structures      │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### 🛡️ **[Server](https://github.com/pali-org/server)**
- **Cloudflare Workers** backend with **D1 database**
- **API key authentication** with admin/client roles
- **One-time secure initialization** (no hardcoded secrets)
- **Emergency admin reset** capabilities
- **Full CRUD operations** with search functionality

### 🖥️ **[Terminal](https://github.com/pali-org/terminal)**
- **Production-ready CLI** (`pacli`) for automation and scripting
- **Interactive TUI** (`patui`) for terminal-based workflows
- **Streamlined setup** with `pacli init` command
- **Complete API coverage** including admin operations

### 📚 **[Types](https://github.com/pali-org/types)**
- **Shared Rust types** ensuring consistency across components
- **API request/response structures** with full documentation
- **Comprehensive test coverage** and validation logic

## 🚀 Quick Start

### 1. Deploy Your Server

```bash
# Clone and deploy the server
git clone https://github.com/pali-org/server.git
cd server

# Create D1 database
wrangler d1 create pali-database
# Update wrangler.toml with the database_id from above

# Run migrations and deploy
wrangler d1 migrations apply pali-database
wrangler deploy
```

### 2. Set Up the CLI

```bash
# Install the terminal client
git clone https://github.com/pali-org/terminal.git
cd terminal
cargo build --release
```

### 3. Connect Everything

```bash
# One command setup - configures endpoint AND initializes server
./target/release/pacli init https://your-server.workers.dev

# Start managing todos immediately!
./target/release/pacli add "Deploy Pali to production"
./target/release/pacli list
./target/release/pacli complete 1
```

## ✨ Key Features

### 🔐 **Security First**
- **No hardcoded credentials** - secure initialization workflow
- **Role-based API keys** - admin vs client permissions
- **Emergency admin reset** - never get locked out
- **Audit logging** - track all authentication attempts

### 🎯 **Developer Experience**
- **One-command setup** - from deployment to first todo in 3 commands
- **Comprehensive CLI** - full API coverage with intuitive commands
- **Type safety** - shared Rust types prevent integration errors
- **Production ready** - zero warnings, comprehensive error handling

### ☁️ **Serverless & Scalable**
- **Cloudflare Workers** - global edge deployment
- **D1 database** - serverless SQLite with automatic scaling
- **No infrastructure management** - focus on your todos, not ops

### 🛠️ **Extensible**
- **Clean API** - build custom clients easily
- **Shared types** - integrate with existing Rust projects
- **Multi-binary design** - use CLI or TUI independently

## 📖 Documentation

Each component has detailed documentation:

- **[Server Docs](https://github.com/pali-org/server)** - API reference, deployment, configuration
- **[Terminal Docs](https://github.com/pali-org/terminal)** - CLI commands, TUI usage, development
- **[Types Docs](https://github.com/pali-org/types)** - Data structures, validation, examples


## 🎯 Use Cases

### For Individuals
- **Personal task management** with full data ownership
- **CLI-based workflows** for developers who live in the terminal
- **Self-hosted alternative** to cloud todo services

### For Teams  
- **Shared todo management** with role-based permissions
- **API integration** into existing tools and workflows
- **Custom client development** using our type-safe API

### For Developers
- **Learning serverless architecture** with real production code
- **Rust ecosystem exploration** across web APIs, CLI tools, and type systems
- **Multi-repository coordination** patterns and best practices

## 🚀 Production Status

**Current State**: Ready for production deployment!

- ✅ **Server**: Full authentication system, all endpoints secured, production-ready
- ✅ **Terminal**: Complete CLI with 17 passing tests, zero warnings, comprehensive docs
- ✅ **Types**: Shared type safety across all components
- ✅ **Integration**: Perfect API alignment between all components

**Ready for**: Public preview, production deployments, community feedback

## 🔮 Roadmap

- **Rate limiting** - Prevent abuse and ensure fair usage
- **Web UI** - Browser-based interface for non-terminal users  
- **Mobile clients** - iOS and Android apps using the same API
- **Team features** - Shared workspaces and collaboration
- **Plugin system** - Extend functionality with custom modules

## 💬 Getting Help

- **🐛 Found a bug?** Open an issue in the relevant repository ([server](https://github.com/pali-org/server/issues), [terminal](https://github.com/pali-org/terminal/issues), [types](https://github.com/pali-org/types/issues))
- **💡 Have a feature request?** Start a discussion in the [server repository](https://github.com/pali-org/server/discussions)
- **❓ Need support?** Check the documentation in each repository's README
- **🤝 Want to contribute?** See the contributing guidelines in individual repositories

## 📄 License

[License details to be added across all repositories]

---

**Built with ❤️ by the Pali Organization**

*Simple tools for getting things done.*