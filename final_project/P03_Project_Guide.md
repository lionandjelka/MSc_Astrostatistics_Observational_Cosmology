**FINAL RESEARCH PROJECT 03 / Week 11 · Bayesian inference**

**Multi-probe cosmological information gain**

# Research question

How much independent cosmological information is gained by combining supernovae and BAO, and under what conditions could quasars add further constraints?

# Data and prerequisites

Use Pantheon+ with its matched covariance and public DESI DR2 BAO distance summaries and covariance. Use the release-specific redshift and observable ordering, units and correlations. A QSO likelihood is optional until an instructor-approved, independently validated distance indicator and calibration model are supplied; a photometric selection alone is not a distance measurement.

# Required investigation

**1. Likelihoods.** Implement flat ΛCDM distances, SN likelihood with a free intercept for uncalibrated data, and BAO likelihood using the supplied D_M/r_d, D_H/r_d or D_V/r_d observables. Use Cholesky solves and match covariance rows to data. State the conditional-independence assumptions.

**2. Identifiability.** Fit SN only, BAO only and SN + BAO. Demonstrate the H0–absolute-magnitude and H0–sound-horizon degeneracies. Use identifiable combinations such as H0 r_d and Ωm or add a clearly documented external calibration. Do not treat fixed r_d as a model-independent measurement.

**3. Bayesian inference.** Specify proper priors and parameter units; use consistent priors when comparing fits. Run MCMC or a validated low-dimensional grid. For MCMC report effective sample size, rank-normalised R-hat and trace diagnostics. Show marginal and joint credible regions.

**4. Information and robustness.** Compare uncertainty ratios and credible-region areas on common identifiable parameters. Optionally estimate KL divergence with direction and estimator stated. Repeat with one prior change and one defensible observational cut; inspect probe-specific residuals and predictive consistency.

# Scientific validation and interpretation

Optional QSO extension: use a documented observable–distance relation, nuisance parameters and intrinsic scatter; propagate calibration uncertainty and avoid double-counting SN information. If calibrated on overlapping SN data, model shared calibration jointly or use an independent calibration set. A valid baseline SN + BAO project receives full credit without quasars.

# Required outputs

Redshift coverage; SN-only and BAO-only constraints; joint contours; calibration-degeneracy figure; precision comparison; prior/cut sensitivity; probe-specific residual or predictive checks.

# Submission and assessment

Submit a reproducible notebook, environment/dependency record, data provenance and a 4–6 page scientific report (question, data, methods, results, limitations, conclusions). Prepare a 10–15 minute oral defence. Real observational data are mandatory; resampling is allowed for uncertainty analysis. Do not present simulated values as observations.

Project rubric / 100: scientific question 10; data audit 10; statistical formulation 15; implementation 15; uncertainty 15; validation 20; interpretation 10; reproducibility 5. Project contributes 40% of course grade; oral defence is assessed separately (10%).

# Guided reading

**Brout et al. (2022). The Pantheon+ analysis: cosmological constraints. ApJ 938, 110.** [<u>Read online</u>](https://arxiv.org/abs/2202.04077) — SN distances and nuisance parameters.

**DESI Collaboration (2025). DESI DR2 results II: BAO measurements and cosmological constraints. Phys. Rev. D 112, 083515.** [<u>Read online</u>](https://arxiv.org/abs/2503.14738) — BAO observables, likelihood and interpretation.

**DESI DR2 public cosmology products.** [<u>Read online</u>](https://data.desi.lbl.gov/doc/papers/dr2/) — Obtain the distance vector and covariance; check the exact release.

**Vehtari et al. (2021). Rank-normalization, folding, and localization: an improved R-hat. Bayesian Analysis 16, 667–718.** [<u>Read online</u>](https://doi.org/10.1214/20-BA1221) — MCMC convergence diagnostics.

**Course case study: arXiv:2608.23579 (as listed in the course README).** [<u>Read online</u>](https://arxiv.org/abs/2608.23579) — Optional QSO calibration audit; bibliographic details not independently verified.
