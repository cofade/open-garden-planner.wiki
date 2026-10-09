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
| **7** | **v1.0.6 - v1.6.x** | :white_check_mark: **Complete** | **CAD Precision & Constraints** |
| **8** | **v1.7 – v1.8.3** | :white_check_mark: **Complete** | **Location, Climate & Planting Calendar** |
| **9** | **v1.8.5 – v1.8.6** | :white_check_mark: **Complete** | **Seed Inventory & Propagation Planning** |
| **10** | **v1.8.6 – v1.8.12** | :white_check_mark: **Complete** | **Companion Planting & Crop Rotation** |
| **11** | **v1.8.13+** | :white_check_mark: **Complete** | **Bed Interior Design, Visual Polish & Advanced 2D Tools** |
| **12** | **v1.9.0 – v1.10.x** | :white_check_mark: **Complete** | **Weather & Smart Features** |
| **13** | **v1.11 – v1.29.1** | :white_check_mark: **Complete (Packages A–D)** | **CAD Precision, Smart Features & Agent Integration** |
| **14** | **v1.24.5 – v1.24.12** | :white_check_mark: **Complete** | **3D Visualization & Sun/Shade** |
| **15** | **v1.25.0 – v1.27.0** | :white_check_mark: **Complete** (Packages 1–3; epic [#284](https://github.com/cofade/open-garden-planner/issues/284)) | **Visual Refresh** |
| 16 | — | :crystal_ball: Future | Platform & Community |
| **17** | **v1.29.3+** | :arrows_counterclockwise: **In progress (L0 ✅ GO, ADR-048)** | **Living Garden 3D** |

---

## Dev Infrastructure

> Infrastructure improvements that apply project-wide, independent of product user stories.

| ID   | Description            | Status |
|------|------------------------|--------|
| DI-1 | SAST pipeline (Bandit) | :white_check_mark: |
| DI-2 | Repository audit 2026-10: snapshot report, living debt register (ADR-047), epic #392 | :arrows_counterclockwise: |
| DI-3 | i18n blind-spot hardening: unique `TRANSLATIONS` keys, shared active-language resolver, full-tree ruff (issues #393/#408/#410, v1.29.2) | :white_check_mark: |
| DI-4 | Serialization & Data Integrity Hardening: TextItem persistence, clipboard unification, background image placeholders, atomic plan loading (issues #394/#400/#397/#403, v1.29.4) | :white_check_mark: |
| DI-5 | CI and release hardening: locked dependencies, platform type budgets, package coverage floors and administrator-enforced checks (issues #404/#401/#402/#399, v1.29.6, [PR #422](https://github.com/cofade/open-garden-planner/pull/422)) | :white_check_mark: |

---

## CI and release hardening package (#404, #401, #402, #399)

**Complete, 2026-10-09; released as v1.29.6 via [PR #422](https://github.com/cofade/open-garden-planner/pull/422).** No application behavior change.
Native uv dependency lock and checked PEP 751 export; clean locked Linux/Windows Python 3.11
per-file type allowances; measured package line floors and branch reporting; reviewed
administrator-enforced required checks and normal merges. Coverage is initially not required
by branch protection. The protection payload and read-only verifier are implemented; live
master enforcement was activated and read back before the normal approved merge.
Temporary-branch enforcement passed in PR #420
(failing head refused; corrected green head merged normally; temporary branches removed).

Final local validation: Windows 7,657 passed / 21 skipped; Linux 7,642 passed / 36 skipped.
Coverage: 39,883/52,841 lines (75.5%) and 9,099/15,490 branches (58.7%); non-UI 79.5% /
67.3%. Both type gates pass at 1,966 errors (Linux 137 files, Windows 136). Locked Windows
PyInstaller build, eight-second startup and subsystem self-test passed. The frozen build
opened the benchmark plan and exported validated PDF, DXF and CSV files. Owner testing
confirmed the frozen build and existing 3D behavior. The protected normal merge and matching
CI release succeeded. One Windows run reported an existing Agent API port-8765 collision
warning; all tests passed. All nine checks passed on the approved head in both push and PR
workflows. CI reports and release artifacts are recorded in the implementing PR and release.

Finalization preserves one invocation: approved feature merge, matching successful CI release,
automatic independently reviewed version-sync chore PR, wiki push and cleanup. No second
manual-test confirmation is required for that mechanical PR. See ADR-050 and deployment docs.

| Issue | Delivery scope | Status |
|---|---|---|
| #404 | Seeded universal lock, packaging/backend group, shared environment setup | Completed in v1.29.6, PR #422 |
| #401 | Locked strict mypy with Linux/Windows per-file allowances and corrected gate docs | Completed in v1.29.6, PR #422 |
| #402 | Fresh Linux package line floors, separate branch report, explicit package inventory | Completed in v1.29.6, PR #422 |
| #399 | Reviewed protection payload and protected/resumable finalization | Completed in v1.29.6; master enforcement verified before merge |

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

## Phase 7: CAD Precision & Constraints (v1.0.6 - v1.6.x) :white_check_mark:

**Goal**: Full 2D geometric constraint system with numeric precision input, construction aids, and pattern placement -- bringing FreeCAD Sketcher-level precision to garden planning.

**Ref**: [GitHub Issue #60](https://github.com/cofade/open-garden-planner/issues/60)

| ID | User Story | Priority | Status |
|----|------------|----------|--------|
| US-7.1 | Measure tool snap to object anchors (centers + edges) | Must | :white_check_mark: |
| US-7.2 | Distance constraint data model & solver | Must | :white_check_mark: |
| US-7.3 | Distance constraint tool (dedicated toolbar tool) | Must | :white_check_mark: |
| US-7.4 | Dimension line visualization (FreeCAD-style, toggleable) | Must | :white_check_mark: |
| US-7.5 | Constraint solver drag integration (chain propagation) | Must | :white_check_mark: |
| US-7.6 | Constraints manager panel | Must | :white_check_mark: |
| US-7.7 | Numeric position input (editable X, Y in properties) | Must | :white_check_mark: |
| US-7.8 | Numeric dimension input (editable width/height/radius) | Must | :white_check_mark: |
| US-7.9 | Horizontal/Vertical alignment constraints | Should | :white_check_mark: |
| US-7.10 | Angle constraints | Should | :white_check_mark: |
| US-7.11 | Symmetry constraints | Should | :white_check_mark: |
| US-7.12 | Construction geometry (helper lines, not in exports) | Should | :white_check_mark: |
| US-7.13 | Draggable guide lines | Should | :white_check_mark: |
| US-7.14 | Linear array placement | Could | :white_check_mark: |
| US-7.15 | Grid array placement | Could | :white_check_mark: |
| US-7.16 | Circular array placement | Could | :white_check_mark: |
| US-7.17 | Coincident constraint (merge two anchor points) | Should | :white_check_mark: |
| US-7.18 | Parallel constraint (two edges stay parallel) | Could | :white_check_mark: |
| US-7.19 | Perpendicular constraint (two edges at 90 degrees) | Could | :white_check_mark: |
| US-7.20 | Equal size constraint (same radius/width/height) | Could | :white_check_mark: |
| US-7.21 | Fix in place / Block constraint | Could | :white_check_mark: |
| US-7.22 | Horizontal/Vertical distance constraints (1D) | Could | :white_check_mark: |
| US-7.23 | FreeCAD-style constraint toolbar + full SVG icon set | Must | :white_check_mark: |

---

## Phase 8: Location, Climate & Planting Calendar (v1.7 – v1.8.3) :white_check_mark:

**Goal**: Enable location-aware planting schedules with a dashboard showing what to do today/this week/this month.

| ID | User Story | Priority | Status |
|----|------------|----------|--------|
| US-8.1 | GPS location & climate zone setup | Must | :white_check_mark: |
| US-8.2 | Frost date & hardiness zone API lookup | Must | :white_check_mark: |
| US-8.3 | Auto-update notification & one-click installer download | Should | :white_check_mark: v1.7.0 |
| US-8.4 | Plant calendar data model | Must | :white_check_mark: v1.8.0 |
| US-8.5 | Planting calendar view (tab) | Must | :white_check_mark: v1.8.2 |
| US-8.6 | Dashboard / today view | Must | :white_check_mark: v1.8.3 |
| US-8.7 | Tab-based main window architecture | Must | :white_check_mark: v1.8.2 |

### Key Features
- **GPS coordinates** on canvas to determine local climate zone and frost dates :white_check_mark:
- **Online API lookup** for frost dates via Open-Meteo ERA5 archive (free, no key, global coverage) :white_check_mark:
- **Auto-update**: background startup check against GitHub Releases API; dismissible notification with "Download & Install" and "Skip this version"
- **Plant calendar data model** extending `PlantSpeciesData` with sowing/transplant/harvest windows relative to frost dates
- **Planting Calendar tab** with month-by-month Gantt chart showing indoor sow, direct sow, transplant, and harvest windows
- **Dashboard** with actionable tasks: "Overdue", "Today", "This Week", "Coming Up"
- **Tab-based main window** architecture (prerequisite for calendar and seed inventory tabs)

Full user stories and technical details: see [`docs/roadmap.md`](https://github.com/cofade/open-garden-planner/blob/master/docs/roadmap.md)

---

## Phase 9: Seed Inventory & Propagation Planning (v1.8.5 – v1.8.6) :white_check_mark:

**Goal**: Manage seed packets, track viability, and plan the full propagation cycle from indoor sowing to transplanting.

| ID | User Story | Priority | Status |
|----|------------|----------|--------|
| US-9.1 | Seed packet data model | Must | ✅ v1.8.4 |
| US-9.2 | Seed viability database | Must | ✅ v1.8.4 |
| US-9.3 | Seed inventory management panel | Must | ✅ v1.8.4 |
| US-9.4 | Seed inventory tab view | Must | ✅ v1.8.4 |
| US-9.5 | Propagation planning (pre-cultivation) | Should | ✅ v1.8.5 |
| US-9.6 | Seed-to-plant manual linking | Should | ✅ v1.8.6 |

### Key Features
- **Seed packet data model** with extended attributes: species, variety, purchase year, quantity, manufacturer, germination conditions (temp, light/dark, stratification), viability
- **Seed viability database** (80+ species) with auto-calculated shelf life and status indicators (good/reduced/expired)
- **Seed inventory panel** with table/card view, color-coded viability, sort/filter, search, reorder indicators
- **Seed Inventory tab** in main window for quick access with summary statistics
- **Propagation planning**: full indoor cycle (sowing, germination, pricking out, hardening off, transplanting) with calculated dates
- **Manual seed-to-plant linking** (does NOT auto-decrement quantity)

Full user stories and technical details: see [`docs/roadmap.md`](https://github.com/cofade/open-garden-planner/blob/master/docs/roadmap.md)

---

## Phase 10: Companion Planting & Crop Rotation (v1.8.6 – v1.8.12) :white_check_mark:

**Goal**: Help gardeners optimize plant placement with companion planting recommendations and multi-year crop rotation tracking.

| ID | User Story | Priority | Status |
|----|------------|----------|--------|
| US-10.1 | Companion planting database | Must | :white_check_mark: v1.8.6 |
| US-10.2 | Companion planting visual warnings | Must | :white_check_mark: v1.8.7 |
| US-10.3 | Companion planting recommendation panel | Should | :white_check_mark: v1.8.8 |
| US-10.4 | Whole-plan compatibility check | Should | :white_check_mark: v1.8.9 |
| US-10.5 | Crop rotation data model | Must | :white_check_mark: v1.8.11 |
| US-10.6 | Crop rotation recommendations | Should | :white_check_mark: v1.8.11 |
| US-10.7 | Season management & plan duplication | Could | :white_check_mark: v1.8.12 |

### Key Features
- **Companion planting database** (60+ species, 200+ relationships) with beneficial/antagonistic classifications and reasons
- **Visual warnings on canvas**: green glow (good companion), red glow (bad companion) within configurable radius
- **Recommendation panel** showing good/bad companions for selected plant
- **Whole-plan compatibility check** with score and conflict list
- **Crop rotation data model** with plant family + nutrient demand (heavy/medium/light feeder + nitrogen fixer) tracking
- **Rotation recommendations**: avoid same family for 2-3 years, follow Heavy, Medium, Light, Green Manure cycle
- **Season management**: duplicate plans for new year, year-layer history per bed, compare view with ghosted previous season

Full user stories and technical details: see [`docs/roadmap.md`](https://github.com/cofade/open-garden-planner/blob/master/docs/roadmap.md)

---

## Phase 11: Bed Interior Design, Visual Polish & Advanced 2D Tools (v1.8.x) :white_check_mark:

**Goal**: Perfect the 2D garden planning experience — bed interior design, visual polish, annotations, shape operations, drawing tools, and workflow improvements.

| Status | US | Description |
|--------|----|-------------|
| ✅ | 11.1 | Plant-bed parent-child relationship |
| ✅ | 11.2 | Plant spacing circles & overlap warnings |
| ✅ | 11.3 | Square-foot grid overlay |
| ✅ | 11.5 | Expanded fill pattern library |
| ✅ | 11.6 | Plant illustration expansion |
| ✅ | 11.7 | Minimap / overview panel |
| ✅ | 11.8 | Free text annotation tool |
| ✅ | 11.9 | Auto area labels |
| ✅ | 11.10 | Callout / leader line annotations |
| ✅ | 11.11 | Group / ungroup |
| ✅ | 11.12 | Boolean shape operations |
| ✅ | 11.13 | Array along path |
| ✅ | 11.14 | Ellipse drawing tool |
| ✅ | 11.15 | Offset tool |
| ✅ | 11.16 | Trim / extend tool |
| ✅ | 11.24 | Find & replace objects |
| ✅ | 11.25 | Missing translations & Change Type menu |

---

## Phase 12: Weather & Smart Features (v1.9.0 – v1.10.x) :white_check_mark:

**Goal**: Bring live weather data into the planner and add smart features for shopping, pest tracking, succession planting, and garden journaling.

| Status | US | Description |
|--------|----|-------------|
| ✅ | 12.1 | Weather forecast widget in Dashboard |
| ✅ | 12.2 | Frost alert & plant-aware warnings |
| ✅ | 12.3 | DXF export |
| ✅ | 12.4 | DXF import |
| ✅ | 12.5 | Multi-page PDF export |
| ✅ | 12.6 | Shopping list generation |
| ✅ | 12.7 | Pest & disease log |
| ✅ | 12.8 | Succession planting |
| ✅ | 12.9 | Garden journal (map-linked notes) |
| ✅ | 12.10 | Soil health tracking & amendment calculator |
| ✅ | 12.11 | Smart amendment composition + toggleable library + soil texture |

### Phase 12 issue work

| Status | Issue / PR | Description |
|--------|------------|-------------|
| ✅ | #283 + #286 / #287 | (v1.26.1) **Toolbars can no longer be lost.** Three toolbars never set an `objectName`, so `QMainWindow.saveState()` warned at every exit — and, more importantly, an unnamed toolbar still reaches the saved state under an empty key, so the restore could only match by layout position and could apply saved state to the *wrong* toolbar. Manual testing then surfaced the real damage: Qt's built-in right-click menu let a stray click hide the **Categories** toolbar, i.e. every object-placement tool, and because the layout is saved on exit it stayed gone across restarts. That menu is now suppressed in both windows, and toolbar visibility is enforced at startup (three core toolbars always on, the two feature toolbars always off), which also repairs any already-broken saved state. Fixes the soil-overlay toolbar returning visible while its menu entry stayed unchecked (#286). Note that preview mode (F11) could cause the same loss with no right-click involved — also fixed. |
| ✅ | #285 / #288 | (v1.26.2) **Internal hygiene, no user-visible change.** Window geometry and preferences are now stored through a single settings chokepoint (`app/settings.create_qsettings()`, ADR-041). Previously the window-state store built its own, which meant the automated test suite read — and overwrote — the developer's own saved window layout, making test results depend on the machine they ran on. Two automated gates now keep the rule enforced. |
| ✅ | #170 / #174 | Auto-populate plant species data on canvas drop + bundled species DB (118 records, ADR-014). Auto-fires US-12.10d warnings. |
| ✅ | #173 / #175 | Soil-warning refresh on reparent + plant z-elevation above bed; bonus fix for edit-via-history duplicate guard. |
| ✅ | PR #184    | Sims-style toolbar: Object Gallery moves out of sidebar into 10 category dropdowns + global search (ADR-018). Adds `UiStateStore` for window/splitter/panel persistence. |
| ✅ | satellite picker | Embedded Google Maps satellite background picker (ADR-019). Drag-to-define rectangle, analytical pixel→meter scale from Web-Mercator (no manual calibration), canvas auto-resizes to the selection, geo metadata persists in `.ogp`. API key via Preferences (PR #344, v1.27.5), with `OGP_GOOGLE_MAPS_KEY` in `.env` as the fallback. Google Maps **JavaScript API redesign shipped** ([#346](https://github.com/cofade/open-garden-planner/issues/346), ADR-019 addendum): EEA-projects get the Static satellite 403 → an in-app JS view capture of the live map (widget grab, analytic scale, baked attribution). Pan-grid capture shipped as v1.27.7 ([#347](https://github.com/cofade/open-garden-planner/issues/347), PR #350, ADR-019 addendum): the picker pans the map across up to a 3x3 grid of viewport positions, grabs each frame and stitches it seam-free at analytic whole-pixel offsets (up to Static-mosaic resolution; FR-IMG-11). |
| ✅ | #199 / #204 | Data-loss-on-update fix (ADR-027). File dialogs now default to `Documents\Open Garden Planner` (never the install dir), and the uninstaller rescues any `.ogp` left in the program folder to `Documents\Open Garden Planner\Recovered Plans` before removing it. Forward-protective: the one upgrade *from* a pre-fix version still runs the old uninstaller, so move plans out of the install folder before that update. |
| ✅ | #200 / #205 | Properties-panel input fields (plant **Name**, text-annotation **Content**) no longer lose focus after each keystroke. The panel used to rebuild itself on every edit, destroying the field you were typing in; it now keeps the field you're editing. Follow-up #206 filed to remove the rebuild-on-every-edit pattern entirely. |
| ✅ | #213 / #217 | Assigning a database species to a generic plant already on the canvas now **resizes the plant to its real size** (drawn circle diameter = the species' max spread), not just its data — and reverts in a single undo. The resize is silent unless you'd set a custom spacing radius, in which case you're asked whether to apply the database values or keep yours. Works for rotated plants without drift. The Load-Custom picker now has clear **OK / Cancel** buttons (double-click a row to confirm). |
| ✅ | #219 / #220 | Rotating a plant that shows the antagonist-companion **warning badge** no longer shifts it slightly on save/reload. Rotation now pivots about the shape's geometric centre regardless of badges or other decorations, so a plant comes back exactly where you left it. |
| ✅ | #218 / #221 | **Resizing a rotated plant now works as expected.** Dragging a handle on a rotated plant (or rectangle/ellipse) follows your cursor, keeps the opposite side fixed, and keeps a plant perfectly round — no more shrinking-when-you-expected-growth, drifting across the canvas, or leftover "ghost" rings. A side handle can now grow a circle too. Save/reopen and undo land it exactly where you left it. Under the hood, how a plant's size relates to its planting-distance ring is now defined in one place. |
| ✅ | #206 / #222 | The Properties panel no longer rebuilds itself on every edit (the root cause behind the old focus-loss). It now updates the affected values in place and only rebuilds when you actually select a different object — typing in **Name**/**Content** keeps focus and the caret, while Position, Size, colour and the Parent Bed / Contained Plants summaries stay correct after a drag, resize, undo/redo, or a related-item rename. The Layer dropdown also refreshes live when a layer is renamed or added while an object is selected. |
| ✅ | #206 / #223 | The **Plant Details** panel now updates when you undo or redo a species assignment while the plant stays selected — previously it kept showing the old species until you clicked away and back. (Behind the scenes, the panels that react to edits are now driven by a single, consistent signal.) |
| ✅ | #294 / #295 | (v1.26.4) **Permapeople's "Test" button no longer lies about valid credentials.** The connectivity check fetched Permapeople's full, unfiltered plant list (~250KB) with a 5s timeout — reliably taking 6+ seconds and timing out even with correct credentials, which the dialog then reported as "check your credentials". Fixed by requesting a single record instead of the full list, and by reporting a genuine connectivity or server problem distinctly from a rejected credential going forward, so an outage won't get misreported as bad credentials either. |
| ✅ | #296 + #297 + #299 / #298 | (v1.26.5) **Plant search results were silently disappearing, and species data wasn't making it onto your plants.** A live audit of all three plant-lookup services found two bugs that dropped search results with no error shown, plus several fields Permapeople and Trefle actually provide but the app was throwing away — photos, life-cycle, mature height/spread, and soil pH, now correctly filled in when you assign a species. Trefle's search results still couldn't carry some of this data at the time (tracked separately as #297, fixed below) — Permapeople and the bundled database weren't affected. Also fixed, found while testing this: setting a plant's "Current Spread" for a young plant now visibly shrinks its icon on the map (it used to only shrink the sun/shade shadow, leaving the icon at full mature size) — the room it reserves for spacing/companion-planting stays at the mature size either way, so this is purely visual. |
| ✅ | #297 / #301 | (v1.26.6) **Confirming a Trefle search result now actually fills in Sun/Water/pH/Foliage, and each search result now shows where its data comes from.** Trefle's search results only ever carried a plant's name and taxonomy — the growing-requirement fields lived on a separate, richer per-species lookup that nothing was calling, so they silently stayed blank no matter which plant you picked. Confirming a result now fetches that richer record and fills the gaps in. Along the way: each row in the search results list now shows its source (e.g. "— Trefle" vs "— Custom Plant"), so a plant you saved yourself with the same name as a real species can no longer be confused for live, up-to-date data — previously the two looked identical. |
| ✅ | #302 + #304 + #305 / #306 | (v1.26.7) **Idle CPU/memory churn stopped, zero-result plant searches no longer look like failures, and only one toolbar button is ever highlighted.** Four independent idle feedback loops (minimap thumbnail render, soil-mismatch, plant-spacing and companion-planting refreshers) kept re-rendering the whole scene ~10× per second forever whenever a bed or a plant was on the plan and nobody was touching the app — the cause behind a macOS user's process ballooning to 134 GB after an hour in the background. The app now goes fully quiet once idle (0 scene changes, 0 renders), pinned by tests on the real window. A plant search that no database matches (e.g. a rare mango variety) now says *"No plants matched …"* instead of *"All plant APIs failed — check your credentials"*, and names a provider that is actually down. Activating a constraint tool (e.g. Equal Size) no longer leaves **Select** highlighted alongside it. |

---

## Phase 13: CAD Precision Boost — Package A (v1.11.0) ✅

**Goal**: Close the most-cited CAD precision gaps in one PR — typed coordinate input (relative + polar), two new snap modes (midpoint + intersection) under a unified snap engine, and a Dynamic Input cursor overlay. See ADR-020 (snap engine) and ADR-021 (input pipeline). Bundled as GitHub issue #186.

| Status | US | Description |
|--------|----|-------------|
| ✅ | A1 | Relative coordinate input `@dx,dy` (status bar + cursor overlay) |
| ✅ | A2 | Polar coordinate input `@dist<angle` |
| ✅ | A3 | Midpoint + intersection snap modes, View-menu toggles |
| ✅ | A4 | Dynamic Input cursor-anchored overlay |

---

## Phase 13: CAD Precision Boost — Package B (v1.12.0) ✅

**Goal**: Close the remaining CAD precision gaps in one coordinated release — curve tools (cubic Bezier + 3-point arc), corner editors (fillet + chamfer), and three new reference-point-aware snap modes (nearest, perpendicular, tangent). See ADR-022 (Bezier model + filleted-rectangle conversion) and ADR-023 (snap pipeline v2).

| Status | US | Description |
|--------|----|-------------|
| ✅ | B1 | Cubic Bezier pen tool (`B`) — click-only authoring produces a Catmull-Rom-smooth curve through the anchors; drag overrides with manual tangents |
| ✅ | B2 | 3-point Arc tool (`A`) — circumcenter math + collinear→polyline fallback |
| ✅ | B3 | Fillet (`Shift+F`) + Chamfer (`Shift+C`) — polyline/polygon mutate in place; rectangle → polygon-with-arc (destructive, undoable) |
| ✅ | B4 | Nearest-point fallback snap (priority 45, default off) — auto-emits POINT_ON_EDGE / POINT_ON_CIRCLE constraints for snapped polyline vertices |
| ✅ | B5 | Perpendicular snap from active tool's `last_point` (priority 25) |
| ✅ | B6 | Tangent snap onto circles + arcs from `last_point` (priority 26) |
| ⛔ | B7 | Paper Space MVP — **dropped during PR #191 manual-test review.** Existing `pdf_report_service` already produces multi-page PDFs at chosen paper sizes; a second-space CAD-style workflow added no user value on top |

**Follow-up issues**: ✅ #192 (TANGENT constraint type), ✅ #196 (snap-to-constraint for MIDPOINT + PERPENDICULAR), ✅ #197 (constraint enforcement on drag), ✅ #190 (overlay real-finalize test) — all resolved in PR #198 "Make snap-constraints real" (v1.13.0; snap engagements become enforceable constraints, TANGENT = edge⟂radius + POINT_ON_CIRCLE, see ADR-024). ✅ #193 (vertex/handle editing for Bezier + Arc), ✅ #195 (arc endpoint precision) — both resolved in PR #202 "Curve item polish" (v1.14.0; selection-driven `CurveControlHandle` reshape with one-undo-step, exact cubic-Bézier arc rendering, and the 3-point arc tool reordered to start→end→bulge, see ADR-025). ✅ #187 Mirror tool (US-B4 remainder) — resolved in PR #203 "Mirror tool" (v1.15.0; reflect selection across a two-click axis with Shift 45° constrain, Copy/Move, per-type rebuild in `core/mirror_geometry.py`, Move preserves item_id so constraints stay bound, result clamped to canvas, see ADR-026). **Package B epic #187 is now closed.**

---

## Phase 13: Garden Smart Features — Package C (epic #188) ✅ Complete (v1.20.0)

**Goal**: Extend the Phase 12 smart-features set with harvest logging, task reminders, vertical/container gardening, and parametric smart symbols.

| Status | US | Description |
|--------|----|-------------|
| ✅ | C1 | Harvest tracking / yield log (v1.19.0, PR #235) — per-plant/bed **"Log Harvest…"** dialog (Entry + History, undoable Add/Edit/Delete) keyed by item UUID under the additive `.ogp` `harvest_logs` key (no FILE_VERSION bump). Garden-wide **Harvest** dashboard tab (**Ctrl+6**) with per-species/year/unit totals (different units never summed), CSV export + optional PDF "Harvest summary" page. Each harvest auto-creates a pin-less `harvest`-tagged journal note; history carries forward on new-season rollover. Double-click a row to select the plant/bed on the canvas. Mirrors the pest-log architecture. See FR-23. |
| ✅ | C2 | Task management & reminders (v1.17.0, PR #227) — unified **Tasks** tab (Ctrl+5) aggregating auto-generated tasks (planting calendar, succession, soil amendments, frost) + user-created manual tasks, grouped by urgency, with done/snooze/dismiss/archive, undoable manual tasks, additive `.ogp` persistence, and a startup overdue-task reminder bar. See ADR-029. **Convergence (#228) + panel-staleness fix (#225):** the planting-calendar dashboard now shares the same task-generation engine and a single status write-path (`set_task_completion` delegates to `set_task_status`); soil-mismatch became a shared generator (shown on both surfaces) and manual tasks now appear on the calendar's actionable strip; the calendar/companion/crop-rotation panels refresh correctly on undo/redo. |
| ✅ | C3 | Vertical gardening + container gardening (v1.20.0, PR #236) — **Containers**, **Round Containers**, and **Wall Planters** as soil-bearing plant-parents (per-container soil profile: material/drainage/fill-height → auto soil volume in litres + watering hint; capacity-overrun badge; soil tests + amendment calc; shopping-list volume by height) plus a **Trellis** vertical structure (plant-parent but no soil — its context menu offers Pest/Harvest/Succession, not Soil-test/Grid; climber spacing is measured 1-D along the trellis's rotation-aware long axis). New **"Vertical & Container"** toolbar category; all ride existing shape items with new `ObjectType`s (predicate split, ADR-031); additive `.ogp` (no FILE_VERSION bump). |
| ✅ | C4 | Parametric blocks / smart symbols (v1.20.0, PR #236) — **engine shipped; sidebar panel deferred (hidden) this release.** Reusable parametric blocks (raised-bed-with-rows, pergola, fence panel, gabled greenhouse, 3-section compost bay) defined in versioned **JSON** (bundled + user `<app-data>/smart_symbols/`, drop-a-file extensible) with a declarative geometry DSL evaluated by a safe no-`eval` evaluator; instances store `id+version+params` and **regenerate** geometry (cached-geometry fallback on missing/version-mismatch), edit by typed parameter in the properties panel (undoable), and export to DXF as BLOCK + INSERT. Untrusted-JSON loading is crash-proof by construction (the user-file loader skips any bad file). The **Smart Symbols sidebar panel is hidden from the UI** pending clearer demand (one-line re-enable); symbols in an existing plan still work. See ADR-032, FR-25. |

---

## UI/UX: Sidebar Accordion (issue #226) ✅

**Goal**: Declutter the right sidebar — replace the static stack of 9 always-expanded panels with a hover-peek + click-to-pin accordion.

| Status | Issue | Description |
|--------|-------|-------------|
| ✅ | #226 | Hover-peek + click-to-toggle sidebar accordion (v1.18.0). All panels **collapsed at startup** (no pin persistence). **Hover** peeks a bar open in place; **click** the title toggles it open/closed with an **animated** organic expansion. Panels keep a **fixed order** (opening one never reorders the list); open panels **fill the surplus space** (content-weighted — one fills the sidebar, several share by content size) and the sidebar **scrolls** on overflow. The three selection-driven panels (Plant Details / Companion / Crop Rotation) are **hidden entirely until a matching item is selected** (no empty placeholder bars): a plant shows + auto-opens Plant Details + Companion, a bed shows + auto-opens Crop Rotation, and an auto-opened panel is **closable with one click** (stays closed for that selection; a new selection re-opens it). New `SidebarController` owns a `COLLAPSED/PEEKING/PINNED` state machine over one `QVBoxLayout` in a `QScrollArea` (no reparenting). The first cut used a bottom `QSplitter` (equal-share/draggable) but was reworked after manual testing (reordering + no animation + unclosable selection panels). Deferred: keyboard equivalents. See ADR-030. |

---

## Canvas: Per-object Stacking Order (issue #338)

**Goal**: Let you reorder objects **within one layer** — Bring to Front, Bring Forward, Send Backward, Send to Back — from the right-click menu, the Properties panel, or the keyboard.

| Status | Issue | Description |
|--------|-------|-------------|
| ✅ | #338 | Right-click any object → **Arrange** submenu (or the Properties panel's Arrange row, or `Ctrl+]`/`Ctrl+[`/`Ctrl+Shift+]`/`Ctrl+Shift+[`, mirrored by `Ctrl+Up`/`Ctrl+Down`/`Ctrl+Shift+Up`/`Ctrl+Shift+Down`) to move it to the front/back of its layer or step it one place past the nearest overlapping object. Works on a multi-selection (keeps relative order) and across several layers at once (one undo step). A bed you select drags its planted contents along as one block, and a plant can never be arranged behind its own bed. **Also fixes a real bug**: saving and reopening a plan used to silently flip the front-to-back order of same-layer objects every time — that's fixed, and old save files load correctly too. Pasted/duplicated objects now also keep their original layer, which they didn't before. AI assistants get the same four actions through a new `arrange_object` tool. |

---

## Phase 13: Agent Integration — Package D (MCP server, epic #237) — Complete (v1.29.1, PR #382)

**Goal**: Let AI agents (Claude, Cursor, any MCP client) work on a garden plan via an embedded Model Context Protocol server. D1 provides read/visualise/export; D2.0–D2.5 provide the token-gated domain write surface and global history; D2.6 completed the D2 tool layer in v1.27.11 (PR #361); D2.7 closed the D2 loop with `get_history` and D3.1 delivered the first domain intelligence, both in v1.28.2 (PR #370); D3.2 added succession in v1.28.4 (PR #374); **D3.3 (#332) and D3.4 (#333) shipped in v1.29.1 via PR #382, completing Package D and closing epic #237.** Owner approved release after plan/PR review and agent-driven live QA. The preexisting German amendment-task naming gap is tracked in #408. The write-enabled surface is 57 tools, 5 resources and 6 prompts.

| Status | US | Description |
|--------|----|-------------|
| ✅ | D1.1 | Embedded MCP server spike (v1.21.0, PR #239). An **on-by-default**, read-only, **loopback-only** streamable-HTTP server runs inside the GUI on a background thread, exposing one tool `get_plan_summary` (bed/plant/shape counts, canvas size, layers, file, dirty flag). Reusable `MainThreadBridge` marshals tool calls onto the Qt main thread (write-ready core); async handler + `anyio.to_thread` keep the event loop free; `abort_pending()` gives deadlock-free shutdown. Reads go through a read-only `ProjectManager.snapshot_dict` (never mutates). Proved the **PyInstaller bundling** of the `mcp`/`uvicorn`/`starlette`/`pydantic` stack (frozen-exe served a real client) — fixing two real packaging traps (`mcp.cli` `sys.exit` during `collect_submodules`; uvicorn needs `multiprocessing`). Default-on chosen after manual testing showed opt-in was an adoption dealbreaker. See ADR-033/034, FR-26, §8.19. |
| ✅ | D1.2 | Read/query tools (v1.22.0, PR #241). Adds `list_objects`/`get_object` (UUID-addressed, curated schema with a `raw=True` escape hatch), spatial queries (`objects_in_region`, `objects_in`, `plants_in_bed`, `nearest_objects`, `measure_distance`), and `get_diagnostics` (companion/spacing/soil/capacity/crop-rotation — reads the plan's already-computed canvas warnings, no recomputation). Structural/spatial logic is Qt-free pure functions (`queries.py`) over the existing `snapshot_dict`; a per-geometry `object_bbox` normaliser covers every serialised shape. New `AgentProviders` bundle is the extension seam for render/export/writes. Coordinates in the native scene frame (cm). No `FILE_VERSION` change. Verified end-to-end against a real plan; two adversarial review passes fully addressed. See ADR-034 addendum, §8.19, FR-AGENT-06/07/08. |
| ✅ | D1.3 | Vision tool (v1.23.0, PR #242). Adds `render_canvas_image(x?, y?, width?, height?, layers?, image_width_px?)`, returning a PNG of the live canvas plus a structured `RenderMeta` block, reusing the existing `services/scene_rendering.render_scene_region` pipeline (the same one `ExportService.export_to_png`/the PDF report already use — no new rendering logic). New Qt-touching `agent_api/render.py` (the one non-Qt-free module in the package); `resolve_image_pixel_size` double-clamps requested width **and** the derived height to `[128, 2048]`. `AgentProviders.render` is the first *parametrized* provider — one atomic main-thread hop resolves the default region, forces layer visibility, renders, and PNG-encodes. Two facts were empirically verified against the installed mcp 1.28.1 SDK: `Image` isn't pydantic-representable, so the naive tool signature crashes `build_server()` at decoration time (fixed via `@mcp.tool(structured_output=False)`, plus promoting `Image` to a genuine top-level import in `server.py` — a nested-function annotation under `from __future__ import annotations` can't resolve a name that only lives inside `build_server()`'s locals); and `render_scene_region`'s `y_flip=True` inverts the rendered image's pixel Y-axis relative to D1.2's documented scene frame — the correction formula is documented on `RenderMeta.px_per_cm` and pinned by a dedicated coordinate-frame regression test. **Manual-test fix:** `layers` was originally subtractive-only (could only hide, never show) — a layer the user had toggled off in the live Layers panel stayed invisible even when explicitly requested by name; `_hidden_layers_not_in` now snapshots every layer-bearing item's original visibility, forces the exact requested set, and restores the original state afterward, so an agent asking for a hidden layer gets it with no lasting side effect on the human's UI. Independent fresh-worktree review found no P0/P1s; three P2 nits (restore-ordering robustness, a docstring precision fix, an aspect-ratio-at-clamp-boundary note) were addressed. No `FILE_VERSION` change. See ADR-034 addendum, §8.19, FR-AGENT-09. |
| ✅ | D1.4 | Export/save tools (v1.24.0, PR #243). Adds `save_plan(file_path?)`, `export_pdf(file_path?, paper_size?, orientation?)`, `export_dxf(file_path?)`, and `export_csv(kind, file_path?)` — the first Agent API tools with a **filesystem side effect**, each calling the exact same service the GUI's File > Export/Save menu already uses (`PdfReportService`/`DxfExportService`/`ExportService`/`ShoppingListService`/`ProjectManager.save`), no new export logic. New `agent_api/exports.py`'s `resolve_export_path` reuses the `app/paths.py` #199/#204 safe-path chokepoint when no path is given, else force-applies the suffix and requires the parent directory already exist (a typo'd path fails clearly instead of silently creating a directory tree). `save_plan` with no path and no project open raises rather than inventing a filename, mirroring the GUI's own Save-As requirement; given a path it becomes the project's file going forward, mirroring `application._save_to_file` exactly (including the issue-#178 stale shopping-list-price prune). No token auth needed — none of the four can make an edit an agent isn't otherwise capable of (`save_plan` persists what's already on screen; the export tools never touch the live plan); that gate stays reserved for D2. Independent review found two real P1s, both fixed: `previous_file_path` returned the literal string `"None"` instead of JSON `null` on a never-saved project's first save-as, and `paper_size`/`orientation` weren't `Literal`-typed (silently falling back to A4/landscape on a bad value). **Bonus fix found while verifying the frozen exe:** `installer/ogp.spec` excluded `"unittest"`, but `ezdxf`'s query support transitively needs it via `pyparsing.testing` at import time — this silently broke DXF export/import (US-12.3/12.4) in any freshly-built frozen exe, not just this PR's `export_dxf`. A real-world dogfood test (an independent Claude instance driving the live MCP server against a real 53m×41m/3-bed/11-plant plan) confirmed all four tools end-to-end, including `previous_file_path`'s round-trip-restore use case. No `FILE_VERSION` change. See ADR-034 addendum, §8.19, FR-AGENT-10. |
| ✅ | D1.5 | Agent API resources + read-analysis prompts (v1.24.1, PR #250, issue #249) — the last leg of the epic's locked "Tools + resources + prompts" MCP surface design. 5 read-only `@mcp.resource()`s: `garden://plan` (curated `PlanSummary`), `garden://plan/raw` (uncurated snapshot dict), `garden://canvas.png` (full-canvas PNG), `garden://diagnostics`, `garden://species` (bundled DB, 118 records — the one genuinely new data source, needs no `AgentProviders` field/main-thread hop since it's static Qt-free bundled data). 2 read-analysis `@mcp.prompt()`s: `audit-plan` (layout + diagnostics → prioritized improvements) and `describe-garden` (narrative description), both composed by a new pure `agent_api/prompts.py` (Qt-free text builders, capped at 50 objects for `describe-garden`). Almost entirely registration/wiring over D1.1–D1.4's existing providers. Verified directly against `mcp` 1.28.1 source: resources are simpler than tools (a `bytes` return + `mime_type` auto-produces `BlobResourceContents`, no `Image`/`structured_output=False` workaround needed). No `FILE_VERSION` change; no token auth needed (read-only). Two senior-review passes: the first found no P0/P1s (three P2 nits fixed); a second, independent pass run fresh in an isolated worktree during finalize caught one real P1 the first missed (a mandatory arc42 black-box-view doc gap for the new `prompts.py` module) plus a stale README version pin, both fixed same-session, with regression tests added for two previously-uncovered prompt branches. Real-world dogfood test: an independent Claude instance connected a real MCP client to a live running instance with an actual open plan (3 beds/11 plants/29 shapes) and read every resource + invoked every prompt end-to-end, confirming a genuine live `soil_mismatch` diagnostic surfaced correctly and `describe-garden` named the plan's actual objects. See ADR-034 addendum, §8.19, FR-AGENT-11. |
| ✅ | D1.6 | AI client onboarding (v1.24.2, PR #251, issue #240) — in-app "Connect AI Assistant…" dialog (Help menu + Preferences → Agent API button) shows the connect URL and, per detected client, either one-click registers it or hands back a guided copy-paste snippet. New Qt-free `services/ai_client_onboarding.py`: **Cursor** via a direct atomic JSON merge into `~/.cursor/mcp.json`; **Claude Code** via the `claude mcp add --transport http --scope user` CLI (preferred over hand-editing `~/.claude.json`'s nested per-project schema); **Claude Desktop is detection-only** — verified live against `modelcontextprotocol.io`'s own docs that its local config only documents stdio servers, so a plain local HTTP endpoint is registered through the app's own Settings → Connectors → "Add custom connector" UI instead (auto-writing a guessed schema, or the `mcp-remote` npm bridge workaround, rejected as unnecessary risk). Introduces this codebase's **first atomic-write pattern** (temp file + `os.replace`, backup-before-overwrite, preserves every other key/server) since every prior JSON writer here only ever wrote its own file. **Four senior-review rounds**, each catching a real issue before the next: (1) unguarded `subprocess.TimeoutExpired`/`OSError` from the Claude Code CLI call reaching an unguarded Qt slot; (2) that install blocking the GUI thread up to ~45s with zero visual feedback (added a WaitCursor + button-disable, mirroring `preferences_dialog._test_api`'s existing blocking-call precedent); (3) **the significant one** — the Preferences dialog's Connect button derived its URL from comparing widget state to *saved settings*, not from whether the server was actually **running**, so a saved-but-dead port (e.g. a port conflict at launch) would have been silently registered into a client's config as if it worked; fixed with one shared `GardenPlannerApp.agent_api_running_url()` accessor both entry points now call; (4) a stale doc line describing the just-removed pattern, plus a direct regression test added for the accessor itself. No token auth needed (registering a client isn't scene-mutating); no `FILE_VERSION` change. See ADR-035, §8.19, FR-AGENT-12. **Follow-up (v1.24.4, PR #254, issue #253):** onboarding no longer needs the `claude` CLI — when it's absent, Claude Code registers via a direct **fail-closed** atomic merge into `~/.claude.json`'s top-level `mcpServers` (`type: "http"`, preserves OAuth/trust); Claude Desktop's row is now an honest "can't reach localhost — use Claude Code/Cursor" note (no snippet); and the Connect dialog's rows scroll so a revealed snippet no longer clips behind Close. |
| ✅ | D2.0 | Agent write path — token gate + first write slice (v1.24.3, PR #252). The token auth ADR-033 required, plus the first two scene-mutating tools **`move_object`**/**`delete_object`**. Two independent gates: an off-by-default "Allow AI assistants to edit the plan" toggle AND an auto-generated token, delivered to clients **in the connect URL as `?token=`** (Claude Code stores but doesn't transmit configured headers on tool-call requests, so the URL is the reliable channel; the server also accepts a bearer header). Reads stay open (loopback); the gate is per-tool. Each write runs through the GUI's own command path (Ctrl+Z reverses it) and mirrors GUI **behaviour** — a bed carries its contained plants, a moved plant re-evaluates bed membership, delete removes referencing constraints + a house's roof ridge; writes refuse constrained / journal-pin / locked-layer / group-member items. See ADR-036, FR-AGENT-13, §8.19/§8.11. **Follow-up (v1.24.4, PR #268, issue #267):** corrected the agent API coordinate-frame descriptions — the scene is CAD Y-up (ADR-002, +y = north), but every tool description said "+y down", so agents moved objects the wrong compass direction; now a positive dy moves north and a negative dy south. Pure description fix — the move/read/render math (incl. the test-pinned render pixel formula) was already correct. |
| ✅ | D2.1 | Agent object creation (v1.26.3, PR #290) — `create_object(object_type, x, y, width?, height?, radius?, name?, species?)` behind the D2.0 double gate. Covers plants (TREE/SHRUB/PERENNIAL, radius optional → the app's own 100/50/30 cm defaults) and the five soil containers (GARDEN_BED/RAISED_BED/CONTAINER/WALL_PLANTER rectangular, CONTAINER_ROUND round). Coordinates are **centres**, in the same Y-up frame the read tools report. Items are built by the `.ogp` loader's own factory, so an agent-created object is constructed exactly like a loaded one. Mirrors the GUI's gallery-drop orchestration: bundled-species auto-populate, today's planting date stamped on every new plant (which drives the growth/shadow/sun views), and active-layer assignment. A plant created inside a bed is linked to it **within the single create step**, so this is always exactly one undo step. Refuses — leaving the scene and undo stack untouched — out-of-slice types, dimensions that don't fit the shape, missing/zero/negative/non-finite extents, implausibly large sizes (the metres-for-centimetres slip), unreachable positions, a species on a non-plant, and a locked active layer. |
| ✅ | #291 | **Agent API dead in every released exe** (v1.26.3, PR #292). The embedded server never started in the shipped windowed build: `console=False` allocates no console, and a launch with no inherited stdout handle leaves `sys.stdout` as `None` (a shell-piped run inherits a handle instead — measured, ~300 bytes reach stdout), so uvicorn's default log config call to `sys.stdout.isatty()` failed when the config was built — the server died silently in every release since D1.1, with the traceback destroyed (no logging handler is configured, and `sys.stderr` was `None` too). Fixed with `log_config=None`. The Connect dialog also no longer tells users to enable an already-enabled feature, and `--selftest` now starts the server and asserts it binds — the gate that would have caught it. |
| ✅ | D2.2 | Agent resize + rotate, and the canonical geometry-apply path (PR #335, issue #326) — `resize_object` takes **absolute target dimensions in cm** and **preserves the object's scene centre for every type**, so coordinates read before a resize stay valid; `rotate_object` takes degrees, **positive = counter-clockwise**, absolute by default with `relative=True` to accumulate. The bigger half of the story is what it refused to do: `ResizeItemCommand` takes a caller-supplied apply function, so every call site had written its own copy, and adding the agent would have made another. The rect-backed ones — the properties panel, the circle/rectangle/ellipse drag handles, the vertex-edit corner drag, and the agent — now share one function, and rotation now has a single implementation for every shape. (A polygon is resized from its vertex list rather than a box, so it keeps its own path.) **That extraction uncovered three live bugs, none of them new**: typing a new size for a *rotated* object in the properties panel displaced it by up to 73 cm; dragging a rotated rectangle's corner saved it 331 cm from where it appeared; and resizing a rotated object that is size-linked to another moved it 70 cm. All three are exactly 0 cm when unrotated, which is why nobody had ever seen them. All fixed — and review caught that the first attempt at the corner-drag fix had merely traded one of these bugs for a worse one. The rotation direction was measured against a real object before being documented, and is pinned by a test that checks where a corner actually ends up. Refuses polygons and polylines by name (vertex editing comes later), plus the existing constrained/locked-layer/group/pin list. |
| ✅ | D2.3 | Agent species assignment + explicit bed reparenting (PR #335, issue #327) — `set_species` gives a plant you drew by hand a species from the bundled database, which is what makes the plant details, planting calendar and soil-mismatch warnings apply to it; the footprint adopts the species' real mature size exactly as it does in the app, through the same shared helper the plant panel and species search use. `set_parent_bed` links a plant to a bed **without moving it** — the one situation a move can't reach, when a bed was drawn around plants that were already there. It deliberately doesn't require the plant to be inside the bed (neither does the app's own Link action) and reports whether the link and the geometry agree. A trellis counts as a plant parent though it holds no soil; a house is refused by name. One undo step each. |
| ✅ | D2.4–D2.5 | Layer tools (#328) and shape/structure creation (#329) shipped in v1.27.8 via PR #352: UUID-addressed layer reads/writes with locked-layer protection, plus loader-backed circle/rectangle/ellipse/polygon/polyline/callout creation, HOUSE+ridge composite undo, discovery, and roster drift guards. |
| ✅ | D2.6 | **Low-level geometry escape hatches** (#330, shipped v1.27.11 via PR #361) — unauthenticated `get_geometry` returns stable live scene-frame geometry and referencing constraints; token-gated `set_object_position` and polygon/polyline `set_vertex`/`add_vertex`/`delete_vertex` each use the GUI's command path via the shared `geometry_apply` builder. Constrained geometry writes permanently refuse rather than partially running the live multi-item solver; the read exposes why. Owner manual verification completed across all nine checklist items. |
| ✅ | #353–#355 | **Post-D2.4/D2.5 hardening** (v1.27.10, PR #360) — same-scene load cleanup keeps layer counts and object enumeration aligned; concurrent deletes fail closed; authenticated MCP `undo`/`redo` use the global GUI history one command at a time; callout offsets are bounded before Qt construction; the spatial-index CI guard uses repeated medians. Real-client integration coverage and owner manual verification are included. |
| ✅ | #365 | **Document lifecycle + layer-lock reversal** (v1.28.0, PR #367) — `new_plan(width_cm?, height_cm?, force?)` and `open_plan(file_path, force?)`, so an agent is not limited to whatever plan the user happens to have open. Both are **token-gated like `delete_object`**, because they can discard unsaved work, and both reuse the GUI's own paths (extracted as `_new_project_document` and a raising `_load_project_file`, so an agent never gets a modal error box on its behalf). Each refuses on a dirty plan unless `force=true`, because the GUI asks the user there and an agent cannot. Plus the **layer-lock policy reversal**: `set_layer_property(locked=…)` now works both ways through the same command the Layers panel uses, while the object-level guards stay absolute — "unlock, then edit" is just two ordinary undoable calls. |
| ✅ | #366 | **Generalized AI-client onboarding** (v1.28.0, PR #367) — clients become **registry data** instead of `if`/`elif` branches, so the dialog gained **OpenCode, Codex, and Gemini CLI** with no vendor-specific code beyond one completeness-tested per-client note. Three serializers keyed on config syntax; **TOML is appended surgically** so the user's own comments in Codex's file survive (and no new dependency is needed), and **JSONC needs a tolerant reader** or a commented `opencode.jsonc` would fail closed into a dead end. **The read-only connect URL is now the default hand-out** — the single "Copy URL" button used to copy the *write-enabled* URL, which is how a live write credential ended up pasted into a chat. Clients also report **detected / registered / stale**, so a rotated token or changed port surfaces instead of silently failing. A client CLI is also **capability-probed rather than assumed** - two OpenCode generations exist (1.18.x has no `--global` and stores servers flat as `mcp.<name>`; 2.x nests under `mcp.servers`), one machine can hold both, and the probe is **tri-state**: an indeterminate answer refuses rather than guessing, because the wrong guess writes a project config into the working directory. |
| ✅ | #311 | **Data attribution & licence notice** (v1.28.1, PR #368) — `license` + `attribution` objects in all bundled data files, "Data Sources & Licenses" section in About dialog, licence line in Plant Details. Closes the CC BY-SA compliance gap. |
| ✅ | #317 | **Plant profile header** (v1.28.1, PR #368) — thumbnail, description, external links (Wikipedia/PFAF/POWO) in Plant Details with off-thread fetching and disk caching. |
| ✅ | #318 | **Permapeople companions fetch** (v1.28.1, PR #368) — `get_companions()` with pagination, local cache, three-tier companion service (bundled → custom → provider). |
| ✅ | D2.7 | **History introspection** (#362, v1.28.2, PR #370) — unauthenticated read-only `get_history` reports `undo_depth` / `redo_depth` / `next_undo_text` / `next_redo_text` from the same global LIFO stack Ctrl+Z mutates, and never mutates it. This makes two of D2's core invariants machine-checkable with no human reading a menu: "one call = one undo step" and "a refusal leaves the scene **and** the stack untouched" — the second was previously invisible, because a write that pushed a command while leaving the scene byte-identical passed every available check. Qt-free (`agent_api/history.py`, behind a Protocol). |
| ✅ | D3.1 | **Companion / domain-intelligence tools** (#319, v1.28.2, PR #370) — unauthenticated read-only `suggest_companions` / `find_compatible_sets` / `find_sets_for_bed` / `check_placement`, the `plan-polyculture-bed` prompt, and a Companion-panel "Suggest a compatible set…" action. Sets are maximal Bron–Kerbosch cliques over the beneficial-companion graph with antagonist pairs as hard exclusions. **The panel and the prompt do not pass the bed as `must_include`** — that is measurably wrong, because Bron–Kerbosch emits only *maximal* cliques, so the call returns 0 sets for 91% of two-plant and 100% of three-plant beds; `find_sets_for_bed()` instead ranks sets by how much of the bed they keep and names the plants that clash. `check_placement` resolves the bed itself and reports `unknown_bed` for anything that is not a plant-parent type rather than a clean-looking `neutral`; spacing/soil are `null` (use `get_diagnostics`). Eight senior-review rounds; the last two found defects a fully green suite could not see. |
| ✅ | D3.2 | **Succession tools** (#331, v1.28.4, PR #374) — unauthenticated read-only `get_succession_plan` / `find_succession_gaps` / `suggest_succession` plus the token-gated `set_succession_plan`, and the `plan-succession` prompt. **First agent write into `ProjectData` rather than the scene graph**: no geometry, no badge, no `geometry_apply.py` - the canvas refresh is inherited from the existing `succession_plans_changed` signal chain instead of a duplicated call, and every refusal leaves both the plan **and** the undo stack untouched. Ships four corrections to the issue's own spec: there are **four** season segments (`early_spring`/`late_spring`/`summer`/`fall`), not three; the no-location month-based fallback was **extracted** from the succession dialog into `models/succession.py` so the GUI and an agent cannot disagree; bed resolution uses `is_bed_type`, so a TRELLIS is refused; and the within-plan rotation rule is new logic, because `CropRotationService.check_plant_placement` only compares against `records[0]` and succession entries never enter rotation history (the cross-year cooldown IS reused). `fits_window` reports "too slow" and "maturity unknown" alike; a too-slow candidate is returned ranked last, never dropped. No `FILE_VERSION` change. ADR-034/036 addenda, FR-AGENT-25. |
| ✅ | D3.3 | **Calendar & task tools** (#332, v1.29.1, PR #382) — unauthenticated read-only `get_tasks` / `get_task_calendar`, token-gated `add_manual_task` / `edit_manual_task` / `delete_manual_task`, and the `plan-my-week` prompt. **The whole seven-generator task engine becomes agent-reachable for the first time.** Each task carries the generator's own fields plus the render-time `urgency` (from `classify_urgency`, never re-implemented) and the `status` from the shared store the Tasks tab reads. **Carries the D3 localisation decision**, stated once for both D3 stories: machine keys (`task_id`/`task_type`/`source`) are stable English; `title`/`notes` are display strings in the user's UI language. Three corrections to the issue's own spec shipped with it: `Task.source` has **six** values for seven generators (both soil generators emit `soil`, so `task_type` carries what `source` cannot); `build_plan_state` needed a `today` parameter for reproducibility at all, since only it called `date.today()`; and **agent task-status mutation is refused** — `set_task_status` is not a command, so exposing it would make it the one agent write a single Ctrl+Z cannot reverse. Generated tasks are refused by name on edit/delete. `status` hiding matches `tasks_view` exactly (`archived` + `dismissed`), so the agent is not a third surface disagreeing with the other two. FR-AGENT-27. |
| ✅ | D3.4 | **Soil amendment tools** (#333, v1.29.1, PR #382) — unauthenticated read-only `get_soil_status` / `recommend_amendments` / `get_soil_mismatches`, token-gated `record_soil_test`, and the `plan-soil-amendments` prompt. **Not a pure wrapper, and the issue misdescribed the localisation problem**: it blamed amendment *names*, but those are bilingual *data* (`Amendment.name`/`name_de`) with a stable `id`. The real gap was narrower and sharper — `get_mismatched_plants`' reason sentences were `translate`-only prose with **no machine key**. That is now one canonical `(reason_code, display_text)` builder, with `get_mismatched_plants` reduced to a projection so both in-app callers are untouched. Three further corrections: the parameters are named `n_level`/`p_level`/`k_level` after the model (a name that states its scale is the cheapest guard) and the secondaries the issue omitted are added, because `_NUTRIENT_KINDS` reasons over all six; the ranges are **per-nutrient** (`k_level` is `1–4`, the kit has no K0; secondaries `0–2`), so one shared range check would be wrong; and **lab ppm is refused by name** because nothing in `services/` reads `*_ppm` and no conversion exists (US-12.10c), so a ppm-only record would report UNKNOWN health while looking complete. Also: `health_level` rates pH/N/P/K only and returns the **overall** rating for an unrecognised parameter, so a secondary reports `health_level: null` rather than the bed's health mislabelled as calcium's; and `record_source` (`bed`/`global`/`none`) is reported because `get_effective_record` applies its hierarchy invisibly. FR-AGENT-28. |
| ✅ | #237 | **Epic closed — Package D complete.** D1 (read/visualise/export), D2.0–D2.7 (the token-gated write layer plus history) and D3.1–D3.4 (domain intelligence + guided prompts) are all shipped: **57 tools, 5 resources, 6 prompts**. No `FILE_VERSION` change was needed at any point. |

---

## Packages F & G — Permaculture & Polyculture, and Plant Data Quality

> Nine issues from the permapeople.org research session. Membership and order live in the
> `> Package map & order` blockquote at the head of each issue, which is the most current
> statement of each package's shape. **GitHub outranks this table.** Full rows are in
> `docs/roadmap.md`; the section headers were added in the D3.3/D3.4 package because nine
> filed issues — three of them shipped — had no roadmap presence at all.

| Status | US | Description |
|--------|----|-------------|
| 📋 | **F1** (#312) | Permaculture layer + plant function tags on species. **Foundation of Package F — do first.** F2 and parts of F3/F5 depend on it. |
| 📋 | **F2** (#313) | Plant guilds — guild templates, canvas membership, missing-role diagnostic. After F1. |
| 📋 | **F3** (#314) | Sun-requirement × computed hours-of-sun diagnostic + canvas badge. Independent. |
| 📋 | **F4** (#315) | Plan timeline scrubber — `removal_date` + plan-state-at-date visibility. Independent. |
| 📋 | **F5** (#316) | Bundled example-plan gallery + template export/import. **Last.** |
| ✅ | **G1–G3** (#311, #317, #318) | Data attribution & licence, plant profile header, Permapeople companions fetch. Shipped v1.28.1 (PR #368). |
| 📋 | **G4** (#320) | Plant favourites & named collections — Plant Lists panel with drag-to-canvas and JSON import/export. The last open item in Package G. |

---

## Manual-pass follow-up: four defects (#373, #377, #378, #380)

Shipped together in one PR. Four defects found while dogfooding the agent tooling and the D3.2 manual pass, each invisible to a green suite for a structural reason.

| Status | Issue | Description |
| ------ | ----- | ----------- |
| ✅ | [#377](https://github.com/cofade/open-garden-planner/issues/377) | **Tool previews drew behind beds.** Shape-tool previews kept Qt's default `z = 0` while real items get a derived z inside `(0, 100)`, so a preview was invisible over any bed it overlapped. New `core/tools/preview_z.py` holds the reserved band (999–1002, below the minimap's 10000 cutoff) for the eleven modules that build a preview. The issue's own module list was wrong (it omitted `construction_tool.py`), so a drift-guard test re-derives the set from source. §8.25.6, §11.4.2. |
| ✅ | [#378](https://github.com/cofade/open-garden-planner/issues/378) | **Crop Rotation panel ignored an existing succession plan.** The panel now shows a display-only **"Planned This Season"** section (planned crops with their botanical family, clearly not history) and names the gap when there is a plan but no history. `CropRotationService` is deliberately untouched — feeding the plan into `get_recommendation` would change the 3-year cooldown for every caller (the rejected option). ADR-036 addendum. |
| ✅ | [#373](https://github.com/cofade/open-garden-planner/issues/373) | **Shutdown waited ~10 s for the Agent API thread.** Measured: 0.19 s without a client, 10.03 s with an MCP client holding the SSE stream open (uvicorn's graceful shutdown waits for that connection). `force_exit` alone does **not** fix it; `stop()` now escalates: a graceful `should_exit` first (quiet, ~0.2 s with no client), then — only if the thread outlasts 1 s — force-exit, cancel the loop's tasks and stop the loop (→ about 1.3–2.2 s with a client streaming). §11.4.2. |
| ✅ | [#380](https://github.com/cofade/open-garden-planner/issues/380) | **Agent writes were not canvas-clamped.** The rule now lives in Qt-free `core/canvas_bounds.py`, called by the canvas-view clamp paths and the agent create/move paths (with a parity test; the properties panel, mirror tool and resize handle still carry their own copies), so an object cannot be created or moved fully off-plan. Adds `ObjectRef.outside_canvas` + a `get_diagnostics` kind for objects already saved off-plan. Deliberate reversal of the "stage just off-plan" rationale; vertex writes are flag-only. ADR-036 addendum, FR-AGENT-26. |

---


D3.3/D3.4 review and frozen-client verification corrected soil response envelopes,
annual/cross-year task generation, missing propagation, global-record staleness,
German amendment names and numeric input coercion. Real-client integration tests
use the production provider graph. Manual testing remains the final release gate.

## Phase 14: 3D Visualization & Sun/Shade :white_check_mark: Complete (v1.24.5 – v1.24.12)

**Goal**: Full three-dimensional garden view with sun/shade simulation — the milestone that was planned to justify a major version bump.

**Complete — epic [#255](https://github.com/cofade/open-garden-planner/issues/255) closed** (planned 2026-07-19; slice order was deliberately 2D-first so the sun/shade value would ship even if the 3D engine spike returned NO-GO — it returned GO):

| US | Description | Issue | Status |
|----|-------------|-------|--------|
| US-E1 | Solar position engine (Qt-free NOAA/Meeus `core/solar.py`) | [#256](https://github.com/cofade/open-garden-planner/issues/256) | ✅ v1.24.5 |
| US-E2 | Object height property (additive metadata + resolver + panel field) | [#257](https://github.com/cofade/open-garden-planner/issues/257) | ✅ v1.24.5 |
| US-E3 | 2D analytic shadow overlay + sun date/time control | [#258](https://github.com/cofade/open-garden-planner/issues/258) | ✅ v1.24.6 |
| US-E4 | Hours-of-sun heatmap — smooth cool→warm ramp with labeled hourly contour lines ([#276](https://github.com/cofade/open-garden-planner/issues/276) redesign) | [#259](https://github.com/cofade/open-garden-planner/issues/259) | ✅ v1.24.7 · redesign v1.24.11 |
| US-E5 | 3D engine spike — GO/NO-GO, ADR-038 | [#260](https://github.com/cofade/open-garden-planner/issues/260) | ✅ v1.24.7 — **GO: PyQt6-3D** (frozen-exe gate passed) |
| US-E6 | 3D view MVP (extruded footprints, orbit camera, solar light) | [#261](https://github.com/cofade/open-garden-planner/issues/261) | ✅ v1.24.8 |
| US-E7 | First-person walkthrough | [#262](https://github.com/cofade/open-garden-planner/issues/262) | ✅ v1.24.9 |
| US-E8 | Plant growth-over-time visualization | [#263](https://github.com/cofade/open-garden-planner/issues/263) | ✅ v1.24.10 |
| US-E9 | *(Optional)* Asset-forge dev tooling — house-style skill, tileability gate, procedural pilot textures | [#264](https://github.com/cofade/open-garden-planner/issues/264) | ✅ v1.24.12 |

> **Decision — there is no v2.0.** All nine user stories shipped, but each PR merged under the CI default (patch), so Phase 14 landed across **v1.24.5 – v1.24.12** rather than as a v2.0 release. Reviewed at completion and deliberately left that way: the 3D view isn't (yet) prominent enough in day-to-day use to carry a major-version claim. Versioning stays continuous and CI-driven.

---

## Phase 15 — Visual Refresh

| Package | Description | Issue | Status |
| ------- | ----------- | ----- | ------ |
| 1 | Themed iconography + modernized chrome — 72-icon runtime-tinted line set (Tabler v3.45.0 + bespoke, replaces the legacy per-tool colored SVGs from US-5.8/US-7.23), theme tokens/typography roles, live light↔dark switch everywhere, conformance + provenance gates | [#279](https://github.com/cofade/open-garden-planner/issues/279) | ✅ v1.25.0 |
| 2 | Plant illustration redesign ("Lush Sprite") — all 123 plant SVGs procedurally generated (seeded archetype builders, byte-determinism + visual-weight gates, dome-foreshortened canopies, conifer whorls, clumped tufts; hedge texture regenerated in the same leaf style) | [#281](https://github.com/cofade/open-garden-planner/issues/281) | ✅ v1.26.0 |
| 3 | Scoped 2026-08-17 into three sequential PRs (ADR-042, FR-30; `minor` on the last merge → v1.27.0): **3a** generated "Lush Object" furniture/infrastructure sprites + 9 new object types ([#308](https://github.com/cofade/open-garden-planner/issues/308)) · **3b** all 24 textures regenerated by a numpy torus painter (`scripts/generate_asset_forge_textures.py`, Lush everywhere, pixel-exact `--check`), seams gone, legacy Qt generator deleted ([#309](https://github.com/cofade/open-garden-planner/issues/309)) · **3c** comprehensive iconography (162-icon provider set, status bar, tabs, all menus, ~25 emoji sites, layers panel) + View-menu submenus + Ctrl+4/5 ([#310](https://github.com/cofade/open-garden-planner/issues/310)) | [#284](https://github.com/cofade/open-garden-planner/issues/284) | ✅ 3a: [PR #322](https://github.com/cofade/open-garden-planner/pull/322) → v1.26.8 · ✅ 3b: [PR #323](https://github.com/cofade/open-garden-planner/pull/323) → v1.26.9 · ✅ 3c: [PR #325](https://github.com/cofade/open-garden-planner/pull/325) → **v1.27.0** (all 2026-08-18) |

---

---

## Task-date correctness + audit P1 cluster — **shipped v1.29.5** (PR [#419](https://github.com/cofade/open-garden-planner/pull/419))

Six issues from two sources — three correctness bugs found by the ADR-048 L0 senior reviews, three effort-S items from the 2026-10 repository audit (both audit P0s were already closed).

| # | Title | Outcome |
|---|-------|---------|
| [#414](https://github.com/cofade/open-garden-planner/issues/414) | GUI task surfaces miss every frost-relative window anchored on another year's frost (TD-037) | Every GUI surface routes through one shared multi-anchor entry point |
| [#415](https://github.com/cofade/open-garden-planner/issues/415) | Propagation editor saves steps in the wrong year | Editor shows real dates; inverted overrides ignored, never destroyed |
| [#416](https://github.com/cofade/open-garden-planner/issues/416) | Harvest offsets are read two ways | Documentation made true; row conversion split out to [#418](https://github.com/cofade/open-garden-planner/issues/418) |
| [#396](https://github.com/cofade/open-garden-planner/issues/396) | Agent API: make Host/Origin (DNS-rebinding) validation explicit (TD-012) | `TransportSecuritySettings` configured by OGP; floor `mcp>=1.23` |
| [#395](https://github.com/cofade/open-garden-planner/issues/395) | Array tools have zero coverage behind their modal dialogs (TD-013) | 13 integration tests; **215 statements newly covered** (321 of 325 never ran before, 106 still do not), per the committed `scripts/measure_array_tool_coverage.py` |
| [#398](https://github.com/cofade/open-garden-planner/issues/398) | Skills contradict `ci.yml` / `server.py` / `docs/09` (TD-015) | Four statements corrected in both skill trees + a drift guard |

**The headline fix.** The Tasks tab, the planting-calendar dashboard and the Gantt each anchored their task windows on the *current year's* last spring frost, while the agent anchored on every year that could reach the date. Measured over 64 bundled species × 6 frost dates × every 10th day of 2026 (222 cases; the `--wide` harness over every day gives 18,007): **1,849 (task, frost-date, day) cases the GUI missed; 0 after the fix**, with 0 surplus tasks. A southern plan (20 September frost) put a tomato harvest at 29 Nov 2026 – 7 Feb 2027, so on 1 January 2027 a tomato-only plan read *"No tasks — you're all caught up."*

**New decisions**: ADR-049 (frost-date semantics — one parser, `02-29` substituted as 1 March in a non-leap year) and an ADR-029 addendum (multi-anchor task surfaces).

**Known limitation**: garlic's harvest WINDOW lands about three months LATE (October, not July) under *both* readings of the bundled data \u2014 its row fits the frost-relative reading on maturity (182 d against a stated 180-210), so it was never evidence against that reading; the row is wrong about the crop. The correction is [#418](https://github.com/cofade/open-garden-planner/issues/418), which needs a cited horticultural source per row.
## Phase 16: Platform & Community (Future) :crystal_ball:

**Goal**: Extend the platform with community features, plugins, and cross-platform support.

- Plugin system for extensibility
- Community template sharing / marketplace
- Irrigation planning & drip system design
- Cost estimation & budget tracking (advanced)
- Cross-platform packaging (macOS, Linux)
