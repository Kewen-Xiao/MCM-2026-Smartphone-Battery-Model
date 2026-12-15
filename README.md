# Phone Battery Life Anxiety: How to Make Electronic Devices Accompany Users Longer

**2026 Mathematical Contest in Modeling (MCM), Problem A: Modeling Smartphone Battery Drain**
Team #2622003 · **Honorable Mention** ([official COMAP results, Problem A](https://www.contest.comap.com/undergraduate/contests/mcm/contests/2026/results/2026_MCM_Problem_A_Results.pdf))

> This paper was submitted to COMAP's 2026 MCM. Publication rights belong to COMAP. It is shared here as a record of our work, not as an independent publication.

## Overview

Smartphone battery life depends on two things at once: what the battery can still deliver, and what the user is asking the phone to do. Most simple estimates treat these separately, so they struggle to predict how long a phone will last under changing use.

We built an interpretable, continuous-time model that links the two. A physics-based state-of-charge (SOC) model describes the battery, a regression model calibrated on measured smartphone power data describes the load, and an uncertainty layer captures how real usage fluctuates. The model predicts SOC over time and the time to empty (TTE), and identifies which activities drain the battery fastest.

<p align="center">
  <img src="figures/01-battery-load-diagram.png" width="48%" alt="Battery and load coupling">
  <img src="figures/02-workflow.png" width="48%" alt="Modelling workflow">
</p>
<p align="center"><em>Left: battery drain is driven by the load (screen, CPU, GPS, network, background tasks) acting on the battery. Right: modelling workflow.</em></p>

## Method

1. **Continuous-time SOC model.** SOC follows a Coulomb-counting ordinary differential equation, with effective capacity scaled by state of health (SOH). Terminal voltage follows a first-order Thevenin model with a 5th-order OCV(SOC) polynomial, and the phone shuts down when voltage falls below a cut-off, so it can die before SOC reaches zero.
2. **Load-to-current calibration.** Subsystem power proxies (CPU, GPU, display, network, memory and others) are mapped to discharge current with standardised ridge regression. A non-negative least squares model is fitted alongside it for physically consistent sensitivity analysis.
3. **Battery ageing.** Capacity fade and internal-resistance growth are modelled from open degradation data and checked against NASA cycling and impedance measurements.
4. **Uncertainty.** Experiments are clustered into four usage modes. A Markov chain switches between them every 5 minutes, and Monte Carlo simulation turns this into a full TTE distribution. Local (tornado) and global (Spearman) sensitivity analyses rank the drivers.

## Key results

| Result | Value |
|---|---|
| Ridge current model, 5-fold cross-validation | R² = 0.963, RMSE = 0.053 A, MAE = 0.039 A |
| CPU power proxy, high-drain vs low-drain experiments (top vs bottom 20%) | about 3.6× higher |
| Memory power proxy, high-drain vs low-drain | about 2.5× higher |
| Effect of a 20% increase in sustained CPU load | about 8% shorter TTE |
| Mean TTE shift for an aged battery (SOH = 0.63) under fluctuating usage | about 35% shorter |

Usage variability is the largest source of uncertainty in battery life, followed by battery ageing. Calibration uncertainty in the current model is small by comparison.

<p align="center">
  <img src="figures/03-ridge-current-validation.png" width="48%" alt="Ridge current model validation">
  <img src="figures/04-rapid-drain-drivers.png" width="48%" alt="Drivers of rapid drain">
</p>
<p align="center"><em>Left: predicted vs observed discharge current. Right: subsystem fold-change between high-drain and low-drain experiments; CPU and memory stand out.</em></p>

<p align="center">
  <img src="figures/05-runtime-gain-by-subsystem.png" width="48%" alt="Runtime gain by subsystem">
  <img src="figures/06-good-day-vs-bad-day.png" width="48%" alt="Good day vs bad day SOC curves">
</p>
<p align="center"><em>Left: estimated runtime gain from a 20% reduction in each subsystem. Right: SOC over a "good day" and a "bad day" of usage, for a new and an aged battery.</em></p>

<p align="center">
  <img src="figures/07-monte-carlo-tte.png" width="60%" alt="Monte Carlo TTE distribution">
</p>
<p align="center"><em>Monte Carlo TTE distribution under fluctuating usage, new vs aged battery.</em></p>

## Recommendations from the model

- **Users:** cut sustained CPU load first, then manage display brightness and bright content, and avoid heavy use while the phone is hot.
- **Operating systems:** smooth bursts of compute, defer background work to charging time, make power saving more aggressive as the battery ages, and report remaining time as a range rather than a single number.

## Data

All data used are open:

- **AndroWatts** smartphone power-rail dataset, 1,000 "new battery" experiments ([doi:10.5281/zenodo.14314943](https://doi.org/10.5281/zenodo.14314943))
- **Battery Degradation Datasets** (Mendeley Data), OCV curves and capacity by state of health ([doi:10.17632/v8k6bsr6tf.1](https://doi.org/10.17632/v8k6bsr6tf.1))
- **NASA PCoE Li-ion Battery Aging Datasets**, cycling and impedance data

## Repository contents

```
paper/2622003.pdf   Full competition paper, including COMAP's required AI use report
figures/            Selected figures from the paper
```

## Team and my contribution

Team #2622003: XIAO Kewen, Wu Jiachang, [teammate]

My contribution: [describe the parts you did yourself, matching what you wrote in your applications]

## Rights

No licence is granted. Publication rights to the paper belong to COMAP; all other content © the authors. This content may not be copied, reproduced, modified, distributed, or used for any commercial purpose without explicit written permission from the author and COMAP.
