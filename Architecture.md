# Architecture Overview

Open Garden Planner follows the [arc42](https://arc42.org/) architecture documentation template.

## Tech Stack

- **Python 3.11+** with **PyQt6** for desktop UI
- **QGraphicsView/Scene** for hardware-accelerated 2D canvas
- **Trefle.io / Perenual / Permapeople** APIs for plant species data
- **pytest + pytest-qt** for testing
- **ruff** for linting

## Key Modules

```
src/open_garden_planner/
├── app/application.py            # Main window (GardenPlannerApp)
├── core/
│   ├── commands.py               # Undo/redo command pattern
│   ├── project.py                # Save/load, ProjectManager
│   ├── object_types.py           # ObjectType enum, default styles
│   ├── fill_patterns.py          # Texture/pattern rendering
│   ├── plant_renderer.py         # Plant SVG loading & rendering
│   ├── furniture_renderer.py     # Furniture/hedge SVG rendering
│   ├── snapping.py               # Object snap system
│   ├── alignment.py              # Align/distribute tools
│   ├── i18n.py                   # Internationalization
│   ├── geometry/                 # Point, Polygon, Rectangle primitives
│   └── tools/                    # Drawing tools (select, rectangle, polygon, circle, etc.)
├── ui/
│   ├── canvas/                   # Canvas view, scene, and item classes
│   ├── panels/                   # Sidebar panels (tools, properties, layers, plants)
│   ├── dialogs/                  # Dialogs (new project, welcome, preferences)
│   ├── widgets/toolbar.py        # Main toolbar
│   └── theme.py                  # Light/dark theme system
├── services/
│   └── plant_api.py              # Plant database API integration
└── resources/                    # Icons, textures, plant SVGs, translations
```

## Full Documentation

Detailed architecture documentation is available in the repository:

| Section | Description |
|---------|-------------|
| [Introduction & Goals](https://github.com/cofade/open-garden-planner/tree/master/docs/01-introduction-and-goals) | Vision, goals, target users |
| [Constraints](https://github.com/cofade/open-garden-planner/tree/master/docs/02-constraints) | Technical/org constraints, licensing |
| [Context & Scope](https://github.com/cofade/open-garden-planner/tree/master/docs/03-context-and-scope) | External APIs, plant API setup |
| [Solution Strategy](https://github.com/cofade/open-garden-planner/tree/master/docs/04-solution-strategy) | Tech stack, design decisions |
| [Building Block View](https://github.com/cofade/open-garden-planner/tree/master/docs/05-building-block-view) | Architecture layers, module structure |
| [Runtime View](https://github.com/cofade/open-garden-planner/tree/master/docs/06-runtime-view) | Drawing, save/load, export flows |
| [Deployment View](https://github.com/cofade/open-garden-planner/tree/master/docs/07-deployment-view) | Windows installer, CI/CD |
| [Crosscutting Concepts](https://github.com/cofade/open-garden-planner/tree/master/docs/08-crosscutting-concepts) | Coordinate system, i18n, themes |
| [Architecture Decisions](https://github.com/cofade/open-garden-planner/tree/master/docs/09-architecture-decisions) | ADRs for key technical choices |
| [Quality Requirements](https://github.com/cofade/open-garden-planner/tree/master/docs/10-quality-requirements) | Performance targets, testing |
| [Risks & Technical Debt](https://github.com/cofade/open-garden-planner/tree/master/docs/11-risks-and-technical-debt) | Open questions, risks |
| [Glossary](https://github.com/cofade/open-garden-planner/tree/master/docs/12-glossary) | Terms, keyboard shortcuts |
