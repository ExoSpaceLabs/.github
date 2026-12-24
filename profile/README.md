# ExoSpaceLabs

![ExoSpaceLabs Logo](../imgs/ExoSpaceLabs-Logo.png)

**Expanding with Space**

ExoSpaceLabs develops open-source engineering infrastructure for spacecraft communications, embedded avionics, real-time execution, simulation, FPGA integration, and mission observability. The portfolio emphasizes standards-based interfaces, explicit ownership boundaries, reproducible builds, representative hardware validation, and reusable contracts that can move from desktop simulation to embedded targets.

## Project Portfolio

| Project | Lifecycle / current baseline | Engineering state (2026-12-24) |
| --- | --- | --- |
| **[CCSDSPack](https://github.com/ExoSpaceLabs/CCSDSPack)**<br><img src="https://raw.githubusercontent.com/ExoSpaceLabs/CCSDSPack/main/docs/imgs/Logo.png" alt="CCSDSPack logo" height="64"> | **Released v2.2.0** | Published 2026-12-12 with C11/C++17 protocol-boundary consolidation and incremental stream reception. Pi 5 arm64 and STM32H755 physical acceptance PASS. Post-release validation/compliance proposals are being triaged for a possible v2.2.1, not established release failures. |
| **[HardRT](https://github.com/ExoSpaceLabs/hardrt)**<br><img src="https://raw.githubusercontent.com/ExoSpaceLabs/hardrt/main/docs/images/HardRT_logo.png" alt="HardRT logo" height="84"> | **Released 0.7.0** | Published 2026-12-20 after full STM32H755 CM7 qualification: **16/16 functional, 56/56 benchmark PASS**. Bounded timeout-queue operations and deeper timing instrumentation; future v0.8 work remains distinct from this accepted baseline. |
| **[SpWKit](https://github.com/ExoSpaceLabs/spwkit)**<br><img src="https://raw.githubusercontent.com/ExoSpaceLabs/spwkit/main/img/SpWKit_logo.png" alt="SpWKit logo" height="48"> | **Released v0.7.0; v0.8 in development** | Portable C11 SpaceWire-facing software stack, simulation, UDP, Linux virtual devices, DRIVER contract. Physical PC↔Pi↔STM32 RAW-Ethernet functionality PASS. End-to-end throughput attribution, STM32 RX burst sensitivity and ECSS node management/MIB applicability remain pre-v0.8 gates, not qualified native SpaceWire electrical links. |
| **[EXN](https://github.com/ExoSpaceLabs/exn)**<br><img src="https://raw.githubusercontent.com/ExoSpaceLabs/exn/main/docs/images/exn_logo_transparent.png" alt="EXN logo" height="76"> | **P0 ICD approved; no system release** | Central PUS-C architecture, generated interface model and P0 runtime/verification/HK definitions promoted to main on 2026-12-10. Main/develop aligned at this audit. Actual Ground → PI-COMMS → STM32 OBC hardware implementation remains the next acceptance gate. |
| **[EXN-GS](https://github.com/ExoSpaceLabs/exn-gs)**<br><img src="https://raw.githubusercontent.com/ExoSpaceLabs/exn/main/docs/images/exn_logo_transparent.png" alt="EXN logo" height="76"> | **Active HIL baseline; no release** | Host C++17 transport daemon, CLI, FTXUI and simulator exist. Must adopt the promoted P0 central ICD and demonstrate the real Pi/OBC end-to-end loop before claiming system acceptance. |
| **[WorldSat Monitor](https://github.com/ExoSpaceLabs/world-sat-monitor)**<br><img src="https://raw.githubusercontent.com/ExoSpaceLabs/world-sat-monitor/main/frontend/public/favicon.svg" alt="WorldSat Monitor logo" height="68"> | **Documented v1.1.0 baseline; active development** | Self-hosted 3D satellite/constellation platform. Develop now includes ground-station visibility/contacts and ESTRACK/SatNOGS catalogue plus dedicated Analysis and shared UTC cursor. Backend contact timeline PR #80 and browser qualification remain open; **not a published v1.2 release**. |

Private EXN implementation and SpWKit FPGA companion repositories are tracked separately in [Project Status](../docs/PROJECTSTATUS.md); their design/bring-up progress is not represented as a public software release.

## Current Engineering Position

**Released and hardware-accepted foundations**

```text
CCSDSPack v2.2.0  [GitHub Release 2026-12-12] [Pi 5 + STM32H755 PASS]
HardRT 0.7.0      [GitHub Release 2026-12-20] [H755 16/16 + 56/56 PASS]
SpWKit v0.7.0     [GitHub Release 2026-09-21] [physical RAW-Ethernet functional PASS]
```

**Active engineering and release priorities**

```text
P0  SpWKit v0.8         transport performance + ECSS/MIB/API readiness
P0  HardRT             0.7 publication complete; scope v0.8 timing/PI work
P0  EXN definitions    P0 ICD promoted; maintain central consistency
P1  EXN implementation Ground ↔ Pi Antenna ↔ STM32 OBC integration/HIL
P1  WorldSat Monitor   AN-03 contact prediction + browser acceptance; v1.2 gate
P2  FPGA tracks        private KV260/SpaceWire RTL and optional EXN FPGA node
```

**Qualification boundaries:** validated STM32/RAW Ethernet tests are not physical SpaceWire electrical HIL; published kernel benchmarks are not universal WCET or schedulability certification; merged development work is not automatically a tagged release.

The current versions, active pull requests, qualification evidence and all organization repositories are recorded in **[Project Status](../docs/PROJECTSTATUS.md)**.

## Engineering Focus

- **Space communications:** CCSDS Space Packets, ECSS PUS-C, SpaceWire transport, protocol validation, routing, and interoperability contracts.
- **Embedded and real-time systems:** STM32/Cortex-M software, deterministic scheduling, bounded synchronization, DMA/cache ownership, and hardware qualification.
- **FPGA and hardware integration:** project-owned RTL and implementation-specific hardware kept behind reusable software-facing provider contracts.
- **Simulation and HIL:** host simulation, virtual/distributed links, device emulation, fault injection, and staged physical integration.
- **Standards and assurance:** scoped ECSS conformance, requirements-to-test traceability, compatibility discipline, and reproducible qualification evidence.
- **Performance characterization:** measurement before optimization, with software, provider/controller, and physical-link effects kept distinct.
- **Mission observability:** satellite tracking, propagation, provider/source health, state persistence, and operational visualization.
- **Release engineering:** version-driven publication, multi-platform CI, external-consumer validation, hardware evidence, and deterministic regeneration of qualification diagnostics.

Detailed lifecycle and development state is maintained in **[Project Status](../docs/PROJECTSTATUS.md)**.

## Engineering Principles

Projects are expected to have a defined scope, documented interfaces, automated validation, explicit versioning/compatibility policy, and a credible route to representative hardware. EXN owns mission-visible component interfaces; implementation-internal contracts remain with the component that owns them. Public APIs should expose implementation-independent contracts, and claims should follow evidence.

## Contributing

Issues and pull requests are welcome where a repository is open for contribution. Use each repository's documentation and issue tracker for project-specific requirements, compatibility constraints, and current priorities.

## Contact

- **GitHub:** [ExoSpaceLabs](https://github.com/ExoSpaceLabs)
- **Discussions:** [GitHub Discussions](https://github.com/orgs/ExoSpaceLabs/discussions)
- **Email:** exospacelabs@gmail.com

Repository-level license files are authoritative for each project.
