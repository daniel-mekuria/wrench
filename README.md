# wrench

A Rust CLI toolkit for systems-level operations. Fast, safe, and minimal — provides utilities for common administrative and diagnostic tasks.

## Overview

Systems administration often involves quick one-off tasks: inspecting files, checking network state, parsing logs, managing processes. Wrench brings these together into a single fast Rust binary with a clean subcommand interface.

## Structure

```
src/          - Source code (subcommands in modules)
assets/       - Static assets (man pages, completions)
Cargo.toml    - Project manifest
```

## Features

- **Fast** — compiled Rust, no runtime overhead
- **Safe** — memory-safe by design, no segfaults or buffer overflows
- **Cross-platform** — Linux, macOS, Windows support
- **Plugin architecture** — extend with custom subcommands
- **Shell completions** — auto-generated for bash, zsh, fish
- **Minimal footprint** — single static binary, no dependencies

## Installation

```bash
cargo install --path .
```

Or download a pre-built binary from releases.

## Usage

```bash
wrench <command> [options]

Commands:
  inspect     Inspect system state (processes, network, files)
  parse       Parse and filter log files
  network     Network diagnostics and port scanning
  proc        Process management and monitoring
  disk        Disk usage analysis and cleanup
  completion  Generate shell completions
  help        Print help information

Options:
  -v, --verbose    Enable verbose output
  -j, --json       Output as JSON
  -q, --quiet      Suppress non-essential output
```

### Examples

```bash
# Inspect listening ports
wrench network ports

# Parse a log file for errors
wrench parse /var/log/app.log --level error --tail 100

# Find largest files in a directory
wrench disk analyze /var/log --sort size --top 20

# Generate shell completions
wrench completion zsh > ~/.zsh/completions/_wrench
```

## Development

```bash
cargo build          # build
cargo test           # run tests
cargo clippy         # lint
cargo build --release  # optimized build
```

## License

MIT
