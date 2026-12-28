# Railway Buffer Stop Selection Checklist (EN / UIC / AREMA / KAI / IRS / GOST)

![License](https://img.shields.io/badge/license-MIT-blue)
![Engineering Reference](https://img.shields.io/badge/status-preliminary%20screening-yellow)
![Standards](https://img.shields.io/badge/standards-EN%20%7C%20UIC%20%7C%20AREMA%20%7C%20KAI%20%7C%20IRS%20%7C%20GOST-teal)

**An open-source, supplier-neutral engineering reference for railway track-end protection systems.**

This repository provides a **preliminary screening checklist** to help railway engineers, EPC contractors, port terminal designers, and metro depot planners evaluate buffer stop solutions across global rail standards. It consolidates common pitfalls observed in tender specifications, field installations, and post-commissioning maintenance.

**Target Standards:** EN (CEN/CENELEC), UIC (International Union of Railways), AREMA (North America), KAI (Indonesia), IRS (Indian Railways), GOST (CIS).

---

## ⚠️ Engineering Disclaimer

**Preliminary Sizing / Indicative Estimate — Subject to Formal Engineering Review.**

This checklist and dataset are for **preliminary design screening only**. They do NOT constitute:
- Certified design calculations
- Compliance certificates
- Binding performance guarantees or freight quotations
- Site-specific engineering approvals

Always engage qualified track engineers and conduct formal design verification per your jurisdiction's railway authority requirements.

---

## Repository Contents

- [`README.md`](./README.md) — Overview, quick-reference matrix, and links to free interactive browser tools.
- [`data/global_rail_profiles_7regions.csv`](./data/global_rail_profiles_7regions.csv) — Machine-readable dimensions for 7 published rail sections (UIC60, R54/UIC54, BS113A, AREMA 115RE, AREMA 136RE, IRS 52 kg, GOST R65).
- [`checklist/R1_R13_tender_audit.md`](./checklist/R1_R13_tender_audit.md) — Printable 13-point tender specification audit table with weights and RFI questions.
- [`LICENSE`](./LICENSE) — MIT License.

---

## Quick-Reference: Global Rail Profile & Gauge Matrix

| Rail Profile | Standard | Height (mm) | Foot Width (mm) | Head Width (mm) | Web (mm) | Mass (kg/m) | Common Gauges (mm) |
|---|---|---:|---:|---:|---:|---:|---|
| **UIC60 (60E1)** | EN 13674-1 | 172.0 | 150.0 | 72.0 | 16.5 | 60.21 | 1435, 1520, 1676 |
| **R54 / UIC54 (54E1)** | EN 13674-1 / KAI Indonesia | 159.0 | 140.0 | 70.0 | 16.0 | 54.77 | 1067, 1435, 1000 |
| **BS113A (56E1)** | BS 11 / EN 13674-1 | 158.75 | 139.7 | 69.85 | 20.0 | 56.30 | 1435, 1000 |
| **AREMA 115RE** | AREMA Manual Ch. 4 | 168.28 | 139.7 | 69.06 | 15.88 | 56.90 | 1435 |
| **AREMA 136RE** | AREMA Heavy Haul | 185.74 | 152.4 | 74.61 | 17.46 | 67.60 | 1435 |
| **IRS 52 kg** | Indian Railways (IRS) | 156.0 | 136.0 | 67.0 | 15.5 | 51.89 | 1676, 1000 |
| **GOST R65** | GOST R 51685 | 180.0 | 150.0 | 75.0 | 18.0 | 64.72 | 1520 |

*Do NOT interchange UIC60 clamp blocks onto R54 (10 mm narrower foot), BS113A (20.0 mm web), or IRS 52 kg (14 mm narrower foot) without dedicated inserts.*

---

## 13-Point Track-End Engineering Pitfall Checklist (Summary)

Full weighted audit table and RFI wording: [`checklist/R1_R13_tender_audit.md`](./checklist/R1_R13_tender_audit.md)

### Dynamics & Rail Interface
- **R1 — Effective colliding mass & first-contact speed**: Verify kinetic energy `Ek = 0.5 * m * v^2` using impact speed, not normal operating speed.
- **R2 — Empty vs loaded deceleration envelope**: Define maximum allowable deceleration (`m/s^2`) and peak coupler reaction force (`kN`) for both empty and loaded consists.
- **R3 — Exact running rail profile & worn-head tolerance**: Match clamp shoe flange/web geometry to the actual rail section and allowable head wear.
- **R4 — Track gauge & available clear overrun length**: Verify obstacle-free straight rail behind the stop datum (turnouts, insulated joints, check rails, walls).
- **R5 — Coupler / side-buffer geometry & height mismatch**: Confirm coupler type (AAR, UIC side buffer, Scharfenberg, SA-3), nominal height above top-of-rail, and vertical variation.

### Climate & Site Security
- **R6 — Wet / monsoon rail friction derating (`0.12 → 0.08`)**: Include rain/monsoon or oily-film friction derating (+50% to +71% sliding distance vs dry).
- **R7 — Constant-force clamping vs wear/thermal fade**: Evaluate friction-force drop across long slides and whether spring-compensated constant-force clamping is required.
- **R8 — Ambient temperature & low-temp hydraulic oil / seal spec**: Specify min/max ambient temperature (e.g., `-40°C` to `+55°C`) for seals, hydraulic fluid, and steel toughness.
- **R9 — Corrosion coating & open-air anti-theft fastener protection**: Define ISO 12944 class (C4 vs C5M marine) and tamper-resistant nut shrouds for open-access tracks.

### Civil, Logistics & O&M
- **R10 — 40GP container shipping width envelope (`≤ 2,296 mm`)**: Rigid frames exceeding the `2,340 mm` ISO 40GP door width trigger out-of-gauge flat-rack sea freight (indicatively `2.5×–4.0×` cost).
- **R11 — Substructure / concrete foundation reaction boundary**: Clearly separate device supply scope from civil foundation, anchor bolt, and ballast compaction responsibilities.
- **R12 — Crane-free maintenance & short possession window**: Confirm routine wear-pad inspection and replacement can be performed inside tight track-possession windows with hand tools.
- **R13 — Post-impact inspection, reset SOP & QA documentation**: List required MDR handover items (`EN 10204 3.1` MTC, WPS/WPQR, UT/MT NDT, FAT report, post-impact reset manual, optional SGS/BV/TUV PSI).

---

## Free Interactive Engineering Tools (No Login Required)

| Tool | Purpose | Link |
|---|---|---|
| **Tools Hub** | Overview of all 5 free preliminary sizing tools | https://railstoptech.com/tools |
| **Impact Energy Simulator** | Compute kinetic energy, deceleration curves & stroke | https://railstoptech.com/simulator/ |
| **Rail Profile & Gauge Checker** | Check clamp-shoe compatibility across 7 global rail sections | https://railstoptech.com/tools/rail-profile-checker |
| **Wet-Rail Overrun Calculator** | Compare dry vs damp vs monsoon vs oily stopping distances | https://railstoptech.com/tools/wet-rail-overrun |
| **40GP Container Fit Checker** | Check standard container fit vs flat-rack freight risk | https://railstoptech.com/tools/container-fit-checker |
| **13-Point Tender Pitfall Check** | Interactive RFP readiness score with copyable RFI questions | https://railstoptech.com/tools/tender-pitfall-check |
| **Global Rail Standards Matrix** | Engineering guide comparing EN / UIC / AREMA / KAI / IRS / GOST | https://railstoptech.com/guides/global-rail-standards-matrix |

---

## Contact & Contributing

- **Maintained by:** RAILSTOP Engineering — [https://railstoptech.com](https://railstoptech.com)
- **Technical enquiries:** `sales@railstoptech.com` | WhatsApp `+852 94216933`
- **Contributing:** Open an issue or pull request with additional track-end pitfalls (include track gauge, rail profile, climate context, and public standard reference).

## License

Released under the [MIT License](./LICENSE). When citing, please credit: *Railway Buffer Stop Selection Checklist, RAILSTOP (railstoptech.com)*.

*Last Updated: 2026-12-28*
