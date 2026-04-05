# DevOS – Developer Environment & Tooling Guide

> A productivity guide and toolkit for developers to rapidly set up coding environments, AI tooling, terminal configurations, and development workflows.

DevOS is a curated collection of **best practices, setup guides, and reusable configurations** to help you:
- ⚡ Fast-track your development environment setup (terminal, shell, CLI tools)
- 🤖 Integrate modern AI tooling into your workflow
- 🛠️ Access battle-tested aliases and shortcuts
- 📚 Find guides on high-value dev setup patterns

## Current Features

### 1. **Terminal Setup Guide** (`cli/terminal_setup.md`)
Cross-platform terminal configuration for **WSL (Ubuntu) and macOS**:
- Oh My Zsh + Oh My Posh shell framework
- Modern CLI tools: `eza`, `bat`, `fd`, `ripgrep`, `fzf`, `btop`
- Nerd Font installation for icon support
- Step-by-step setup instructions for both platforms

### 2. **CLI Cheatsheet** (`cli/cli_cheatsheet.md`)
Quick reference for custom aliases and shortcuts:
- **Navigation**: fuzzy find, quick directory jumps (`..`, `...`, etc.)
- **Listing**: enhanced `ls` commands with git integration
- **Git aliases**: streamlined git workflow commands
- Requires custom `.zshrc` setup (documented in Terminal Setup)

## Planned Features

- 🤖 **AI Tooling Guides**: Claude Code, GitHub Copilot, and AI-first workflows
- 📦 **Project Templates**: Starter configs for common stacks (Node/Next, Python, Rust, etc.)
- 🔧 **Dev Tool Integration**: Docker, container setup, local databases
- 📋 **Environment Checklist**: Pre-flight checks for new dev environments
- 🎯 **Workflow Optimization**: Productivity patterns for AI-assisted development

## Quick Start

```bash
# Clone the repo
git clone <repo-url>
cd devos

# Follow the guide for your OS
cd cli/
cat terminal_setup.md    # WSL or Mac setup
cat cli_cheatsheet.md    # Aliases reference
```

## Contributing

Have a productivity hack, tool setup, or environment configuration that works great? PRs welcome! 

## License

MIT

---

**DevOS**: Where developer productivity meets great tooling. 🚀
