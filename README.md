# Slow Download Attack (Slow Read DoS)

This repository provides a high-performance **Rust** implementation of the **Slow Download Attack**, also known as the Slow Read Attack. This tool is designed for security researchers to demonstrate how Layer 7 resources can be exhausted by manipulating TCP flow control.

## Project Structure

* `src/main.rs` - Core attack logic using Rust's networking capabilities.
* `Cargo.toml` - Project configuration and dependency management.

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
```

## How It Works

* **TCP Window Tuning**: The client informs the server of a very small receive buffer.
* **Slow Consumption**: The application reads only a few bytes at a time, staying just above the threshold.
* **Resource Tie-up**: The server is unable to close the connection or free the worker thread because the client is still "legitimately" receiving data.
* **Denial of Service**: Once the server's maximum connection limit is reached, it can no longer serve legitimate users.

## Mitigation

* **Minimum Throughput Limits**: Configure web servers to drop connections that fall below a specific byte rate.
* **Proxy Buffering**: Use a reverse proxy (e.g., Nginx) to buffer responses.
* **Tuning Timeouts**: Implement aggressive write timeouts for slow clients.

## Warning

> [!CAUTION]
> This tool is for **educational and authorized security testing purposes only**. Unauthorized use of this software against any target is strictly prohibited.

## License

This project is licensed under the MIT License.
