# Wire Arc Additive Manufacturing (WAAM): Process Optimisation and Residual Stress Characterisation

**CSIR – National Metallurgical Laboratory (CSIR-NML), Jamshedpur**
**Role:** Apprentice Trainee  |  **Duration:** Jan 2023 – Jun 2023

---

## Overview

Wire Arc Additive Manufacturing (WAAM) is a metal 3D-printing process. An electric arc melts a metal wire, and a robot lays the molten metal down layer by layer to build a part. WAAM can build large metal parts quickly and at low cost. Its main challenges are getting consistent bead quality and controlling the residual stress and distortion left behind by repeated heating and cooling.

In this project I worked on three things:

1. **Process optimisation:** tuned the WAAM process settings for different alloys using design of experiments (DoE).
2. **Residual stress measurement:** measured the residual stress inside printed parts using the **contour method**.
3. **Dimensional inspection:** checked the printed parts on a **coordinate measuring machine (CMM)**.

---

## 1. WAAM Setup and Slab Fabrication

<p align="center">
  <img src="waam-robot-cell.png" alt="WAAM robotic cell with welding torch and printed slab" width="420">
</p>
<p align="center"><em>Figure 1: WAAM cell. A 6-axis industrial robot moves the arc-welding torch, and a wire feeder and welding power source supply the wire and the arc. A printed slab sits on the fixture on the right.</em></p>

- The robot follows a programmed path and deposits weld beads layer by layer to build a wall or slab.
- Each layer partly re-melts the layer below it, so the heat input and cooling between layers decide the bead shape, the bonding and the final properties.
- Test slabs were printed in **different alloys** to study how the process settings affect build quality.

---

## 2. Process Optimisation with Design of Experiments (DoE)

Bead quality in WAAM depends on several process settings that interact with each other. Testing one setting at a time takes too long and misses these interactions, so a design of experiments (DoE) approach was used:

1. **Select the factors:** the process settings that control heat input and deposition.
2. **Plan the runs:** a structured DoE plan, so each print gives the most information.
3. **Print and evaluate:** build test samples and check bead geometry, surface quality and defects.
4. **Analyse the results:** find which settings matter most and choose the best combination for each alloy.
5. **Verify:** print with the chosen settings and confirm the quality using residual stress and CMM measurements (Sections 3 and 4).

**Outcome:** improved WAAM build quality across different alloys, verified by residual stress and CMM measurements.

---

## 3. Residual Stress Measurement: The Contour Method

<p align="center">
  <img src="contour-method.png" alt="Contour method steps" width="460">
</p>
<p align="center"><em>Figure 2: Contour method steps. (A) Part with residual stress. (B) Part cut into two halves. (C) Cut surface profile measured with a CMM probe. (D) Data processing. Figure adapted from M. Prime and A. DeWald (2013).</em></p>

The contour method measures residual stress across a full 2D cross-section of a part:

| Step | What happens |
|------|--------------|
| **A. Starting part** | The printed part holds locked-in residual stress from repeated heating and cooling. |
| **B. Cut** | The part is cut into two halves along the plane of interest, usually by wire EDM so the cut adds very little stress of its own. |
| **C. Measure** | Cutting releases the stress, so the cut faces deform slightly. Both faces are scanned point by point on a CMM to capture this surface profile. |
| **D. Process** | The two profiles are aligned, averaged, cleaned and smoothed. The measured shape is then applied to a model of the part to calculate the residual stress that caused it. |

**Why this method:** it gives a full stress map across the section, not just a few surface points, which is useful for large WAAM parts.

---

## 4. Dimensional Inspection on a Coordinate Measuring Machine (CMM)

<p align="center">
  <img src="cmm-measurement.jpg" alt="CMM measuring a WAAM printed slab" width="420">
</p>
<p align="center"><em>Figure 3: A WAAM-printed slab being measured on a CMM with a Renishaw PH10M PLUS probe head and an SP25M scanning probe.</em></p>

- The CMM measured the **dimensions and surface profile** of the printed parts.
- The same setup captured the **cut-surface profiles** for the contour method (Section 3).
- The CMM data were used to check **dimensional accuracy** and to compare the quality of different process settings.

---

## Skills and Tools

- **Manufacturing:** Wire Arc Additive Manufacturing (WAAM), robotic arc deposition
- **Experiment design:** design of experiments (DoE), process parameter optimisation
- **Characterisation:** contour method for residual stress, coordinate measuring machine (CMM)
- **Materials:** studying how process settings affect build quality in different alloys

---

## Reference

- M. B. Prime and A. T. DeWald, "The Contour Method," in *Practical Residual Stress Measurement Methods*, G. S. Schajer (ed.), Wiley, 2013.

---

## Author

**Suraj Kumar**
MS (Robotics and Automation), Indian Institute of Technology Madras
[GitHub](https://github.com/surajkumar2510) · [LinkedIn](https://www.linkedin.com/in/suraj-kumar-42050a198/)

*This work was done as an Apprentice Trainee at CSIR-NML, Jamshedpur. The photos are from the lab. Detailed data are not shared here.*
