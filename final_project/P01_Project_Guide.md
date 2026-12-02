**FINAL RESEARCH PROJECT 01 / Week 9 · Multivariate statistics**

**Robust multivariate selection of SDSS quasars**

# Research question

How sensitive is quasar sample membership to feature representation, distance metric and measurement uncertainty?

# Data and prerequisites

Real SDSS DR14Q catalogue. Use the official FITS release or a documented instructor-provided subset. The current repository SQL file is a placeholder; do not assume the teaching CSV exists. Record catalogue version, retrieval route, identifiers, magnitude definition, extinction treatment, quality flags and every cut. Use a fixed reproducible subset if memory is limited.

# Required investigation

**1. Data audit.** Inspect redshift, photometric errors, missing values, duplicates and selection effects. Recalculate colours from consistently corrected magnitudes; specify redshift bins and minimum occupancy. Report counts before and after cuts.

**2. Feature geometry.** Compare z + five magnitudes; z + four colours; z + reference magnitude + four colours; and the full redundant vector. Compute rank, eigenvalues, condition number and correlations. Explain why the ten-dimensional vector has rank at most six.

**3. Selection metrics.** Compare standardised diagonal, median/MAD, pseudoinverse Mahalanobis and shrinkage covariance distances. Use identical candidate sets and a prespecified selection fraction (e.g. 5% per bin). Compare Spearman ranks and Jaccard overlap; test invariance between invertible feature representations using ordinary Mahalanobis distance.

**4. Stability.** Bootstrap reference objects within each bin (200–500 repetitions), rank a fixed candidate pool and calculate selection frequencies. Separately perturb magnitudes using their reported uncertainties; recompute colours, not independent colour noise. State the error-correlation assumption.

# Scientific validation and interpretation

Compare selected objects with the parent and redshift/luminosity-matched samples using held-out spectral properties (e.g. line widths or mass estimates if available). Avoid calling absolute magnitude an independent measurement. If no physical catalogue is available, analyse held-out photometric observables and explicitly limit the conclusion. Investigate redshift-bin sensitivity.

# Required outputs

Correlation heatmap; eigenvalue spectrum; PCA projection; overlap versus redshift; bootstrap selection-frequency distribution; held-out validation plot. Report sample counts and effect sizes, not only p-values.

# Submission and assessment

Submit a reproducible notebook, environment/dependency record, data provenance and a 4–6 page scientific report (question, data, methods, results, limitations, conclusions). Prepare a 10–15 minute oral defence. Real observational data are mandatory; resampling is allowed for uncertainty analysis. Do not present simulated values as observations.

Project rubric / 100: scientific question 10; data audit 10; statistical formulation 15; implementation 15; uncertainty 15; validation 20; interpretation 10; reproducibility 5. Project contributes 40% of course grade; oral defence is assessed separately (10%).

# Guided reading

**Pâris et al. (2018). The SDSS quasar catalogue: fourteenth data release. A&A 613, A51.** [<u>Read online</u>](https://www.sdss4.org/dr14/algorithms/qso_catalog/) — Catalogue selection, photometry and flags.

**Ledoit & Wolf (2004). A well-conditioned estimator for large-dimensional covariance matrices. J. Multivar. Anal. 88, 365–411.** [<u>Read online</u>](https://doi.org/10.1016/S0047-259X(03)00096-4) — Shrinkage covariance and conditioning.

**Jolliffe & Cadima (2016). Principal component analysis: a review and recent developments. Phil. Trans. R. Soc. A 374, 20150202.** [<u>Read online</u>](https://doi.org/10.1098/rsta.2015.0202) — PCA, scaling and interpretation.

**Course case study: arXiv:2608.23579 (as listed in the course README).** [<u>Read online</u>](https://arxiv.org/abs/2608.23579) — Critically examine selection versus standardisation; bibliographic details not independently verified.
