# Experimental parameters and result summary

This file is an index, not a replacement for the dissertation's full methods and results.

## Main induction model

The dissertation describes a GRN with genotype `G`, interaction matrix `B`, and phenotype `P`. Standard development iterates:

`P(t + 1) = P(t) + τ1 tanh(BP(t)) − τ2 P(t)`, with `P(0) = G`.

The within-lifetime process combines:
1. a plastic search over phenotype mutations, with acceptance controlled by fitness and an energy gate; and
2. a contrastive interaction-matrix update over repeated rounds.

The update is:

`B ← B + η(P+ P+ᵀ − P Pᵀ)`

where `P` is the phenotype at the start of the plastic search and `P+` is the phenotype at its end. The induced matrix is used for the lifetime score and is not inherited.

## Reported headline results

| Result | Reported value |
|---|---:|
| Plastic AUC, first to fifth induction round | 0.76 to 0.95 |
| Runs improving across five rounds and eleven structures | 52 / 55 |
| Native fitness after 20,000 generations, adaptive-ability selection | 1.29 ± 0.54 |
| Native fitness after 20,000 generations, phenotype selection | 2.73 ± 0.07 |
| Interaction-matrix target alignment, adaptive-ability vs phenotype selection | 0.16 vs 0.70 |
| Modularity in modular environment, adaptive-ability vs phenotype selection | 0.09 vs 0.22 |

For the full parameter values, gate definitions, experimental design, confidence/variation measures and qualifications, consult Chapters 3–6 and Appendix A of the dissertation.
