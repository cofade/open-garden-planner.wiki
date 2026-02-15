# Contributing

We welcome contributions! This project aims to be technically clean and attractive for both users and contributors.

## Getting Started

1. Read the [Roadmap](Roadmap) and [Architecture](Architecture) to understand the vision
2. Check the [Issues](https://github.com/cofade/open-garden-planner/issues) for tasks and discussions
3. Fork the repository and create a feature branch
4. PRs must pass CI (tests, linting)

## Development Setup

```bash
git clone https://github.com/cofade/open-garden-planner.git
cd open-garden-planner
python -m venv venv
venv\Scripts\activate     # Windows
pip install -e .
```

## Running Tests & Linting

```bash
# Run tests
python -m pytest tests/ -v

# Lint
python -m ruff check src/
```

## Branch & Commit Conventions

- **Branch naming**: `feature/US-X.X-short-description`
- **Commit messages**: `feat(US-X.X): Description` for features, `fix: Description` for bug fixes

## AI-Assisted Development

**AI-assisted development is welcome.** Feel free to use Claude Code, GitHub Copilot, Cursor, or other AI-powered coding tools. We care about the quality of the result, not how you got there. Just ensure every contribution includes proper tests.

## License

By contributing, you agree that your contributions will be licensed under the [GPLv3](https://github.com/cofade/open-garden-planner/blob/master/LICENSE).
