# Proposal visual assets: provenance and limitations

Reviewed 2026-12-11 for the team's Nittany AI Challenge submission fork.
**None of the existing electrical drawings is an as-built schematic of the
tested dual-microphone, PC-output prototype.** AURA is the earlier project name;
the drawings remain useful historical standalone-output proposals for Wavelength.
Do not relabel them as physical validation evidence.

## Recommended selection and captions

For the implemented system, use the existing architecture diagram in the
[root README](../../README.md) with the [current PC audio wiring](../../audio_passthrough/PC_AUDIO.md).
That is a software/system diagram, not an electrical schematic or build proof.

For a clearly labeled **proposed standalone extension**, the circuit view is the
most readable existing electrical figure: it shows real wired module connections
instead of mostly net-label connections or terminal-map pads.

| Design | Original vector PDF | Faithful framed vector export | PNG at 300 DPI |
| --- | --- | --- | --- |
| Module circuit (recommended historical figure) | [AURA_circuit_schematic.pdf](../../hardware/exports/AURA_circuit_schematic.pdf) | [AURA_circuit-cropped.pdf](schematics/AURA_circuit-cropped.pdf) | [AURA_circuit-300dpi.png](schematics/AURA_circuit-300dpi.png) |
| Physical pad wiring map | [AURA_breadboard_schematic.pdf](../../hardware/exports/AURA_breadboard_schematic.pdf) | [AURA_breadboard-cropped.pdf](schematics/AURA_breadboard-cropped.pdf) | [AURA_breadboard-300dpi.png](schematics/AURA_breadboard-300dpi.png) |
| Bare-IC architecture | [AURA_schematic.pdf](../../hardware/exports/AURA_schematic.pdf) | [AURA-cropped.pdf](schematics/AURA-cropped.pdf) | [AURA-300dpi.png](schematics/AURA-300dpi.png) |

Suggested circuit caption: **Historical proposed standalone audio circuit for
Wavelength (originally AURA): NUCLEO-F411RE, one INMP441 microphone module,
PCM5102 DAC module and MAX97220 evaluation-kit headphone output. This design
predates the tested dual-microphone/PC-playback configuration; assembly, output
levels and standalone operation are not established by this drawing.**

Suggested wiring caption: **Historical terminal-level wiring proposal for the
single-microphone standalone configuration. Named pads, common 3.3 V/GND rails,
manual controls and analog attenuation are preserved from the original KiCad
export; this is not the wiring of the tested dual-microphone prototype.**

Suggested bare-IC caption: **Early AURA bare-IC architecture proposal, including
PCM5102A, MAX97220A and a separate headphone jack. It is distinct from the later
module-based proposal and does not establish a completed PCB or standalone build.**

Exports preserve the original electrical lines, labels, notes and title blocks.
Only 18 points of outside sheet margin were trimmed on each edge; internal blank
space is retained to avoid moving or losing information. PDFs retain vector
content; PNGs are native 300-DPI renders. See [manifest.json](schematics/manifest.json)
for source SHA-256 values, crop rectangles and pixel dimensions. No generated or
redrawn circuitry is used. Original PDFs remain unchanged.

## Complete electrical drawing inventory

| Repository paths | Contents and stage |
| --- | --- |
| [hardware/AURA.kicad_sch](../../hardware/AURA.kicad_sch), [AURA.kicad_pro](../../hardware/AURA.kicad_pro) | Bare-IC architecture: U1 INMP441, U2 PCM5102A, U3 MAX97220A, J1/J2 Nucleo CN7/CN10, J3 SJ-3523-SMT-TR jack; decoupling/charge-pump parts, test points, controls and mute. Preliminary; no PCB present. |
| [hardware/AURA_schematic.pdf](../../hardware/AURA_schematic.pdf), [hardware/exports/AURA_schematic.pdf](../../hardware/exports/AURA_schematic.pdf) | Byte-identical vector exports of the bare-IC drawing (SHA-256 in manifest); intentionally retained, not deleted as duplicates. |
| [hardware/AURA_circuit.kicad_sch](../../hardware/AURA_circuit.kicad_sch), [AURA_circuit.kicad_pro](../../hardware/AURA_circuit.kicad_pro), [hardware/exports/AURA_circuit_schematic.pdf](../../hardware/exports/AURA_circuit_schematic.pdf) | Module-based wired circuit: M1 INMP441, M2 Adafruit PCM5102 #6250, M3 MAX97220AEVKIT+, J1 Nucleo header contacts. Conditional assembly proposal, not measured output hardware. |
| [hardware/AURA_breadboard.kicad_sch](../../hardware/AURA_breadboard.kicad_sch), [AURA_breadboard.kicad_pro](../../hardware/AURA_breadboard.kicad_pro), [hardware/exports/AURA_breadboard_schematic.pdf](../../hardware/exports/AURA_breadboard_schematic.pdf) | Same documented module proposal presented as physical pad/contact wiring; X/circle symbols are pads, not additional microphones. |

