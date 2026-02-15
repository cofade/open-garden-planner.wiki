# Development Roadmap

## Overview

| Phase | Version | Status | Description |
|-------|---------|--------|-------------|
| 1 | v0.1 | :white_check_mark: Complete | Foundation: Canvas, drawing, file operations |
| 2 | v0.2 | :white_check_mark: Complete | Precision: Image import, calibration, measurement |
| 3 | v0.3 | :white_check_mark: Complete | Objects & Styling: Rich objects, textures, layers |
| 4 | v0.4 | :white_check_mark: Complete | Plants & Metadata: Plant objects, API, sidebar |
| 5 | v0.5 | :white_check_mark: Complete | Export & Polish: PNG/SVG/CSV export, shortcuts, themes |
| Backlog | - | :white_check_mark: Complete | Rotation, vertex editing, annotations |
| **6** | **v1.0** | :white_check_mark: **Complete** | **Visual Polish & Public Release** |
| **7** | **v1.1** | :construction: **Planned** | **CAD Precision & Constraints** |
| 8 | v2.0+ | :crystal_ball: Future | Advanced Features |

---

## Phase 1: Foundation (v0.1) :white_check_mark:

**Goal**: Basic working application with canvas, drawing, and file operations.

| ID | User Story | Status |
|----|------------|--------|
| US-1.1 | Create new project with specified dimensions | :white_check_mark: |
| US-1.2 | Pan and zoom the canvas smoothly | :white_check_mark: |
| US-1.3 | Draw rectangles and polygons on the canvas | :white_check_mark: |
| US-1.4 | Select, move, and delete objects | :white_check_mark: |
| US-1.5 | Save project to file and reopen it | :white_check_mark: |
| US-1.6 | Undo and redo actions | :white_check_mark: |
| US-1.7 | See cursor coordinates in real-time | :white_check_mark: |
| US-1.8 | Application displays OGP logo icon | :white_check_mark: |
| US-1.9 | GitHub repository displays banner image | :white_check_mark: |

---

## Phase 2: Precision & Calibration (v0.2) :white_check_mark:

**Goal**: Image import, calibration, and measurement tools for real-world accuracy.

| ID | User Story | Status |
|----|------------|--------|
| US-2.1 | Import a background image (satellite photo) | :white_check_mark: |
| US-2.2 | Calibrate the image by marking a known distance | :white_check_mark: |
| US-2.3 | Toggle a grid overlay | :white_check_mark: |
| US-2.4 | Snap objects to the grid | :white_check_mark: |
| US-2.5 | Measure distances between any two points | :white_check_mark: |
| US-2.6 | See area/perimeter of selected polygons and circles | :white_check_mark: |
| US-2.7 | Adjust background image opacity | :white_check_mark: |
| US-2.8 | Lock the background image to prevent moving it | :white_check_mark: |
| US-2.9 | Draw circles by clicking center then a rim point | :white_check_mark: |

---

## Phase 3: Objects & Styling (v0.3) :white_check_mark:

**Goal**: Rich object types with visual customization.

| ID | User Story | Status |
|----|------------|--------|
| US-3.1 | Add property objects (house, fence, path, etc.) | :white_check_mark: |
| US-3.2 | Set fill color for objects | :white_check_mark: |
| US-3.3 | Apply textures/patterns to objects | :white_check_mark: |
| US-3.4 | Set stroke style (color, width, dash pattern) | :white_check_mark: |
| US-3.5 | Add labels to objects displayed on canvas | :white_check_mark: |
| US-3.6 | Organize objects into layers | :white_check_mark: |
| US-3.7 | Show/hide and lock layers | :white_check_mark: |
| US-3.8 | Copy and paste objects | :white_check_mark: |

---

## Phase 4: Plants & Metadata (v0.4) :white_check_mark:

**Goal**: First-class plant objects with metadata and database integration.

| ID | User Story | Status |
|----|------------|--------|
| US-4.1 | Add plant objects (tree, shrub, perennial) | :white_check_mark: |
| US-4.2 | Set plant metadata (species, variety, dates) | :white_check_mark: |
| US-4.3 | Search for plant species from online database | :white_check_mark: |
| US-4.4 | Create custom plant species in library | :white_check_mark: |
| US-4.5 | View plant details in properties panel | :white_check_mark: |
| US-4.6 | Add garden beds with area calculation | :white_check_mark: |
| US-4.7 | Filter/search plants in project | :white_check_mark: |
| US-4.8 | Organized sidebar with icon-based tool panels | :white_check_mark: |
| US-4.9 | Resize objects by dragging handles | :white_check_mark: |

---

## Phase 5: Export & Polish (v0.5) :white_check_mark:

**Goal**: Production-ready release with export capabilities and polished UX.

| ID | User Story | Status |
|----|------------|--------|
| US-5.1 | Export plan as PNG in various resolutions | :white_check_mark: |
| US-5.2 | Export plan as SVG | :white_check_mark: |
| US-5.3 | Export plant list as CSV | :white_check_mark: |
| US-5.4 | Keyboard shortcuts for all common actions | :white_check_mark: |
| US-5.5 | Light and dark mode switch | :white_check_mark: |
| US-5.6 | Welcome screen with recent projects | :white_check_mark: |
| US-5.7 | Auto-save periodically | :white_check_mark: |
| US-5.8 | Professional SVG icons for all drawing tools | :white_check_mark: |

---

## Phase 6: Visual Polish & Public Release (v1.0) :white_check_mark:

**Goal**: Transform the application into a visually stunning, professionally polished product ready for its first public release.

**Visual Direction**: Lush illustrated style with organic shapes, rich textures, and depth through shadows.

