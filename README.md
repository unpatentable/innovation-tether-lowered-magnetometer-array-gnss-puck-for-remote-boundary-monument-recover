# Tether-Lowered Magnetometer-Array GNSS Puck for Remote Boundary Monument Recovery

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [City Planning Tools](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=city-planning-tools)

---

### Why We Invented This Technology
Docket: open problem #12478 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
A boundary survey cannot be certified from imagery alone, because the controlling evidence (buried iron corner monuments) is invisible from the air. This disclosure describes a 400 g puck that a standard RTK drone lowers on a 5 m tether onto each record-predicted corner. Twenty vector magnetometers solve for the magnetic pole at the top of the buried rod, giving its horizontal offset from a co-axial GNSS antenna that logs a static carrier-phase baseline at the same time. The puck also serves as photogrammetric control for mapping improvements. A licensed surveyor certifies remotely from the evidence packet. The design budget is about 14 mm at 95 percent confidence, inside ALTA/NSPS tolerance, with no survey crew on site.

## Background & Prior Work
ALTA/NSPS Land Title Surveys require corner monuments to be located with Relative Positional Precision of 2 cm plus 50 ppm at 95 percent confidence (figure from recall of the 2021 standards). The 2026 standards allow imagery and remote sensing to show features only "(excluding boundaries)" (Table A item 15). Monument recovery therefore stays manual: a crew sweeps a handheld magnetic locator, digs, and occupies the pin with a rover or prism.

Drone magnetometry exists, but the applications found were wells, pipelines and archaeology, flown at metres of altitude (SPH Engineering kits; a UAV fluxgate pipeline study; rope-suspended gradiometers). Smart ground-control targets such as Propeller AeroPoints log GNSS but sense nothing beneath them. Patents cover handheld ferrous-rod locators (US4837489A), locators naming survey markers as targets (US20110181289A1) and RTK utility-line locators that need an energised line (US11474262). None of these combines set-down magnetic pole localisation with a co-located static GNSS observation placed without a person.

## Competitive Landscape & Strategic Edge
Conventional survey firms sell crew days. Drone-data platforms (Propeller, DroneDeploy) and instrument makers (Trimble, Leica, Schonstedt) supply tools that assume a person at the corner. Three blind spots follow:
- **Airborne magnetics** is optimised for area coverage, so nobody treats a single rod as a point-metrology target measured at contact range.
- **Ground-control makers** treat targets as passive references, not as instruments that measure what lies under them.
- **Remote-survey efforts** concentrate on imagery, which the standards exclude for boundaries.

The puck attacks the one step that blocks certification, costs hundreds of dollars in parts, and leaves the licensed surveyor's legal role untouched. Path-dependent adoption needs that last property.

## Core Concept
**Principle disclosure.** The assigned principle, ionic exchange, cannot solve this problem at full severity. Every ion-transport signature of a buried rod (corrosion self-potential, induced polarisation, electromigrated Fe²⁺) is millivolt-level, moisture-dependent, smeared laterally by roughly the burial depth, and absent under pavement. None can fix a point to 2 cm. The nearest principle acting on the same iron is its magnetostatic near field, used here. Ionic exchange is retained only in an optional corroboration embodiment below. Aircraft design supplies four borrowed elements: the towed magnetometer bird, compass-swing compensation, the weight-on-wheels switch, and the sonobuoy re-drop pattern.

**Physical basis.** A survey rod (12–19 mm diameter, 0.45–0.9 m long) has an axial demagnetising factor N ≈ 0.002–0.005. Induced and remanent magnetisation therefore lie along its axis, and the field near the top is that of a point pole on the rod axis at the rod top. That is the point a surveyor occupies. For susceptibility χ ≈ 200 in a 36 A/m vertical field, M = χH/(1+Nχ) ≈ 5 kA/m. Pole strength is q = M·A ≈ 1 A·m for a 16 mm rod. Then B = μ₀q/(4πr²) ≈ 4,500 nT at 0.15 m and 1,100 nT at 0.3 m (estimates). Compact ferrous junk produces dipole fields falling as 1/r³, which the array distinguishes.

