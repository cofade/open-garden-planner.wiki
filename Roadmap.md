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
| 17 | — | Complete with L6 (L0 ✅ **GO** — ADR-048, 2026-10-05; L1 ✅ v1.29.10 + v1.30.14, L2 ✅ v1.31.0, L3 ✅ v1.32.0, L4 ✅ v1.34.0, L5 ✅ v1.35.0, L6 ✅ v1.37.0, L7 ✅ v1.36.0; epic [#383](https://github.com/cofade/open-garden-planner/issues/383)) | Living Garden 3D |

## Dev Infrastructure

These improvements apply across the project.

| Status | ID   | Description            | Notes                                                         |
|--------|------|------------------------|---------------------------------------------------------------|
| ✅     | DI-1 | SAST pipeline (Bandit) | HIGH-severity scan in CI; `bandit>=1.7.0` added as dev dep   |
| ✅     | DI-2 | Repository audit 2026-10 | Historical snapshot preserved; [current reconciliation and packages A1–A13](https://github.com/cofade/open-garden-planner/blob/master/docs/11-risks-and-technical-debt/audits/2026-10/audit-2026-10-reconciliation.md) account for 73 P2/P3 findings; all 15 original standalone P0/P1 remediations are complete after #406 in v1.30.2 (PR #477); **A1 (#453), A2 (#454) and A5 (#457) shipped in PRs #487, #490 and #489; the remaining A4/A6/A7/A9/A12/A13 completed in v1.34.5 (PR #640)** — epic #392 closed |
| ✅     | DI-3 | i18n blind-spot hardening | Unique `TRANSLATIONS` keys + shared `active_language()` + full-tree ruff; issues #393/#408/#410; v1.29.2 (PR #411); §11.4, ADR-045 addendum |
| ✅     | DI-4 | Serialization & Data Integrity Hardening | Free-text annotations (`TextItem`) in `.ogp` + roundtrip matrix tests (#394), clipboard serializer unification (#400), background image placeholder & UUID deduplication (#397), atomic two-phase plan loading & autosave safety (#403); v1.29.4 (PR #412); §11.3, §11.4 |
| ✅     | DI-5 | CI and release hardening | Locked dependencies, platform type budgets, package coverage floors, and administrator-enforced checks; issues #404/#401/#402/#399; v1.29.6 (PR #422); ADR-050 |
| ✅     | DI-6 | Wiki sources and community policies | Repository-owned wiki sources, offline rendering/checks, and community policies; ADR-051; manual publication is tracked in issue #417 |

The repository audit is complete: the remaining packages A4/A6/A7/A9/A12/A13
shipped in v1.34.5 (PR #640).
The [living debt register](https://github.com/cofade/open-garden-planner/blob/master/docs/11-risks-and-technical-debt/README.md)
records individual outcomes. The dated audit snapshot preserves the original findings.
The [current reconciliation and package map](https://github.com/cofade/open-garden-planner/blob/master/docs/11-risks-and-technical-debt/audits/2026-10/audit-2026-10-reconciliation.md)
links the remaining work to thematic bundle issues.
All 15 original standalone P0/P1 remediation issues are complete after #406 shipped in [v1.30.2](https://github.com/cofade/open-garden-planner/releases/tag/v1.30.2) via [PR #477](https://github.com/cofade/open-garden-planner/pull/477).
Bed membership reconciliation (#443) and atomic constrained rotations (#485) shipped in [v1.34.9](https://github.com/cofade/open-garden-planner/releases/tag/v1.34.9) via [PR #649](https://github.com/cofade/open-garden-planner/pull/649) after full owner manual acceptance. The same release preserves FIXED locks when creating Parallel/Perpendicular relations and attaches indicators to the selected edge.
The CAD-precision integrity package (#655, #656, #657, #658, #661, #662, #668, #669, #670) shipped in [v1.34.10](https://github.com/cofade/open-garden-planner/releases/tag/v1.34.10) via [PR #672](https://github.com/cofade/open-garden-planner/pull/672) after full owner manual acceptance: FIXED locks round-trip, grouped rotated shapes keep their frame, bed identity survives corner edits, the fillet arc is baked into its host, incidence has one resolver, a converted raised bed becomes a garden bed with its soil pattern, and offsetting an open fence/path creates a parallel line.
Audit package A1 (#453: numeric input safety, verified release downloads, bounded image ingestion and owner-only Linux settings) shipped in [v1.30.3](https://github.com/cofade/open-garden-planner/releases/tag/v1.30.3) via [PR #487](https://github.com/cofade/open-garden-planner/pull/487) after owner acceptance.
Audit package A5 (#457: constraint descriptors, numerical solver assertions,
fixed-state feasibility and German default object labels) shipped in
[v1.30.4](https://github.com/cofade/open-garden-planner/releases/tag/v1.30.4) via
[PR #489](https://github.com/cofade/open-garden-planner/pull/489) after owner acceptance.
Audit package A2 (#454: pinned build tools, dependency review, frozen-package notices
and SBOM) shipped in [v1.30.5](https://github.com/cofade/open-garden-planner/releases/tag/v1.30.5) via [PR #490](https://github.com/cofade/open-garden-planner/pull/490) after owner acceptance.
Translation completeness for every registered locale (#496) shipped in [v1.30.6](https://github.com/cofade/open-garden-planner/releases/tag/v1.30.6) via [PR #497](https://github.com/cofade/open-garden-planner/pull/497) after owner acceptance.
Worker lifecycle safety, bounded caches, and test hygiene (#480, #483, #482, #474, #449, #448) shipped in [v1.30.7](https://github.com/cofade/open-garden-planner/releases/tag/v1.30.7) via [PR #498](https://github.com/cofade/open-garden-planner/pull/498) after owner acceptance.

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

## Package F: complete

F1/F2 passed owner frozen-app acceptance and shipped via [PR #433](https://github.com/cofade/open-garden-planner/pull/433).

| Story | Work | Status | Issue |
|---|---|---|---|
| F1 | Species traits, function filters and food-forest layers. | ✅ v1.30.0 | [#312](https://github.com/cofade/open-garden-planner/issues/312) |
| F2 | Plant guilds, template editing, saved membership and diagnostics. | ✅ v1.30.0 | [#313](https://github.com/cofade/open-garden-planner/issues/313) |
| F3 | Sun requirements compared with computed hours of sun. | ✅ v1.30.1 (with #428, PR #436) | [#314](https://github.com/cofade/open-garden-planner/issues/314) |
| F4 | Plan lifetimes and combined sun controls. | Shipped v1.30.17, PR #533 | [#315](https://github.com/cofade/open-garden-planner/issues/315) |
| F5 | Offline learning layouts and portable templates; owner accepted. | Shipped v1.33.0, PR #610 | [#316](https://github.com/cofade/open-garden-planner/issues/316) |

## Package G: complete

| Story | Status | Issue |
|---|---|---|
| G1: data licence and attribution | ✅ v1.28.1 | [#311](https://github.com/cofade/open-garden-planner/issues/311) |
| G2: plant profile header | ✅ v1.28.1 | [#317](https://github.com/cofade/open-garden-planner/issues/317) |
| G3: provider companion data and cache | ✅ v1.28.1 | [#318](https://github.com/cofade/open-garden-planner/issues/318) |
| G4: plant favourites and named collections | ✅ [PR #421](https://github.com/cofade/open-garden-planner/pull/421) | [#320](https://github.com/cofade/open-garden-planner/issues/320) |

## Phase 14: 3D and sun/shade complete

All nine stories shipped across **v1.24.5–v1.24.12**.
Phase 14 delivered solar calculations, analytic 2D shadows, hours-of-sun heatmaps,
a Qt 3D view, walkthrough, and plant growth over time.
Ground remains flat. The Phase 14 renderer had lighting but no engine shadow maps; Phase 17 L1 replaced it in v1.30.14.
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

## Phase 17: Living Garden 3D (epic [#383](https://github.com/cofade/open-garden-planner/issues/383)) — L0 complete (GO), L1–L7 complete

**Current product (since v1.30.14, [PR #484](https://github.com/cofade/open-garden-planner/pull/484))**: the 3D view is the Qt Quick 3D workspace in the main window — View → "3D View" shows it beside the plan (Plan / 3D / Split, Alt+1 / 2 / 3); it follows every edit, casts shadow-map shadows checked against the 2D ones, selects in both directions and walks with collision. The Qt 3D viewer window of US-E6 / E7, unreachable since L1.9, was deleted in L1.10 with its two `PyQt6-3D*` pins, the pre-L1.1 scene module and the L0 spike (its values frozen in `tests/data/l0_spike_reference.json`). The workspace also paints the plan's flat surfaces onto its ground (L1.5). What FR-SUN-06 / 07 / 08 promised and what the new view does is §8.29.9's parity table; the owner shipped the default with #532 open (ADR-060 addendum D5). v1.30.13 was the last release with the Qt 3D window. L0 is complete with a GO; L1.0 (one simulation clock) shipped in v1.29.10 and L1.1–L1.10 in v1.30.14.

**Goal**: make the 3D mode the reason to open the app — *Lush Cinematic* look, experience + analyze (editing stays in 2D, 3D only selects), 100 % procedural models, and **truth before beauty** (heights, spreads, sun, shadows, date and north gated against the data). Owner decisions 2026-10-03. Renderer: Qt Quick 3D replacing the deprecated Qt 3D, decided by the ADR-048 GO/NO-GO spike. Every 3D-visible change goes `ogp-3d-creator` → `ogp-3d-reviewer` → `senior-reviewer` (skills `ogp-lush-cinematic`, `ogp-3d-renderer`).

| Status | Package | Description | Issue |
| ------ | ------- | ----------- | ----- |
| ✅ | L0 | **Proof of Beauty** — ADR-048 criteria committed before measuring; deterministic bench plans; dormant `--spike-q3d` renderer with sky, soft shadows, procedural trees/plants/roofs/fences; measurements M1–M12 in the container and the frozen Windows exe; Beauty Board; agents + skills. **GO 2026-10-05 (owner GPU run in ADR-048 entry 19); evidence tooling deleted.** | [#384](https://github.com/cofade/open-garden-planner/issues/384) |
| ✅ | L1 | **New engine, new light** — sim clock, scene contract v2, engine package, Plan/3D/Split workspace without camera resets, sky + presets, ground bake, built world v0, plant v0, selection sync + walk collision, default flip, Qt 3D removal. **L1.0 ✅ sim clock shipped v1.29.10 ([PR #429](https://github.com/cofade/open-garden-planner/pull/429)); L1.1–L1.10 ✅ shipped v1.30.14 ([PR #484](https://github.com/cofade/open-garden-planner/pull/484))** — see below | [#385](https://github.com/cofade/open-garden-planner/issues/385) |
| ✅ | L2 | **Analyze in 3D** — shadow and sun-hours drapes + ground probe, sun path + compass + day sweep, info card v1 + growth jump with before/after, Cutaway / X-ray. **✅ shipped v1.31.0 ([PR #584](https://github.com/cofade/open-garden-planner/pull/584)) after owner acceptance (ADR-063, FR-3D-ANALYZE-01 … 08)** — see below | [#386](https://github.com/cofade/open-garden-planner/issues/386) |
| ✅ | L3 | **Plant Forge** — shipped in v1.32.0 ([PR #593](https://github.com/cofade/open-garden-planner/pull/593)) after owner acceptance (ADR-064, FR-3D-FORGE-01 … 06) — see below | [#387](https://github.com/cofade/open-garden-planner/issues/387) |
| ✅ | L4 | **Built world complete** — roof styles, paths, glass, 24 object builders, water and lawn. **✅ shipped v1.34.0 ([PR #613](https://github.com/cofade/open-garden-planner/pull/613)) after owner acceptance (ADR-065, FR-3D-BUILT-01 … 08)** — see below | [#388](https://github.com/cofade/open-garden-planner/issues/388) |
| ✅ | L5 | **Living garden** — year/day playback through the SimClock, moods, weather presets as a look, shader particles (rain, snow, leaves, butterflies, fireflies) on the wind's clock, Today's Weather, Garden Light / String Lights. **✅ shipped v1.35.0 ([PR #699](https://github.com/cofade/open-garden-planner/pull/699)) after owner acceptance (ADR-070, FR-3D-LIVE-01 … 09)** — see below | [#389](https://github.com/cofade/open-garden-planner/issues/389) |
| ✅ | L6 | **Director's cut** — one capture path through a second `View3D`, photo mode (focus click, exposure, grades, vignette, up to 4K), camera tours (drone orbit, keyframes, time-lapse) saved as MP4 or PNG sequence, `render_3d_view` MCP tool, and the Family garden example. **Shipped in v1.37.0 (PR #729) after owner acceptance (ADR-072, FR-3D-PHOTO-01 … 03, FR-3D-TOUR-01 … 03, FR-AGENT-31)** — see below | [#390](https://github.com/cofade/open-garden-planner/issues/390) |
| ✅ | L7 | *(optional)* **Sky 6.12** — Qt 6.12 LTS pins, `SkyMaterial` atmosphere and clouds. **Shipped in v1.36.0 ([PR #721](https://github.com/cofade/open-garden-planner/pull/721)) after owner acceptance (ADR-048 addendum L7, FR-3D-LOOK-08)** — see below | [#391](https://github.com/cofade/open-garden-planner/issues/391) |

### 3D performance and stability (Slice A) — **#452 shipped in v1.34.11 ([PR #676](https://github.com/cofade/open-garden-planner/pull/676)), 2026-11-01**

Five issues from the 3D follow-up cluster (#452, #475, #531, #534, #598), delivered in
one branch with ADR-069. #452 shipped in v1.34.11 with measured evidence. #531 and #598 were built and WITHDRAWN
(both touched the same engine files; the render tier showed the in-place geometry path
drawing nothing). #475 and #534 are open. Only #452 is closed.

| Issue | State | Evidence |
|---|---|---|
| [#531](https://github.com/cofade/open-garden-planner/issues/531) | **open — reverted** | the in-place Model reconciliation was built and then withdrawn: both render tiers show a replaced geometry drawn as nothing (pickable, zero pixels), so a changed part still gets a new Model | the render tier's `test_replace_geometry_changes_the_silhouette` is green on the restored path; the failure is recorded in ADR-069 |
| [#598](https://github.com/cofade/open-garden-planner/issues/598) | **open — not shipped** | the seasonal-parts index was built with #531 on the same QML/host files and was withdrawn with it; its engine half is not in the shipped change | the issue stays open |
| [#452](https://github.com/cofade/open-garden-planner/issues/452) | **done — shipped in v1.34.11** — native triangulation (`mapbox-earcut`, ADR-069), a repriced work bound, cooperative 4 ms whole-plan reads and a geometry lane; 4,096-vertex rings and long drawn paths now get solids | heartbeat p95 1.7–3.6 ms / max 8–20 ms on the issue's three plans (4.0/5.4/12.6 s in one block before); `scripts/measure_capture_heartbeat.py` |
| [#475](https://github.com/cofade/open-garden-planner/issues/475) | **open** — ground tiles are still painted by the controller's sliced ground passes; the global pixel grid and padded tiles are not implemented | the #615 two-/four-tile contracts still pass unchanged |
| [#534](https://github.com/cofade/open-garden-planner/issues/534) | **open** — the wind-memory growth is not fixed; no closing keyword | the xfail stays |

### Symbol and shadow correctness (Slice B) — **#599 and #440 shipped in v1.34.13, PR #686, 2026-11-02**

Two issues from the analytical correctness cluster (`261030_PLAN.md` §4), delivered in one branch with Addenda to ADR-032, ADR-037, and ADR-048.
- **#599 (Typed smart-symbol members):** Canonical `_spec_to_item` instantiating typed `ObjectType` items (`RAISED_BED`, `GREENHOUSE`, `COMPOST`, `FENCE`). Exclude `role: "guide"` elements from 3D records and shadows. Stable deterministic UUIDs (`uuid5`) so child plant-to-bed links survive edits. Atomic undo command (`ChangeSmartSymbolParamCommand`) reconciling bed membership. Definition versioning: older instances retain saved children; incompatible param edits are disabled with a translated explanation. Zero `FILE_VERSION` bump; Smart Symbols sidebar stays hidden per owner policy.
- **#440 (Geometry-aware analytical caster path):** 2D overlay, heatmap, plant exposure, and 3D drape consume shared plain-data representations. Structural 3D roof/wall profiles for ridged buildings (`gable`, `hip`, `shed`); flat roofs stay on prism path. Angle-dependent structural fence porosity (`WOODEN_FENCE`, `METAL_FENCE`, `CHAIN_LINK`). Casters grouped by owner first; independent overlapping casters multiply transmittance ($T_1 \times T_2$). Fractional sun accumulation (`minutes * transmittance`), float32 `sample_transmittance` bounded by `MAX_SAMPLE_SHADE_BYTES = 64 MiB`. 3D `shadow_drape` accepts `WeightedShadowRegion` sequences for linear RGB multiplier interpolation. Shaded area within 10% relative-area and 15 cm reach across all 9 built-world families at 15°, 35°, 60°.

| Issue | State | Evidence |
|---|---|---|
| [#599](https://github.com/cofade/open-garden-planner/issues/599) | **done — shipped in v1.34.13 (PR #686)** | typed member instantiation (`ObjectType.RAISED_BED` etc.), stable `uuid5` UUIDs, plant parenting preserved across param edits, single atomic undo command, definition versioning fallback; `tests/integration/test_smart_symbols.py` (13 passed) |
| [#440](https://github.com/cofade/open-garden-planner/issues/440) | **done — shipped in v1.34.13 (PR #686)** | pitched roof projection matching 3D envelope, angle-dependent fence porosity, owner-grouped casting, multiplicative independent overlap ($T_1 \times T_2$), 64 MiB memory bound; `scripts/measure_built_world_shadows.py --check` passes with 0 violations across all 9 families |

### Test lifecycle, popup focus, release classification, and 3D workspace modularization — **shipped 2026-10-28 as v1.34.2, PR #632**

One package covers #561, #515, #460, #463, #583, and #580 (closing #447).
- **#515 / AUD-019 / #447:** Parented CategoryDropdown to CategoryToolbar, reclaiming 870 leaked widgets per cycle on window close and eliminating native access violations during QApplication.setStyleSheet re-polish.
- **#561:** Suppressed focus-stealing popups during automated test runs via WA_ShowWithoutActivating and WindowDoesNotAcceptFocus.
- **AUD-018:** Documented formal test layer contract and test-suite hygiene in §8.10.
- **AUD-038 / AUD-086 / AUD-090:** Added tag disposition validation in 
elease.yml, documented ADR-050 version derivation evaluation addendum, and enforced check_release_classification.py in CI to differentiate executable changes from chore PRs.
- **#583:** Split ui/view3d/workspace.py from 2,381 to 1,861 lines by extracting selection, walk, analysis, wipe, and legend coordinators with typed protocols (EngineHost, EngineSink, ShadowsSource, HeatmapSource, SunHoursSource).
- **#580:** Expanded info card body line budget (BODY_LINES = 8) to keep all fact rows (including harvest window) visible without vertical clipping at the narrowest 455 px split pane width.
- **#577:** De-scoped for dedicated geometry research; preserved clean ground drape depth occlusion.

### L6 acceptance highlights — Director's cut (#390, ADR-072) — **shipped v1.37.0, PR #729**

| Criterion (#390) | Delivered | Evidence |
|---|---|---|
| Photo mode: focus click, exposure, LUT, vignette | `PhotoSettings` through the one environment; the view previews it; all off is the view, 0 levels apart; a click focuses on a point | `test_directors_cut.py`, `test_directors_cut_render.py` |
| Export up to 4K "through the offscreen path" | up to 4K through a second `View3D` instead: `offscreen.py` refuses beside a shown view. Identical to the view, 54 to 140 ms at 4K on the GPU, flat over 60 pictures | ADR-072 decisions 1 to 4, PF-E3D-18 |
| `core/camera_path.py` (Catmull-Rom), drone orbit, time-lapse tour, PNG sequences | a centripetal spline at constant speed, the orbit from the view's pose, a day or a year on the sim clock, frames computed from their index; the clock is put back | `test_camera_path.py`, `test_directors_cut.py` |
| Video "once a Qt Multimedia path is verified for size and licence"; the owner: both photo and video in this issue | Verified: inside the pinned wheel, FFmpeg 9.0.1 LGPL 2.1+, about 20 MB; H.264 from the system's encoder, MPEG-4 fallback; BT.709 frames | `test_video_writer.py`, `--selftest`, ADR-072 decisions 8 and 9, PF-E3D-20 |
| MCP `render_3d_view`: read-only, a second View3D, camera and date never jump, a clean "warming up" refusal, ADR-034 addendum | as asked; the refusal takes under a millisecond of work | `test_agent_api_render_3d.py`, `test_directors_cut_render.py` |
| (owner) the Beauty Board's plan as a shipped example | `family-garden`, built by the same builder with the same ids, in English, German and Spanish | `test_example_content.py` |
| (owner's manual test) the blur must be visible, must not crash the app, and a focus keeps a whole plant sharp | the slider narrows the sharp band from 60 % to 3 % of the depth (at least 60 cm); the first blur focuses what the camera looks at; on Ultra the reflections stand down while the blur is drawn (Qt's render thread died in `d3d11.dll`; cause #744) | PF-E3D-21, `test_quick3d_qml.py`, `test_directors_cut.py`, `test_directors_cut_render.py::test_blur_on_the_ultra_preset_draws_and_does_not_take_the_render_thread_down` |

### L7 acceptance highlights — Sky 6.12 (#391, ADR-048 addendum L7) — **shipped v1.36.0, PR #721**

| Criterion (#391) | Delivered | Evidence |
|---|---|---|
| Move all Qt pins together to 6.12 LTS | `PyQt6` / `PyQt6-Qt6` 6.12.0; `PyQt6-WebEngine` 6.140.0 had to move too (6.10 fails to import next to 6.12; ADR-038's scope note corrected); QtPdf now `PyQt6-Pdf` (dev) | lock gate, governance test, frozen smoke + `--selftest`, PF-CI-17 |
| `SkyMaterial` + a port of Qt's AdvancedSky (Hillaire atmosphere, volumetric clouds), BSD-3 (shaders: MIT), credited after a per-file licence check | opt-in sky model (Preferences → 3D View → Sky); shader ported, its two look-up tables and the cloud noise computed in numpy and handed over as texture data (a `SkyMaterial` draws white until every texture exists, PF-E3D-14); per-file check (`qml/PROVENANCE.md`): `atmosphere.frag` and the LUT port `atmosphere_lut.py` MIT with the app's parts GPL-3.0-or-later, `AtmosphereSky.qml` and the cloud noise BSD-3-Clause | `qml/PROVENANCE.md`, `qml/LICENSE-qt-skymaterial.txt`, `test_scene3d_cloud_noise.py` (voxels vs the C++ recipe) |
| Cloud cover from the weather preset (L5.2) | the weather's cloud is the clouds' cover; a new **Partly cloudy** weather (cover 0.4, also from the forecast's code 2) shows scattered clouds, which no L5 preset produced (owner's manual test) | ADR-048 addendum L7's revision, ADR-070 addendum L7, `test_scene3d_weather.py` |
| (owner's manual test) the atmosphere must not crash the app | Qt 6.12.0's sky-material light cube crashed natively; the atmosphere now only draws the sky on screen and the painted sky lights the garden under both models | PF-E3D-17, `test_quick3d_qml.py`, `test_quick3d_host.py` (`TestSky`) |
| Re-run the sky probe (`sky_ok`) and the shadow IoU gates after the upgrade | both skies, every board gate; the sun mapping derived from the shaders and measured, not assumed | `test_view3d_looks_render.py` (board parametrized by sky model) |

Also from the bump: the 3D wind follows the operating system's "reduce motion" (FR-3D-LOOK-04), the selection witness honours 6.12's cull-aware pick (PF-E3D-13), QTBUG-151940 re-checked (still leaking; known limit 11). Pre-existing and filed: #714 (the distant-horizon gate fails on `master` too).

### L5 acceptance highlights — Living garden (#389, ADR-070) — **shipped v1.35.0, PR #699**

All four slices of the issue, the optional L5.3 and L5.4 included:

- **L5.1 — year and day playback through the shared `SimClock`.** Animate on the Plan & Sun
  toolbar plays *The Day* (wraps onto the same date: no `date_changed`) or *The Year* (wraps
  inside the plan's year, the time kept) at Slow / Normal / Fast (`core/playback.py`); it writes
  through the toolbar's own paths, so 2D shadows, hours of sun, the 3D light and the 3D growth
  follow their subscriptions (3D regrowth throttled at 2 Hz). Moods — night, twilight, rain,
  snow, overcast, morning dew, golden hour, day — are named from the look (`weather.mood_of`);
  morning dew is a mist and a wet sheen east of the meridian until the sun is 18° up. The
  reduced-motion setting now also stills the particles.
- **L5.2 — weather presets and particles; wind as a shader value.** Clear / Overcast / Rain /
  Snow in the 3D strip's Weather menu, applied as a LOOK (`weather.apply_weather`): the sun's
  direction, the shadows' places, the 2D study and the drapes are untouched; a clear look
  outside the morning equals `look_for`'s field for field but its new `atmosphere`. Particles
  are GPU-shader quads on two Models declared once, moved by the wind's clock: ≤ 5,000 at once
  (4,960 by construction, pinned); with reduced motion the idle frame counter stays at 0
  (render tier); rain costs +3.7 % and snow +1.9 % of a Medium frame (gate 15 %, interleaved
  measurement — PF-L3D-18). Wet and snowy ground share ONE set of ground values, so the plan
  meets the meadow without a step.
- **L5.3 — Today's Weather.** Follows the Planting Calendar's own Open-Meteo forecast (WMO
  code → preset) only while the plan date is today; the 3D view fetches nothing.
- **L5.4 — garden lights.** `GARDEN_LIGHT` and `STRING_LIGHTS` on every §8.23 surface (the
  lantern's sprite, tools, gallery, Change Type, default heights 110 / 250 cm, 3D builders, agent
  `create_object`). After the owner's manual test a string is a LINE — a post at every click, its
  2D picture drawn along it from the layout its 3D model uses — and casts no 2D shadow;
  at dusk the bulbs glow and the six lamps nearest the camera's target light the garden (a pool
  of point lights made once). Bulb positions are ONE function per kind, shared by the builder
  and the light. `bench_built.ogp` gained one of each (appended last).
- Reviews: the `ogp-3d-reviewer` and `senior-reviewer` passes are recorded in the PR; an
  automated security review found a hostile outline typed a light could raise out of the
  workspace's pass — fixed (the bulbs follow the builder's plain-block rule) and pinned. The
  first 3D review rejected the board (ADR-070 addendum): a weather recoloured the Analyze
  drapes — the weather now PAUSES while a drape lies on the ground (FR-3D-LIVE-09) —, the
  fog drew a seam on every cloudy horizon (recalibrated, and the board's horizon probe now
  runs per weather), lantern heads drew white with dark cores (the light moved under the
  lantern, the pane went, a warm glow in front of the bulb) and butterflies drew as ghosts (a life share is a
  count, not an opacity). Deferred polish: #687. The senior review then added the garden's
  life end to end through the production Plant Forge, Today's Weather asking for its
  forecast and the living host calls in `EngineHost`; its second round found that a new or
  opened plan still received the OLD place's forecast (the ask came before the new location
  was set) — the ask now waits for the new document's location, and the weather widget
  cancels and drops another place's fetch. The third 3D review held a cloudy evening's
  exposure at noon's (an overcast sunset was 98 % as bright as noon) and made wet leaves
  less glossy (cream glints in the rain at a low sun). Engine follow-ups: #689.

### Out of scope (deferred)
- Snow on roofs and on a bed's soil (principled `vc` parts take no snow cover).
- The forecast's hour or its wind direction — Today's Weather is the day's code; the wind's
  direction is a look.

### Docs updated on completion

| Document | Section |
|----------|---------|
| `docs/09-architecture-decisions/` | ADR-070 (with the owner's addendum); ADR-059 builders addendum (the garden light's shadow row) |
| `docs/functional-requirements.md` | FR-3D-LIVE-01 … 09 |
| `docs/08-crosscutting-concepts/` | §8.29.13, §8.10.16, §8.23.1 (25 artifacts; a line has no sprite) |
| `docs/05-building-block-view/` | weather, particles, lights, playback, workspace_living, string_lights, string_lights_paint |
| `docs/11-risks-and-technical-debt/pitfalls/` | PF-L3D-18, PF-LIF-12, PF-UI-33 |
| `docs/12-glossary/` | Playback, Weather (3D), Today's Weather, Mood (3D), Morning dew, Garden's life, Lamp pool, Garden Light / String Lights |
| skills | `ogp-3d-renderer` §19, `ogp-lush-cinematic` living-garden values, `debug-verbose` case studies 184–186 |

### L4 follow-up hardening — **shipped 2026-10-27 as v1.34.1, PR #630**

One PR covers #611, #607, #604, #617, #624, #618, #609, #600, #603, #626
and #536. Context parameters follow both record types; Low/Medium skip lawn
blade synthesis; exact lawn masking avoids the Python edge loop; roof clamps
have one home and tiny objects use verified prisms. Lawn lighting, corner-aware
shadow reach, the far meadow and distant camera probes receive rendered pins.
Translucent path rims exclude their texture's middle. Selection and reload
measurements wait for admitted forged LODs; screen scaling and first-expose
waits are explicit; the memory soak measures after presented uploads retire.
No memory/performance bound is relaxed. Measurements and residual manual checks
are recorded in [the hardening evidence](https://github.com/cofade/open-garden-planner/blob/master/docs/11-risks-and-technical-debt/audits/2026-10/3d-hardening-611.md).

### L4 acceptance highlights — Built world complete (#388, ADR-065) — **shipped v1.34.0, PR #613**

- **L4.1 roofs and facades:** Roof style (Automatic / Gable / Hip / Single slope /
  Flat), pitch (5–60°) and overhang (0–150 cm) are optional, additive item metadata
  edited in the Properties panel, one undo step each, with no FILE_VERSION bump. The
  roof's top stays the building's height. Windows go on walls that can hold them; the
  door faces the nearest path (a garage the driveway), stored as a wall index so a
  move stays transform-only. Roof-aware 2D casters stay with #440.
- **L4.2 surfaces:** Stepping stones (the 2D walk, slid onto the path at its ends),
  boardwalk planks, paving kerbs, gravel edging, terrace and driveway
  kerbs or deck boards, pond water and coping are `ground_detail` relief: drawn on
  the painted ground, no shadow, never picked. Paths are real widths: presets
  70–100 cm, default 80 cm, the panel up to 500 cm (owner comment on #388).
- **L4.3 / L4.4 objects:** All 24 furniture, play, utility and structure kinds have
  bevelled builders in the 2D object palette, bounded at 4,000 triangles. Every
  object kind has a default height and casts in 2D and 3D. Greenhouse glass keeps
  the existing glass material: scene-wide OIT broke L2's drapes (measured).
  Smart-symbol builders are deferred (#599): a smart symbol is a group of items L4 builds.
- **L4.5 water, lawn, detail:** Lawn blades (220 / m², ≤ 36,000 per lawn, ≤ 60,000
  per plan, water-filled by area) are cut out under flat items above the lawn and
  enclosed buildings on it. L4 originally built blades at every preset; the follow-up
  package admits their geometry only from High up. From Medium
  up, `ground.frag` derives detail normals from the baked ground's own luminance; no
  asset. #586: the Beauty Board's shots include the ground bake.
- **Reviews:** `ogp-3d-reviewer` approved in round 3. The endless meadow is a frame in the
  plan's plane, because one 4 km quad under the plan lost the depth test to it (PF-L3D-13/14).
  Path relief stays within the path. Deck boards lie on the ground. No blades grow through a
  pond's coping or past a gravel or dirt path's round ends, and a path loop keeps its lawn.
  `senior-reviewer` round 1 found three P1s, now fixed:
  - a drag over a lawn re-cuts its blades at most every 0.4 s;
  - decks and other relief are bounded by construction;
  - a roof's lowest edge stays at least half its eave floor above the ground, the style kept.
- **Owner manual passes (2026-10-27, ADR-065's "Owner's manual pass" and "Owner's second manual pass" addenda):** gravel and dirt paths are their
  textures, opaque, in 2D and 3D; a new house is terracotta in 2D, with sandstone 3D walls;
  windows sit either side of a centred door; the fog follows the camera's distance. The
  parasol, fire pit, planter pot, cold frame, rain barrel, water tap, swing, hammock and
  pergola got real default heights: they show them in the panel and cast in 2D and 3D. The
  ground's detail-normal strength is 3.0.

  Follow-ups: #600, #603–#605, #607, #609, #611, #615–#621, #623, #624.

**Delivery (27 October 2026):** [v1.34.0](https://github.com/cofade/open-garden-planner/releases/tag/v1.34.0)
shipped via [PR #613](https://github.com/cofade/open-garden-planner/pull/613), merge
`bcdbb5fd`, after the owner's third manual pass ("all perfect") confirmed every
checklist step, including the second pass's two decisions built into this round
(every standing object without a 2D default now has a real, settable height; the
detail-normal strength is 3.0). `ogp-3d-reviewer` re-reviewed the second pass's
changes and found two P1s, both fixed before merge: the AO fade switched SSAO on at
Low quality regardless of `aoEnabled` (PF-L3D-15), and a house built as a plain
block (a hole, two regions, or an unbuildable ridge) had a sandstone top instead of
roof tiles. `senior-reviewer`'s re-review found one P1, filed rather than fixed per
the owner's non-blocking-defect policy: a plant inside a cold frame or planter pot
now reads 0 h of sun (#621), because both holders gained a height and a shadow in
this round and the per-plant sun estimate was never taught to spare them. Local
validation at the final head (feea6faf): the default tier passed 19,470 (252
skipped; the one local failure is the frozen inventory test, which needs the 3.11
builder interpreter and passes 29/29 there); the perf tier passed 104 at the first
merge, not re-run locally since (the dev box's timings drift with load, #616); the
render tier (Direct3D 11, RTX 4070) passed 198, 6 xfailed, 1 skipped — the looks
file's 9 board tests errored at setup when the Beauty Board driver finished
(`status=ok`) and then crashed while exiting with 0xC000041D (#623), and that file
run alone passed 21 (1 xpassed). The frozen exe (rebuilt at feea6faf): the 8-s
smoke exited 124 once; `--selftest` exited 0 five times in a row (each a Direct3D
11 frame on the RTX 4070, `result=PASS`, 0 Qt errors). All 15 CI checks passed
before protected merge; the matching Release workflow passed, including
provenance attestation. Deliberately left open:
#615 (whether a four-tile ground bake must hold 10 ms on CI), #619 (detail 3.0's
sky-blue gravel crescents under a low sun — owner taste), #621 (the cold-frame/
planter sun regression above), #623 (the intermittent exit crash) and #624 (far
shadows and the meadow edge at extreme zoom/pitch).

### L3 acceptance highlights — Plant Forge (#387, ADR-064) — **shipped v1.32.0, PR #593**

- **L3.0:** Shared traits cover 123 recipes in 13 archetypes. Object SVG material
  tables have one stdlib-only home with byte-conformance checks. Exact Lemon Balm
  aliases now select the herb sprite; melon/flax keep their corrected fallbacks.
- **L3.1–L3.3:** Skeleton/tube/leaf builders cover broadleaf trees, conifers,
  palms, shrubs, hedges and herbaceous forms. LOD caps are 25,000/6,000/800 at
  18/45 m thresholds; cache bounds 256 entries/64 MiB. Crown area drives leaf
  cover at every LOD. Bare structural wood remains grounded at full height.
- **L3.4:** Climbers prefer a trellis parent, then a nearby structure within 50 cm
  of the canopy edge, then a bamboo tripod. Local finite support guides preserve
  physical contact when reachable within the canopy, including rotated plants
  and supports; farther supports cannot enlarge the recorded footprint.
- **L3.5–L3.6:** Background synthesis admits only current document/geometry/LOD
  results. Orbit and walk update LOD. Seasons update existing Models, with
  independent flower, fruit and tuber controls. Exact harvest days share the
  task calendar and local frost dates. Render gates and the Beauty Board exercise
  the production forge. PR #593 review fixes are pinned by workspace, calendar,
  coverage and winter-height regressions. Owner beauty/manual acceptance passed.
  Support discovery runs on the synthesis thread and reuses exact structural
  dependencies on date changes. The 300-plant / 100-support render timing gate
  calls the production workspace refresh and checks zero geometry work/churn.
  Finalization corrected its sampling protocol: the unchanged 16.0 ms threshold
  applies to the worst per-date median of 15 fixed, interleaved wall-time samples;
  raw samples and tails remain visible, and a 20 ms negative control proves rejection
  (ADR-064, section 8.29.11).

Cold synthesis measurement: 123 recipes, height 420 cm / radius 180 cm / seed 303, median of
three builds per recipe on Python 3.11: median 3.69 ms, p90 13.07 ms, maximum 23.01 ms;
warm median 0.0012 ms. Synthesis excludes engine uploads and presentation.

**Delivery (25 October 2026):** [v1.32.0](https://github.com/cofade/open-garden-planner/releases/tag/v1.32.0)
shipped via [PR #593](https://github.com/cofade/open-garden-planner/pull/593), merge
`bdaecb21`, after the owner confirmed all executable checks passed. Local validation:
18,340 source tests passed (249 skipped), 115 timing tests passed, 142 render tests
passed (one expected platform-control failure), and both frozen checks passed
(smoke exit 124, detached self-test exit 0). Independent 3D and senior reviews ended
without outstanding findings; all 23 feature-head CI checks passed before protected
merge. The matching Release workflow passed, including provenance attestation.
Automation did not establish presented FPS; the owner accepted interactive use on
the active display. Existing ground-texture/wind issues #532/#534 remain separate.


### L2 acceptance highlights — Analyze in 3D (#386, ADR-063) — **shipped v1.31.0, PR #584**

- **L2.1 drapes + sun probe.** The 3D ground shows the plan's own 2D analysis: the shadow overlay's polygons (`SunShadowController.drape_polygons()` / `shadows_changed`) or the heatmap's map (`SunHeatmapController.result()` / `computed`, the plain-data `SunHoursMap`), row 0 = south, in the canvas's ramp. Choosing the hours of sun switches the shared Hours of Sun on. A click on the ground reads the map's cell and its band and pins it. Each drape is ONE mesh in ONE Model for the scene's life — no Model or texture per change (#531, #532). Found on the engine: a blended custom material must keep the frame's alpha, or the drape brightens the ground with the window's white (PF-L3D-06).
- **L2.2 sun path + day sweep.** Arcs of the plan date, 21 June, 21 December and 20 March, each one local day from `core.solar`, cut at the horizon; the gate holds — every noon point IS `solar_position` at the day's highest sun. A compass rose with translated letters as geometry. The day sweep runs the shared clock from sunrise to sunset and fills the drape from the map's own per-sample masks (taken by local time of day: the map samples a UTC day), then gives the time back.
- **L2.3 info card v1 + growth jump.** The card names the height's source at the plan date, the growth share, the measured sun and band, and the sowing / harvest windows (`task_generator.calendar_windows`, now the generator's own formula). +1 / +3 / +10 years move the shared date (29 February → 1 March) and show a before/after wipe built from exactly two pictures; Back returns. Plant labels (optional) are left for L3.
- **L2.4 Cutaway / X-ray.** Roofs off by one scene property; the items between the eye and the selection fade (Qt-free segment casts over the meshes the engine holds, the pick oracle's own triangle test), unpickable while faded.
- **Tests:** the §8.10 workflow `tests/integration/test_view3d_analysis.py` (real shadow overlay and heatmap worker beside the workspace), four new unit files, the QML scene without a GPU, the render tier on GPU / WARP / OpenGL, the frozen `--selftest` (both overlay shaders compiled and judged).
- **Owner acceptance (2026-10-24), two manual passes.** Pass 1 found the 3D hours-of-sun drape not following the toolbar switch going on, and the 2D shadows and heatmap hidden under lawns (ground surfaces now lie in `GROUND_Z_RANGE` under the overlays; PF-L3D-09, PF-CAN-22, FR-STACK-09). Pass 2 replaced the strip's separate Past/Future label with the Today button saying Past or Future in place at one width (ADR-062 addendum, PF-TST-26), and found the startup Welcome dialog switched off in the owner's real settings by a review probe, not by the code (PF-TST-27; the startup path is now pinned by `tests/integration/test_startup_welcome.py`; guard follow-up #587). Every checklist step was then confirmed and release authorized. Every CI job passed on the merged head (12 jobs, 23 check runs); the frozen smoke and `--selftest` passed; senior review ended with no P0/P1. The required `Dependencies` checks were unblocked by #575 (v1.30.21), merged first. Open owner questions (X-ray look, fading plants in a selected bed, flat vs tinted sun map, floor inside buildings, near half of the arcs #578, generic shapes under the sun study; the other five tracked in #589) keep the shipped behaviour until decided. Follow-ups: #573, #574, #576–#583, #586–#589; the sync's own process gap is #590.
### Parallel non-3D hardening — **shipped 2026-10-25 as v1.31.1, PR #585**

Built beside L2 without touching the 3D/sun/sim-clock stack: a styled line's walk
is clipped to the visible viewport and budgeted (#450), `addItem` gives an appended
solid the derivation's own next fixed-grid z so one derivation serves a whole loop
(and a one-item-per-command loop), dense vertex-edit overlays are sampled in viewport
pixels (#551), boolean union accepts a contact-connected selection of any size and
ellipses and refuses a result above the plan's polygon vertex cap (#550),
Preferences scrolls its form and opens at content height (#569), and a local build
compares the venv with `pylock.toml` (#538). #446 was closed with evidence: the
whole-name/alias rule shipped in v1.30.18, and the three whole-word residues are the
alias-table case the owner declined. Contributed content: @Sevoiger's personal-fork
implementation informed #550/#551; #569 was reported by @jbuijgers (fork branch
`fix/preferences-dialog-height`). §8.25 (one derivation per layer), §8.9 (shared
path clip), ADR-043 and ADR-061 addenda, FR-EDIT-19, FR-UI-14; the residual
per-command UI refresh (#592) and the dense-overlay scroll re-sample (#594) shipped
in the follow-up batch below.

### Non-3D follow-up hardening, batch 2 — **shipped 2026-10-26 as v1.32.1, PR #596**

Seven work items from the review ledger of L2 (#584) and the non-3D batch (#585), built
without changing the 3D/forge product code, the sun model or serialization:

- **Test signal (#562, #573).** Windows' `offscreen` Qt has no font database, so
  every family resolved to a box engine and the Plan & Sun layout file failed 20
  cases on the dev box while Linux CI passed. `tests/conftest.py::ui_font_family`
  now registers the real Windows faces once and makes Verdana 10 the application
  font; `tests/unit/test_test_font_contract.py` pins the real-engine contract;
  `test_plan_timeline.py`'s leaked `arial.ttf` registration is gone. The file is
  **78 passed / 76.9 s** on the dev box (was 20 failed / 55 passed / 3 skipped).
- **Settings safety (#587).** `create_qsettings()` refuses the production names
  under `offscreen`/`minimal` or in an exact agent/tooling shell unless the
  product's `main()` (`OGP_PRODUCT_PROCESS`) or `script_isolation`'s rebound
  names marked the process; `OGP_ALLOW_PRODUCTION_SETTINGS`
  is the deliberate one-off override. A probe can no longer switch off the
  owner's Welcome dialog. ADR-041 addendum, PF-TST-29.
- **Command-proportional refresh (#592).** `ConstraintGraph.fixed_item_ids()`
  scopes the lock-badge refresh; `Command.changes_ground_band` (default true) lets
  move/resize/rotate/vertex/curve/copy/link/constraint commands skip the
  scene-wide ground-band scan. 600 single adds: **0.31 s → 0.11 s**; a 100-command
  pin counts zero classifications and zero badge refreshes. ADR-043 addendum,
  PF-CAN-25, FR-EDIT-20.
- **Dense overlay scroll (#594).** A selected 16 384-vertex outline re-sampled
  every scrollbar step (~98 ms). The sample is now reused while the viewport stays
  inside the scene region it was taken over; a zoom or a pan beyond it samples
  again (**0.01 ms** cached). ADR-057 addendum, PF-CAN-26, FR-EDIT-20.
- **One height resolver (#581).** `core/object_height.resolve_height()` is the
  single precedence ladder; `effective_height_cm`, `height_source` and
  `height_source_at` project it. Answers unchanged, ADR-037 addendum.
- **PEP 639 license metadata (#574).** SPDX `license`, `license-files`, no license
  classifier, and a `setuptools>=77` build floor; the wheel is Metadata 2.4 with
  `License-Expression` and the LICENSE file, and builds without the deprecation
  warning. ADR-050 addendum, PF-CI-14.
- **Release-status duty (#590).** `finalize-us` §5 now also updates the feature
  ADR/addendum Status line and the README Status paragraph, the two statements
  three syncs in a row left stale.

The local full suite no longer carries the Windows-offscreen Plan & Sun failures:
the file is **78/78** on the dev box and the full suite is green; the root cause
was the box font engine. `docs/08` §8.8/§8.9/§8.10/§8.25, the five ADR addenda, FR-EDIT-20,
PF-CAN-25/26, PF-TST-28/29 and PF-CI-14 record the rules.

**Owner manual pass (2026-10-25) added three fixes to the same release PR.**
Help → About reported **1.2.0** in a direct PyInstaller build because a tracked, stale
`_version.py` shadowed `__version__`; the module is now a gitignored build artifact,
written before PyInstaller and removed after it, read dynamically, with a `__version__`
fallback, a conditional PyInstaller hidden import and a `--selftest` version check against
the version being built (PF-CI-15, ADR-050 addendum). Every short Properties input now shares one **120 px** control column: every numeric
field (right-aligned, including grid spacing, stroke width, soil and object height,
plant spacing, diameter, container height/volume, text size, symbol parameters, and
the position/size/semi-axes pairs) plus every combo (object type, layer, material,
fill pattern, stroke/path style, symbol choice, font) and the colour buttons
(`FIELD_WIDTH`, `_style_numeric_field`, `_style_combo`). A combo value longer than
the column keeps its full text in a tooltip; the popup always shows full names.
Position and size fields carry `X:`/`Y:`/`W:`/`H:` inside the box so both start at
the column edge. Name and text fields stay full width by design; the height tooltip
refreshes on every edit. A gallery drop of a **named** species now adopts
`max_spread_cm` like the Plant Database and Plant Lists drops, so an 8 m apple tree is
no longer 2 m wide in 3D; the display rule for a plant the owner resized is unchanged
(FR-PLANT-15). The only 3D-tier change is its test gate: **16 ms locally**, **25 ms on
CI's software rasterisers** (the 20 ms negative control still exceeds either budget),
after WARP timing failures across runners.

### L1.0 acceptance highlights — one sim clock (#385, ADR-053) — **shipped v1.29.10, [PR #429](https://github.com/cofade/open-garden-planner/pull/429)**

- **One moment for the whole app.** `core/sim_clock.SimClock` (Qt-free) is owned by `GardenPlannerApp`. The sun toolbar is a view of it (it writes edits and mirrors the clock back silently). The shadow overlay reads it (`utc` for the sun, `plan_date` for growth), and the heatmap request and the 3D view read it too. It is not persisted, and every session starts at "now" (FR-SUN-04).
- **Gate: a time change never fires `date_changed`.** It holds by construction on the product's path: the toolbar hands the clock its naive wall reading, which is stored as given, never derived from an instant. It is swept over every minute of an ordinary day and of both DST days, and through the real toolbar on America/Nuuk's pre-midnight-gap day (every slider value plus Animate ticks). The sun and heatmap suites stay green; four app-glue tests in three files now pass local wall times, and the toolbar's `datetime_changed` now carries the wall reading (one toolbar test renamed).
- **Fixes found on the way** (PF-DOM-22):
  - shadows and 3D grew plants for the instant's UTC date, while the heatmap used the local date;
  - a date change while the heatmap computed, or after the worker returned with its result still queued, let the old day's map paint (and a second launch in that queued window could abort the process — unreachable from the busy button, now refused);
  - the date picker allowed years that Windows' system-zone conversion cannot handle (now 1971–2999).
- No `.ogp` change and no new UI strings. The plan for the other ten stories is outlined in the #385 issue table; they were built on story branches and shipped together in PR #484 (v1.30.14).

### L1.0 docs updated on completion

| Document | Section |
|----------|---------|
| `docs/09-architecture-decisions/` | ADR-053 (new); ADR-037 growth addendum revision + inline supersession marker on its time-control paragraph; ADR-048 stale ADR-049 pointer |
| `.claude/skills/` + `.agents/skills/` | `ogp-architecture-contract` invariant 10 (Qt-free list, Channel rule); `ogp-3d-sunshade-campaign` (sim time not persisted, ADR-053 pointer); `application.py` citation lines in `ogp-architecture-contract`, `ogp-config-and-flags`, `ogp-research-frontier` |
| `docs/functional-requirements.md` | FR-SUN-04, FR-SUN-05, FR-SUN-06, FR-SUN-08 |
| `docs/08-crosscutting-concepts/` | §8.20 "One simulation clock" |
| `docs/05-building-block-view/` | `core/sim_clock.py` |
| `docs/06-runtime-view/` | §6.8 Sim clock fan-out |
| `docs/11-risks-and-technical-debt/` | PF-DOM-22 |
| `docs/12-glossary/` | Plan date, Sim clock |
| `CLAUDE.md` / `AGENTS.md` | Phase 17 pickup note |

### L1.1–L1.10 — the new 3D view (#385, ADR-059, ADR-060) — **shipped v1.30.14, [PR #484](https://github.com/cofade/open-garden-planner/pull/484)**

- **The 3D view is a Plan / 3D / Split workspace in the main window**, rendered with Qt Quick 3D (View → "3D View" opens Split; Alt+1 / 2 / 3). The Qt 3D viewer window, `core/scene3d/legacy.py`, `core/walk_camera.py`, the L0 spike and both `PyQt6-3D*` wheels are deleted, and `tests/unit/test_no_qt3d_left.py` keeps them out.
- **One story each:** L1.1 scene contract v2 (`core/scene3d/`); L1.2 the engine package (`ui/view3d/quick3d/`, CI `Render 3D` on Windows WARP and Linux); L1.3 the workspace (lazy engine, crash marker and software fallback); L1.4 looks and sky (presets with Automatic, twilight, wind, reduced motion); L1.5 the ground bake (the plan's flat surfaces painted onto the ground, matching 2D pixel for pixel); L1.6 the built world; L1.7 plant silhouettes (`core/plant_art/`); L1.8 selection sync, the info card and walk collision; L1.9 the default flip with throttled date playback (§8.29.9 holds the FR-SUN-06 / 07 / 08 parity table and the measured budgets); L1.10 the removal.
- **Fixed on the way:** defects of the released app #438, #439, #441, #467, #468, #469, #478, #479, #523, #527; the test suite and developer scripts writing into the developer's real profile, #442; and two found in the new view before it shipped, #476 (a Qt Quick 3D texture trap) and #529 (picket moiré at Low).
- **Owner acceptance, 2026-10-19:** the 36-step manual checklist passed, and the seven decisions put at the pull request were all kept as built — the twilight fade, the noon horizon's lime band, 4× MSAA at Low, the flat sky in compatibility mode, `master`'s rule for a loaded sprite's stated stroke, the new view's cost over the old window (no lighter default preset), and the default shipped with Qt 6.11's ground-texture leak #532 open (ADR-060 addendum D5).
- **Known limitations, filed:** #531 and #532, and the `priority: high` follow-ups #534–#536, #538 and #540 (wind memory, the look on a software-only adapter, a render-test flake, a local build’s contents, CI coverage of the default workspace). Follow-ups #537/#539/#541/#542 shipped on 2026-10-23 as v1.30.19 ([PR #565](https://github.com/cofade/open-garden-planner/pull/565)) after owner acceptance: workspace cleanup/Walk icon, navigation from other tabs, native Reset key text, and no-op throttle stamps. Controlled-clock regressions replace the uptime-dependent test; all three reject the old stamp. Docs updated: ADR-060 addendum, runtime view, §8.29.9, PF-TST-25, both context files and debug-verbose libraries.
- **Docs:** ADR-059 and ADR-060 with their addenda, ADR-048's closing addendum, §8.29, §8.10.5–8.10.13, PF-L3D-01 to PF-L3D-05 and PF-E3D-01 to PF-E3D-09, FR-SUN-06 / 07 / 08, FR-SUN-11, FR-33, the FR-3D-* requirements and the glossary's scene terms (Scene record, Scene diff, Engine sink, …).

## Recent hardening

- **v1.29.2:** display-language and translation-registration corrections.
- **v1.29.4:** annotation persistence, shared clipboard serialization, background placeholders, and atomic plan loading.
- **v1.29.5:** task windows across year boundaries, propagation dates, explicit MCP Host/Origin checks, and array-tool tests.
- **v1.29.6:** locked dependencies, platform type budgets, coverage floors, and administrator-enforced branch checks.
- **v1.29.8:** persistent handled-error logging and corrected harvest offsets, including garlic calibration ([PR #426](https://github.com/cofade/open-garden-planner/pull/426), #405/#418).
- **v1.29.9:** canvas performance correction on the 500-object reference plan ([PR #430](https://github.com/cofade/open-garden-planner/pull/430), #409).
- **v1.30.2:** constraint-tool characterization and coverage ([PR #477](https://github.com/cofade/open-garden-planner/pull/477), #406).
- **v1.30.6:** source-derived translation completeness for every registered locale ([PR #497](https://github.com/cofade/open-garden-planner/pull/497), #496).

Issues #399, #401, #402, and #404 completed in v1.29.6.
Logging [#405](https://github.com/cofade/open-garden-planner/issues/405),
constraint-tool coverage [#406](https://github.com/cofade/open-garden-planner/issues/406),
canvas performance [#409](https://github.com/cofade/open-garden-planner/issues/409),
and harvest-data correction [#418](https://github.com/cofade/open-garden-planner/issues/418)
are complete. Use [the canonical roadmap](https://github.com/cofade/open-garden-planner/blob/master/docs/roadmap.md)
for the remaining work (audit epic [#392](https://github.com/cofade/open-garden-planner/issues/392) completed in v1.34.5 via [PR #640](https://github.com/cofade/open-garden-planner/pull/640)).

L4 follow-up hardening shipped in v1.34.1 via PR #630 after owner executable acceptance;
the included canonical Phase 17 section records its scope and evidence.

The 2D sun study's geometry and estimates (#444, #481, #620), the plant stacking rule
(#629) and a settable height for every footprint (#628) shipped in v1.34.3 via
[PR #627](https://github.com/cofade/open-garden-planner/pull/627) after owner acceptance:
a closed fence's shadow is its stroke and a self-crossing outline casts its lobes, a plant
draws above the bed it stands in whether or not the link was made, any footprint can take a
height while keeping its 2D fill on top (a raised lawn keeps its blades, a raised pool its
water), and a plant dropped into a bed undoes in one step. The internal test-lifecycle and
workspace work (#561, #515, #583, #580) shipped in v1.34.2 via
[PR #632](https://github.com/cofade/open-garden-planner/pull/632).

Elevated-plant sun exposure at the exact soil plane (#641), complete Properties
dropdown icons (#643), self-test crash diagnostics that survive the fatal callback
(#623), and corrected paved path corners, plus a gravel 3D rim that follows the
rounded painted outline (#605), shipped in
[v1.34.6](https://github.com/cofade/open-garden-planner/releases/tag/v1.34.6)
via [PR #645](https://github.com/cofade/open-garden-planner/pull/645).

The 3D visual and engine hardening package (#535, #576, #578, #582, #589, #615, #619)
shipped in v1.34.7 via [PR #647](https://github.com/cofade/open-garden-planner/pull/647):
software-adapter detection, screen-constant sun-path arcs with the near-half fade,
the lower ground slope clamp, the interior floor and bed plants under Cutaway, and the
Cutaway shader pre-warm.

Canvas pinch-to-zoom and two-finger pan (#321), the bridge search priced at what it
costs (#451), and the default 3D workspace's close/compatibility rows in the render
tier (#540) shipped in
[v1.34.8](https://github.com/cofade/open-garden-planner/releases/tag/v1.34.8)
via [PR #650](https://github.com/cofade/open-garden-planner/pull/650). The touch path
was accepted on its automated evidence (no physical touch device was available); the
hardware checklist is in the PR.
