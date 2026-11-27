# Piezopeening Coverage Simulator

**Dr Régis Kubler**, Arts et Métiers Institute of Technology
*Developed with the assistance of Claude Opus 5.5 (Anthropic), October 2026*

**User guide (PDF):** [piezopeening_simulator_guide.pdf](docs/piezopeening_simulator_guide.pdf), online at https://rkubler.github.io/piezopeening-coverage/docs/piezopeening_simulator_guide.pdf. LaTeX sources in [`docs/`](docs/).

![Piezopeening hammering process (depths not to scale)](piezopeening_hammering.gif)

Interactive educational tool showing how surface coverage builds up in
**piezopeening**: a spherical tool driven by a piezoelectric actuator hammers
the surface at frequency *f* while a CNC machine moves it along straight lines
at the feed velocity *V_feed*.

**▶ Live simulator:** https://YOUR-USERNAME.github.io/piezopeening-coverage/

## What the simulator shows
- Top view of the treated zone: tool path and every dent footprint
- Side view of the tool kinematics: penetration h(t) = U_off + a·sin(2πf·t) and contact phases
- Impact spacing, dent radius, dent length / width / aspect ratio, contact time
- Impact velocity (normal, tangential, resultant) and impact angle
- Map of how many times each point is hit, and its histogram
- Animated map of the final dent depth (deepest trace kept), with a rainbow depth scale and user-selected depth profiles across and along the feed and the theoretical ridge and scallop heights
- Share of the surface at 0 %, 100 %, 200 % and ≥ 300 % local coverage
- Comparison with a random process (shot peening) with the same mean number of hits
- One-pass coverage versus step-over, with the gap-free limit

All parameters can be set with sliders or typed values: tool diameter, frequency,
amplitude, offset, penetration efficiency, feed velocity, step-over, phase shift
between lines, tool path, number of passes and offset between passes.

## Model
- Tool tip penetration: h(t) = η·(U_off + a·sin(2πf·t)); contact when h > 0
  (h > 0 means the tip is below the initial surface)
- Impact spacing along a line: s = V_feed / f
- Dent radius at maximum penetration: r = √(2R·h_max − h_max²), R = tool radius
- Footprint: union of the contact circles while the tool moves during contact
- Mean hits per point per pass: λ = A / (s·p), p = step-over
- Normal impact velocity: v_n = 2πf·√(a² − U_off²); impact angle from the normal: atan(V_feed / v_n)


## Two definitions of the coverage

- Coverage C = impacted area / initial area of the measured zone. Overlapping dents count once, so C ≤ 100 %.
- Local coverage of a point: 0 % if not impacted, 100 % if impacted once, 200 % twice, 300 % three times, …
- Weighted coverage C_w = area-weighted average of the local coverage = Σ s_k × (100 % × k), where s_k is the share of the area impacted k times. It counts the overlaps and can exceed 100 %. C_w / C is the mean number of impacts on an impacted point.

The time-based coverage of the shot-peening standards (NF L 06-832, SAE J2277) is meant for random impacts and is not used for piezopeening.

Version 2.2 (27 November 2026): the time-based coverage (base time, NF L 06-832) is removed; two definitions are used: the coverage (impacted area / initial area) and the weighted coverage (local coverage 0, 100, 200, 300 %… averaged over the area), with a new panel "Two definitions of the coverage" (shares by local coverage and both coverages versus passes, overlap ratio, mean impacts per impacted point). The hit map gives the local coverage of the point under the cursor.

Version 2.1 (22 November 2026): export of every figure as a PNG image (as shown at that instant) and of the data of every chart, map and table as a CSV file.

Version 2.0 (18 November 2026): 2D roughness of the profiles (Ra, Rq, Rp, Rv, Rt, Rz, Rsk, Rku, RSm, ISO 4287) across and along the feed, and 3D areal roughness of the zone (Sa, Sq, Ssk, Sku, Sp, Sv, Sz, Sdq, Sdr, ISO 25178), computed on the simulated depth map without filtering.

Version 1.9 (18 November 2026): new readouts "Base time" and "Coverage (NF L 06-832)", which can exceed 100 %; option for the 1.25 factor.

Version 1.8 (18 November 2026): the equivalent coverage level and the 1.25 option are removed; coverage is the dented area divided by the total area.

## Use
Open the live link above, or download `index.html` and open it in any web
browser (works offline; no installation needed).

## Limitations
Educational kinematic model: rigid spherical tool with imposed sinusoidal
motion; the dent is the trace of the sphere. Elastic recovery, actuator
stiffness, material pile-up and friction are not modelled. Use the
penetration efficiency η to calibrate against measured dent diameters.

## Author and acknowledgement
Dr Régis Kubler, Arts et Métiers Institute of Technology.
The simulator was developed with the assistance of Claude Opus 5.5 (Anthropic),
October 2026. All content was reviewed by the author.

## Licence
Code: MIT, see [LICENSE](LICENSE). Documentation: CC BY 4.0.

## Cite as
Kubler, R. (2026). *Piezopeening Coverage Simulator*. Arts et Métiers Institute of Technology. Zenodo. DOI: [to add]
