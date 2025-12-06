# DesktopNotify - Cross-Platform Notifications Library: Implementation Plan

This implementation plan outlines the development of a cross-platform desktop and terminal notification library for Elixir. The library provides a unified API for sending notifications across macOS, Linux, and Windows using platform-native tools (osascript, notify-send, PowerShell) with optional enhanced features via terminal-notifier and BurntToast. The architecture emphasizes graceful degradation, proper error handling, and zero external Elixir dependencies.

## Overview

The library establishes three architectural layers: Platform Detection for OS and terminal identification, Terminal Notifications for universal bell and terminal-specific escape sequences, and System Notifications for OS-native notification center integration. Each layer operates independently, allowing applications to use any combination based on their needs.

**Key Deliverables**:
- Platform detection module identifying OS (macOS/Linux/Windows) and terminal emulator (iTerm2/Kitty/etc.)
- Terminal notification module with universal bell and terminal-specific escape sequences
- System notification modules for each platform with graceful fallbacks
- Unified `DesktopNotify` API combining all notification channels
- Comprehensive test suite with platform-specific mocking
- Documentation with usage examples

## Phase Documents

- [Phase 1: Project Foundation and Platform Detection](#phase-1-project-foundation-and-platform-detection)
- [Phase 2: Terminal Notifications](#phase-2-terminal-notifications)
- [Phase 3: System Notifications - macOS](#phase-3-system-notifications---macos)
- [Phase 4: System Notifications - Linux and Windows](#phase-4-system-notifications---linux-and-windows)
- [Phase 5: Unified API and Integration](#phase-5-unified-api-and-integration)

---

# Phase 1: Project Foundation and Platform Detection

This phase establishes the Elixir project structure and implements the platform detection layer. Accurate platform detection enables smart routing of notifications to the appropriate backend, while graceful fallbacks ensure the library works even in unrecognized environments.

## 1.1 Project Initialization

The project initialization creates the standard Elixir library structure with proper configuration for documentation and testing. The library name `desktop_notify` reflects its purpose as a cross-platform desktop notification solution.

### 1.1.1 Create Elixir Library Structure

Generate the base Elixir library and configure mix.exs with all required dependencies and project metadata.

- [ ] 1.1.1.1 Run `mix new desktop_notify` to create the library project
- [ ] 1.1.1.2 Configure mix.exs with project metadata: description, package info, source URL
- [ ] 1.1.1.3 Add development dependencies: ex_doc, credo, dialyxir
- [ ] 1.1.1.4 Configure ExDoc with proper grouping and extras
- [ ] 1.1.1.5 Create .formatter.exs with appropriate settings
- [ ] 1.1.1.6 Run `mix deps.get` and verify compilation succeeds

### 1.1.2 Configure Project Structure

Establish the module namespace and directory structure for the library.

- [ ] 1.1.2.1 Create `lib/desktop_notify.ex` as the main public API module
- [ ] 1.1.2.2 Create `lib/desktop_notify/platform.ex` namespace for platform detection
- [ ] 1.1.2.3 Create `lib/desktop_notify/terminal.ex` namespace for terminal notifications
- [ ] 1.1.2.4 Create `lib/desktop_notify/system.ex` namespace for system notifications
- [ ] 1.1.2.5 Create `lib/desktop_notify/command.ex` for shell command execution utilities
- [ ] 1.1.2.6 Add module documentation with `@moduledoc` for all namespace modules

### 1.1.3 Unit Test Suite - Project Initialization

Verify the project structure is correctly set up and compiles without errors.

- [ ] 1.1.3.1 Create `test/desktop_notify_test.exs` with basic module existence tests
- [ ] 1.1.3.2 Test that all namespace modules are defined and accessible
- [ ] 1.1.3.3 Verify project compiles with `mix compile` returning exit code 0
- [ ] 1.1.3.4 Run `mix test` and verify all tests pass

## 1.2 OS Detection

The OS detection module uses Erlang's `:os.type/0` to identify the operating system at runtime. This enables platform-specific code paths without compile-time conditionals.

### 1.2.1 Implement OS Detection Module

Create the module that identifies the current operating system and provides a consistent API for querying platform capabilities.

- [ ] 1.2.1.1 Create `DesktopNotify.Platform.OS` module
- [ ] 1.2.1.2 Implement `os/0` returning `:macos`, `:linux`, `:windows`, or `:other`
- [ ] 1.2.1.3 Use `:os.type/0` with pattern matching: `{:unix, :darwin}` → `:macos`, `{:unix, _}` → `:linux`, `{:win32, _}` → `:windows`
- [ ] 1.2.1.4 Implement `macos?/0`, `linux?/0`, `windows?/0` convenience functions
- [ ] 1.2.1.5 Implement `unix?/0` returning true for both macOS and Linux
- [ ] 1.2.1.6 Add `@doc` documentation for all public functions

### 1.2.2 Unit Test Suite - OS Detection

Test OS detection with mocked `:os.type/0` responses to ensure correct classification across all platforms.

- [ ] 1.2.2.1 Create `test/desktop_notify/platform/os_test.exs`
- [ ] 1.2.2.2 Test `os/0` returns `:macos` for `{:unix, :darwin}`
- [ ] 1.2.2.3 Test `os/0` returns `:linux` for `{:unix, :linux}` and other unix variants
- [ ] 1.2.2.4 Test `os/0` returns `:windows` for `{:win32, :nt}`
- [ ] 1.2.2.5 Test `os/0` returns `:other` for unrecognized tuples
- [ ] 1.2.2.6 Test all convenience functions (`macos?/0`, `linux?/0`, etc.) return correct booleans

## 1.3 Terminal Detection

Terminal detection examines environment variables to identify the specific terminal emulator in use. This enables terminal-specific escape sequences for enhanced notifications.

### 1.3.1 Implement Terminal Detection Module

Create the module that identifies the current terminal emulator from environment variables.

- [ ] 1.3.1.1 Create `DesktopNotify.Platform.Terminal` module
- [ ] 1.3.1.2 Implement `terminal/0` returning terminal atom (`:iterm2`, `:kitty`, `:windows_terminal`, etc.)
- [ ] 1.3.1.3 Detect iTerm2 via `ITERM_SESSION_ID` environment variable
- [ ] 1.3.1.4 Detect Kitty via `KITTY_WINDOW_ID` environment variable
- [ ] 1.3.1.5 Detect Windows Terminal via `WT_SESSION` environment variable
- [ ] 1.3.1.6 Detect Apple Terminal via `TERM_PROGRAM == "Apple_Terminal"`
- [ ] 1.3.1.7 Detect tmux via `TMUX` environment variable
- [ ] 1.3.1.8 Detect GNOME Terminal via `GNOME_TERMINAL_SCREEN` environment variable
- [ ] 1.3.1.9 Detect Konsole via `KONSOLE_VERSION` environment variable
- [ ] 1.3.1.10 Return `:unknown` when no terminal is detected
- [ ] 1.3.1.11 Implement `tty?/0` using `:io.getopts/1` to check if stdout is a TTY

### 1.3.2 Unit Test Suite - Terminal Detection

Test terminal detection with mocked environment variables to ensure correct identification of all supported terminals.

- [ ] 1.3.2.1 Create `test/desktop_notify/platform/terminal_test.exs`
- [ ] 1.3.2.2 Test detection of iTerm2 with `ITERM_SESSION_ID` set
- [ ] 1.3.2.3 Test detection of Kitty with `KITTY_WINDOW_ID` set
- [ ] 1.3.2.4 Test detection of Windows Terminal with `WT_SESSION` set
- [ ] 1.3.2.5 Test detection of Apple Terminal with `TERM_PROGRAM` set
- [ ] 1.3.2.6 Test detection of tmux with `TMUX` set
- [ ] 1.3.2.7 Test detection of GNOME Terminal with `GNOME_TERMINAL_SCREEN` set
- [ ] 1.3.2.8 Test detection of Konsole with `KONSOLE_VERSION` set
- [ ] 1.3.2.9 Test returns `:unknown` when no environment variables are set
- [ ] 1.3.2.10 Test priority order when multiple terminal variables are set

## 1.4 Command Execution Utilities

The command execution module provides a safe wrapper around `System.cmd/3` with proper error handling, timeout support, and result normalization.

### 1.4.1 Implement Command Execution Module

Create utilities for executing external commands with consistent error handling and result formatting.

- [ ] 1.4.1.1 Create `DesktopNotify.Command` module
- [ ] 1.4.1.2 Implement `run/2` accepting command string and args list
- [ ] 1.4.1.3 Implement `run/3` with options: `:timeout`, `:stderr_to_stdout`
- [ ] 1.4.1.4 Return `{:ok, output}` on exit code 0
- [ ] 1.4.1.5 Return `{:error, {:exit_code, code, output}}` on non-zero exit
- [ ] 1.4.1.6 Catch `:enoent` and return `{:error, :command_not_found}`
- [ ] 1.4.1.7 Catch `:eacces` and return `{:error, :permission_denied}`
- [ ] 1.4.1.8 Implement `find_executable/1` wrapping `System.find_executable/1`
- [ ] 1.4.1.9 Implement `available?/1` returning boolean for executable existence

### 1.4.2 Unit Test Suite - Command Execution

Test command execution with safe commands and error scenarios.

- [ ] 1.4.2.1 Create `test/desktop_notify/command_test.exs`
- [ ] 1.4.2.2 Test successful command execution returns `{:ok, output}`
- [ ] 1.4.2.3 Test failed command returns `{:error, {:exit_code, code, output}}`
- [ ] 1.4.2.4 Test non-existent command returns `{:error, :command_not_found}`
- [ ] 1.4.2.5 Test `find_executable/1` finds existing commands
- [ ] 1.4.2.6 Test `find_executable/1` returns nil for non-existent commands
- [ ] 1.4.2.7 Test `available?/1` returns correct booleans

## 1.5 Integration Tests - Phase 1

Verify all Phase 1 components work together correctly.

### 1.5.1 Platform Detection Integration

Test the complete platform detection flow from OS detection through terminal identification.

- [ ] 1.5.1.1 Create `test/integration/platform_test.exs`
- [ ] 1.5.1.2 Test `Platform.OS.os/0` returns valid atom on current system
- [ ] 1.5.1.3 Test `Platform.Terminal.terminal/0` returns valid atom on current system
- [ ] 1.5.1.4 Test `Platform.Terminal.tty?/0` returns boolean
- [ ] 1.5.1.5 Test `Command.available?/1` correctly identifies system commands
- [ ] 1.5.1.6 Verify no crashes occur during platform detection on any supported OS

---

# Phase 2: Terminal Notifications

This phase implements terminal-based notifications that work across all platforms. Terminal notifications provide immediate feedback through the universal ASCII BEL character and enhanced notifications through terminal-specific escape sequences for iTerm2, Kitty, and VTE-based terminals.

## 2.1 Universal Bell Notification

The ASCII BEL character (`\a`) is the most universal notification mechanism, triggering audible or visual alerts in virtually all terminal emulators. This serves as the baseline fallback for all terminal notifications.

### 2.1.1 Implement Bell Module

Create the module that sends the universal ASCII BEL character for terminal bell notifications.

- [ ] 2.1.1.1 Create `DesktopNotify.Terminal.Bell` module
- [ ] 2.1.1.2 Implement `ring/0` that writes `"\a"` to stdout via `IO.write/1`
- [ ] 2.1.1.3 Implement `ring/1` accepting count parameter for multiple bells
- [ ] 2.1.1.4 Return `:ok` on success
- [ ] 2.1.1.5 Handle non-TTY gracefully (no-op or configurable behavior)
- [ ] 2.1.1.6 Add `@doc` documentation explaining bell behavior across terminals

### 2.1.2 Unit Test Suite - Bell

Test bell functionality with IO capture to verify correct output.

- [ ] 2.1.2.1 Create `test/desktop_notify/terminal/bell_test.exs`
- [ ] 2.1.2.2 Test `ring/0` writes BEL character to stdout
- [ ] 2.1.2.3 Test `ring/1` with count writes multiple BEL characters
- [ ] 2.1.2.4 Test returns `:ok` on success
- [ ] 2.1.2.5 Use `ExUnit.CaptureIO` to verify output content

## 2.2 iTerm2 Notifications

iTerm2 supports rich notifications through OSC escape sequences, including posting to macOS Notification Center and bouncing the dock icon for attention.

### 2.2.1 Implement iTerm2 Module

Create the module for iTerm2-specific notification escape sequences.

- [ ] 2.2.1.1 Create `DesktopNotify.Terminal.ITerm2` module
- [ ] 2.2.1.2 Implement `notify/1` sending message to Notification Center via `\e]9;message\a`
- [ ] 2.2.1.3 Implement `bounce/0` for default dock bounce (once)
- [ ] 2.2.1.4 Implement `bounce/1` accepting mode: `:yes`, `:once`, `:no`, `:fireworks`
- [ ] 2.2.1.5 Use `\e]1337;RequestAttention=mode\a` for dock bounce
- [ ] 2.2.1.6 Implement `available?/0` checking for `ITERM_SESSION_ID` environment variable
- [ ] 2.2.1.7 Return `:ok` on success, `{:error, :not_available}` when not in iTerm2

### 2.2.2 Unit Test Suite - iTerm2

Test iTerm2 escape sequences with IO capture.

- [ ] 2.2.2.1 Create `test/desktop_notify/terminal/iterm2_test.exs`
- [ ] 2.2.2.2 Test `notify/1` outputs correct OSC 9 escape sequence
- [ ] 2.2.2.3 Test `bounce/0` outputs OSC 1337 with `once` mode
- [ ] 2.2.2.4 Test `bounce/1` with all mode options outputs correct sequences
- [ ] 2.2.2.5 Test `available?/0` returns true when `ITERM_SESSION_ID` is set
- [ ] 2.2.2.6 Test `available?/0` returns false when environment variable is missing

## 2.3 Kitty Notifications

Kitty terminal supports desktop notifications through its own OSC 99 escape sequence protocol, allowing separate title and body content.

### 2.3.1 Implement Kitty Module

Create the module for Kitty-specific notification escape sequences.

- [ ] 2.3.1.1 Create `DesktopNotify.Terminal.Kitty` module
- [ ] 2.3.1.2 Implement `notify/2` accepting title and body strings
- [ ] 2.3.1.3 Send title via `\e]99;i=1:d=0:p=title;#{title}\e\\`
- [ ] 2.3.1.4 Send body via `\e]99;i=1:d=1:p=body;#{body}\e\\`
- [ ] 2.3.1.5 Implement `notify/1` accepting only body (uses default title)
- [ ] 2.3.1.6 Implement `available?/0` checking for `KITTY_WINDOW_ID` environment variable
- [ ] 2.3.1.7 Return `:ok` on success, `{:error, :not_available}` when not in Kitty

### 2.3.2 Unit Test Suite - Kitty

Test Kitty escape sequences with IO capture.

- [ ] 2.3.2.1 Create `test/desktop_notify/terminal/kitty_test.exs`
- [ ] 2.3.2.2 Test `notify/2` outputs correct OSC 99 escape sequences for title and body
- [ ] 2.3.2.3 Test `notify/1` uses default title
- [ ] 2.3.2.4 Test `available?/0` returns true when `KITTY_WINDOW_ID` is set
- [ ] 2.3.2.5 Test `available?/0` returns false when environment variable is missing

## 2.4 VTE-Based Terminal Notifications

VTE-based terminals (GNOME Terminal, Fedora Terminal, etc.) support notifications through OSC 777 escape sequences.

### 2.4.1 Implement VTE Module

Create the module for VTE-based terminal notification escape sequences.

- [ ] 2.4.1.1 Create `DesktopNotify.Terminal.VTE` module
- [ ] 2.4.1.2 Implement `notify/2` accepting title and body strings
- [ ] 2.4.1.3 Send notification via `\e]777;notify;#{title};#{body}\a`
- [ ] 2.4.1.4 Implement `notify/1` accepting only body (uses default title)
- [ ] 2.4.1.5 Implement `available?/0` checking for `GNOME_TERMINAL_SCREEN` environment variable
- [ ] 2.4.1.6 Return `:ok` on success, `{:error, :not_available}` when not in VTE terminal

### 2.4.2 Unit Test Suite - VTE

Test VTE escape sequences with IO capture.

- [ ] 2.4.2.1 Create `test/desktop_notify/terminal/vte_test.exs`
- [ ] 2.4.2.2 Test `notify/2` outputs correct OSC 777 escape sequence
- [ ] 2.4.2.3 Test `notify/1` uses default title
- [ ] 2.4.2.4 Test `available?/0` returns correct boolean based on environment

## 2.5 Terminal Title Setting

Setting the terminal window/tab title provides a non-intrusive notification mechanism that works across most terminals.

### 2.5.1 Implement Title Module

Create the module for setting terminal window/tab titles.

- [ ] 2.5.1.1 Create `DesktopNotify.Terminal.Title` module
- [ ] 2.5.1.2 Implement `set/1` accepting title string
- [ ] 2.5.1.3 Send title via `\e]0;#{title}\a` (xterm-compatible)
- [ ] 2.5.1.4 Implement `reset/0` to restore default title
- [ ] 2.5.1.5 Return `:ok` on success

### 2.5.2 Unit Test Suite - Title

Test title escape sequences with IO capture.

- [ ] 2.5.2.1 Create `test/desktop_notify/terminal/title_test.exs`
- [ ] 2.5.2.2 Test `set/1` outputs correct OSC 0 escape sequence
- [ ] 2.5.2.3 Test `reset/0` clears the title

## 2.6 Unified Terminal Notification API

The unified terminal API automatically selects the best notification method based on detected terminal, falling back gracefully when specific features aren't available.

### 2.6.1 Implement Terminal Facade Module

Create the unified API that routes to the appropriate terminal-specific module.

- [ ] 2.6.1.1 Create `DesktopNotify.Terminal` module as the main terminal notification API
- [ ] 2.6.1.2 Implement `notify/2` accepting title and body
- [ ] 2.6.1.3 Detect terminal via `Platform.Terminal.terminal/0`
- [ ] 2.6.1.4 Route to iTerm2 module when terminal is `:iterm2`
- [ ] 2.6.1.5 Route to Kitty module when terminal is `:kitty`
- [ ] 2.6.1.6 Route to VTE module when terminal is `:gnome_terminal`
- [ ] 2.6.1.7 Fall back to `Bell.ring/0` for unknown terminals
- [ ] 2.6.1.8 Implement `notify/3` with options: `:silent` (skip bell), `:bell_only`
- [ ] 2.6.1.9 Implement `bell/0` as alias for `Bell.ring/0`
- [ ] 2.6.1.10 Implement `set_title/1` as alias for `Title.set/1`

### 2.6.2 Unit Test Suite - Terminal Facade

Test the unified terminal API with mocked terminal detection.

- [ ] 2.6.2.1 Create `test/desktop_notify/terminal_test.exs`
- [ ] 2.6.2.2 Test `notify/2` routes to iTerm2 module when detected
- [ ] 2.6.2.3 Test `notify/2` routes to Kitty module when detected
- [ ] 2.6.2.4 Test `notify/2` routes to VTE module when detected
- [ ] 2.6.2.5 Test `notify/2` falls back to bell for unknown terminals
- [ ] 2.6.2.6 Test `:silent` option suppresses bell
- [ ] 2.6.2.7 Test `:bell_only` option skips terminal-specific sequences

## 2.7 Integration Tests - Phase 2

Verify all Phase 2 terminal notification components work together.

### 2.7.1 Terminal Notification Integration

Test the complete terminal notification flow from API call through escape sequence output.

- [ ] 2.7.1.1 Create `test/integration/terminal_test.exs`
- [ ] 2.7.1.2 Test `Terminal.notify/2` produces output on current terminal
- [ ] 2.7.1.3 Test `Terminal.bell/0` produces BEL character
- [ ] 2.7.1.4 Test `Terminal.set_title/1` produces title escape sequence
- [ ] 2.7.1.5 Verify no crashes occur during terminal notification on any supported terminal
- [ ] 2.7.1.6 Test graceful degradation when running outside a terminal (non-TTY)

---

# Phase 3: System Notifications - macOS

This phase implements macOS system notifications using the built-in `osascript` command and optional enhanced notifications via `terminal-notifier`. The macOS notification system integrates with Notification Center for persistent, actionable notifications.

## 3.1 AppleScript Notifications (osascript)

The `osascript` command is built into macOS and provides basic notification functionality without any external dependencies. Notifications appear in Notification Center but lack advanced features like custom icons or click actions.

### 3.1.1 Implement osascript Module

Create the module for sending notifications via AppleScript's `display notification` command.

- [ ] 3.1.1.1 Create `DesktopNotify.System.MacOS.OSAScript` module
- [ ] 3.1.1.2 Implement `notify/2` accepting message and options keyword list
- [ ] 3.1.1.3 Support `:title` option (default: "Elixir")
- [ ] 3.1.1.4 Support `:subtitle` option
- [ ] 3.1.1.5 Support `:sound` option (e.g., "Glass", "Ping", "default")
- [ ] 3.1.1.6 Build AppleScript command: `display notification "message" with title "title"`
- [ ] 3.1.1.7 Append `subtitle "subtitle"` when option provided
- [ ] 3.1.1.8 Append `sound name "sound"` when option provided
- [ ] 3.1.1.9 Implement `escape/1` to escape double quotes in strings
- [ ] 3.1.1.10 Execute via `System.cmd("osascript", ["-e", script])`
- [ ] 3.1.1.11 Return `{:ok, _}` on success, `{:error, reason}` on failure
- [ ] 3.1.1.12 Implement `available?/0` checking for osascript and macOS

### 3.1.2 Unit Test Suite - osascript

Test osascript command generation and execution handling.

- [ ] 3.1.2.1 Create `test/desktop_notify/system/macos/osascript_test.exs`
- [ ] 3.1.2.2 Test `notify/2` builds correct AppleScript with message only
- [ ] 3.1.2.3 Test `notify/2` includes title when option provided
- [ ] 3.1.2.4 Test `notify/2` includes subtitle when option provided
- [ ] 3.1.2.5 Test `notify/2` includes sound when option provided
- [ ] 3.1.2.6 Test `escape/1` properly escapes double quotes
- [ ] 3.1.2.7 Test `available?/0` returns true on macOS with osascript
- [ ] 3.1.2.8 Test `available?/0` returns false on non-macOS platforms

## 3.2 Terminal-Notifier (Optional Enhanced)

`terminal-notifier` is an optional macOS tool that provides richer notification features including click actions, custom icons, notification grouping, and URL opening.

### 3.2.1 Implement terminal-notifier Module

Create the module for enhanced notifications via terminal-notifier when available.

- [ ] 3.2.1.1 Create `DesktopNotify.System.MacOS.TerminalNotifier` module
- [ ] 3.2.1.2 Implement `notify/2` accepting message and options keyword list
- [ ] 3.2.1.3 Support `:title` option
- [ ] 3.2.1.4 Support `:subtitle` option
- [ ] 3.2.1.5 Support `:sound` option
- [ ] 3.2.1.6 Support `:open` option for URL to open on click
- [ ] 3.2.1.7 Support `:execute` option for command to run on click
- [ ] 3.2.1.8 Support `:group` option for notification grouping/replacement
- [ ] 3.2.1.9 Support `:sender` option to use another app's icon
- [ ] 3.2.1.10 Build args list from options: `["-message", msg, "-title", title, ...]`
- [ ] 3.2.1.11 Execute via `System.cmd(path, args)`
- [ ] 3.2.1.12 Implement `remove/1` to remove notification by group ID
- [ ] 3.2.1.13 Implement `available?/0` using `System.find_executable/1`
- [ ] 3.2.1.14 Return `{:error, :not_installed}` when terminal-notifier is missing

### 3.2.2 Unit Test Suite - terminal-notifier

Test terminal-notifier argument building and availability detection.

- [ ] 3.2.2.1 Create `test/desktop_notify/system/macos/terminal_notifier_test.exs`
- [ ] 3.2.2.2 Test `notify/2` builds correct args with message only
- [ ] 3.2.2.3 Test `notify/2` includes all supported options in args
- [ ] 3.2.2.4 Test `remove/1` builds correct args for group removal
- [ ] 3.2.2.5 Test `available?/0` returns true when executable found
- [ ] 3.2.2.6 Test `available?/0` returns false when executable not found
- [ ] 3.2.2.7 Test returns `{:error, :not_installed}` when not available

## 3.3 Unified macOS Notification API

The unified macOS API automatically selects the best available notification method, preferring terminal-notifier when available for its richer features.

### 3.3.1 Implement macOS Facade Module

Create the unified API that routes to the best available macOS notification method.

- [ ] 3.3.1.1 Create `DesktopNotify.System.MacOS` module as the main macOS notification API
- [ ] 3.3.1.2 Implement `notify/2` accepting message and options
- [ ] 3.3.1.3 Check terminal-notifier availability first
- [ ] 3.3.1.4 Fall back to osascript when terminal-notifier unavailable
- [ ] 3.3.1.5 Implement `notify/3` with `:prefer` option (`:osascript` or `:terminal_notifier`)
- [ ] 3.3.1.6 Implement `remove/1` delegating to terminal-notifier (error if unavailable)
- [ ] 3.3.1.7 Implement `available?/0` returning true if any backend available
- [ ] 3.3.1.8 Return `{:error, :unsupported_platform}` when not on macOS

### 3.3.2 Unit Test Suite - macOS Facade

Test the unified macOS API routing and fallback behavior.

- [ ] 3.3.2.1 Create `test/desktop_notify/system/macos_test.exs`
- [ ] 3.3.2.2 Test `notify/2` uses terminal-notifier when available
- [ ] 3.3.2.3 Test `notify/2` falls back to osascript when terminal-notifier missing
- [ ] 3.3.2.4 Test `:prefer` option overrides automatic selection
- [ ] 3.3.2.5 Test `remove/1` returns error when terminal-notifier unavailable
- [ ] 3.3.2.6 Test `available?/0` returns correct boolean

## 3.4 Integration Tests - Phase 3

Verify all Phase 3 macOS notification components work together.

### 3.4.1 macOS Notification Integration

Test the complete macOS notification flow on actual macOS systems.

- [ ] 3.4.1.1 Create `test/integration/macos_test.exs`
- [ ] 3.4.1.2 Tag all tests with `@tag :macos` for platform-specific filtering
- [ ] 3.4.1.3 Test `MacOS.notify/2` succeeds on macOS (skip on other platforms)
- [ ] 3.4.1.4 Test `MacOS.available?/0` returns true on macOS
- [ ] 3.4.1.5 Test graceful error handling when osascript fails
- [ ] 3.4.1.6 Test notification with all options (title, subtitle, sound)

---

# Phase 4: System Notifications - Linux and Windows

This phase implements system notifications for Linux (via notify-send and kdialog) and Windows (via PowerShell and BurntToast). Each platform has unique requirements and optional enhanced tools.

## 4.1 Linux notify-send

The `notify-send` command from libnotify is the standard approach for Linux desktop notifications. It integrates with D-Bus and works across most desktop environments.

### 4.1.1 Implement notify-send Module

Create the module for sending notifications via notify-send on Linux.

- [ ] 4.1.1.1 Create `DesktopNotify.System.Linux.NotifySend` module
- [ ] 4.1.1.2 Implement `notify/3` accepting title, body, and options keyword list
- [ ] 4.1.1.3 Support `:urgency` option (`:low`, `:normal`, `:critical`)
- [ ] 4.1.1.4 Support `:icon` option for notification icon path
- [ ] 4.1.1.5 Support `:timeout` option in milliseconds (note: ignored by GNOME)
- [ ] 4.1.1.6 Support `:app_name` option for application name
- [ ] 4.1.1.7 Build args list: `[title, body, "--urgency=level", ...]`
- [ ] 4.1.1.8 Execute via `System.cmd("notify-send", args)`
- [ ] 4.1.1.9 Implement `available?/0` using `System.find_executable/1`
- [ ] 4.1.1.10 Return `{:error, :not_installed}` when notify-send is missing

### 4.1.2 Unit Test Suite - notify-send

Test notify-send argument building and availability detection.

- [ ] 4.1.2.1 Create `test/desktop_notify/system/linux/notify_send_test.exs`
- [ ] 4.1.2.2 Test `notify/3` builds correct args with title and body only
- [ ] 4.1.2.3 Test `notify/3` includes urgency option correctly formatted
- [ ] 4.1.2.4 Test `notify/3` includes icon option correctly formatted
- [ ] 4.1.2.5 Test `notify/3` includes timeout option correctly formatted
- [ ] 4.1.2.6 Test `available?/0` returns correct boolean based on executable presence

## 4.2 Linux kdialog (KDE)

For KDE desktop environments, `kdialog` provides native integration with the KDE notification system.

### 4.2.1 Implement kdialog Module

Create the module for KDE-native notifications via kdialog.

- [ ] 4.2.1.1 Create `DesktopNotify.System.Linux.KDialog` module
- [ ] 4.2.1.2 Implement `notify/2` accepting message and options keyword list
- [ ] 4.2.1.3 Support `:timeout` option in seconds (default: 5)
- [ ] 4.2.1.4 Use `--passivepopup` for non-blocking notifications
- [ ] 4.2.1.5 Execute via `System.cmd("kdialog", ["--passivepopup", message, timeout])`
- [ ] 4.2.1.6 Implement `available?/0` using `System.find_executable/1`
- [ ] 4.2.1.7 Return `{:error, :not_installed}` when kdialog is missing

### 4.2.2 Unit Test Suite - kdialog

Test kdialog argument building and availability detection.

- [ ] 4.2.2.1 Create `test/desktop_notify/system/linux/kdialog_test.exs`
- [ ] 4.2.2.2 Test `notify/2` builds correct args with message
- [ ] 4.2.2.3 Test `notify/2` uses default timeout of 5 seconds
- [ ] 4.2.2.4 Test `notify/2` uses custom timeout when provided
- [ ] 4.2.2.5 Test `available?/0` returns correct boolean

## 4.3 Unified Linux Notification API

The unified Linux API automatically selects the best available notification method based on the desktop environment.

### 4.3.1 Implement Linux Facade Module

Create the unified API that routes to the appropriate Linux notification method.

- [ ] 4.3.1.1 Create `DesktopNotify.System.Linux` module as the main Linux notification API
- [ ] 4.3.1.2 Implement `notify/3` accepting title, body, and options
- [ ] 4.3.1.3 Detect KDE via `KDE_SESSION_VERSION` or `XDG_CURRENT_DESKTOP` environment variables
- [ ] 4.3.1.4 Prefer kdialog when in KDE environment
- [ ] 4.3.1.5 Fall back to notify-send as default
- [ ] 4.3.1.6 Implement `notify/4` with `:prefer` option (`:notify_send` or `:kdialog`)
- [ ] 4.3.1.7 Implement `available?/0` returning true if any backend available
- [ ] 4.3.1.8 Return `{:error, :unsupported_platform}` when not on Linux

### 4.3.2 Unit Test Suite - Linux Facade

Test the unified Linux API routing and fallback behavior.

- [ ] 4.3.2.1 Create `test/desktop_notify/system/linux_test.exs`
- [ ] 4.3.2.2 Test `notify/3` uses notify-send by default
- [ ] 4.3.2.3 Test `notify/3` prefers kdialog in KDE environment
- [ ] 4.3.2.4 Test `:prefer` option overrides automatic selection
- [ ] 4.3.2.5 Test `available?/0` returns correct boolean
- [ ] 4.3.2.6 Test returns error when no notification tool available

## 4.4 Windows PowerShell Notifications

Windows toast notifications work through PowerShell and the Windows Runtime APIs. The native approach requires no additional modules.

### 4.4.1 Implement PowerShell Module

Create the module for Windows toast notifications via PowerShell.

- [ ] 4.4.1.1 Create `DesktopNotify.System.Windows.PowerShell` module
- [ ] 4.4.1.2 Implement `notify/3` accepting title, body, and options
- [ ] 4.4.1.3 Build XML toast template with title and body text elements
- [ ] 4.4.1.4 Use Windows.UI.Notifications.ToastNotificationManager API
- [ ] 4.4.1.5 Implement `escape/1` to escape single quotes for PowerShell
- [ ] 4.4.1.6 Execute via `System.cmd("powershell", ["-NoProfile", "-ExecutionPolicy", "Bypass", "-Command", script])`
- [ ] 4.4.1.7 Implement `available?/0` checking for powershell and Windows OS
- [ ] 4.4.1.8 Return `{:error, reason}` with descriptive error messages

### 4.4.2 Unit Test Suite - PowerShell

Test PowerShell script generation and availability detection.

- [ ] 4.4.2.1 Create `test/desktop_notify/system/windows/powershell_test.exs`
- [ ] 4.4.2.2 Test `notify/3` builds correct PowerShell script with title and body
- [ ] 4.4.2.3 Test `escape/1` properly escapes single quotes
- [ ] 4.4.2.4 Test generated XML is valid toast template
- [ ] 4.4.2.5 Test `available?/0` returns correct boolean based on platform

## 4.5 Windows BurntToast (Optional Enhanced)

BurntToast is a PowerShell module that simplifies Windows toast notifications and provides additional features like buttons and images.

### 4.5.1 Implement BurntToast Module

Create the module for enhanced notifications via BurntToast when available.

- [ ] 4.5.1.1 Create `DesktopNotify.System.Windows.BurntToast` module
- [ ] 4.5.1.2 Implement `notify/3` accepting title, body, and options
- [ ] 4.5.1.3 Use `New-BurntToastNotification` cmdlet
- [ ] 4.5.1.4 Support `:sound` option
- [ ] 4.5.1.5 Support `:app_logo` option for custom icon
- [ ] 4.5.1.6 Implement `available?/0` checking if BurntToast module is installed
- [ ] 4.5.1.7 Check via `Get-Module -ListAvailable -Name BurntToast`
- [ ] 4.5.1.8 Return `{:error, :not_installed}` when BurntToast is missing

### 4.5.2 Unit Test Suite - BurntToast

Test BurntToast command generation and availability detection.

- [ ] 4.5.2.1 Create `test/desktop_notify/system/windows/burnttoast_test.exs`
- [ ] 4.5.2.2 Test `notify/3` builds correct PowerShell command
- [ ] 4.5.2.3 Test `notify/3` includes sound option when provided
- [ ] 4.5.2.4 Test `available?/0` detection logic
- [ ] 4.5.2.5 Test returns `{:error, :not_installed}` when not available

## 4.6 Unified Windows Notification API

The unified Windows API automatically selects the best available notification method, preferring BurntToast when available.

### 4.6.1 Implement Windows Facade Module

Create the unified API that routes to the best available Windows notification method.

- [ ] 4.6.1.1 Create `DesktopNotify.System.Windows` module as the main Windows notification API
- [ ] 4.6.1.2 Implement `notify/3` accepting title, body, and options
- [ ] 4.6.1.3 Check BurntToast availability first
- [ ] 4.6.1.4 Fall back to native PowerShell when BurntToast unavailable
- [ ] 4.6.1.5 Implement `notify/4` with `:prefer` option (`:powershell` or `:burnttoast`)
- [ ] 4.6.1.6 Implement `available?/0` returning true if any backend available
- [ ] 4.6.1.7 Return `{:error, :unsupported_platform}` when not on Windows

### 4.6.2 Unit Test Suite - Windows Facade

Test the unified Windows API routing and fallback behavior.

- [ ] 4.6.2.1 Create `test/desktop_notify/system/windows_test.exs`
- [ ] 4.6.2.2 Test `notify/3` uses BurntToast when available
- [ ] 4.6.2.3 Test `notify/3` falls back to PowerShell when BurntToast missing
- [ ] 4.6.2.4 Test `:prefer` option overrides automatic selection
- [ ] 4.6.2.5 Test `available?/0` returns correct boolean

## 4.7 Integration Tests - Phase 4

Verify all Phase 4 Linux and Windows notification components work together.

### 4.7.1 Linux Notification Integration

Test the complete Linux notification flow on actual Linux systems.

- [ ] 4.7.1.1 Create `test/integration/linux_test.exs`
- [ ] 4.7.1.2 Tag all tests with `@tag :linux` for platform-specific filtering
- [ ] 4.7.1.3 Test `Linux.notify/3` succeeds on Linux (skip on other platforms)
- [ ] 4.7.1.4 Test `Linux.available?/0` returns true on Linux with notify-send
- [ ] 4.7.1.5 Test notification with urgency levels

### 4.7.2 Windows Notification Integration

Test the complete Windows notification flow on actual Windows systems.

- [ ] 4.7.2.1 Create `test/integration/windows_test.exs`
- [ ] 4.7.2.2 Tag all tests with `@tag :windows` for platform-specific filtering
- [ ] 4.7.2.3 Test `Windows.notify/3` succeeds on Windows (skip on other platforms)
- [ ] 4.7.2.4 Test `Windows.available?/0` returns true on Windows
- [ ] 4.7.2.5 Test graceful error handling when PowerShell fails

---

# Phase 5: Unified API and Integration

This phase creates the unified `DesktopNotify` API that automatically routes to the appropriate platform backend, combining terminal and system notifications for maximum reliability. It also includes comprehensive documentation and final integration testing.

## 5.1 Unified Notification API

The main `DesktopNotify` module provides a single entry point for all notification needs, automatically detecting the platform and terminal to choose the best notification method.

### 5.1.1 Implement Main API Module

Create the unified public API that combines terminal and system notifications.

- [ ] 5.1.1.1 Implement `DesktopNotify.notify/2` accepting title and body
- [ ] 5.1.1.2 Implement `DesktopNotify.notify/3` with options keyword list
- [ ] 5.1.1.3 Send both terminal and system notifications by default
- [ ] 5.1.1.4 Support `:terminal` option (`:only`, `:skip`, default: `:both`)
- [ ] 5.1.1.5 Support `:system` option (`:only`, `:skip`, default: `:both`)
- [ ] 5.1.1.6 Support `:silent` option to suppress terminal bell
- [ ] 5.1.1.7 Route system notification to appropriate platform module based on OS detection
- [ ] 5.1.1.8 Aggregate results from both notification channels
- [ ] 5.1.1.9 Return `{:ok, %{terminal: result, system: result}}` on success
- [ ] 5.1.1.10 Return partial success when one channel fails

### 5.1.2 Implement Convenience Functions

Add convenience functions for common notification patterns.

- [ ] 5.1.2.1 Implement `bell/0` as shortcut for terminal bell only
- [ ] 5.1.2.2 Implement `system_notify/2` as shortcut for system notification only
- [ ] 5.1.2.3 Implement `terminal_notify/2` as shortcut for terminal notification only
- [ ] 5.1.2.4 Implement `success/2` with green styling/success sound
- [ ] 5.1.2.5 Implement `error/2` with red styling/error sound
- [ ] 5.1.2.6 Implement `warning/2` with yellow styling/warning sound
- [ ] 5.1.2.7 Map styling to platform-specific options (urgency on Linux, sound on macOS)

### 5.1.3 Implement Async Notifications

Add support for fire-and-forget notifications to avoid blocking the caller.

- [ ] 5.1.3.1 Implement `notify_async/2` spawning notification in background task
- [ ] 5.1.3.2 Implement `notify_async/3` with options
- [ ] 5.1.3.3 Use `Task.start/1` for fire-and-forget execution
- [ ] 5.1.3.4 Return `:ok` immediately without waiting for notification delivery
- [ ] 5.1.3.5 Add `:async` option to main `notify/3` for inline async mode

### 5.1.4 Unit Test Suite - Main API

Test the unified API routing and option handling.

- [ ] 5.1.4.1 Create `test/desktop_notify_test.exs` (expand existing)
- [ ] 5.1.4.2 Test `notify/2` sends both terminal and system notifications
- [ ] 5.1.4.3 Test `:terminal` option controls terminal notification
- [ ] 5.1.4.4 Test `:system` option controls system notification
- [ ] 5.1.4.5 Test convenience functions route to correct channels
- [ ] 5.1.4.6 Test `success/2`, `error/2`, `warning/2` apply correct styling
- [ ] 5.1.4.7 Test async functions return immediately
- [ ] 5.1.4.8 Test partial success handling when one channel fails

## 5.2 Configuration System

Add optional runtime configuration for customizing default behavior.

### 5.2.1 Implement Configuration Module

Create a configuration module for managing notification defaults.

- [ ] 5.2.1.1 Create `DesktopNotify.Config` module
- [ ] 5.2.1.2 Implement `get/1` and `get/2` for accessing config values
- [ ] 5.2.1.3 Support `:default_title` configuration
- [ ] 5.2.1.4 Support `:default_sound` configuration per platform
- [ ] 5.2.1.5 Support `:prefer_terminal` configuration (which terminal module to prefer)
- [ ] 5.2.1.6 Support `:prefer_system` configuration per platform
- [ ] 5.2.1.7 Read configuration from Application environment
- [ ] 5.2.1.8 Provide sensible defaults when not configured

### 5.2.2 Unit Test Suite - Configuration

Test configuration loading and defaults.

- [ ] 5.2.2.1 Create `test/desktop_notify/config_test.exs`
- [ ] 5.2.2.2 Test `get/1` returns configured values
- [ ] 5.2.2.3 Test `get/2` returns default when key not configured
- [ ] 5.2.2.4 Test all configuration options are recognized
- [ ] 5.2.2.5 Test configuration affects notification behavior

## 5.3 Documentation

Create comprehensive documentation for the library.

### 5.3.1 Module Documentation

Add thorough documentation to all public modules.

- [ ] 5.3.1.1 Add `@moduledoc` to `DesktopNotify` with overview and examples
- [ ] 5.3.1.2 Add `@doc` to all public functions with examples
- [ ] 5.3.1.3 Add typespecs (`@spec`) to all public functions
- [ ] 5.3.1.4 Document platform-specific behavior and limitations
- [ ] 5.3.1.5 Document optional dependencies (terminal-notifier, BurntToast)
- [ ] 5.3.1.6 Run `mix docs` and verify documentation generates correctly

### 5.3.2 Project Documentation

Create README and additional documentation files.

- [ ] 5.3.2.1 Create comprehensive README.md with installation instructions
- [ ] 5.3.2.2 Document quick start usage examples
- [ ] 5.3.2.3 Document platform requirements and optional tools
- [ ] 5.3.2.4 Document configuration options
- [ ] 5.3.2.5 Add troubleshooting section for common issues
- [ ] 5.3.2.6 Update CLAUDE.md with implementation details

### 5.3.3 Unit Test Suite - Documentation

Verify documentation is complete and accurate.

- [ ] 5.3.3.1 Run `mix docs` and verify no warnings
- [ ] 5.3.3.2 Verify all public functions have documentation
- [ ] 5.3.3.3 Verify all examples in documentation are valid Elixir code
- [ ] 5.3.3.4 Run doctests if any examples are testable

## 5.4 Integration Tests - Phase 5

Final integration tests verifying the complete library works end-to-end.

### 5.4.1 Cross-Platform Integration

Test the unified API across all supported platforms.

- [ ] 5.4.1.1 Create `test/integration/desktop_notify_test.exs`
- [ ] 5.4.1.2 Test `DesktopNotify.notify/2` succeeds on current platform
- [ ] 5.4.1.3 Test `DesktopNotify.bell/0` works universally
- [ ] 5.4.1.4 Test graceful degradation when system notification unavailable
- [ ] 5.4.1.5 Test async notification doesn't block caller
- [ ] 5.4.1.6 Test configuration affects behavior correctly

### 5.4.2 Error Handling Integration

Test error handling across failure scenarios.

- [ ] 5.4.2.1 Create `test/integration/error_handling_test.exs`
- [ ] 5.4.2.2 Test behavior when no notification tools available
- [ ] 5.4.2.3 Test behavior when notification command fails
- [ ] 5.4.2.4 Test partial success reporting
- [ ] 5.4.2.5 Verify no crashes occur under any failure scenario
- [ ] 5.4.2.6 Test error messages are descriptive and actionable

---

## Success Criteria

1. **Cross-Platform Support**: Library works on macOS, Linux, and Windows
2. **Terminal Notifications**: Bell and terminal-specific escape sequences work
3. **System Notifications**: Platform-native notifications display correctly
4. **Graceful Degradation**: Library handles missing tools without crashing
5. **Optional Enhancements**: terminal-notifier and BurntToast work when available
6. **Unified API**: Single entry point routes to appropriate backends
7. **Test Coverage**: Minimum 80% code coverage with passing test suite
8. **Documentation**: Comprehensive docs with examples and troubleshooting

## Files to Create

```
lib/
├── desktop_notify.ex                          # Main public API
├── desktop_notify/
│   ├── command.ex                             # Shell command utilities
│   ├── config.ex                              # Configuration management
│   ├── platform/
│   │   ├── os.ex                              # OS detection
│   │   └── terminal.ex                        # Terminal detection
│   ├── terminal.ex                            # Terminal notification facade
│   ├── terminal/
│   │   ├── bell.ex                            # Universal bell
│   │   ├── iterm2.ex                          # iTerm2 escape sequences
│   │   ├── kitty.ex                           # Kitty escape sequences
│   │   ├── vte.ex                             # VTE escape sequences
│   │   └── title.ex                           # Terminal title setting
│   ├── system/
│   │   ├── macos.ex                           # macOS notification facade
│   │   ├── macos/
│   │   │   ├── osascript.ex                   # AppleScript notifications
│   │   │   └── terminal_notifier.ex           # terminal-notifier support
│   │   ├── linux.ex                           # Linux notification facade
│   │   ├── linux/
│   │   │   ├── notify_send.ex                 # notify-send support
│   │   │   └── kdialog.ex                     # KDE kdialog support
│   │   ├── windows.ex                         # Windows notification facade
│   │   └── windows/
│   │       ├── powershell.ex                  # Native PowerShell toasts
│   │       └── burnttoast.ex                  # BurntToast module support

test/
├── desktop_notify_test.exs
├── desktop_notify/
│   ├── command_test.exs
│   ├── config_test.exs
│   ├── platform/
│   │   ├── os_test.exs
│   │   └── terminal_test.exs
│   ├── terminal_test.exs
│   ├── terminal/
│   │   ├── bell_test.exs
│   │   ├── iterm2_test.exs
│   │   ├── kitty_test.exs
│   │   ├── vte_test.exs
│   │   └── title_test.exs
│   └── system/
│       ├── macos_test.exs
│       ├── macos/
│       │   ├── osascript_test.exs
│       │   └── terminal_notifier_test.exs
│       ├── linux_test.exs
│       ├── linux/
│       │   ├── notify_send_test.exs
│       │   └── kdialog_test.exs
│       ├── windows_test.exs
│       └── windows/
│           ├── powershell_test.exs
│           └── burnttoast_test.exs
└── integration/
    ├── platform_test.exs
    ├── terminal_test.exs
    ├── macos_test.exs
    ├── linux_test.exs
    ├── windows_test.exs
    ├── desktop_notify_test.exs
    └── error_handling_test.exs
```
