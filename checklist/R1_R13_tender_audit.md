# R1–R13 Railway Buffer Stop Tender Specification Audit Checklist

> **Disclaimer:** Preliminary Sizing / Indicative Estimate — Subject to Formal Engineering Review. This checklist is supplier-neutral and does not replace certified project calculations or railway authority approvals.

Interactive online scorer: https://railstoptech.com/tools/tender-pitfall-check

---

## Group A — Dynamics & Rail Interface

| ID | Check Item | Weight | Why It Matters | Recommended RFI Question |
|---:|---|---:|---|---|
| **R1** | Effective colliding mass & first-contact speed explicitly stated | 10 | Kinetic energy grows with the square of speed (`Ek = 0.5 * m * v^2`). Confusing operating speed with design impact speed causes severe under-sizing. | Please confirm the governing effective colliding mass (t) and first-contact impact speed (km/h) for both empty and fully loaded consists. |
| **R2** | Empty vs loaded deceleration envelope defined | 8 | A high-resistance stop sized for loaded freight can exceed passenger or empty-wagon deceleration / coupler-force limits. | What maximum allowable longitudinal deceleration (m/s^2) and peak coupler reaction force (kN) govern empty vs loaded vehicles? |
| **R3** | Exact running rail profile & worn-head tolerance confirmed | 10 | UIC60 (150 mm foot), R54/UIC54 (140 mm), BS113A (20 mm web), and IRS 52kg (136 mm foot) are NOT interchangeable without matched clamps. | Please confirm the exact rail section (e.g., UIC60 / R54 / BS113A / AREMA 115RE / IRS 52kg / GOST R65), rail inclination, and maximum allowable head wear. |
| **R4** | Track gauge & available clear overrun length verified on site | 9 | Turnouts, insulated joints, check rails, or platform buffers inside the slide zone can block sliding buffer stops or trigger derailment. | Please confirm the exact track gauge (mm) and obstacle-free straight rail length (m) behind the stop datum (turnouts, joints, cables, walls). |
| **R5** | Coupler / side-buffer geometry & height mismatch checked | 7 | Mixed-fleet height differences can introduce pitching/yaw-jamming torque on sliding frames unless impact plates or hydraulic stages equalize contact. | Specify coupler type (AAR / UIC side buffer / Scharfenberg / SA-3), nominal centerline height above top-of-rail (mm), and vertical variation across the fleet. |

## Group B — Climate & Site Security

| ID | Check Item | Weight | Why It Matters | Recommended RFI Question |
|---:|---|---:|---|---|
| **R6** | Wet / monsoon rail friction derating (0.12 -> 0.08) included | 9 | Designing sliding friction stops on dry rail values alone can leave 50%+ extra stopping distance uncovered during tropical rain or industrial spills. | Should sliding-distance calculations incorporate wet/rain rail friction derating (e.g., mu = 0.08 vs dry 0.12) or oily contamination margins? |
| **R7** | Constant-force clamping vs wear/thermal fade addressed | 7 | Conventional wedge-only clamps can lose significant braking force as friction surfaces wear and heat up during long slides. | Specify allowable friction-force variation across the full sliding stroke and confirm whether spring-compensated constant-force clamping is preferred. |
| **R8** | Ambient temperature & low-temp hydraulic oil / seal spec | 6 | Standard hydraulic fluids thicken sharply below -20 C, causing excessive peak impact forces in cold regions (e.g., Central Asia / North Europe). | Confirm minimum and maximum design ambient temperatures (e.g., -40 C to +55 C) for elastomer seals, hydraulic fluid, and impact-toughness steel grades. |
| **R9** | Corrosion coating & open-air anti-theft fastener protection | 6 | Coastal/port assets require C5M coatings; unmanned rural sidings benefit from recessed/tamper-resistant nut shrouds. | Confirm corrosion class (e.g., ISO 12944 C4 vs C5M marine) and whether anti-theft fastener shrouds are required for open-access tracks. |

## Group C — Civil, Logistics & O&M

| ID | Check Item | Weight | Why It Matters | Recommended RFI Question |
|---:|---|---:|---|---|
| **R10** | 40GP container shipping width envelope (<= 2,296 mm) checked | 7 | Rigid wide-gauge frames exceeding 2,340 mm container door width force expensive out-of-gauge flat-rack sea freight (often 2.5x-4.0x cost). | Confirm whether equipment must ship inside standard ISO 40GP containers (<= 2,296 mm rigid width) or if bolt-on split assemblies are acceptable. |
| **R11** | Substructure / concrete foundation reaction boundary carved out | 8 | Fixed hydraulic stops transmit high horizontal and overturning moments into concrete blocks; supply scope must separate device vs civil works. | Please clarify supply battery limit for civil foundations, anchor bolts, sleeper tie-downs, and track-ballast compaction verification. |
| **R12** | Crane-free maintenance & short possession window specified | 7 | Full frame disassembly with mobile cranes can consume 3-4+ hours of track possession; modular friction pads shorten routine servicing. | Are routine wear-pad inspection and replacement required to be performed with standard hand tools inside a limited track-possession window without cranes? |
| **R13** | Post-impact inspection, reset SOP & QA documentation listed | 6 | Clear MDR deliverables (EN 10204 3.1 MTC, NDT, FAT, optional PSI) prevent handover disputes after delivery or an emergency impact event. | List required handover documents (e.g., EN 10204 3.1 MTC, WPS/WPQR, UT/MT NDT, FAT report, O&M post-impact reset manual, SGS/BV/TUV PSI). |

---

## Companion Interactive Tools

- **Tools Hub:** https://railstoptech.com/tools
- **Impact Energy Simulator:** https://railstoptech.com/simulator/
- **Rail Profile & Gauge Checker:** https://railstoptech.com/tools/rail-profile-checker
- **Wet-Rail Overrun Calculator:** https://railstoptech.com/tools/wet-rail-overrun
- **40GP Container Fit Checker:** https://railstoptech.com/tools/container-fit-checker
- **Global Rail Standards Matrix:** https://railstoptech.com/guides/global-rail-standards-matrix