**Apparatus.** The puck is 200 mm in diameter, 60 mm tall and about 400 g, built with nylon and brass hardware and a centred pouch cell.
- **Magnetometers:** twenty three-axis AMR ICs (MMC5983MA class, nominal 40 nT rms at 100 Hz). Eight sit at radius 45 mm and eight at 85 mm in the base plane, and four sit 40 mm higher.
- **GNSS:** a multi-band receiver (ZED-F9P class) with its antenna phase centre on the array axis.
- **Other parts:** an IMU, a radio link, three feet, and a 180 mm asymmetric coded fiducial on top.
- **Carriage:** a 5 m UHMWPE tether from an off-the-shelf drone winch on an RTK multirotor.
- **Base:** an identical puck in open sky at the launch point.

**Procedure.**
1. The surveyor computes record corners from deeds and plats, fits them to imagery, and issues search boxes (typically 3 m × 3 m).
2. At each lift, the puck hangs at least 3 m above ground, where the field is uniform across the array. Firmware equalises all twenty sensors against their common mean, removing offsets, gain mismatch and puck self-field. No bench calibration is ever needed.
3. Skim: the puck is flown 0.2–0.4 m above ground at up to 0.5 m/s on 0.3 m line spacing. The trigger is an inter-sensor difference above 100 nT, which is orientation-independent to first order.
4. Set-down: the winch lowers the puck onto the peak. IMU stillness starts the session. The drone hovers offset with 1 m of slack.
5. Fit: 30 s of averaged data is fitted by Levenberg–Marquardt to
 B_i = B₀ + G·r_i + Σ_k (μ₀q_k/4π)(r_i − p_k)/|r_i − p_k|³, k = 1, 2.
 G is symmetric and traceless (5 terms). The top pole is p₁ = (x, y, −d). The bottom pole is p₂ = p₁ − L·u with q₂ = −q₁. That gives 15 unknowns against 60 observations.
6. Acceptance requires all of the following:
 - the 95 percent semi-major axis of (x, y) is at most 8 mm;
 - residual rms is at most three times noise;
 - a re-fit with free falloff exponent returns 1.7–2.4 (pole-like);
 - the offset is at most 0.10 m, otherwise the drone re-places the puck by the reported vector.
7. Position: a static carrier-phase baseline from base to puck runs 120–180 s, in at least two occupations 30 minutes apart. Heading comes from the fiducial in the drone's nadir image registered into the photogrammetric block (within 2°), cross-checked against fitted B₀. Tilt comes from the IMU. Corner = antenna position + R·(x, y).
8. A mapping flight at 1 cm ground sample distance or finer captures improvements and encroachments. Close-ups at about 1 mm capture exposed monuments, cap stampings and chiselled crosses, with the puck alongside as scale and control.
9. Least-squares network adjustment yields the precision for each corner pair. RINEX files, residual maps, covariances and images form the packet the surveyor reviews and certifies.

**Error budget (95 percent, horizontal, design estimate).**

| Source | Allocation |
|---|---|
| GNSS relative position | 8 mm |
| Magnetic offset | 10 mm |
| Lever arm (0.10 m × 2°) | 4 mm |
| Antenna and array centring | 2 mm |
| Root-sum-square | ≈14 mm |

The total is below 20 mm plus 50 ppm. Limits are:
- Rod tops deeper than about 0.3 m are flagged, because position sensitivity degrades as r³.
- Non-magnetic buried monuments are not detected.
- Steel fence posts are modelled as extra poles at imaged positions and widen the covariance.

**Optional embodiments.**
- **Release-and-dwell:** pucks are dropped from a release hook and log for 2–12 hours at canopy-obstructed corners. A drone grapple on a nylon hoop recovers them. Alternatively, LED arrows let an untrained occupant slide a couriered puck into range.
- **Ionic corroboration ring:** five Ag/AgCl gel electrodes behind cation-exchange-membrane junctions record the corrosion self-potential low over a rod as a second, non-magnetic line of evidence. The risk is that the signal is millivolt-level, needs moist soil and is unvalidated. It is excluded from the accuracy budget.

## Physics & Logical Feasibility
Above ground the region is source-free, so ∇·B = 0 and ∇×B = 0. Distant steel is captured to first order by a uniform field plus a five-term gradient, which leaves the near pole's strongly curved field separable. With 50 nT residual calibration error against 4,500 nT, single-sensor lateral sensitivity is σ ≈ σ_B·r/(2B) ≈ 1 mm at 0.15 m. Systematics, not noise, set the 10 mm allocation. Hovering motor currents at 5 m contribute under 1 nT (estimate). Short dual-frequency baselines cancel ionospheric and orbit error.

