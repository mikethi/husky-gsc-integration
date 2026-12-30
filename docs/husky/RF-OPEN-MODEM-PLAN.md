# Husky RF and open-modem research plan

**Device:** Google Pixel 8 Pro (`husky`)
**SoC:** Tensor G3 (`zuma`)
**Document status:** Research baseline; not a claim of a complete open RF stack
**Last updated:** 2026-12-29

## 1. Purpose and scope

This document separates three related but distinct work areas:

1. **Modem control and protocol:** booting the communications processor (CP), IPC, SIM state, registration, packet data, SMS and calls.
2. **RF operation:** radio bands, RF front-end control, transmit/receive paths, antenna configuration, power control, calibration and regulatory constraints.
3. **Open integration:** replacing or documenting proprietary host-side dependencies where technically and legally possible, while retaining the vendor firmware and calibration components that are not open.

"Open modem" in this plan means an open, inspectable host-side software integration. It does not imply that the modem firmware, RF calibration, cryptographic material or proprietary vendor interfaces are open-source.

## 2. Evidence rules

Use these labels in future entries:

- **[V] Verified:** directly observed on the identified device/build, or established by an exact source-code reference.
- **[S] Source:** established in source code or a published technical document, but not necessarily exercised on this phone.
- **[I] Inference:** plausible interpretation that still needs evidence.
- **[U] Unknown:** not established.
- **[X] Not tested:** an explicit test gap.

Every hardware result should record the device codename, kernel/build identity, date, test conditions, evidence location and whether it came from the user's phone or another contributor's device.

Do not convert a source-code symbol, generic string match or unrelated SoC reference into a verified hardware capability.

## 3. Current Husky baseline

### 3.1 Device and software identity

- [V] Device codename: `husky`.
- [V] SoC family: Google Tensor G3 / `zuma`.
- [V] The reported baseband build string in the collected device baseline begins `g5300i`.
- [V] The device uses UFS storage at `13200000.ufs`.
- [V] The user's recent device baseline reported Android 16, slot B, and a locked verified-boot state at the time that baseline was collected.

These details identify the test platform; they do not establish the RF front-end design or the modem's complete hardware revision.

### 3.2 Existing public Husky modem work

The public Omamobile Husky notes describe a modem bring-up performed on a contributor's Pixel 8 Pro using local test kernel and userspace builds.

The notes report:

