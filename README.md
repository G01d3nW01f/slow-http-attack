Slow Download Attack (Slow Read DoS)
This repository provides a high-performance Rust implementation of the Slow Download Attack, also known as the Slow Read Attack. This tool is designed for security researchers to demonstrate how Layer 7 resources can be exhausted by manipulating TCP flow control.

Overview
The Slow Download Attack exploits the way servers handle slow clients. By advertising a small TCP receive window and reading data at a minimal rate, the attacker forces the server to keep the connection and its associated resources (threads, buffers, and slots) occupied for an extended duration.

Project Structure
src/main.rs - Core attack logic using Rust's networking capabilities.

Cargo.toml - Project configuration and dependency management.

Prerequisites
Rust (Cargo): Ensure you have the latest stable version of Rust installed.

Permissions: Sufficient network privileges to open multiple concurrent sockets.

Usage
1. Build
Compile the project into an optimized release binary:

Bash
cargo build --release
2. Run
Execute the attack by specifying the target and connection parameters:

Bash
cargo run -- <TARGET> <PORT> <PATH> <NUM_CONNECTIONS>
How It Works
TCP Window Tuning: The client informs the server of a very small receive buffer.

Slow Consumption: The application reads only a few bytes at a time, staying just above the timeout threshold.

Resource Tie-up: The server is unable to close the connection or free the worker thread because the client is still "legitimately" receiving data.

Denial of Service: Once the server's maximum connection limit is reached, it can no longer serve legitimate users.

Mitigation
Minimum Throughput Limits: Configure web servers to drop connections that fall below a specific byte rate.

Proxy Buffering: Use a reverse proxy (e.g., Nginx) to buffer responses, allowing the backend server to release resources quickly.

Tuning Timeouts: Implement aggressive write timeouts for slow clients.

Legal Disclaimer
[!CAUTION]
This tool is for educational and authorized security testing purposes only. Unauthorized use of this software against any target is strictly prohibited and may be subject to legal action.

License
This project is licensed under the MIT License.