"No site visit" is met only in a qualified sense. A 1 A·m pole yields about 0.1 nT at 30 m, so no orbital or high-altitude sensor can locate a pin, and hardware must touch the ground. The primary embodiment needs no survey personnel and no entry onto the property. A Part 107 pilot stands on public right-of-way or operates beyond line of sight under waiver.

## Implementation Readiness & Key Constraints
All parts are catalogue items. The plan and budget are:
- **Months 0–6:** five prototype pucks, the solver, and winch integration ($45k hardware, $80k firmware and software).
- **Months 6–12:** blind trials on parcels whose monuments have conventional coordinates, covering turf, pavement, fence-line and canopy corners ($65k).
- **Months 12–24:** pilots with licensed surveyors in two or three states, plus regulatory counsel ($25k) and contingency ($25k).

The total is $240k. Pucks are sealed, have no buttons, charge in their case, start automatically and self-calibrate each lift. The pilot runs a scripted mission. Dependencies are winch-equipped RTK drones, state rules on responsible charge, and validation that the magnetic allocation holds near steel clutter.

## Utility & Purpose
The puck removes the one field task that forces a crew onto commercial sites. That task is finding buried corner monuments and measuring them to certified tolerance. Expected on-site time is one to three hours of scripted flight (estimate), and the surveyor's work becomes desk review, so turnaround is set by review time, not crew backlog. Beneficiaries are buyers, lenders, title insurers and surveyors facing labour shortages. Smaller owners whose deals stall on survey lead time also benefit. Immediate uses are ALTA/NSPS surveys on parcels with open-sky corners and update surveys where earlier monuments exist.

## Potential Applications & Impact
Beyond title surveys, the same puck could support:
- cadastral monument inventories for counties;
- right-of-way and pipeline-easement retracement;
- corner perpetuation before road reconstruction;
- post-disaster boundary re-establishment when debris hides monuments;
- land-administration programmes that lack survey crews.

As an enabling technology, it turns monument recovery into a logged, reproducible measurement with a covariance. Courts and insurers have never had that for locator-and-shovel work. Open publication keeps pole-fit monument metrology available to any drone or instrument maker. It could also seed a public standard for machine-recovered monument evidence, and repeat occupations could build statewide monument databases.

## Market/Adoption Feasibility (If Applicable)
All cost figures are estimates. Puck parts cost about $300–450, and a kit with two pucks and a winch costs under $2,500 excluding the drone. Per-survey cost is a gig pilot at $300–600, courier and processing, and six to ten surveyor hours for records, review and certification. That totals roughly $1,500–2,500, against $5,000 or more today. Adoption follows existing channels, because licensed surveyors remain the certifying party and title companies receive the same deliverable. Barriers are insurer comfort with unexcavated monuments and varying state supervision rules. Enablers are cheap multi-band GNSS, national pilot networks and the 2026 standards' practice-based fieldwork language (as read from a redline, unverified against the clean text).

## Risk & Counterarguments
- **Magnetic clutter:** reinforced curbs, fences and utilities may push fits outside acceptance. The rejection rate is unknown until trials.
- **Monument condition:** bent or deep pins and non-magnetic monuments need conventional recovery.
- **Cap stampings:** stampings on buried caps cannot be read without excavation. Surveyors must accept "ferrous rod, not excavated" descriptions.
- **Missing monuments:** setting them is optional under Table A item 1, but some state laws require it. That needs a local installer and breaks the no-visit goal there.
- **Supervision rules:** state definitions of direct supervision may not accept remote responsible charge.
- **GNSS:** ground-level antennas suffer near buildings and canopy.
- **Flight:** tether snagging and flight over people or roads raise safety and FAA constraints.

## Open Questions & Future Research Directions
- What fraction of real commercial corners pass acceptance?
- How does the magnetic allocation scale with depth, soil magnetism and rod type (pipe, rebar, capped)?
- Can fitted pole strength and length serve as a reliable monument "character" description?
- Do long-dwell released pucks restore tolerance under canopy?
- Does the self-potential ring add discriminating power, or should it be dropped?
- Can small induction coils extend detection to non-ferrous monuments?
- What evidence format would state boards and title underwriters accept as standard practice?
- Can a drone-carried driver set capped rods where law requires?