Associated connectivity/check artifacts: `hardware/exports/AURA_netlist.net`,
`AURA_erc.rpt`, `AURA_breadboard_netlist.net`, `AURA_breadboard_erc.rpt`,
`AURA_circuit_netlist.net`, `AURA_circuit_erc.rpt` (all in `hardware/exports/`).
Connectivity was checked against the module circuit netlist. ERC files are design
checks, not physical verification. Custom symbols: `hardware/symbols/AURA.kicad_sym`,
`AURA_breadboard.kicad_sym`, `AURA_wiring.kicad_sym`; library tables:
`hardware/sym-lib-table`, `hardware/fp-lib-table`. The custom jack footprint is
`hardware/footprints/AURA.pretty/Jack_3.5mm_CUI_SJ-3523-SMT-TR.kicad_mod`.

Other architecture/wiring material: [hardware README](../../hardware/README.md),
[hardware architecture](../hardware_architecture.md), [wiring guide](../wiring_guide.md),
[pin mapping](../pin_mapping.md), [breadboard wiring](../breadboard_wiring.md),
[component requirements](../component_requirements.md), [electrical review](../electrical_review.md),
[hardware bring-up](../hardware_bringup.md), [open questions](../open_questions.md)
and [BOM](../BOM.csv). These preserve earlier assumptions; prefer the current
[PC audio documentation](../../audio_passthrough/PC_AUDIO.md),
[validation log](../../audio_passthrough/VALIDATION.md) and
[v3 manifest](../../releases/Wavelength-v3/manifest.json) for documented prototype evidence.
The experiment PDFs in [the evidence directory](../evidence/nittany-ai-2026-12-11/)
are synthetic host-result plots, not hardware schematics or acoustic measurements.

## Connections and discrepancies

| Area | Existing standalone drawings | Documented PC-connected prototype |
| --- | --- | --- |
| Capture | One INMP441; SD to PB14, SCK PB13, WS PB12, L/R grounded | Two INMP441s; primary SD PB14, reference SD PC12; both L/R grounded |
| Shared clocks | PB12/PB13 also drive DAC WSEL/BCK; second receiver clock links absent | WS PB12 linked to PA4; BCK PB13 linked to PC10 for I2S3 slave capture |
| Output | PB15 to DAC DIN; analog L/R to amplifier/headphone jack | Processed PCM over ST-LINK serial/MIC4 to Windows player and PC headphone/AUX output; standalone analog path not established |
| Controls | PA0/PA1 encoder A/B, PA4 encoder push, PB0/PB1 buttons; PA8 via SW6 to amplifier SHDN | PA4 is used for reference WS; do not wire the old PA4 push switch into current dual-capture setup |
| Power | Common 3.3 V/GND; bare design includes USB/JP5/JP1 notes and decoupling | USB-connected Nucleo and microphone supply; full proposed DAC/amplifier power budget and safe listening levels remain unverified |

The module netlist connects M2 VIN/FIL/MU to 3.3 V, FM/DE to GND,
MCK/3V unused, and M1 L/R to GND. Its DAC L/R feed M3 INL-/INR-
through 47 kOhm series / 10 kOhm shunt networks; INL+/INR+ are grounded.
PA8 reaches JU1 SHDN through SW6; the kit shunt must be removed and the
SHDN-side contact identified. The kit's onboard HP_OUT is the jack, while its
external output pads are unused. The bare-IC design instead uses 47 kOhm input /
4.7 kOhm feedback networks (nominal -0.1 V/V), charge pumps and a separate jack.
These circuits are not interchangeable. See the original hardware notes for
dummy-load and assembly checks; no new electrical validation was performed.

## Authentic app visuals and privacy review

No existing standalone app screenshots or hardware photographs were found in
the tracked tree or inspected local web-export artifacts; `hearing-app/src/assets/blank-splash.png`
is a launch asset, not a screenshot. The archived planning PDF includes sketches,
not captures of working software. Existing experimental plots are not app visuals.

An existing local Expo web export can be served without touching the serial
bridge, but native Chrome capture was denied by the computer-use approval system
in this session. **No new app screenshots are supplied.** For a later capture,
use the actual Home, Manual (Noise Reduction and Advanced), and Settings screens;
label captures as disconnected unless real hardware is connected and verified.
Only include a learned confirmation after an actual matching successful device
acknowledgment. This review did not connect to hardware or manufacture acknowledgments.

All pages of the three distinct schematic PDFs and the three-page historical
notes PDF were rendered and visually reviewed, and their text/metadata inspected.
No personal contacts, account identifiers or machine paths were observed in those
PDF pages/metadata. The schematic author fields are blank; title/creator metadata
contains project/KiCad information. The notes retain their historical document
title and browser producer metadata. Exported netlists contain an old absolute
local source/library path; do not attach those as proposal figures. No private
values are repeated here. This is a scoped review, not a guarantee about Git history.

Physical ML correction/recall, real-room benefit and standalone headphone output
remain unverified; neither drawings nor disconnected screenshots can establish them.
