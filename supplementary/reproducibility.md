# Reproducibility notes

## Main project

The main project repository contains the GRN model, experiment scripts and results, regression suite, and IRIDIS job scripts. The dissertation describes twelve shared modules around one model; experiments import the same development, plasticity and induction routines. Default parameters are held in `Config.py`.

The regression suite is run before each experiment and cluster job. The dissertation's Appendix B lists eighteen assertions and explains the implementation defects they guard against. Run the test command documented by the repository (the dissertation records `python tests.py`) before running experiments.

## Reproduction repositories

- Hinton and Nowlan reproduction: NumPy and Matplotlib.
- Self-modelling Hopfield network: NumPy and Matplotlib.
- Evolving GRNs / Hebbian interactions: NumPy, Matplotlib and SciPy.

Install dependencies using each repository's own `requirements.txt`. The repository source is authoritative for current commands and file names.

## Randomness and compute

The dissertation discusses reproducibility controls and records use of the University of Southampton IRIDIS High Performance Computing Facility. Use the seeds and job configurations supplied in the relevant repository. Do not assume that a local run is equivalent to the cluster experiment unless its configuration, seed and software environment match.

## Interpretation

The dissertation distinguishes the within-lifetime plastic-search result from the evolutionary-transfer result. These are separate experimental claims and should not be conflated.