- [S] A PCIe modem path, with `pcie_0`, its PHY, modem and CPIF device-tree nodes in the test configuration.
- [S] Shared memory mapped uncached for the CP boot path.
- [S] A `cpif.ko` test driver with additional logging and a link-pinning test control.
- [S] Google's `cbd` and `rfsd` launched from a vendor chroot; Android `rild` was not used in that test.
- [V, upstream contributor's test] LTE registration and packet data were demonstrated on that test stack.
- [V, upstream contributor's test] SMS worked using a non-IMS request.
- [V, upstream contributor's test] VoLTE call attempts were made, but call setup and audio remained unreliable.
- [X] Emergency calls, eSIM, 2G calls, suspend with the modem online, automatic boot-time start and validation on a published kernel were listed as untested.

**Attribution:** these results are from the public upstream Husky notes and must not be represented as measurements from this repository owner's device.

Reference:
https://github.com/omamobile/omamobile/blob/main/device/husky/NOTES.md

Relevant upstream discussion:
https://github.com/omamobile/omamobile/issues/867

## 4. RF subsystem: knowns and unknowns

The available U-Boot source-inspection output is not sufficient to establish a Husky RF implementation.

The scan found generic modem-related references, including:

- `xyzModem` and YMODEM transfer support;
- modem-related symbols for unrelated Exynos generations;
- Qualcomm modem definitions and unrelated board configuration;
- a Husky UFS host comment.

These are search hits, not evidence of a Husky RF driver, modem transport, RF calibration path or radio-control implementation.

### 4.1 RF facts still requiring primary evidence

| Area | Status | Evidence needed |
|---|---|---|
| Modem-to-AP transport | [S] | Husky device tree, PCIe/CPIF driver and live enumeration |
| RF transceiver identity | [U] | Board documentation, vendor source or hardware identification |
| RF front-end modules | [U] | Schematics, board data or verified device-tree bindings |
| Antenna topology | [U] | Board documentation or reliable hardware evidence |
| TX power control | [U] | Modem protocol and vendor interface documentation |
| RX path and diversity | [U] | Modem/RF documentation and measured behavior |
| Supported bands | [U] | Authoritative modem capability data for the exact device |
| RF calibration ownership | [U] | Partition map and vendor documentation; do not publish calibration contents |
| Regulatory constraints | [U] | Applicable certification and regulatory documentation |
| GNSS coexistence | [U] | Shared RF/antenna documentation and controlled tests |

Do not infer supported bands, transmit power, antenna routing or RF calibration format from the baseband version string alone.

## 5. Open-modem architecture to investigate

The intended architecture is a documented Linux host-side stack with explicit boundaries:

1. **Hardware description:** device-tree nodes, clocks, resets, regulators, PCIe PHY and interrupt routing.
2. **Transport:** PCIe link, CPIF, shared-memory windows and required coherency attributes.
3. **CP lifecycle:** power sequencing, authentication/firmware handoff and boot-to-online state.
4. **IPC:** the exact transport and message framing used by the modem's host interface.
5. **Radio interface:** SIM, registration, network selection, signal reporting, data sessions, SMS and calls.
6. **Userspace policy:** service lifecycle, permissions, recovery, logging and thermal policy.
7. **Vendor boundary:** firmware, proprietary services and private calibration data, with provenance recorded but private payloads excluded.

For each boundary, record the exact source file, symbol, binding, protocol document or runtime observation. Do not invent a transport or substitute a generic modem interface without proving that the device implements it.

## 6. Safety and privacy boundary

The following must never be committed to a public repository, issue, pull request or shared log:

- IMEI, serial numbers, IMSI, ICCID, phone numbers or subscriber identifiers;
- raw EFS, modem NV, `persist`, `modem_userdata`, `devinfo` or other calibration/identity partition contents;
- private radio calibration blobs or extracted proprietary firmware;
- SIM PINs, PUKs, credentials, authentication material or private keys;
- raw captures that may contain any of the above.

Keep radio partition backups private and local. Publish only sanitized metadata, hashes where appropriate, and conclusions that do not expose device identity or calibration content.

Do not write modem, radio, EFS, NV or calibration partitions as part of this research plan. Any hardware-changing experiment requires a separately reviewed, explicit runbook and human approval.

## 7. Work plan

### RF-1: Establish the hardware inventory

- [ ] Identify the modem and RF-related devices from authoritative source and device-tree evidence.
- [ ] Map the PCIe/CPIF path and relevant power, clock, reset and interrupt dependencies.
- [ ] Identify the RF front-end components from trustworthy board documentation.
- [ ] Record which facts are shared across `husky`, `shiba` and `akita`, and which are board-specific.

**Pass:** each claimed component has an exact source or hardware reference. No inference is presented as a measured fact.

### RF-2: Establish the modem host interface

- [ ] Trace CP boot and online-state transitions.
- [ ] Document shared-memory regions, ownership, coherency and bounds from source.
- [ ] Trace IPC message paths from kernel to userspace.
- [ ] Identify proprietary dependencies and their exact interfaces.
- [ ] Document failure and recovery behavior without changing persistent modem state.

**Pass:** the host-side control path is documented end to end, with evidence for every boundary.

### RF-3: Separate open code from vendor dependencies

- [ ] Inventory kernel drivers and userspace components.
- [ ] Record source availability and license for each component.
- [ ] Identify which vendor firmware is required and where it is sourced.
- [ ] Keep proprietary binaries and calibration data out of Git.
- [ ] Define stable host-side interfaces where the evidence supports them.

**Pass:** every component has a provenance and licensing status; no proprietary payload is redistributed.

### RF-4: Validate radio functionality

- [ ] Record modem online state.
- [ ] Record SIM detection and registration.
- [ ] Test packet data and record interface/routing behavior.
- [ ] Test SMS.
- [ ] Test outgoing and incoming calls, including audio in both directions.
- [ ] Test restart and suspend/resume behavior.
- [ ] Record thermal conditions and failures.

**Pass:** each result is repeatable on a named build and device, with private identifiers removed. Emergency-call testing requires a separately approved, safe test method.

## 8. Immediate next steps

1. Obtain the exact Husky kernel and device-tree source revision used for the modem work.
2. Trace the `pcie_0` and CPIF path from the board DTS into the kernel drivers.
3. Compare the source implementation with the public Husky bring-up notes.
4. Build a source-backed modem interface map.
5. Only then expand the RF inventory and identify which parts can be independently implemented or documented.

The U-Boot inspection report should remain a separate source-audit artifact. Its generic modem matches are not evidence that U-Boot currently initializes or controls the Husky modem.

## 9. References

- Omamobile Husky bring-up notes:
  https://github.com/omamobile/omamobile/blob/main/device/husky/NOTES.md
- Omamobile agent workflow and safety rules:
  https://github.com/omamobile/omamobile/blob/main/AGENTS.md
- Omamobile roadmap:
  https://github.com/omamobile/omamobile/blob/main/docs/ROADMAP.md
- Public modem and power discussion:
  https://github.com/omamobile/omamobile/issues/867

---

**Status:** initial research baseline only. No claim is made here that a complete open RF stack exists or that the modem has been validated on this repository owner's current device.
