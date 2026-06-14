# RHIE - Rail Health Intelligence Engine

**Predictive Maintenance Dashboard for Indian Railways**

> Built for **Far Away 2026** by **Team Moshi Moshi Japan**

---

## Overview

RHIE (Rail Health Intelligence Engine) is a comprehensive predictive maintenance platform designed for the Indian Railways track network. It combines advanced analytical mechanics with machine learning to predict rail degradation, detect defects early, and schedule maintenance proactively — ultimately improving safety and reducing downtime across one of the world's largest railway systems.

The system integrates:
- **Hertz Contact Theory** — wheel-rail contact stress modelling
- **Winkler Foundation Bending** — rail deflection on elastic foundation
- **Paris Law Crack Propagation** — fatigue crack growth prediction
- **CWR (Continuous Welded Rail) Thermal Stress** — thermal buckling risk analysis
- **Gradient Boosting ML Model** — achieving R² = 0.993 and 93.7% defect detection accuracy

Coverage spans **68 Indian Railways divisions** and **20 climate zones**, all delivered through a single self-contained HTML dashboard.

---

## Coordinate System Convention

| Axis | Direction | Description |
|------|-----------|-------------|
| **Z** | Longitudinal | Direction of train passage |
| **Y** | Vertical | Loading direction (downward) |
| **X** | Lateral | Side-to-side |

---

## Simulation Work

### Thermomechanical Dynamic Transient Analysis

A finite element simulation was performed on a rail segment to model the combined effects of:
- **Solar heating** — thermal loading from environmental exposure
- **Train passage** — dynamic mechanical loading from axles

The simulation covers a **5-second window**, which corresponds to approximately **4-5 axles passing over the rail segment** under observation. This is a dynamic transient analysis capturing the time-dependent thermomechanical response of the rail.

> **Important Note:** The simulations are NOT extremely accurate in absolute terms. The actual modelling involves Hertzian contact mechanics and crack propagation mechanics, which are not available to free users on simulation software. However, those parts have been performed **analytically** and are packaged inside the dashboard. The simulation provides a qualitative understanding of the thermomechanical behaviour of rails under operational conditions.

---

## Simulation Results

### Displacement Analysis

#### X-Direction Displacement (Lateral)
Lateral displacement of the rail segment due to combined thermal and mechanical loading.

https://github.com/Prachiyyyy/Moshi-Moshi-Japan-zuupFARAWAY/raw/main/X_displacemen.MP4

*(See: [`X_displacemen.MP4`](X_displacemen.MP4))*

#### Y-Direction Displacement (Vertical / Loading Direction)
Vertical deflection of the rail under the passing train load — directly related to Winkler foundation bending behaviour.

https://github.com/Prachiyyyy/Moshi-Moshi-Japan-zuupFARAWAY/raw/main/Y_displacement.MP4

*(See: [`Y_displacement.MP4`](Y_displacement.MP4))*

#### Z-Direction Displacement (Longitudinal / Direction of Travel)
Longitudinal displacement caused by thermally-induced expansion/contraction and the rolling contact of wheels.

https://github.com/Prachiyyyy/Moshi-Moshi-Japan-zuupFARAWAY/raw/main/Z_displacement.MP4

*(See: [`Z_displacement.MP4`](Z_displacement.MP4))*

---

### Stress Analysis

#### Von Mises Stress Distribution
The Von Mises stress is a scalar measure of the combined state of stress at each point in the rail, used to predict yielding under complex loading conditions.

**Plot-over-path Analysis (Transverse Section):**

![Von Mises Stress - Plot over Path 1](rail_segment-Thermomechanical-Run_3_NODE_DATA__Von%20Mises%20Stress__Plot-over-path%201.png)

This graph shows the Von Mises stress distribution along a transverse path through the rail cross-section during the thermomechanical simulation (Run 3). The stress profile reveals the concentration of stresses at critical locations — particularly at the rail head (wheel-rail contact zone) and the rail foot (tension zone during bending). The peak stresses in the rail head correspond to the Hertzian contact region where fatigue crack initiation is most likely to occur.

**Plot-over-path Analysis (Extended View):**

![Von Mises Stress - Plot over Path 1 (Extended)](rail_segment-Thermomechanical-Run_3_NODE_DATA__Von%20Mises%20Stress__Plot-over-path%201(1).png)

