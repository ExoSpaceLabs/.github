# ExoSpaceLabs Project Status

[Organization profile](../profile/README.md)

**Snapshot:** 2026-12-24 (GitHub repository, release and issue audit).

This is the organization-wide **status and version inventory**, not an instruction to bump any software package. A **published GitHub Release**, a **documented application baseline**, an **unreleased development branch** and **physical qualification** are deliberately separate states.

## Portfolio Status

| Repository | Latest public baseline | Current state | Next gate |
| --- | --- | --- | --- |
| [CCSDSPack](https://github.com/ExoSpaceLabs/CCSDSPack) | **v2.2.0 GitHub Release** (2026-12-12) | Published; Pi 5 and STM32H755 qualified. Three post-release compliance/validation issues under investigation. | Reproduce and disposition [#259–261](https://github.com/ExoSpaceLabs/CCSDSPack/issues); approve any v2.2.1 scope separately. |
| [HardRT](https://github.com/ExoSpaceLabs/hardrt) | **0.7.0 GitHub Release** (2026-12-20) | Published; full H755 campaign PASS, 16/16 functional and 56/56 benchmark. | v0.8 planning; optional simultaneous mutex-expiry optimization and broader timing bounds, not retroactive 0.7 release blockers. |
| [SpWKit](https://github.com/ExoSpaceLabs/spwkit) | **v0.7.0 GitHub Release** (2026-09-21) | Release stable; v0.8 development open, physical RAW Ethernet functionally PASS; throughput diagnosis, burst sensitivity and ECSS scope remain unresolved. | Close v0.8 [performance](https://github.com/ExoSpaceLabs/spwkit/issues/266) and [standards-applicability](https://github.com/ExoSpaceLabs/spwkit/issues/271) gates before freeze. |
| [EXN](https://github.com/ExoSpaceLabs/exn) | **No system release** | Approved central P0 PUS-C architecture and generated interface baseline promoted to main 2026-12-10; main/develop heads match at audit. | Protect baseline, address only demonstrated ICD ambiguities, and execute [P0 implementation handoff](https://github.com/ExoSpaceLabs/exn/issues/19). |
| [EXN-GS](https://github.com/ExoSpaceLabs/exn-gs) | **No published release** | Ground daemon, CLI, FTXUI and simulator baseline present; central P0 adoption and physical Pi/OBC conformance still open. | [Adopt approved P0 ICD](https://github.com/ExoSpaceLabs/exn-gs/issues/8) and perform [real HIL acceptance](https://github.com/ExoSpaceLabs/exn-gs/issues/9). |
| [WorldSat Monitor](https://github.com/ExoSpaceLabs/world-sat-monitor) | **v1.1.0 documented application baseline** (no GitHub Release entry found) | Active development beyond main: ground-station manager, ESTRACK/SatNOGS catalogue, visibility/contact rendering and dedicated Analysis workspace with shared UTC cursor merged to develop; backend contact timeline PR open. | [AN-03 contact prediction](https://github.com/ExoSpaceLabs/world-sat-monitor/pull/80), browser/WebGL qualification and distinct v1.2 release gate. |
| [EXN Pi / exn-pi-cam](https://github.com/ExoSpaceLabs/exn-pi-cam) *(private)* | **No release** | Component boundaries documented; PI-COMMS/exn-linkd P0 implementation outstanding. | Implement Wi-Fi/TCP → supervised UART/COBS/PUS-C gateway. |
| [EXN OBC / exn-mcu-rtos](https://github.com/ExoSpaceLabs/exn-mcu-rtos) *(private)* | **No release** | Design defined; [P0 CM7 bootstrap PR #17](https://github.com/ExoSpaceLabs/exn-mcu-rtos/pull/17) open, no accepted complete P0 Ground loop. | CM7 firmware/bootstrap, UART/COBS, released CCSDSPack C11, verification/HK; physical P0 acceptance. |
| [EXN FPGA AI](https://github.com/ExoSpaceLabs/exn-fpga-ai) *(private)* | **No release** | Design placeholder; processing endpoint/USB/Ethernet/PS-PL implementations pending. | Defer optional FPGA control and Service 220 data plane until P0 control loop. |
| [SpWKit FPGA](https://github.com/ExoSpaceLabs/spwkit-fpga) *(private)* | **No release** | KV260/Vivado and VHDL blink bring-up work; Rev-A LVDS adapter DRC-clean; real SpaceWire RTL/physical HIL not completed. | GPIO proof, LVDS path, owned SpaceWire RTL and driver integration. |
| [.github](https://github.com/ExoSpaceLabs/.github), [.github-private](https://github.com/ExoSpaceLabs/.github-private) | **N/A** | Organization profile, public status and internal portfolio documentation; not independently versioned software. | Maintain an evidence-based, consistent inventory. |

**Version authority:** GitHub Releases for CCSDSPack, HardRT and SpWKit; the current repository README for WorldSat's v1.1.0 application baseline. Do not equate release candidates, issue names or commits on `develop` with published releases. An absence of a GitHub Release does not establish that no tags or artifacts exist.

## Release and Qualification Evidence

### CCSDSPack — v2.2.0 published

- **Released 2026-12-12:** [v2.2.0](https://github.com/ExoSpaceLabs/CCSDSPack/releases/tag/v2.2.0), replacing v2.1.0 as the latest stable baseline.
- Authoritative C11 packet/wire validation with C++17 ownership facade; incremental C11 stream reception, consolidated split/contiguous parsing, transactional paths, bounded CUC and installed-package documentation.
- Frozen replacement candidate `58826e2b8e750e238eb77dfd33536551a2d8d762`: Pi 5 native arm64 C11 **3/3**, C++ **190/190**, installed-package/CLI qualification PASS; STM32H755 CM7 **eight sections / target PASS**. Linux, Windows and robustness CI accepted; timing tradeoffs recorded rather than hidden.
- [#259](https://github.com/ExoSpaceLabs/CCSDSPack/issues/259) possible missing secondary-header bytes validation, [#260](https://github.com/ExoSpaceLabs/CCSDSPack/issues/260) optional strict ECSS PUS packet mode and [#261](https://github.com/ExoSpaceLabs/CCSDSPack/issues/261) mission-level compliance clarification are **post-release candidates**, not established v2.2.0 release failures.

### HardRT — 0.7.0 published

- **Released 2026-12-20:** [0.7.0](https://github.com/ExoSpaceLabs/hardrt/releases/tag/0.7.0); historical 0.6.0 qualification remains valid for that earlier version.
- Optimized private timed-IPC cancellation to O(1) queue traversal (insertion remains O(N)); expanded Cortex-M BASEPRI/scheduler/IPC diagnostic and boundedness evidence.
- **Frozen qualification source:** `d8010f96c5d325dc2f8660de71fae3dfbfed9d8d`, STM32H755 CM7, **16/16 functional**, **56/56 mandatory benchmark**, board probe and Overall PASS, with zero failed/skipped. Extra development-only timing diagnostics are not mandatory release metrics.
- **Scope:** reproducible configuration-specific evidence, *not* a universal WCET or schedulability guarantee. The intentionally adverse 32-waiter mutex-expiry measurement remains a v0.8 optimization candidate [#123](https://github.com/ExoSpaceLabs/hardrt/issues/123); test-task and clock constraints matter.

### SpWKit — v0.7.0 stable; v0.8 not released

- **Published:** [v0.7.0](https://github.com/ExoSpaceLabs/spwkit/releases/tag/v0.7.0). Public C11 backend/DRIVER contract, simulation, UDP, Linux DEVICE/VSPD, scoped ECSS-E-ST-50-12C software evidence and physical STM32 DMA/cache boundary are established.
- Functional PC↔Pi 5, PC↔STM32H755 and Pi↔STM32H755 RAW Ethernet campaigns **PASS**, but this does not prove native SpaceWire electrical/FPGA interoperability or stable throughput.
- [#266](https://github.com/ExoSpaceLabs/spwkit/issues/266) ACK/retry and host/clock performance attribution, [#264](https://github.com/ExoSpaceLabs/spwkit/issues/264) reproducible end-to-end performance campaign, and [PR #269](https://github.com/ExoSpaceLabs/spwkit/pull/269) burst sensitivity remain open.
- [PR #270](https://github.com/ExoSpaceLabs/spwkit/pull/270) and [#271/#272](https://github.com/ExoSpaceLabs/spwkit/issues/271) assess ECSS E-ST-40/Q-ST-80 applicability and missing node management/MIB scope before ABI freeze. Positive compliance claims must stay confined to tested applicability rows.
- **Do not call v0.8 released** or confuse the separate private SpWKit-FPGA RTL work with the public software release gate.

## EXN — approved P0 definitions; implementation still pending

EXN is the **single authority** for mission-visible logical component-to-component contracts, including co-located Pi services; internals of CM7↔CM4, Linux processes, PS↔PL and Ground daemon/UI remain owned by their implementation repositories.

The approved P0 baseline was promoted via [EXN PR #26](https://github.com/ExoSpaceLabs/exn/pull/26) on **2026-12-10**; the central reference commit used for downstream pinning is `96e8cf2e4b1696488e259adc81a2bee379ec66b7`. EXN `main` and `develop` heads matched when checked on 2026-12-24. The generated P0 interface artifacts, routing/cached HK, verification, time and event policies are the implementation reference. A frozen definition does **not** imply that the corresponding physical service has been built.

```text
Ground / EXN-GS
      ↕ Wi-Fi / TCP
Pi 5: PI-COMMS / Antenna ↔ supervised exn-linkd
      ↕ 3.3 V UART / COBS / CCSDS PUS-C
STM32H755 CM7: OBC / HardRT / DAS / CCSDSPack
```

**P0 excludes mandatory camera, KV260, FPGA, CN13 USB and direct Pi–FPGA Ethernet.** An uninstalled optional endpoint is not a failed endpoint. Ground access always routes via Antenna even though the TC logical source remains Ground.

Current execution gaps: [OBC CM7 bootstrap PR #17](https://github.com/ExoSpaceLabs/exn-mcu-rtos/pull/17), [OBC P0 integration #13](https://github.com/ExoSpaceLabs/exn-mcu-rtos/issues/13), [Pi Antenna #3](https://github.com/ExoSpaceLabs/exn-pi-cam/issues/3), and [Ground adoption/HIL #8–9](https://github.com/ExoSpaceLabs/exn-gs/issues/8). The FPGA processing endpoint and Pi/FPGA object-plane are later independent gates, not P0 release blockers.

## WorldSat Monitor — active feature development, not new release

- Repository README still states **v1.1.0**. GitHub Releases API returned no release entries at this audit; do not treat merged `develop` features as v1.2 publication.
- Ground-station CRUD, spherical visibility/contact volumes, Earth occlusion, custom/ESTRACK/SatNOGS catalogue import and state persistence advanced through the December GS/GS-CAT merges.
- Dedicated Analysis workspace [#74](https://github.com/ExoSpaceLabs/world-sat-monitor/pull/74) and shared UTC time cursor/resizable globe [#79](https://github.com/ExoSpaceLabs/world-sat-monitor/pull/79) merged by **2026-12-21**. [AN-03 #80](https://github.com/ExoSpaceLabs/world-sat-monitor/pull/80) geometric backend contact prediction remains **open**.
- Browser/WebGL end-to-end CI [#39](https://github.com/ExoSpaceLabs/world-sat-monitor/issues/39), v1.2 acceptance [#45](https://github.com/ExoSpaceLabs/world-sat-monitor/issues/45), later contact/network/AOI roadmaps [#47–49](https://github.com/ExoSpaceLabs/world-sat-monitor/issues/47) remain separate qualification/development tracks. Serverless Sites [PR #41](https://github.com/ExoSpaceLabs/world-sat-monitor/pull/41) was merged; the October snapshot's claim that it was still open is obsolete.

## SpWKit FPGA and other hardware-dependent development

- **SpWKit FPGA:** proprietary KV260/SpaceWire implementation; LVDS Rev-A adapter design DRC pass and basic VHDL/JTAG procedures are not equivalent to FPGA loopback or physical SpaceWire link acceptance. [Bring-up #6](https://github.com/ExoSpaceLabs/spwkit-fpga/issues/6) remains open.
- **EXN FPGA AI:** KV260 processing endpoint, PS USB host control, Pi direct Ethernet objects, hardware HK and PL processing are still implementation tasks after the P0 OBC/Ground loop.
- **EXN-GS:** software HIL baseline exists, but do not claim real P0 hardware acceptance before the actual Antenna/OBC path passes.
- **EXN Pi/OBC:** documents are ahead of production code; P0 implementation remains the next real integration milestone.
- **DAS:** maintained at [Inczert/device-abstraction-stack](https://github.com/Inczert/device-abstraction-stack), *outside the ExoSpaceLabs GitHub organization*. Its separately released v0.1.0 package is a dependency; it is not counted as an ExoSpaceLabs organization repository.

## Open Pull Requests at the Audit

- SpWKit: [performance #265](https://github.com/ExoSpaceLabs/spwkit/pull/265), [STM32 burst #269](https://github.com/ExoSpaceLabs/spwkit/pull/269), [ECSS applicability #270](https://github.com/ExoSpaceLabs/spwkit/pull/270).
- EXN OBC: [CM7 P0 bootstrap #17](https://github.com/ExoSpaceLabs/exn-mcu-rtos/pull/17).
- WorldSat Monitor: [AN-03 prediction #80](https://github.com/ExoSpaceLabs/world-sat-monitor/pull/80).

No other organization PRs were reported open by GitHub at the time of this audit. **Open issues are not proof that a feature is missing**, and merged features are not automatically releases.

## Approved Execution Priorities (release-first)

1. **P0 — SpWKit v0.8:** close performance/ACK attribution and ECSS/MIB/API applicability decisions; freeze exact candidate; repeat affected software and real-hardware acceptance; then publish after CI. Do not expand scope without a release-impact rationale.
2. **P0 — HardRT:** **0.7.0 is already released and physically accepted**. Close publication bookkeeping if any is outstanding; define *bounded* v0.8 scope rather than reopening 0.7 qualification.
3. **P0 — EXN definitions:** preserve the promoted P0 central ICD; resolve only concrete interoperability defects through central change control; keep downstream artifacts pinned and consistent.
4. **P1 — EXN Ground↔Antenna↔OBC:** implement and accept the first real vertical slice against the frozen ICD.
5. **P1/P2 — WorldSat Monitor:** finish AN-03/browser qualification and perform the distinct v1.2 release gate.
6. **P2 — FPGA tracks:** continue KV260/SpWKit LVDS/RTL qualification and EXN FPGA implementation independently of the P0 control-plane gate.
7. **Maintenance — CCSDSPack:** published v2.2.0 remains stable while post-release findings are reproduced and triaged.

**Release discipline:** hardware qualification ≠ system integration qualification; software/ECSS scope claims ≠ full physical SpaceWire compliance; `develop` ≠ published version; a passed targeted test ≠ full unfiltered release campaign.
