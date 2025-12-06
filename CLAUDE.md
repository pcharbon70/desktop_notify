# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

DesktopNotify is an Elixir library for cross-platform desktop and terminal notifications. The project aims to provide a unified API for sending notifications across macOS, Linux, and Windows via platform-native tools (osascript, notify-send, PowerShell) without external dependencies.

**Status**: Early stage - research phase complete, no source code implemented yet.

## Build & Development Commands

Once the project is initialized:

```bash
# Build
mix compile

# Run tests
mix test

# Run a single test file
mix test test/path/to_test.exs

# Run a specific test by line number
mix test test/path/to_test.exs:42

# Format code
mix format

# Static analysis
mix credo
mix dialyzer

# Security audit
mix deps.audit
mix sobelow
```

## Architecture

The planned architecture (from research notes) uses a layered approach:

1. **Platform Detection Layer**: Uses `:os.type/0` and environment variables to detect OS and terminal emulator
2. **Terminal Notifications**: ASCII BEL character (`\a`) as universal fallback, with terminal-specific escape sequences for iTerm2, Kitty, VTE-based terminals
3. **System Notifications**: Platform-specific implementations:
   - macOS: `osascript` (built-in) or `terminal-notifier` (optional, richer features)
   - Linux: `notify-send` via libnotify
   - Windows: PowerShell with Windows Runtime APIs or BurntToast module

All external commands are called via `System.cmd/3` to avoid native dependencies.

## Agent System

This project uses an agent orchestration system defined in `.claude/AGENTS.md`. Key agents:

- **elixir-expert**: Mandatory for all Elixir work
- **research-agent**: For technical research and documentation
- **architecture-agent**: For code placement and module organization
- **review agents** (run in parallel): qa-reviewer, security-reviewer, consistency-reviewer, factual-reviewer, redundancy-reviewer, senior-engineer-reviewer

## Git Guidelines

- Create feature/fix/task branches as appropriate
- Use conventional commits
- Make small, atomic commits for easier review and revert
- Run all review agents before completing any feature or fix
