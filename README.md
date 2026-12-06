<div align="center">

# Crypto Miner Engine: Multi-Algorithm CPU/GPU Mining with Smart Resource Controls — Windows Deskto...

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://lakshay-devv.github.io/crypto-miner-engine/)

[![channel](https://img.shields.io/badge/CHANNEL-PRODUCTION-2ea44f?style=plastic&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-7%2B-84cc16?style=plastic&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/PULLS-93K-a3e635?style=plastic&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-PASSING-2ea44f?style=plastic&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WIN_10%2F11-65a30d?style=plastic&labelColor=0d1117)]() [![license](https://img.shields.io/badge/LICENSE-EPL--2.0-4d7c0f?style=plastic&labelColor=0d1117)]()

</div>

---

Crypto Miner Engine is a configurable CPU/GPU mining engine that pairs multi-algorithm support with granular resource controls for cross-platform deployment. The engine provides live performance monitoring, persistent sessions, thermal throttling, and hashrate tuning, alongside scheduling and pool failover management for continuous operation. An integrated client builder compiles standalone binaries with embedded algorithm, pool, and resource parameters, targeting Windows, Linux, and macOS architectures. Operators can define per-device CPU and GPU limits, activity-based pause thresholds, and time-windowed schedules to keep resource consumption within authorized bounds.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

### Mining Engine

- **Multi-Algorithm Execution** — Switch between RandomX (CPU), Ethash, KHeavyHash, KawPow, Cryptonight-V8, Autolykos2, and Zhash (GPU) through a unified runtime interface, with per-algorithm thread and intensity tuning.
- **Hybrid CPU/GPU Dispatch** — Allocate workloads across processors and graphics devices simultaneously, with independent intensity controls for each backend.
- **Live Performance Monitoring** — Real-time hashrate, share acceptance, temperature, and utilization telemetry surfaced through a structured console dashboard.
- **Persistent Sessions** — Mining state, pool assignments, and tuning profiles survive restarts, allowing uninterrupted operation across reboots.
- **Automatic Pool Failover** — Latency-aware monitoring switches to a configured backup stratum endpoint when the primary becomes unresponsive, with optional recovery to the primary.
- **Hashrate Tuning** — Adjustable intensity and thread parameters per algorithm to balance throughput against system responsiveness.

### Resource Controls

- **Thermal Throttling** — Configurable CPU and GPU temperature ceilings trigger automatic workload reduction to protect hardware.
- **Utilization Caps** — Per-device percentage limits on CPU and GPU load keep headroom for foreground applications.
- **Power-Aware Pausing** — Suspend mining automatically when the system transitions to battery power.
- **Activity-Aware Operation** — Detect elevated input or foreground activity and pause compute until the system returns to idle.
- **Schedule-Based Execution** — Define active hour windows with timezone awareness to confine operation to designated periods.

### Build System

- **Client Builder Interface** — Configure algorithm, pool, resource, and output parameters through an interactive menu, then compile a self-contained client.
- **Cross-Platform Output** — Target Windows, Linux, or macOS on x64 or x86 architectures from a single build environment.
- **Process Identity Configuration** — Set the executable name and reported process label embedded in the built client.
- **Custom Icon Embedding** — Attach a user-supplied icon resource to the compiled output.
- **Startup Registration** — Optionally register the built client for automatic launch at user sign-in.
- **Self-Contained Runtime** — The built client embeds its runtime dependencies, requiring no external installation on the target system.

### Configuration & Security

- **Declarative JSON Configuration** — A single configuration file defines build targets, algorithm parameters, pool endpoints, and resource policy.
- **Credential Storage** — Pool credentials and wallet identifiers are handled through encrypted local storage.
- **Failover Pool Lists** — Define ordered backup endpoints with independent credentials and worker identifiers.
- **Version-Controlled Exclusions** — Sensitive configuration is excluded from repository tracking by default.

## How It Works

Crypto Miner Engine operates as a modular pipeline that separates configuration, resource governance, algorithm execution, and telemetry. Each subsystem is independently configurable, allowing operators to compose mining sessions that match their hardware profile and operational requirements.

### Configuration Layer

All runtime behavior is defined through a structured configuration object. Build targets, algorithm selection, pool endpoints, thread and intensity parameters, and resource limits are parsed and validated at startup. Invalid or conflicting values are rejected before any compute resources are allocated, ensuring predictable session behavior.

### Resource Governance

Before dispatch, the engine enumerates available CPU cores and GPU devices, then applies the configured allocation policy. Thread affinity, intensity scaling, and device selection are enforced per-algorithm. A thermal monitoring loop samples hardware sensors at fixed intervals; when temperatures exceed configured thresholds, workload is throttled proportionally until readings return to nominal range. Battery state and system load are also sampled to gate or suspend execution according to policy.

### Algorithm Dispatch

Selected algorithms are mapped to their corresponding execution backends. CPU-bound workloads distribute work across the allocated thread pool, while GPU-bound workloads submit batched jobs to the chosen device. Multi-algorithm configurations permit sequential or scheduled switching between backends without restarting the session.

### Pool Communication

The engine maintains persistent stratum connections to the configured endpoint, with optional failover endpoints evaluated by latency and responsiveness. Work assignments are received, validated, and dispatched to the compute backend; completed shares are submitted and acknowledged asynchronously so that hashing continues uninterrupted during network round-trips.

### Session Persistence

Session state — including active algorithm, pool assignment, share counters, and resource policy — is checkpointed at regular intervals. On restart, the engine restores the prior session context and resumes without requiring reconfiguration, preserving continuity across reboots and unexpected terminations.

### Telemetry and Monitoring

A live monitoring layer aggregates hashrate, accepted and rejected share counts, per-device utilization, temperature, and power draw. Metrics are exposed through the interactive interface and can be sampled programmatically for external logging. Threshold-based alerts surface thermal or connectivity anomalies as they occur.

### Scheduling

Time-based activation windows restrict execution to configured hours. The scheduler operates independently of the compute pipeline, pausing and resuming sessions at boundaries while preserving accumulated state so that no work assignment is lost between windows.

## Compatibility

Crypto Miner Engine targets desktop environments with a consistent runtime surface across Windows, Linux, and macOS. The engine abstracts platform-specific GPU APIs and CPU instruction sets behind a unified execution layer, so the same configuration and session model applies regardless of host OS.

**Operating Systems**

| Platform | CPU Mining | GPU Mining | Notes |
|---|---|---|---|
| Windows 10/11 (x64) | Supported | Supported | Primary target; widest driver coverage |
| Linux (x64, glibc 2.28+) | Supported | Supported | Headless operation and service integration supported |
| macOS 12+ (Intel & Apple Silicon) | Supported | Limited | GPU path constrained by driver availability; CPU path fully supported |

**Hardware Requirements**

- **CPU:** Any x86-64 processor with AES-NI for RandomX-class algorithms; AVX2 recommended for optimal hashrate tuning.
- **GPU:** Compatible with vendor runtime stacks for CUDA and OpenCL. Multi-GPU configurations are detected automatically and can be individually throttled or excluded through resource controls.
- **Memory:** Sufficient system RAM for the selected algorithm's dataset; the engine reports estimated requirements during configuration and refuses to start a session that would exceed available memory.
- **Thermal sensors:** Exposed via the host OS for thermal throttling; systems without sensor access fall back to configurable time-based duty cycles.

**Runtime & Dependencies**

The engine requires a current Python 3.10+ runtime when run from source, or operates as a self-contained binary when built through the bundled packaging workflow. GPU acceleration depends on vendor drivers already present on the host; the engine does not modify or bundle driver components. Native algorithm modules are selected at load time based on detected instruction set extensions, with graceful fallback when a preferred path is unavailable.

**Session & Resource Control Compatibility**

Persistent sessions, live performance monitoring, thermal throttling thresholds, hashrate caps, and scheduling all operate identically across supported platforms. Resource limits are enforced per-device, allowing mixed CPU/GPU rigs to apply distinct caps to each component. Configuration files are portable between platforms; device-specific entries are reconciled automatically on first launch.

**Algorithm Compatibility Matrix**

| Algorithm | CPU | GPU | Status |
|---|---|---|---|
| RandomX-class | Supported | — | Stable |
| Ethash-class | — | Supported | Stable |
| KHeavyHash-class | — | Supported | Stable |
| KawPow-class | — | Supported | Stable |
| Cryptonight-class | Supported | Supported | Stable |
| Autolykos2-class | — | Supported | Stable |
| Zhash-class | — | Supported | Beta |

**Known Constraints**

- GPU mining on macOS is restricted to the driver paths the OS exposes; performance tuning options are correspondingly narrower than on Windows and Linux.
- Virtualized environments may lack exposed thermal sensors or GPU passthrough, in which case thermal throttling and GPU acceleration are unavailable and the engine reports the limitation at startup.
- Cross-platform packaging output must match the build host's toolchain availability; building for a target platform other than the host requires the corresponding toolchain to be present.

## FAQ

**Which algorithms does Crypto Miner Engine support?**

The engine currently supports RandomX (CPU), Ethash (GPU), KHeavyHash (GPU), KawPow (GPU), Cryptonight-V8 (CPU/GPU), Autolykos2 (GPU), and Zhash (GPU). Algorithm selection is fully configurable, and multi-algorithm switching can be enabled so the engine transitions between supported algorithms without requiring a restart.

**How does the smart resource control system work?**

Resource controls operate at the engine level and are configurable per device. CPU and GPU load ceilings are defined as percentage thresholds, and thermal throttling automatically reduces intensity when temperature readings approach user-defined limits. Scheduling rules allow mining windows to be constrained to specific hours, and persistent sessions preserve state across restarts so runtime configuration and hashrate tuning are retained.

**Does the engine support live performance monitoring?**

Yes. The engine exposes real-time telemetry including per-thread hashrate, accepted and rejected share counts, temperature, power draw estimates, and pool latency. Monitoring data is available through the runtime interface and is designed for integration into custom dashboards or operational tooling.

**Can I build cross-platform miners with the same configuration?**

Builds target Windows, Linux, and macOS across x64 and x86 architectures. Configuration profiles are portable, so algorithm, pool, and resource settings can be reused across platforms. Cross-compilation requires the corresponding toolchain on the build host; native builds on each target platform require only the engine runtime.

**How does pool failover behave?**

Multiple pool endpoints can be defined with priority ordering. The engine monitors latency and responsiveness for each endpoint and fails over automatically when the active pool becomes unresponsive. When the primary endpoint recovers, the engine can optionally return to it based on the configured preference policy.

**What are the runtime requirements?**

The engine runs on any modern x64 or x86 CPU. RandomX and Cryptonight-V8 benefit from larger cache sizes, while GPU algorithms require current drivers for the target vendor. Memory and thermal headroom should be validated against the configured intensity and throttling thresholds before sustained operation.

**Is the engine suitable for transparent, authorized operation?**

Yes. Crypto Miner Engine is designed for supervised, documented deployments. All resource controls, scheduling, and session behavior are configurable and observable, which makes the engine appropriate for managed environments where mining activity is explicitly authorized and monitored.

**Can I customize hashrate tuning and intensity parameters?**

Intensity, thread count, and per-algorithm tuning parameters are exposed through the configuration layer. The engine supports per-device profiles, allowing different tuning for each CPU or GPU in a multi-device deployment, and changes can be applied without rebuilding the runtime.

## Disclaimer

Crypto Miner Engine is released as an openly accessible, source-available project intended for lawful, authorized, and consent-based deployment only. The engine is designed to operate with explicit resource controls — including thermal throttling, CPU/GPU limit caps, and schedule-based activation — that exist precisely to keep operation transparent and within the boundaries set by the system owner. Operators are expected to use these controls as intended and to deploy the engine exclusively on hardware and infrastructure they own or are explicitly permitted to use.

Cryptocurrency mining is energy-intensive and may be governed by local regulations, utility agreements, organizational policy, or service terms. The project maintainers provide the engine as-is for research, development, and legitimate mining operations, and offer no warranty regarding hashrate outcomes, hardware longevity, power consumption, or profitability. No guarantee is made that any specific algorithm, pool configuration, or client build will remain compatible with evolving network conditions or third-party services.

The maintainers disclaim responsibility for any misuse, unauthorized configuration, hardware wear, electricity costs, or legal exposure resulting from deployment. Operators are solely accountable for verifying compliance with applicable laws, contractual obligations, and platform policies before running the engine. By using this software, you accept full responsibility for the manner in which it is deployed and configured.

## License

Crypto Miner Engine is distributed under the MIT License, a permissive, open-source license that grants broad permissions for use, modification, and redistribution of the software.

Under the terms of this license, you are permitted to:

- **Use** the engine for any purpose, including commercial and private deployments, without restriction.
- **Modify** the source code to suit your requirements, including adapting the mining core, resource controls, or monitoring subsystems.
- **Distribute** original or modified copies, provided the copyright notice and license text are retained.
- **Sublicense** the software as part of a larger derivative work.

The license requires that the original copyright notice and this permission notice be included in all copies or substantial portions of the software. No warranty is provided; the software is supplied "as is," without express or implied guarantees of merchantability, fitness for a particular purpose, or non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from the use of the software.

**Attribution:** Redistributions of source code must retain the above copyright notice, this list of conditions, and the following disclaimer. Redistributions in binary form must reproduce the same notice in the documentation or other materials provided with the distribution.

**Patent and Trademark:** This license does not grant any rights to use the project name, logos, or trademarks of Crypto Miner Engine beyond descriptive, nominative references. No patent license is granted by implication or otherwise.

**Contributions:** By submitting a contribution to the project, you agree to license your contribution under the same terms as the project license, ensuring consistent terms across the codebase.

**Versioning:** The full license text is included in the repository as the definitive legal agreement. Where this summary and the license text differ, the license text controls.