| ID | User Story | Priority | Status |
|----|------------|----------|--------|
| US-6.1 | Rich tileable textures for all materials | Must | :white_check_mark: |
| US-6.2 | Illustrated SVG plant rendering (hybrid approach) | Must | :white_check_mark: |
| US-6.3 | Drop shadows on all objects (toggleable) | Must | :white_check_mark: |
| US-6.4 | Visual scale bar on canvas | Must | :white_check_mark: |
| US-6.5 | Visual thumbnail gallery sidebar | Must | :white_check_mark: |
| US-6.6 | Toggleable object labels on canvas | Should | :white_check_mark: |
| US-6.7 | Branded green theme (light/dark variants) | Should | :white_check_mark: |
| US-6.8 | Outdoor furniture objects | Must | :white_check_mark: |
| US-6.9 | Garden infrastructure objects | Must | :white_check_mark: |
| US-6.10 | Object snapping & alignment tools | Should | :white_check_mark: |
| US-6.11 | Fullscreen preview mode (F11) | Should | :white_check_mark: |
| US-6.12 | Internationalization (EN + DE, Qt Linguist) | Must | :white_check_mark: |
| US-6.13 | Print support with scaling | Should | :white_check_mark: |
| US-6.14 | Windows installer (NSIS) + .ogp file association | Must | :white_check_mark: |
| US-6.15 | Path & fence style presets | Must | :white_check_mark: |

---

## Phase 7: CAD Precision & Constraints (v1.1) :construction:

**Goal**: Full 2D geometric constraint system with numeric precision input, construction aids, and pattern placement — bringing FreeCAD Sketcher-level precision to garden planning.

**Ref**: [GitHub Issue #60](https://github.com/cofade/open-garden-planner/issues/60)

### Must Have

| ID | User Story | Status |
|----|------------|--------|
| US-7.1 | Measure tool snap to object anchors (centers + edges) | |
| US-7.2 | Distance constraint data model & solver | |
| US-7.3 | Distance constraint tool (dedicated toolbar tool) | |
| US-7.4 | Dimension line visualization (FreeCAD-style, toggleable) | |
| US-7.5 | Constraint solver drag integration (chain propagation) | |
| US-7.6 | Constraints manager panel | |
| US-7.7 | Numeric position input (editable X, Y in properties) | |
| US-7.8 | Numeric dimension input (editable width/height/radius) | |

### Should Have

| ID | User Story | Status |
|----|------------|--------|
| US-7.9 | Horizontal/Vertical alignment constraints | |
| US-7.10 | Angle constraints | |
| US-7.11 | Symmetry constraints | |
| US-7.12 | Construction geometry (helper lines, not in exports) | |
| US-7.13 | Draggable guide lines | |

### Could Have

| ID | User Story | Status |
|----|------------|--------|
| US-7.14 | Linear array placement | |
| US-7.15 | Grid array placement | |
| US-7.16 | Circular array placement | |

### User Story Details

#### US-7.1: Measure Tool Snap to Object Anchors
Enhance the measure tool to snap to object center points and edge midpoints when clicking near objects, enabling precise object-to-object distance measurement.

#### US-7.2: Distance Constraint Data Model & Solver
Implement the constraint data model and iterative position-based constraint solver (Gauss-Seidel relaxation) that resolves constraint chains. Supports pinned items, chain propagation, and over-constrained detection.

#### US-7.3: Distance Constraint Tool
Dedicated toolbar tool (shortcut: K) for creating distance constraints between two objects. Workflow: click object A, select anchor, click object B, select anchor, enter target distance.

#### US-7.4: Dimension Line Visualization
FreeCAD-style dimension annotations with witness lines, arrowheads, and distance text. Satisfied constraints shown in blue/green, violated in red. Toggleable via View menu.

#### US-7.5: Constraint Solver Drag Integration
Wire the solver into the drag system so moving a constrained object propagates through the chain in real-time. Includes save/load support and undo/redo for constraint-propagated moves.

#### US-7.6: Constraints Manager Panel
Dedicated sidebar panel listing all constraints with status, edit, and delete — like FreeCAD's "Randbedingungen" panel.

#### US-7.7: Numeric Position Input
Editable X, Y coordinate fields in the properties panel for precise object positioning by typing exact values.

#### US-7.8: Numeric Dimension Input
Editable width/height/radius fields in the properties panel for precise resizing.

#### US-7.9: Horizontal/Vertical Alignment Constraints
Constrain two objects to stay on the same horizontal or vertical line.

#### US-7.10: Angle Constraints
Fix the angle between three objects (vertex at middle object). Common presets: 90, 45, 60, 120 degrees.

#### US-7.11: Symmetry Constraints
Mirror objects across a horizontal or vertical axis, maintaining symmetric positions.

#### US-7.12: Construction Geometry
Helper lines/circles that guide placement but don't appear in exports or prints (like FreeCAD's blue construction lines).

#### US-7.13: Draggable Guide Lines
Horizontal/vertical guide lines draggable from rulers for alignment reference, with object snapping support.

#### US-7.14-7.16: Array Placement
Place copies of objects in linear, grid, or circular patterns with exact spacing. Useful for planting rows, fence posts, and decorative arrangements.

---

## Phase 8: Advanced Features (Future, v2.0+) :crystal_ball:

Future enhancements beyond v1.1:

- Additional drawing tools (arcs, curves, bezier paths)
- DXF import/export for CAD interoperability
- 3D visualization (Qt3D integration)
- Sun path simulation
- Plant growth over time visualization
- Companion planting suggestions
- Plugin system
- Community plant library sharing
- Seasonal view (spring/summer/autumn/winter appearance)
- Irrigation planning
- Companion planting matrix
- Cost estimation
