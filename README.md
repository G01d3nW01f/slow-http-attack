# Slow Download Attack (Slow Read DoS)

This repository provides a high-performance **Rust** implementation of the **Slow Download Attack**, also known as the Slow Read Attack. This tool is designed for security researchers to demonstrate how Layer 7 resources can be exhausted by manipulating TCP flow control.

## Overview

The Slow Download Attack exploits the way servers handle slow clients. By advertising a small TCP receive window and reading data at a minimal rate, the attacker forces the server to keep the connection and its associated resources (threads, buffers, and slots) occupied for an extended duration.

## Project Structure

* `src/main.rs` - Core attack logic using Rust's networking capabilities.
* `Cargo.toml` - Project configuration and dependency management.

## Prerequisites

* **Rust (Cargo)**: Ensure you have the latest stable version of Rust installed.
* **Network Permissions**: Sufficient privileges to open multiple concurrent sockets.

## Usage

### 1. Build
Compile the project into an optimized release binary:
```bash
cargo build --release
```

### 2. Run
Execute the attack by specifying the target and connection parameters:

```bash
cargo run -- <TARGET_IP> <PORT> <PATH> <NUM_CONNECTIONS>





