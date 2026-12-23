# Contributing to HORIZON – StarNav

Thank you for your interest in contributing to HORIZON – StarNav!

We welcome bug reports, feature suggestions, documentation improvements, and code contributions.

## Getting Started

1. Fork the repository.
2. Clone your fork.
3. Create a new branch for your changes.
4. Make your changes.
5. Test your changes before submitting a pull request.

## Development Environment

HORIZON is written in Rust and uses Cargo workspaces.

Requirements:
- Rust stable toolchain
- Cargo

Build the project:

```bash
cargo build --workspace
```

Run tests:

```bash
cargo test --workspace
```

Check formatting:

```bash
cargo fmt --all -- --check
```

Run Clippy:

```bash
cargo clippy --workspace --all-targets
```

## Pull Requests

- Keep changes focused and reasonably sized.
- Follow existing code conventions.
- Include tests where appropriate.
- Update documentation when necessary.
- Explain the purpose and reasoning behind your changes.
- Ensure all relevant checks pass.

## Code Style

- Follow standard Rust formatting using rustfmt.
- Prefer readable, maintainable code.
- Avoid unnecessary dependencies.
- Keep platform-specific functionality isolated in `sc-platform`.

## License

By contributing, you agree that your contributions will be distributed under the project's GNU General Public License v3.0 (GPL-3.0-only).

Thank you for helping make HORIZON better!