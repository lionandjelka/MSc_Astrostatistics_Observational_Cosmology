**FINAL RESEARCH PROJECT 02 / Week 10 · Non-parametric inference**

**Gaussian-process cosmological reconstruction**

# Research question

Are deviations from a flat ΛCDM distance–redshift relation robust to GP kernel, mean function and observational covariance choices?

# Data and prerequisites

Use the Pantheon+ release and its statistical-only and statistical-plus-systematic covariance files. Reuse scripts/pantheon_covariance_tools.py. Follow release conventions for distance moduli, redshifts, calibrators and repeated observations. Apply the same row mask to both covariance axes. State the absolute-distance calibration or fit a free additive intercept.

# Required investigation

**1. Baseline.** Fit a flat ΛCDM reference using the same data, calibration and covariance as the GP. Define the reconstruction target: distance modulus or residual relative to a stated mean. Plot data and reference with uncertainties.

**2. GP likelihood.** Implement C = K + C_obs using Cholesky solves, not explicit inversion. Compare diagonal statistical errors, statistical-only covariance and full covariance. Distinguish latent-function uncertainty from predictive observation uncertainty; the standard sklearn alpha argument cannot encode a full covariance.

**3. Model sensitivity.** Compare RBF, Matérn 3/2 and Matérn 5/2 kernels, using consistent amplitude and length-scale priors or bounds. Compare a centred constant mean and a ΛCDM reference mean. Fit hyperparameters by marginal likelihood; for the preferred model assess hyperparameter uncertainty via posterior sampling or a grid.

**4. Validation.** Use redshift-block cross-validation, accounting for train–test cross-covariance when predicting correlated observations. Report predictive log scores and interval coverage; check numerical conditioning and high-redshift boundary effects. Assess deviations with joint posterior draws or an explicitly defined global statistic.

# Scientific validation and interpretation

Optional: reconstruct H(z) from derivatives of comoving distance only under spatial flatness and a stated absolute calibration; otherwise reconstruct a dimensionless expansion rate. Propagate joint GP derivative uncertainty and reject physically inadmissible distance derivatives transparently. Do not interpret pointwise excursions as evidence of new physics.

# Required outputs

Hubble diagram; kernel comparison with latent uncertainty; covariance sensitivity; hyperparameter likelihood/posterior; residual reconstruction; blocked-validation scores and coverage. Optional H(z) plot with propagated uncertainty.

# Submission and assessment

Submit a reproducible notebook, environment/dependency record, data provenance and a 4–6 page scientific report (question, data, methods, results, limitations, conclusions). Prepare a 10–15 minute oral defence. Real observational data are mandatory; resampling is allowed for uncertainty analysis. Do not present simulated values as observations.

Project rubric / 100: scientific question 10; data audit 10; statistical formulation 15; implementation 15; uncertainty 15; validation 20; interpretation 10; reproducibility 5. Project contributes 40% of course grade; oral defence is assessed separately (10%).

# Guided reading

**Brout et al. (2022). The Pantheon+ analysis: cosmological constraints. ApJ 938, 110.** [<u>Read online</u>](https://arxiv.org/abs/2202.04077) — Data, calibration and covariance.

**Pantheon+ / SH0ES public data release.** [<u>Read online</u>](https://github.com/PantheonPlusSH0ES/DataRelease) — Read release documentation before selecting rows.

**Rasmussen & Williams (2006). Gaussian Processes for Machine Learning. MIT Press.** [<u>Read online</u>](https://gaussianprocess.org/gpml/) — Chapters 2, 4 and 5: regression, kernels and model selection.

**Seikel, Clarkson & Smith (2012). Reconstruction of dark energy and expansion dynamics using Gaussian processes. JCAP 06, 036.** [<u>Read online</u>](https://doi.org/10.1088/1475-7516/2012/06/036) — Cosmological reconstruction and derivatives.
