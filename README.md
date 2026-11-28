# Natural Induction in Gene Regulatory Networks

**Conditions for Transfer from Self-Modelling Networks**  
MSc Artificial Intelligence dissertation, University of Southampton — October 2026

> **Repository status:** prepared as an academic landing page for the dissertation, its supplementary material and the associated code repositories. Please check the university's rules and obtain any required written permission before making this repository public.

## Abstract

Natural induction proposes a within-lifetime adaptive process in which a system improves its optimisation by reorganising its internal dynamics in response to environmental pressure. This dissertation investigates whether a gene regulatory network (GRN) can implement induction as a process distinct from natural selection, with induced solutions confined to an individual's lifetime.

The project first reproduces earlier work on learning-guided evolution, self-modelling Hopfield networks and evolving Hebbian interactions in GRNs. It then introduces a GRN induction mechanism with two nested processes: a plastic search over phenotype space, gated by fitness and an energy differential, and a contrastive update to the interaction matrix over repeated rounds within a lifetime.

The results indicate that induction improves plastic search within a lifetime, but the resulting adaptive-ability measure does not provide a useful signal for evolution in the tested model. Across five induction rounds, mean plastic AUC increases from 0.76 to 0.95 across eleven interaction structures, with improvement in 52 of 55 runs. In evolutionary experiments, selection on adaptive ability performs worse than selection on phenotype: after 20,000 generations in a switching environment, native fitness is 1.29 ± 0.54 versus 2.73 ± 0.07, and interaction-matrix alignment is 0.16 versus 0.70. The dissertation attributes this limitation to sign symmetry in the energy function and saturation of the adaptive signal.

## Research question

Can a gene regulatory network implement natural induction as a genuinely separate, within-lifetime process, and does that process contribute to adaptation beyond natural selection alone?

## Main contributions

- Re-implementations of earlier models used as baselines: Hinton and Nowlan's learning-guided evolution, self-modelling in a Hopfield network, and evolving Hebbian interactions in GRNs.
- A GRN model with a within-lifetime plastic search and a contrastive update to its interaction matrix.
- Experiments separating the within-lifetime effect of induction from its use as an evolutionary fitness signal.
- A regression suite designed to guard against implementation defects that could silently alter experimental results.

## Key findings

- **Within-lifetime effect:** across five rounds, plastic AUC rises from 0.76 to 0.95 averaged over eleven interaction structures; 52 of 55 runs improve.
- **Evolutionary transfer:** adaptive ability saturates over almost the whole two-tenet space and does not provide a useful selection gradient in the tested conditions.
- **Switching environment:** after 20,000 generations, adaptive-ability-selected lineages have native fitness of 1.29 ± 0.54, compared with 2.73 ± 0.07 for phenotype-selected lineages.
- **Interaction structure:** target alignment is 0.16 versus 0.70; in the modular environment, modularity is 0.09 versus 0.22.
- **Mechanistic explanation:** the energy function is invariant under sign inversion, so the contrastive update reinforces the target and its negative complement equally; the adaptive signal also saturates.

See the dissertation for experimental definitions, qualifications, full results and discussion.

## Repository contents

```text
.
├── README.md
├── CITATION.cff
├── dissertation/
│   └── dissertation.pdf
├── figures/
│   └── README.md
├── supplementary/
│   ├── reproducibility.md
│   └── experimental-parameters.md
└── code/
    └── repositories.md
```

## Code repositories

The four codebases remain separate so that each has its own history and can be reproduced independently:

1. [Main MSc project](https://github.com/Josh999999/MSc-Final-Project) — Chapter 3 model, Chapter 5 experiments and results, regression suite, and IRIDIS job scripts.
2. [How learning guides evolution](https://github.com/Josh999999/How-learning-can-guide-evolution) — Hinton and Nowlan reproduction, §5.2.
3. [Self-modelling Hopfield network](https://github.com/Josh999999/Self-Modelling-Hopefield-Network) — §5.3.
4. [Evolving GRNs creates Hebbian interactions](https://github.com/Josh999999/Heb-s-Rule-GRN) — §5.4 and Appendix A.

## Reproducibility

Start with [the reproducibility notes](supplementary/reproducibility.md) and [experimental parameters](supplementary/experimental-parameters.md). The main project uses a shared `Config.py` for default parameters. The dissertation reports that the regression suite is run before experiments and cluster jobs.

The repositories list their own dependencies and contain the corresponding code and experiment outputs. The dissertation identifies NumPy and Matplotlib as dependencies for the first three codebases, with SciPy additionally listed for the evolving-GRN reproduction. Check each repository's current `requirements.txt` and instructions before running it.

## Figures

The `figures/` directory is reserved for figures exported from the dissertation or generated directly by the code repositories. Add only figures that you have permission to redistribute, and retain their original captions and attribution. See `figures/README.md`.

## Citation

If you use or refer to this work, cite the dissertation using the metadata in [`CITATION.cff`](CITATION.cff). Replace any remaining author or examiner placeholders in the dissertation PDF before distributing it.

## Licence

No licence is asserted by this repository. Unless you add an explicit licence, all rights remain with the relevant rights holder. Check the university's rules and any third-party code/data/figure licences before redistribution.
