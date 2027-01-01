# Contributing to Strata

Thank you for your interest in contributing to **Strata**!

## Tech Stack

- Python >=3.11 (`hatchling` build backend)
- Deterministic discrete-event simulation and fault-injection framework

## Getting Started

1. Fork the repository and create a topic branch from the default branch:
   ```bash
   git checkout -b feat/your-feature
   ```
2. Set up your local development environment:
   ```bash
   pip install -e ".[dev]"
   ```
3. Run verification before opening a pull request:
   ```bash
   pytest
   ```

## Guidelines

- Preserve strict determinism: avoid unseeded randomness or wall-clock dependencies inside `VirtualTime` simulation code.
- Keep pull requests focused on a single logical change.
- Follow existing formatting and lint conventions in the repository.
- Add or update tests whenever you fix a bug or introduce new behavior.
