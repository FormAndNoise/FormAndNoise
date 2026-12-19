# Aarik Wells · Form & Noise

**Creative Technology & AI-Assisted Tooling** · Toronto, ON · [formandnoise@outlook.com](mailto:formandnoise@outlook.com)

I build software tools for creative workflows I want to take part in—bookbinding imposition, multi-deliverable art production, vector tracing, latent-space control, and CAD automation.

I lead the product direction, requirements and acceptance criteria, prompts, workflow design, testing, and remediation. AI systems generate the implementation; I do not hand-write the source code. I test builds against real creative tasks, log concrete failures, and direct fixes—often bringing in independent models to audit for blind spots. Those reviews add another check, not a guarantee.

---

## Featured Projects

### [Cartouche](https://github.com/FormAndNoise/Cartouche) — Deliverable Socket Grids for Visual Series
Local-first desktop workspace (Tauri 2, React 19, Rust, SQLite) for staging, auditioning, and locking artwork across fixed-count projects like tarot decks, card games, icon sets, and storyboards, with a local ComfyUI bridge.
- **Status**: Published [`v0.1.0` installers](https://github.com/FormAndNoise/Cartouche/releases/tag/v0.1.0) for Windows, macOS (Apple Silicon), and Linux; 66 frontend tests and 54 Rust tests.
- **My role**: Product direction, workflow and data-model specification, ComfyUI integration testing, and remediation.

### [Gimbal](https://github.com/FormAndNoise/Gimbal-comfy) — Latent-Space Flight Instruments for ComfyUI
19 ComfyUI custom nodes for directional latent steering (SLERP, orthogonal projection, 2D manifold grids, circular orbits, GPS waypoint caching, channel splitting, and stabilization) across SDXL and FLUX.
- **Status**: Working node suite (`v1.0.0`); 225 test functions and 206 archived RTX 3060 visual test renders with documented failure cases and operating limits.
- **My role**: Product direction, visual QA, failure-mode auditing, and remediation.

### [Quire](https://github.com/FormAndNoise/Quire) — PDF Signature Imposition for Physical Bookbinding
Desktop hot-folder utility (Python, Tkinter, PyMuPDF) that reorders sequential PDF pages into 2-up duplexed signatures with configurable parcel sizes and blackout sheets for Coptic and codex bindings.
- **Status**: Working desktop tool on Windows (`start.bat`) and cross-platform Python; verified through physical printing and folded signature tests.
- **My role**: Product direction, imposition rules, interface workflow, and physical print verification.

### [Pantograph](https://github.com/FormAndNoise/Pantograph) — Dependency-Free Batch Raster-to-Vector Pipeline
Windows batch image preprocessor, ICO round-tripper, and raster-to-vector tracer pairing a CustomTkinter GUI with a zero-dependency Rust engine (`vpipe-cli`) outputting SVG, PDF, or EPS.
- **Status**: Working source build and Windows PyInstaller packager (`build_release.ps1`); 3 of 5 Rust unit tests in `test_vectors.rs` are currently queued for remediation.
- **My role**: Product direction, pipeline stage design, batch testing, and remediation.

### [Pair Programmer](https://github.com/FormAndNoise/pair-programmer) — Cross-Vendor Ping-Pong TDD Agent Harness
Autonomous coding harness that pairs two competing LLM providers as Test Author and Implementer inside a path-confined or Docker-isolated sandbox, with a Rich TUI and a React + FastAPI dev studio.
- **Status**: Working CLI/TUI, zero-cost `--mock` sprint demo, and web bridge; 150 `unittest` tests total across 16 files (121 run without Docker, 29 require Docker; see [test instructions](https://github.com/FormAndNoise/pair-programmer#3-run-the-automated-test-suite)).
- **My role**: Product direction, Outside-In UX contracts, cross-vendor workflow design, testing, and remediation.

---

## More Public Projects

| Project | What It Solves | Current Status | License |
| :--- | :--- | :--- | :---: |
| **[Colophon](https://github.com/FormAndNoise/Colophon)** | ComfyUI node suite (27 nodes, 9 workflows) for LLM-driven manuscript pagination, art direction, and book typesetting (built on `Big-Idea-Technology/ComfyUI-Book-Tools`). | Working ComfyUI suite; 33 QA audit tests documented in `AUDIT-SUMMARY.md`, sample PDF included. | MIT |
| **[Keratin](https://github.com/FormAndNoise/Keratin)** | Model Context Protocol (MCP) bridge connecting Claude and other MCP clients to Rhinoceros 3D 7 (`v0.1.4`: 195 MCP tools indexing 899 RhinoScriptSyntax functions, plus local HTTP/WebSocket mode). | Working Rhino 7 bridge; packaged for PyPI and Rhino Yak; local loopback security guidelines documented. | MIT |

---

## Contact

Open to roles in creative technology, AI tooling, workflow prototyping, and systems QA (Toronto or remote).  
Email: [formandnoise@outlook.com](mailto:formandnoise@outlook.com)
