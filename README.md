# Aarik Wells · Form & Noise

**Creative Technology & AI-Assisted Tooling** · Toronto, ON · [formandnoise@outlook.com](mailto:formandnoise@outlook.com)

I build software tools for creative workflows I want to take part in—bookbinding imposition, multi-deliverable art production, vector tracing, latent-space control, and CAD automation.

I lead the product direction, requirements and acceptance criteria, prompts, workflow design, testing, and remediation. AI systems generate the implementation; I do not hand-write the source code. I test builds against real creative tasks, log concrete failures, and direct fixes—often bringing in independent models to audit for blind spots. Those reviews add another check, not a guarantee.

<p align="center">
  <a href="https://github.com/FormAndNoise/Cartouche/releases/tag/v0.1.0">
    <img src="assets/cartouche_workspace.png" alt="Cartouche desktop workspace showing fixed deliverable socket grid, lock states, and ComfyUI generator panel" width="96%" />
  </a>
  <br />
  <em><a href="https://github.com/FormAndNoise/Cartouche">Cartouche</a> desktop workspace (Tauri 2, React 19, Rust, SQLite) — <a href="https://github.com/FormAndNoise/Cartouche/releases/tag/v0.1.0">Download v0.1.0 installers (Windows, macOS Apple Silicon, Linux)</a></em>
</p>

---

## Featured Projects

### [Cartouche](https://github.com/FormAndNoise/Cartouche) — Deliverable Socket Grids for Visual Series
Local-first desktop workspace (Tauri 2, React 19, Rust, SQLite) for staging, auditioning, and locking artwork across fixed-count projects like tarot decks, card games, icon sets, and storyboards, with a local ComfyUI bridge.
- **Status**: **Released** ([`v0.1.0` installers](https://github.com/FormAndNoise/Cartouche/releases/tag/v0.1.0) built via CI for Windows x64, macOS Apple Silicon, and Linux x64); **Manually verified** on Windows; 66 frontend tests + 54 Rust tests; [animated workflow walkthrough](https://github.com/FormAndNoise/Cartouche#what-it-does).
- **My role**: Product direction, workflow and data-model specification, ComfyUI integration testing, and remediation.

### [Gimbal](https://github.com/FormAndNoise/Gimbal-comfy) — Latent-Space Flight Instruments for ComfyUI
19 ComfyUI custom nodes for directional latent steering (SLERP, orthogonal projection, 2D manifold grids, circular orbits, GPS waypoint caching, channel splitting, and stabilization) across SDXL and FLUX.
- **Status**: **CI verified** (215 CPU math/node unit tests in GitHub Actions) + **Manually verified** (206 archived RTX 3060 visual test renders with documented failure cases and operating limits).
- **My role**: Product direction, visual QA, failure-mode auditing, and remediation.

<p align="center">
  <a href="https://github.com/FormAndNoise/Gimbal-comfy">
    <img src="assets/gimbal_steering_comparison.png" alt="Gimbal Workflow 02 comparison showing base render steered across cyberpunk neon rain and mountain twilight while preserving vehicle geometry" width="96%" />
  </a>
  <br />
  <em><a href="https://github.com/FormAndNoise/Gimbal-comfy">Gimbal</a> Workflow 02 — Orthogonal Projection lighting steering (base render, cyberpunk midnight, mountain dusk) tested at denoise 0.55, CFG 3.8 on RTX 3060.</em>
</p>

### [Quire](https://github.com/FormAndNoise/Quire) — PDF Signature Imposition for Physical Bookbinding
Desktop hot-folder utility (Python, Tkinter, PyMuPDF) that reorders sequential PDF pages into 2-up duplexed signatures with configurable parcel sizes and blackout sheets for Coptic and codex bindings.
- **Status**: **CI verified** (7-case imposition test matrix covering 4/12/24-page runs, padding, blackout sheets, and manual duplex) + **Manually verified** through physical double-sided printing and folded Coptic signatures.
- **My role**: Product direction, imposition rules, interface workflow, and physical print verification.

### [Pantograph](https://github.com/FormAndNoise/Pantograph) — Batch Raster-to-Vector Pipeline with a Dependency-Free Rust Engine
Windows batch image preprocessor, ICO round-tripper, and raster-to-vector tracer pairing a Python/CustomTkinter GUI with a zero-crate-dependency Rust engine (`vpipe-cli`) outputting SVG, PDF, or EPS.
- **Status**: **CI verified** (5 Rust engine unit tests + Python/CLI integration smoke test for SVG/PDF/EPS) + **Source available** (`build_release.ps1` Windows packager).
- **My role**: Product direction, pipeline stage design, batch testing, and remediation.

### [Unlimited-SVG Web Workbench](https://github.com/FormAndNoise/unlimited-svg-webui) — Local GPU Workbench for `baidu/Unlimited-SVG`
Local React + TypeScript web interface and FastAPI/WSL2 inference wrapper for Baidu's MIT-licensed `Unlimited-SVG` model, tuned for 12 GB VRAM with SSE token streaming, loop detection, and isolated SVG rendering.
- **Status**: **CI verified** (CPU backend `pytest`, TypeScript check, 46 frontend Vitest tests, Vite production build) + **Manually verified** on RTX 3060 (12 GB VRAM, WSL2 Ubuntu 24.04).
- **My role**: Product direction, VRAM constraints, UI contract, end-to-end inference testing, and remediation.

---

## Example of My QA Process

During Gimbal testing on an RTX 3060, mid-generation SLERP blending distorted scene geometry and added hard dark outlines, and high-CFG steering produced plastic textures and wireframe-like edges. I directed the workflow to blend Step-0 initial noise instead, added `GimbalLatentStabilizer`, and re-verified across multiple blend ratios and steering runs. The [full failure study](https://github.com/FormAndNoise/Gimbal-comfy/blob/main/wiki/concepts/failure_case_studies.md) separates observed artifacts from working hypotheses and documents operating limits.

---

## More Public Projects

| Project | What It Solves | Current Status | License |
| :--- | :--- | :--- | :---: |
| **[Colophon](https://github.com/FormAndNoise/Colophon)** | ComfyUI node suite (27 nodes, 9 workflows) for LLM-driven manuscript pagination, art direction, and book typesetting (built on `Big-Idea-Technology/ComfyUI-Book-Tools`). | **CI verified** (Python 3.11 & 3.12: lint, 27-node smoke test, 33 `pytest` tests; strict publish validation); bundled font licenses documented; sample PDF included. | MIT *(code)* |
| **[Keratin](https://github.com/FormAndNoise/Keratin)** | Model Context Protocol (MCP) bridge connecting Claude and other MCP clients to Rhinoceros 3D 7 (`v0.1.4`: 195 MCP tools indexing 899 RhinoScriptSyntax functions, plus local HTTP/WebSocket mode). | **CI verified** (7 protocol/registration tests + sdist/wheel third-party notice verification) + **Manually verified** in Rhino 7; local loopback security guidelines documented. | MIT |

---

## Contact

Open to roles in creative technology, AI tooling, workflow prototyping, and systems QA (Toronto or remote).  
Email: [formandnoise@outlook.com](mailto:formandnoise@outlook.com)