## Novelty Threshold Justification
**Medium Novelty.** Every component is known, and the synthesis is new relative to what was found. The closest prior art is handheld ferrous-rod locators ([US4837489A](https://patents.google.com/patent/US4837489A/en)), drone magnetometry at metre-scale standoff ([SPH Engineering](https://www.sphengineering.com/applications/drone-geophysical-surveys)), RTK line locators needing energised targets ([US11474262](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11474262)) and GNSS smart targets. The new elements are:
- a set-down vector array solving the rod-top pole with background-gradient nuisance terms, co-axial with a static GNSS antenna;
- tether placement with aloft self-equalisation and vector-commanded re-placement;
- pole-versus-dipole gating as monument evidence.

Three searches found no equivalent. That is not proof of absence.

## References & Prior Art Checks
- [NSPS 2026 ALTA/NSPS standards redline](https://cdn.ymaws.com/nsps.us.com/resource/resmgr/alta_standards/2026_OFFICIAL_REDLINE_PDF_AL.pdf) and [IPLSA 2026 presentation](https://www.iplsa.org/uploads/1/4/1/2/141294891/2026_alta-nsps_iplsa_20260206.pdf)
- [Drone-borne magnetic gradiometry in archaeology](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11244537/)
- [UAV-mounted fluxgate detection of buried infrastructure](https://www.researchgate.net/publication/315643759_Detecting_Buried_Infrastructure_Using_a_UAV-mounted_Fluxgate_Magnetometer)
- [US20110181289A1](https://patents.google.com/patent/US20110181289)
- From recall: Propeller AeroPoints, Tolles–Lawson aeromagnetic compensation, Euler deconvolution structural index, and the u-blox ZED-F9P and MEMSIC MMC5983MA datasheets.

**Prior art searched:**
1. "drone UAV magnetometer locate buried survey monument property corner iron pin rebar boundary survey". Used: SPH Engineering, the archaeology gradiometry paper, the UAV fluxgate paper, and the [Zenadrone boundary-survey guide](https://www.zenadrone.com/what-is-a-boundary-survey/).
2. "patent magnetometer array GNSS receiver locate buried survey marker iron rod offset from antenna centimeter magnetic locator integrated RTK". Used: US4837489A, US20110181289A1, US11474262.
3. "2026 ALTA/NSPS Minimum Standard Detail Requirements remote sensing imagery "excluding boundaries" Table A item 15 monuments fieldwork relative positional precision". Used: the NSPS redline and the IPLSA presentation.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/tether-lowered-magnetometer-array-gnss-puck-for-remote-boundary-monument-recovery)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-tether-lowered-magnetometer-array-gnss-puck-for-remote-boundary-monument-recovery)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-tether-lowered-magnetometer-array-gnss-puck-for-remote-boundary-monument-recovery)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Tether-Lowered-Magnetometer-Array-GNSS-Puck-for-Remote-Boundary-Monument-Recovery.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Tether-Lowered-Magnetometer-Array-GNSS-Puck-for-Remote-Boundary-Monume.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Tether-Lowered-Magnetometer-Array-GNSS-Puck-for-Remote-Boundary-Monu.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/LmU5Vavk78kW8nWXxzOnp-zJgeCT_pzzNhWhC5EAm54)
- [View Implementation Guide on Arweave](https://arweave.net/SbxSFB0KxDEKcXI6Mwqkr0euyc7QMRjLarMotKYfX_A)

**Suggested Citation:**
> Unpatentable.org (2026). *Tether-Lowered Magnetometer-Array GNSS Puck for Remote Boundary Monument Recovery.* Defensive Publication Series.
> https://unpatentable.org/innovation/tether-lowered-magnetometer-array-gnss-puck-for-remote-boundary-monument-recovery

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "City Planning Tools",
  "published": "2026-12-13",
  "arweave_main_tx": "LmU5Vavk78kW8nWXxzOnp-zJgeCT_pzzNhWhC5EAm54",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "SbxSFB0KxDEKcXI6Mwqkr0euyc7QMRjLarMotKYfX_A",
  "value_unlocked": "$24B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
