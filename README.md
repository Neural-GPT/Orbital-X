<p align="center"><img src="assets/banner.svg" alt="Orbital-X: exoplanet orbit fitting from radial velocities" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/Python-0a0a14?style=for-the-badge&logo=python&logoColor=00f0ff" alt="Python">
<img src="https://img.shields.io/badge/PyTorch-0a0a14?style=for-the-badge&logo=pytorch&logoColor=ff2bd6" alt="PyTorch">
<img src="https://img.shields.io/badge/fits-1%2C200-00f0ff?style=for-the-badge&labelColor=0a0a14" alt="1,200 fits">
<img src="https://img.shields.io/badge/checks-10%2F10-fcee0a?style=for-the-badge&labelColor=0a0a14" alt="10 of 10 checks passed">
</p>

## `⟫ 01 // MISSION`

A planet makes its star wobble. We see that wobble as a change in the star's speed toward or away from us, called **radial velocity (RV)**. From those measurements we can work out the planet's orbit.

**Orbital-X asks: do neural methods fit these orbits better than classic least squares?**

> [!IMPORTANT]
> **Short answer: not in this benchmark.** Least squares was more accurate where the true orbit is known. On real stars there was no statistically clear winner.

## `⟫ 02 // PIPELINE`

<img src="assets/pipeline.svg" alt="Data goes to shared first guesses, then least squares, PINN and Neural ODE, then scoring" width="100%">

All three methods start from the same guesses. For each star, the restart with the lowest training χ² is kept.

## `⟫ 03 // RESULTS`

<img src="assets/results.svg" alt="Median error by method for synthetic and real data" width="100%">

| Metric (median) | Least squares | PINN | Neural ODE |
|:--|--:|--:|--:|
| Synthetic: eccentricity error | **0.032** | 0.062 | 0.049 |
| Synthetic: orbits recovered¹ | **95%** | 90% | 92.5% |
| Real: orbits recovered¹ | **52.5%** | 40% | 47.5% |

<sub>¹ Period within 2% and amplitude K within 25%. For real stars the comparison is with published values, which are estimates and not ground truth.</sub>

**How to read this**

- **Synthetic data:** least squares was closer to the true curve than the PINN on 27 of 40 systems, and than the Neural ODE on 28 of 40 (Wilcoxon p < 0.001).
- **Real data:** the PINN has the lowest median RMSE, but least squares still did better on 24 of 40 stars. The difference is not significant (p = 0.41).

<details>
<summary><b>⟫ Example fits (synthetic), including a miss</b></summary>
<br>

<img src="assets/example_fits.png" alt="Fitted RV curves for three synthetic systems" width="100%">

In the top panel, all three methods miss the sharp dips of the true orbit.
</details>

## `⟫ 04 // RUN IT`

```bash
pip install numpy pandas scipy astropy matplotlib torch torchdiffeq jupyter
jupyter notebook Orbital_X_simple.ipynb
```

Run all cells in order. A GPU is recommended. Finished fits are saved as checkpoints, so an interrupted run resumes where it stopped.

| Output (in `orbitalx_simple/`) | Contents |
|:--|:--|
| `report.html` | full report with all graphs |
| `final_metrics.csv` | summary table |
| `all_fits.csv` | every individual fit |
| `checks.csv` | the 10 correctness checks |

<sub>On Google Colab, outputs go to <code>MyDrive/OrbitalX_simple/</code>. Real data is downloaded from the <a href="https://exoplanetarchive.ipac.caltech.edu">NASA Exoplanet Archive</a>.</sub>

## `⟫ 05 // LIMITS`

- One planet per star; no stellar activity, extra jitter or instrument offsets.
- Neural methods use validation points to pick checkpoints; least squares does not.
- Training budgets differ between methods and were not tuned per star.
- The real sample was filtered to favour clear signals.

<p align="center"><code>// END OF TRANSMISSION //</code></p>
