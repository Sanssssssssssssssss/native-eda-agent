<p align="center">
  <a href="./README.md">简体中文</a> &nbsp;·&nbsp; <strong>English</strong>
</p>

<p align="center">
  <img src="./docs/media/timing-bridge.webp" width="100%" alt="A bridge shaped like a clock waveform spans a canyon cut into a silicon chip.">
</p>

<h1 align="center">Native EDA Agent</h1>

<p align="center">
  An agent edits candidate RTL. The host checks it against a fixed testbench, part and clock.
</p>

<p align="center">
  <a href="#run-the-verifier-offline">Run offline</a> &nbsp;·&nbsp; <a href="./docs/rtl-repair-2026-10-27.md">RTL repairs</a> &nbsp;·&nbsp; <a href="./docs/a7-eight-projects.md">A7 projects</a> &nbsp;·&nbsp; <a href="./docs/README.md">Docs</a>
</p>

A 4×4 packet switch popped the last beat from a FIFO while the downstream port was still applying backpressure. Releasing the input at that instant let the next packet claim a different output too early.

In [this repair](docs/rtl-repair-2026-10-27.md), the host rejected two successive fixes. The agent eventually held the input until the LAST handshake and processed releases before new grants in the same cycle. The original testbench ran through 1,860 packets. Synthesis, place and route, and DRC followed. You can inspect both the [accepted RTL](projects/rtl-from-zero/repaired) and the [measurements](release/summary-rtl-repair.json).

## Run the verifier offline

Start with Windows, Node.js 24, Python 3.13 and PowerShell 7. Run these commands from the repository root. The local setup writes project MCP settings for Codex and Pi, preserving existing settings by default.

```powershell
npm ci --ignore-scripts
pwsh scripts/bootstrap-python.ps1
npm run setup:local
```

The next two commands are independent. Neither needs a model key, Vivado or an FPGA board.

```powershell
npm run verifier:plan -- examples/verification/counter.json
npm run verifier:demo
```

The first command previews the [counter verification plan](examples/verification/counter.json). It lists `counter.v` as editable, counts the protected inputs and sets limits of four rounds and eight calls. The second command runs a separate [synthetic example](scripts/demo-verifier-loop.mjs). A simulated generator claims success on the first attempt. The host finds a mismatch in the evidence and accepts the second attempt. Look for these fields in the output.

```json
{
  "passed": true,
  "round_statuses": ["failed", "passed"],
  "original_rtl_preserved": true,
  "vivado_runs": 0
}
```

The demo substitutes a model and EDA tools while exercising the actual task, feedback, verification and delivery code. Run `npm run validate:agent` for the offline suite. Model API access defaults to off. Read the [provider settings](docs/pi-provider-tuning.md) before enabling it.

## How the host decides

```mermaid
flowchart TD
  U["Codex / Pi / CLI / Workbench"] --> T["Pin inputs, checks and budgets"]
  T --> P["Agent diagnoses and repairs"]
  K["Retrieve rules and SOPs for the failure"] -.-> P
  P --> C["Candidate RTL in a separate directory"]
  C --> V["Host runs the fixed workflow"]
  V --> E["XSim / Vivado"]
  E --> R["Read functional, timing, routing and DRC reports"]
  R -->|Failure evidence and feedback| P
  R -->|Pass| D["Deliver RTL, reports and delivery.json"]
  E -.-> L["Traces and artifacts"]
  classDef default fill:transparent,stroke:#777,stroke-width:1px
  linkStyle default stroke:#888,stroke-width:1px
```

- **Scope of edits.** The host preserves the originals and records the testbench, constraints, part, clocks and dependencies. The agent edits designated RTL in a candidate directory. Tool policies limit file access. There is no OS sandbox.
- **Evidence.** The host reads the reports again and evaluates simulation, timing, routing and rule checks separately. Missing fields stay unknown. Optional [NVIDIA ACE-RTL feedback](docs/ace-rtl-adaptation.md) guides the next repair in the same Pi session.
- **Recovery.** Each round records inputs, calls and failures. The loop can stop on a budget limit, changed inputs or stalled progress. Resuming rechecks the inputs and artifacts, continues from a recorded boundary and carries the used budget forward.

