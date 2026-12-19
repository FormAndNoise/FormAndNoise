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
- **Status**: Published [`v0.1.0` installers](https://github.com/FormAndNoise/Cartouche/releases/tag/v0.1.0) for Windows, macOS (Apple Silicon), and Linux; 66 frontend tests and 54 Rust tests.
- **My role**: Product direction, workflow and data-model specification, ComfyUI integration testing, and remediation.

### [Gimbal](https://github.com/FormAndNoise/Gimbal-comfy) — Latent-Space Flight Instruments for ComfyUI
19 ComfyUI custom nodes for directional latent steering (SLERP, orthogonal projection, 2D manifold grids, circular orbits, GPS waypoint caching, channel splitting, and stabilization) across SDXL and FLUX.
- **Status**: Working node suite (`v1.0.0`); 225 test functions and 206 archived RTX 3060 visual test renders with documented failure cases and operating limits.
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
- **Status**: Working desktop tool on Windows (`start.bat`) and cross-platform Python; verified through physical printing and folded signature tests.
- **My role**: Product direction, imposition rules, interface workflow, and physical print verification.

### [Pantograph](https://github.com/FormAndNoise/Pantograph) — Batch Raster-to-Vector Pipeline with a Dependency-Free Rust Engine
Windows batch image preprocessor, ICO round-tripper, and raster-to-vector tracer pairing a Python/CustomTkinter GUI with a zero-crate-dependency Rust engine (`vpipe-cli`) outputting SVG, PDF, or EPS.
- **Status**: Working source build and Windows PyInstaller packager (`build_release.ps1`); all 5 Rust engine unit tests pass locally and in GitHub Actions CI.
- **My role**: Product direction, pipeline stage design, batch testing, and remediation.

### [Unlimited-SVG Web Workbench](https://github.com/FormAndNoise/unlimited-svg-webui) — Local GPU Workbench for `baidu/Unlimited-SVG`
Local React + TypeScript web interface and FastAPI/WSL2 inference wrapper for Baidu's MIT-licensed `Unlimited-SVG` model, tuned for 12 GB VRAM with SSE token streaming, loop detection, and isolated SVG rendering.
- **Status**: Working local workbench verified on RTX 3060 (12 GB VRAM, WSL2 Ubuntu 24.04); 22 backend `pytest` tests and 46 frontend Vitest tests.
- **My role**: Product direction, VRAM constraints, UI contract, end-to-end inference testing, and remediation.

---

## How I Direct Remediation (Example)

When AI-generated code fails on real inputs, I treat it as a contract and root-cause problem rather than re-prompting blindly:

- **Failure caught ([Gimbal Run 4](https://github.com/FormAndNoise/Gimbal-comfy/blob/main/wiki/concepts/failure_case_studies.md#case-1-mid-denoise-spatial-slerp-run-4))**: During live RTX 3060 testing of `GimbalCompass_Pro`, applying SLERP concept blending at Step 8 of 25 warped tree branches into rock spires with hard black posterized outlines, while high-CFG steering (`6.5–7.5`) produced plastic skin and wireframe hair.
- **Diagnosis & direction**: By Step 8, UNet attention heads had already committed to spatial layout, violating SLERP's isotropic Gaussian assumption; meanwhile, high CFG pushed chroma channels to `4.8σ` beyond the VAE decoder's trained range. Instead of masking artifacts in post-processing, I removed mid-denoise spatial SLERP from the node contract, moved blending strictly to Step-0 initial noise, introduced `GimbalLatentStabilizer` (`ψ = 0.88`, `scale_cap = 8.0`), and documented operating limits (`denoise 0.45–0.60`, `CFG 3.5–4.5`).
- **Verification**: Re-ran 35% / 50% / 65% Step-0 blends and portrait steering passes on the RTX 3060, archived the before/after renders in [`assets/test_runs/`](https://github.com/FormAndNoise/Gimbal-comfy/tree/main/assets/test_runs), and wrote up all four Run 4 failure post-mortems in [`failure_case_studies.md`](https://github.com/FormAndNoise/Gimbal-comfy/blob/main/wiki/concepts/failure_case_studies.md).

---

## More Public Projects

| Project | What It Solves | Current Status | License |
| :--- | :--- | :--- | :---: |
| **[Colophon](https://github.com/FormAndNoise/Colophon)** | ComfyUI node suite (27 nodes, 9 workflows) for LLM-driven manuscript pagination, art direction, and book typesetting (built on `Big-Idea-Technology/ComfyUI-Book-Tools`). | Working ComfyUI suite; passing GitHub Actions CI (Python 3.11 & 3.12: lint, 27-node smoke test, 33 `pytest` tests); sample PDF included. | MIT |
| **[Keratin](https://github.com/FormAndNoise/Keratin)** | Model Context Protocol (MCP) bridge connecting Claude and other MCP clients to Rhinoceros 3D 7 (`v0.1.4`: 195 MCP tools indexing 899 RhinoScriptSyntax functions, plus local HTTP/WebSocket mode). | Working Rhino 7 bridge; packaged for PyPI and Rhino Yak; local loopback security guidelines and upstream Apache 2.0/MIT notices documented. | MIT |

---

## Contact

Open to roles in creative technology, AI tooling, workflow prototyping, and systems QA (Toronto or remote).  
Email: [formandnoise@outlook.com](mailto:formandnoise@outlook.com)
