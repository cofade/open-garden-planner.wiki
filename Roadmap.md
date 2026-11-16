# Development Roadmap

This page summarises the [canonical roadmap](https://github.com/cofade/open-garden-planner/blob/master/docs/roadmap.md).
That document owns current work and delivery status. GitHub issues own the current work list.
The canonical Current work table includes the 2D canvas performance and precision follow-ups.
The overview, infrastructure table, and Phase 17 status below come directly from that document.

## Overview

| Phase | Version | Status | Description |
|-------|---------|--------|-------------|
| 1 | v0.1 | ✅ Complete | Foundation: Canvas, drawing, file operations |
| 2 | v0.2 | ✅ Complete | Precision: Image import, calibration, measurement |
| 3 | v0.3 | ✅ Complete | Objects & Styling: Rich objects, textures, layers |
| 4 | v0.4 | ✅ Complete | Plants & Metadata: Plant objects, API, sidebar |
| 5 | v0.5 | ✅ Complete | Export & Polish: PNG/SVG/CSV export, shortcuts, themes |
| Backlog | v0.5 | ✅ Complete | Rotation, vertex editing, annotations |
| 6 | v1.0 | ✅ Complete | Visual Polish & Public Release |
| 7 | v1.1 – v1.6 | ✅ Complete | CAD Precision & Constraints |
| 8 | v1.7 | ✅ Complete | Location, Climate & Planting Calendar |
| 9 | v1.8.4 – v1.8.6 | ✅ Complete | Seed Inventory & Propagation Planning |
| 10 | v1.8.6 – v1.8.12 | ✅ Complete | Companion Planting & Crop Rotation |
| 11 | v1.8.13+ | ✅ Complete | Bed Interior Design, Visual Polish & Advanced 2D Tools |
| 12 | v1.9.0 – v1.10.x | ✅ Complete | Weather & Smart Features |
| 13 | v1.11 – v1.29.1 | ✅ Complete (Packages A–D) | CAD Precision, Smart Features & Agent Integration |
| 14 | v1.24.5 – v1.24.12 | ✅ Complete (epic [#255](https://github.com/cofade/open-garden-planner/issues/255); no v2.0 bump) | 3D Visualization & Sun/Shade |
| 15 | v1.25.0 – v1.27.0 | ✅ Complete (Packages 1–3: [#279](https://github.com/cofade/open-garden-planner/issues/279)/[#281](https://github.com/cofade/open-garden-planner/issues/281)/[#284](https://github.com/cofade/open-garden-planner/issues/284)) | Visual Refresh |
| 16 | — | Future | Platform & Community |
| 17 | v1.29.10 – v1.37.0 | ✅ Complete (L0–L7; epic [#383](https://github.com/cofade/open-garden-planner/issues/383)) | Living Garden 3D |

## Dev Infrastructure

These improvements apply across the project.

| Status | ID | Scope | Notes |
|--------|----|-------|-------|
| ✅     | DI-1 | SAST pipeline (Bandit) | HIGH-severity scan in CI |
| ✅     | DI-2 | Repository audit 2026-10 | Findings reconciled; epic #392 closed; living debt register §11.3 |
| ✅     | DI-3 | i18n blind-spot hardening | Unique keys, shared `active_language()`, full-tree ruff; ADR-045 addendum |
| ✅     | DI-4 | Serialization & data integrity | Annotations, clipboard, placeholders/UUIDs, atomic loading; §11.3/§11.4 |
| ✅     | DI-5 | CI and release hardening | Locked deps, type budgets, coverage floors, protected checks; ADR-050 |
| ✅     | DI-6 | Wiki sources and community policies | Repository-owned sources and offline checks; ADR-051 |

## Phases 1–15: complete

These phases established drawing, calibration, plants, layers, constraints, exports,
climate calendars, seed inventory, companion planting, crop rotation, garden records,
CAD precision, smart features, Agent Integration, 3D visualization, and the visual refresh.
See the canonical roadmap for the one-line delivery index and the ADR/FR references.

## Phase 16: future

The planned areas are listed in the canonical roadmap's Phase 16 section. None are shipped;
the community documentation in this wiki does not mark Phase 16 complete.

## Phase 17: Living Garden 3D (✅ L0–L7 complete)

Since L1, the 3D view is the Qt Quick 3D workspace in the main window (Plan / 3D / Split); L0 is complete with a GO, and L1–L7 are complete.

| Status | ID | Scope | Version / reference |
|--------|----|-------|---------------------|
| ✅ | L0 | Proof of Beauty — GO on Qt Quick 3D. | ADR-048 |
| ✅ | L1 | New engine, workspace, sky, ground bake, default flip. | v1.30.14; ADR-059/060 |
| ✅ | L2 | Analyze in 3D — drapes, probe, sun path, cutaway. | v1.31.0; ADR-063 |
| ✅ | L3 | Plant Forge — procedural species models and LOD. | v1.32.0; ADR-064 |
| ✅ | L4 | Built world complete — roofs, paths, 24 object builders. | v1.34.0; ADR-065 |
| ✅ | L5 | Living garden — playback, weather look, particles, lights. | v1.35.0; ADR-070 |
| ✅ | L6 | Director's cut — photo mode, tours, video, render tool. | v1.37.0; ADR-072 |
| ✅ | L7 | Sky 6.12 — Qt 6.12 and optional atmosphere sky. | v1.36.0; ADR-048 addendum |

## Current work

The canonical roadmap's "Current work" section lists the active themes and links to the
open issues. No roadmap phase is active.

The canvas repaint and sun-diagnostic package shipped in
[v1.40.4](https://github.com/cofade/open-garden-planner/releases/tag/v1.40.4).
Remaining canvas follow-ups stay in the canonical Current work table.
