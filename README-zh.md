# Docker 开发环境

> [English version](README.md)

一套基于 Docker 的开发者工具教程——每个目录都是一个独立、可复现的容器化环境，带你从命令行基础开始，逐步深入到系统编程和网络诊断。

## 目录

### 入门
- `00-intro-docker` — Docker 基础：镜像构建、容器运行、卷挂载、端口映射

### 工具环境
- `01-git-env` — Git 版本控制与 Make 构建工具
- `02-unix-tools` — Unix 常用工具：coreutils、xxd、file
- `03-debug-tools` — 进程调试：gdb、htop、tmux
- `04-asm-tools` — 汇编开发：nasm、strace 系统调用追踪

### 项目
- `05-project-c` — C 语言项目
- `06-project-rust` — C 与 Rust 混合项目

### 进阶工具
- `07-perf-tools` — 性能基准测试：hyperfine
- `08-crypto-tools` — 加密与网络请求：openssl、curl
- `09-c-tools` — 精简 C 开发环境
- `10-net-tools` — 网络基础：telnet、netcat
- `11-web-tools` — Web 工具：curl、wget、dnsutils
- `12-net-diag` — 网络诊断：nmap、traceroute、ping、whois

### 辅助
- `devcontainer` — VS Code 开发容器配置
- `test-c` / `test-rust` — C 和 Rust 测试示例
