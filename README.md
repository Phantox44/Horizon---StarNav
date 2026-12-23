# HORIZON – StarNav

An open-source Star Citizen companion application written in Rust.

## Features

Work in progress.

## Architecture

HORIZON is structured as a modular Rust workspace.

| Crate | Description |
|---|---|
| sc-app | Application entry point |
| sc-core | Core logic and shared types |
| sc-telemetry | Star Citizen telemetry |
| sc-ui | User interface and widgets |
| sc-platform | Platform-specific functionality |

## Development

### Requirements

- Rust (stable)
- Cargo

### Building

```bash
cargo build