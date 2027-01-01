---
name: msft-photonics
description: Repository-specific guidance for changes and reviews in photon-atom-bot/msft-photonics, covering its documented photonics and simulation domains. Use when working on this repository’s code or documentation, including simulation, GPU/FPGA, integration, and orchestration areas.
---

# msft-photonics

## Project context

The repository describes itself as covering photonic network simulations, hollow-core fiber modeling, quantum optical circuits, dark and bright modes, MicroLED interconnects, and distributed AI agents. Its top-level names include `simulation/`, `gpu/`, `fpga/`, `integration/azure/`, `orchestration/`, `visualization/`, and `native/cpp/`. The README is a short overview, not a specification: do not infer APIs, physical assumptions, or implementation behavior from directory names.

## Workflow

1. **Establish local context.** Read the README and inspect the relevant files plus nearby documentation, configuration, and tests. Identify the specific module and interfaces touched; follow conventions actually present there.
2. **Scope the change.** Tie the proposed edit to the requested photonics, simulation, integration, or orchestration task. Avoid unrelated restructuring and do not invent domain behavior or compatibility guarantees. If requirements are underspecified, make the smallest safe change and state the assumptions.
3. **Implement narrowly.** Preserve existing interfaces unless the request explicitly calls for a change. For model, numerical, GPU, FPGA, or hardware-adjacent work, avoid silently changing equations, units, defaults, device selection, or workload size; explain any requested change to them.
4. **Verify proportionately.** Discover applicable checks from repository documentation and project configuration before running them. For a syntax-only request, use syntax/static checks only and do not imply that code ran or that hardware behavior was validated. For benchmark or performance work, do not launch expensive, long-running, or hardware-affecting workloads unless explicitly asked; prefer a clearly bounded, non-invasive check when the repository documents one.
5. **Report evidence.** Summarize the change and list the exact checks/commands run and their outcomes. Separate static/syntax evidence from runtime, numerical, benchmark, and hardware validation. Explicitly identify checks not run and relevant environment, dependency, or hardware limitations.

## Boundaries

- Treat the README and inspected local sources as the evidence base; do not claim undocumented capabilities, APIs, test coverage, simulation accuracy, or hardware support.
- Do not assume that the npm package name `@alexandrepedrosaai/msft-photonics` defines commands, exports, or runtime behavior; confirm any such details in repository documentation or manifests before relying on them.
- Do not trigger costly simulations, accelerator workloads, FPGA programming, or physical-device actions without explicit authorization.
- Never present syntax checks as proof of runtime correctness or physical/model validity.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
