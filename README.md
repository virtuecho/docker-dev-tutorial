# Docker Development Environment

> [中文版本](README-zh.md)

A Docker-based tutorial for developer tools — each directory is a self-contained, reproducible environment that walks you through a specific topic, from command-line basics through to systems programming and network diagnostics.

## Directory

### Getting Started
- `00-intro-docker` — Docker basics: image building, container running, volume mounting, port mapping

### Tool Environments
- `01-git-env` — Git version control and Make build tool
- `02-unix-tools` — Common Unix tools: coreutils, xxd, file
- `03-debug-tools` — Process debugging: gdb, htop, tmux
- `04-asm-tools` — Assembly development: nasm, strace system call tracing

### Projects
- `05-project-c` — C language project
- `06-project-rust` — C and Rust hybrid project

### Advanced Tools
- `07-perf-tools` — Performance benchmarking: hyperfine
- `08-crypto-tools` — Cryptography and network requests: openssl, curl
- `09-c-tools` — Minimal C development environment
- `10-net-tools` — Networking basics: telnet, netcat
- `11-web-tools` — Web tools: curl, wget, dnsutils
- `12-net-diag` — Network diagnostics: nmap, traceroute, ping, whois

### Auxiliary
- `devcontainer` — VS Code dev container configuration
- `test-c` / `test-rust` — C and Rust test examples