This extended plot provides a broader view of the stress distribution, showing how Von Mises stress varies across a longer path or at a different time step within the simulation. The stress oscillations correspond to the passage of successive axles, and the baseline stress level reflects the thermal pre-stress in the continuously welded rail (CWR). These results validate the analytical models embedded in the RHIE dashboard for predicting stress accumulation and fatigue life.

#### Full Stress Field Animation
The time-varying stress field throughout the entire 5-second simulation window.

*(See: [`stress.MP4`](stress.MP4))*

---

### Strain Analysis

#### Strain Field Animation
The strain response of the rail segment under combined thermal and dynamic loading, showing how material deformation propagates through the rail during axle passage.

*(See: [`strain.MP4`](strain.MP4))*

---

### Temperature Analysis

#### Temperature Field Animation
The thermal distribution in the rail segment, showing the temperature gradient from solar heating and the localized heating effects from frictional wheel-rail contact.

*(See: [`temperature.MP4`](temperature.MP4))*

---

## Dashboard

The RHIE dashboard (`index.html`) is a **single self-contained HTML file** that bundles all analytics, ML predictions, and visualisation into a portable, zero-dependency web application.

### Key Features:
- **Real-time risk assessment** across 68 IR divisions
- **Climate-aware modelling** for 20 Indian climate zones
- **Defect probability scoring** using Gradient Boosting (93.7% accuracy)
- **Remaining useful life estimation** via Paris Law crack growth
- **Thermal buckling risk** for CWR segments
- **Interactive visualisation** of stress, strain, and fatigue data

---

## Analytical Models

### 1. Hertz Contact Theory
Models the elliptical contact patch between wheel and rail, computing contact pressure and subsurface stress distribution. This drives the prediction of rolling contact fatigue (RCF) crack initiation.

### 2. Winkler Foundation Bending
Treats the rail as a beam on elastic foundation (ballast + subgrade), computing deflection, bending moment, and rail-seat forces under moving point loads.

### 3. Paris Law Crack Propagation
```
da/dN = C * (DeltaK)^m
```
Predicts fatigue crack growth rate based on stress intensity factor range, enabling remaining useful life (RUL) estimation for rail segments with detected or predicted defects.

### 4. CWR Thermal Stress Analysis
Computes longitudinal thermal stress in continuously welded rails:
```
sigma = E * alpha * DeltaT
```
Where temperature differentials from the stress-free temperature determine buckling risk and rail break probability.

---

## Machine Learning Model

| Metric | Value |
|--------|-------|
| **Algorithm** | Gradient Boosting |
| **R² Score** | 0.993 |
| **Defect Detection Accuracy** | 93.7% |
| **Coverage** | 68 IR divisions, 20 climate zones |

The ML model fuses outputs from all four analytical models with historical maintenance data, traffic patterns, and environmental conditions to produce actionable maintenance schedules.

---

## File Structure

```
.
├── index.html                          # RHIE Dashboard (self-contained)
├── Dossier.pdf                         # Project documentation/dossier
├── X_displacemen.MP4                   # X-axis displacement simulation
├── Y_displacement.MP4                  # Y-axis displacement simulation
├── Z_displacement.MP4                  # Z-axis displacement simulation
├── stress.MP4                          # Von Mises stress field animation
├── strain.MP4                          # Strain field animation
├── temperature.MP4                     # Temperature field animation
├── rail_segment-Thermomechanical-Run_3_NODE_DATA__Von Mises Stress__Plot-over-path 1.png
│                                       # Von Mises stress graph (path 1)
├── rail_segment-Thermomechanical-Run_3_NODE_DATA__Von Mises Stress__Plot-over-path 1(1).png
│                                       # Von Mises stress graph (extended)
└── README.md                           # This file
```

---

## How to Use

1. Open `index.html` in any modern web browser
2. No server, no installation, no dependencies required
3. Select division, climate zone, and rail parameters
4. View predicted stress, fatigue life, defect probability, and maintenance recommendations

---

## Team

**Team Moshi Moshi Japan** — Far Away 2026 Competition

---

## License

This project was developed for the Far Away 2026 competition. All rights reserved by the team.