[Framework and source](docs/framework-overview.md) · [Task lifecycle](docs/agent-lifecycle.md) · [Mechanisms](docs/mechanisms.md) · [Stability results](docs/stability-2026-10-26.md)

## Inspect a project in the workbench

Run `npm run workbench` and open [127.0.0.1:4317](http://127.0.0.1:4317) on the same machine. Under **工程资产**, select RTL lines, review the diff and create a candidate. A new candidate starts out unverified. Follow the plan and verification rounds in the session, then open **综合与实现** to compare timing and utilization with the original reports.

![RTL source, project files and verification status in the workbench](docs/media/workbench-project.png)

The workbench is for one local user. Sessions and evidence survive a restart. Interrupted work requires an explicit resume. The UI and most linked guides are in Chinese. [Workbench guide](docs/workbench-v08.md) · [Project examples](docs/workbench-visible-projects.md)

## Move from local checks to real tools

```powershell
npm run knowledge -- "跨时钟总线一致性"
npm run sop -- fpga-timing-triage
npm run workflow -- plan examples/workflows/offline-review.json
npm run workflow -- run examples/workflows/offline-review.json
```

These examples use local knowledge, procedures and preflight checks. For a real FPGA run, follow the [project index](projects/README.md) to fetch pinned RTL dependencies. Set up your license and point `EDA_VIVADO_BIN` at the Vivado `bin` directory. The tested baseline is Vivado/XSim 2020.2. Start with [counter simulation](examples/workflows/counter-simulation.json), then review the [out of context AXI implementation](examples/workflows/axi-fabric-ooc.json).

`workflow run` and `resume` can launch tools specified by a workflow. Even `plan` invokes Vivado for the physical optimizer `eda_vivado_optimize`. The analog flow uses a local LTspice installation for batch runs and RC measurement checks. [Tool reference](docs/reference/tools.md)

## Read the results

| Experiment | Recorded outcome | Scope |
| --- | --- | --- |
| [AXI4 DMA and packet switch](docs/rtl-repair-2026-10-27.md) | 0/2 at initial verification, 2/2 after further work | Assisted diagnosis, fixed testbenches and XDC. [Earlier failures](docs/from-zero-rtl-2026-10-27.md) are preserved. |
| [A7-100T projects](docs/a7-eight-projects.md) | 8/8 existing designs passed OOC reruns. 7/7 Pi sessions passed independent review. | Covers SoC, DMA, UDP, AES, AXI, Ethernet, AES DMA SoC and FFT integration. Board testing is separate. |
| [24 RTL tasks](docs/results.md) | 20/24 originally, 23/24 with a longer watchdog on the same RTL | Visible tests. Each timeout policy has its own score. |
| [Offline software checks](release/validation-rtl-repair.json) | 310 checks passed in the repair run | Framework and protocol coverage. Tool runs have separate results. |

The [evaluation guide](docs/evaluation.md) explains the scoring units. [Detailed results](docs/results.md) include CDC warnings, measured optimization gains, retrieval checks and LTspice examples. To verify one group of [archived evidence](results/catalog.json), run `node scripts/results.mjs verify hard-projects-3`.

## Explore the repository

- **Author a task** with [knowledge and SOPs](docs/knowledge-and-sops.md), [workflow examples](examples/workflows) and [project reruns](projects/a7-validation/README.md).
- **Follow the code** through the [repository layout](docs/repository-layout.md), [agent traces](docs/agent-framework-and-traces.md), [tests](tests) and [Windows CI](.github/workflows/validate.yml).
- **Check a version** in the [documentation index](docs/README.md), [history](docs/history/README.md), [release records](release/README.md) or [changelog](CHANGELOG.md).

[Contributing](CONTRIBUTING.md) · [MIT License](LICENSE) · [Third party dependencies and IP](THIRD_PARTY_NOTICES.md)
