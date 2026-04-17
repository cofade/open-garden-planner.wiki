# Contributing

We welcome contributions! This project aims to be technically clean and attractive for both users and contributors.

## Community Channels

| Channel | Purpose |
|---------|---------|
| [GitHub Discussions](https://github.com/cofade/open-garden-planner/discussions) | Questions, ideas, feature requests, general chat — start here before opening an issue |
| [Project Board](https://github.com/users/cofade/projects/1) | Kanban board with all open work items — pick a card from the **Todo** column |
| [Issue Tracker](https://github.com/cofade/open-garden-planner/issues) | Bug reports and confirmed tasks |

## Getting Started

1. Read the [Roadmap](Roadmap) and [Architecture](Architecture) to understand the vision
2. Browse the [Project Board](https://github.com/users/cofade/projects/1) — items in the **Todo** column are ready to be picked up
3. Have a question or idea first? Post in [Discussions](https://github.com/cofade/open-garden-planner/discussions)
4. Fork the repository and create a feature branch
5. PRs must pass CI (tests, linting)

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

## Testing Requirements

**Every pull request must include an integration test. No exceptions.**

- **Unit tests** (`tests/unit/`) — cover pure business logic (geometry, commands, services)
- **UI/widget tests** (`tests/ui/`) — cover dialog and panel widget state
- **Integration tests** (`tests/integration/`) — cover full UI workflows; **required for every new feature**

### Integration test pattern

```python
# Activate tool → simulate gesture → assert scene state
canvas.set_active_tool(ToolType.RECTANGLE)
tool = canvas.tool_manager.active_tool
tool.mouse_press(event, QPointF(100, 100))
tool.mouse_move(event, QPointF(400, 300))
tool.mouse_release(event, QPointF(400, 300))

rects = [i for i in canvas.scene().items() if isinstance(i, RectangleItem)]
assert len(rects) == 1
```

See `docs/08-crosscutting-concepts/` section 8.10 for the full integration test guide.

## AI-Assisted Development

**AI-assisted development is welcome.** Feel free to use Claude Code, GitHub Copilot, Cursor, or other AI-powered coding tools. We care about the quality of the result, not how you got there. Just ensure every contribution includes the required integration test (see above).

## License

By contributing, you agree that your contributions will be licensed under the [GPLv3](https://github.com/cofade/open-garden-planner/blob/master/LICENSE).
