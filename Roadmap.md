# Development Roadmap

This page summarises the [canonical roadmap](https://github.com/cofade/open-garden-planner/blob/master/docs/roadmap.md).
That document owns requirements and completion records. GitHub issues own the current work list.
The overview, infrastructure table, and Phase 17 section below come directly from that document.

## Overview

| Phase | Version | Status | Description |
|-------|---------|--------|-------------|
| 1 | v0.1 | ✅ Complete | Foundation: Canvas, drawing, file operations |
| 2 | v0.2 | ✅ Complete | Precision: Image import, calibration, measurement |
| 3 | v0.3 | ✅ Complete | Objects & Styling: Rich objects, textures, layers |
| 4 | v0.4 | ✅ Complete | Plants & Metadata: Plant objects, API, sidebar |
| 5 | v0.5 | ✅ Complete | Export & Polish: PNG/SVG/CSV export, shortcuts, themes |
| Backlog | - | ✅ Complete | Rotation, vertex editing, annotations |
| ~~6~~ | ~~v1.0~~ | ~~✅ Complete~~ | ~~Visual Polish & Public Release~~ |
| ~~7~~ | ~~v1.1 – v1.6~~ | ~~✅ Complete~~ | ~~CAD Precision & Constraints~~ |
| **8** | **v1.7 – v1.8.3** | **✅ Complete** | **Location, Climate & Planting Calendar** |
| **9** | **v1.8.5 – v1.8.6** | **✅ Complete** | **Seed Inventory & Propagation Planning** |
| **10** | **v1.8.6 – v1.8.12** | **✅ Complete** | **Companion Planting & Crop Rotation** |
| **11** | **v1.8.13+** | **✅ Complete** | **Bed Interior Design, Visual Polish & Advanced 2D Tools** |
| **12** | **v1.9.0 – v1.10.x** | **✅ Complete** | **Weather & Smart Features** |
| **13** | **v1.11 – v1.29.1** | **✅ Complete (Packages A–D)** | **CAD Precision, Smart Features & Agent Integration** |
| **14** | **v1.24.5 – v1.24.12** | **✅ Complete** ([epic #255](https://github.com/cofade/open-garden-planner/issues/255); no v2.0 bump — see the Phase 14 section) | **3D Visualization & Sun/Shade** |
| **15** | **v1.25.0 – v1.27.0** | **✅ Complete** (Packages 1–3; epic [#284](https://github.com/cofade/open-garden-planner/issues/284)) | **Visual Refresh** |
| 16 | — | Future | Platform & Community |
| 17 | — | In progress (L0 ✅ **GO** — ADR-048, 2026-10-05; L1 next; epic [#383](https://github.com/cofade/open-garden-planner/issues/383)) | Living Garden 3D |

## Dev Infrastructure

These improvements apply across the project.

| Status | ID   | Description            | Notes                                                         |
|--------|------|------------------------|---------------------------------------------------------------|
| ✅     | DI-1 | SAST pipeline (Bandit) | HIGH-severity scan in CI; `bandit>=1.7.0` added as dev dep   |
| 🔄     | DI-2 | Repository audit 2026-10 | Snapshot `docs/11-risks-and-technical-debt/audit-2026-10.md`; §11.3 rebuilt as the living register (ADR-047); epic #392 |
| ✅     | DI-3 | i18n blind-spot hardening | Unique `TRANSLATIONS` keys + shared `active_language()` + full-tree ruff; issues #393/#408/#410; v1.29.2 (PR #411); §11.4, ADR-045 addendum |
| ✅     | DI-4 | Serialization & Data Integrity Hardening | Free-text annotations (`TextItem`) in `.ogp` + roundtrip matrix tests (#394), clipboard serializer unification (#400), background image placeholder & UUID deduplication (#397), atomic two-phase plan loading & autosave safety (#403); v1.29.4 (PR #412); §11.3, §11.4 |
| ✅     | DI-5 | CI and release hardening | Locked dependencies, platform type budgets, package coverage floors, and administrator-enforced checks; issues #404/#401/#402/#399; v1.29.6 (PR #422); ADR-050 |
| ✅     | DI-6 | Wiki sources and community policies | Repository-owned wiki sources, offline rendering/checks, and community policies; ADR-051; manual publication is tracked in issue #417 |

The repository audit remains open under [#392](https://github.com/cofade/open-garden-planner/issues/392).
The [living debt register](https://github.com/cofade/open-garden-planner/blob/master/docs/11-risks-and-technical-debt/README.md)
records individual outcomes. The dated audit snapshot preserves the original findings.

## Phases 1–12: complete

These phases established drawing, calibration, plants, layers, constraints, exports,
climate calendars, seed inventory, companion planting, crop rotation, and garden records.
See the canonical roadmap for each user story and its acceptance criteria.

## Phase 13: Packages A–D complete

### Package A: CAD precision ✅

Relative and polar coordinates, midpoint and intersection snapping, and dynamic input shipped in v1.11.0.

### Package B: curves and precision tools ✅

Bezier and arc tools, fillet and chamfer, and additional snapping modes shipped from v1.12.0.
Follow-ups completed constraint enforcement, curve editing, and mirroring.
Paper Space was dropped during manual review. PDF reports provide the supported page-output workflow.

### Package C: garden smart features ✅

Tasks, harvest records, containers, trellises, and smart-symbol support completed in v1.20.0.
The smart-symbol engine, persistence, properties editing, and DXF export shipped.
The Smart Symbols sidebar remains hidden pending demand.

### Package D: Agent Integration ✅

Package D completed in **v1.29.1**, [PR #382](https://github.com/cofade/open-garden-planner/pull/382).
The embedded MCP server supports live-plan reads, images, exports, optional token-gated editing,
and companion, succession, task, and soil tools.
It runs on loopback. Reads and exports do not require a token. Writes require editing to be enabled and a valid token.
Geometry writes refuse constrained objects. Task-status writes remain unavailable because they are not undoable.

## Package F: planned

| Story | Work | Issue |
|---|---|---|
| F1 | Permaculture layers and plant-function tags. Foundation, first. | [#312](https://github.com/cofade/open-garden-planner/issues/312) |
| F2 | Plant guilds. Depends on F1. | [#313](https://github.com/cofade/open-garden-planner/issues/313) |
| F3 | Sun requirements compared with computed hours of sun. | [#314](https://github.com/cofade/open-garden-planner/issues/314) |
| F4 | Plan timeline. | [#315](https://github.com/cofade/open-garden-planner/issues/315) |
| F5 | Example plans and templates. Last in the package. | [#316](https://github.com/cofade/open-garden-planner/issues/316) |

## Package G: complete

| Story | Status | Issue |
|---|---|---|
| G1: data licence and attribution | ✅ v1.28.1 | [#311](https://github.com/cofade/open-garden-planner/issues/311) |
| G2: plant profile header | ✅ v1.28.1 | [#317](https://github.com/cofade/open-garden-planner/issues/317) |
| G3: provider companion data and cache | ✅ v1.28.1 | [#318](https://github.com/cofade/open-garden-planner/issues/318) |
| G4: plant favourites and named collections | ✅ [PR #421](https://github.com/cofade/open-garden-planner/pull/421) | [#320](https://github.com/cofade/open-garden-planner/issues/320) |

## Phase 14: 3D and sun/shade complete

All nine stories shipped across **v1.24.5–v1.24.12**.
The product includes solar calculations, analytic 2D shadows, hours-of-sun heatmaps,
a Qt 3D view, walkthrough, and plant growth over time.
Ground remains flat. The shipped 3D renderer has lighting but no engine shadow maps.
These releases retained patch versioning. There was no v2.0 release.

## Phase 15: visual refresh complete

- **Package 1:** themed icons, typography, and application chrome.
- **Package 2:** procedural plant illustrations.
- **Package 3:** object illustrations, additional garden objects, refreshed textures, and menu organisation.

All three packages shipped across **v1.25.0–v1.27.0**.

## Phase 16: future

Planned areas include plugins, shared templates, irrigation planning, advanced cost estimates,
and cross-platform packaging. These capabilities are not shipped.
The community documentation in this wiki does not mark Phase 16 complete.

## Phase 17: Living Garden 3D (epic [#383](https://github.com/cofade/open-garden-planner/issues/383)) — L0 complete (GO)

**Current product**: the shipped 3D view still uses **Qt 3D**. The Qt Quick 3D implementation remains a dormant `--spike-q3d` spike until L1 delivers the production replacement. L0 is complete with a GO, not a shipped renderer switch.

**Goal**: make the 3D mode the reason to open the app — *Lush Cinematic* look, experience + analyze (editing stays in 2D, 3D only selects), 100 % procedural models, and **truth before beauty** (heights, spreads, sun, shadows, date and north gated against the data). Owner decisions 2026-10-03. Renderer: Qt Quick 3D replacing the deprecated Qt 3D, decided by the ADR-048 GO/NO-GO spike. Every 3D-visible change goes `ogp-3d-creator` → `ogp-3d-reviewer` → `senior-reviewer` (skills `ogp-lush-cinematic`, `ogp-3d-renderer`).

| Status | Package | Description | Issue |
| ------ | ------- | ----------- | ----- |
| ✅ | L0 | **Proof of Beauty** — ADR-048 criteria committed before measuring; deterministic bench plans; dormant `--spike-q3d` renderer with sky, soft shadows, procedural trees/plants/roofs/fences; measurements M1–M12 in the container and the frozen Windows exe; Beauty Board; agents + skills. **GO 2026-10-05 (owner GPU run in ADR-048 entry 19); evidence tooling deleted.** | [#384](https://github.com/cofade/open-garden-planner/issues/384) |
| 📋 | L1 | **New engine, new light** — sim clock, scene contract v2, engine package, Plan/3D/Split workspace without camera resets, sky + presets, ground bake, built world v0, plant v0, selection sync + walk collision, default flip, Qt 3D removal | [#385](https://github.com/cofade/open-garden-planner/issues/385) |
| 📋 | L2 | **Analyze in 3D** — shadow and sun-hours drapes, sun path + day sweep, info card + growth jump, cutaway | [#386](https://github.com/cofade/open-garden-planner/issues/386) |
| 📋 | L3 | **Plant Forge** — procedural species models from the sprite recipes, LODs, phenology | [#387](https://github.com/cofade/open-garden-planner/issues/387) |
| 📋 | L4 | **Built world complete** — roof styles, paths, glass, 24 object builders, water and lawn | [#388](https://github.com/cofade/open-garden-planner/issues/388) |
| 📋 | L5 | **Living garden** — year/day playback, weather, particles, wind (needs [#315](https://github.com/cofade/open-garden-planner/issues/315)) | [#389](https://github.com/cofade/open-garden-planner/issues/389) |
| 📋 | L6 | **Director's cut** — photo mode, camera tours, `render_3d_view` MCP tool | [#390](https://github.com/cofade/open-garden-planner/issues/390) |
| 📋 | L7 | *(optional)* **Sky 6.12** — Qt 6.12 LTS pins, `SkyMaterial` atmosphere and clouds | [#391](https://github.com/cofade/open-garden-planner/issues/391) |

## Recent hardening

- **v1.29.2:** display-language and translation-registration corrections.
- **v1.29.4:** annotation persistence, shared clipboard serialization, background placeholders, and atomic plan loading.
- **v1.29.5:** task windows across year boundaries, propagation dates, explicit MCP Host/Origin checks, and array-tool tests.
- **v1.29.6:** locked dependencies, platform type budgets, coverage floors, and administrator-enforced branch checks.

Issues #399, #401, #402, and #404 completed in v1.29.6.
Remaining audit work includes logging [#405](https://github.com/cofade/open-garden-planner/issues/405),
constraint-tool coverage [#406](https://github.com/cofade/open-garden-planner/issues/406),
and canvas performance [#409](https://github.com/cofade/open-garden-planner/issues/409).
Harvest-data correction remains tracked in [#418](https://github.com/cofade/open-garden-planner/issues/418).
Garlic's calculated harvest window remains about three months late under both existing interpretations.
