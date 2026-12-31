# Does adaptive growth improve a recurrent language model?

**Raghotham Rao PS**
Research preprint · Version 1.0 · 29 December 2026

[DOI 10.5281/zenodo.25744639](https://doi.org/10.5281/zenodo.25744639) · [Code and measurements](https://github.com/psraghothamrao8/sprout-replication) · [Paper website](https://psraghothamrao8.github.io/sprout-preprint/v1.html) · [Full paper, 15 pages](Sprout-v1.0.pdf) · [Version record](https://github.com/psraghothamrao8/sprout-preprint/releases/tag/v1.0.0) · [BibTeX](Sprout-v1.bib)

## Abstract

A recurrent predictor can change its readout while learning from text. Does this help it acquire new computations or avoid the cost of unnecessary ones? Sprout tests pairs of opposing nonlinear units that preserve predictions at birth and can immediately learn from errors. It selects among growth, refitting, removal and retention using subsequent text.

Across 240 immediate continuations from ten novels, growth used 0.204% fewer bits than an always-present six-block extension. The unchanged adapted parent scored slightly better overall. A separate experiment found a small gain from accumulating earlier prediction errors, with little further benefit from learning their timing. The paper derives why wiring and nonlinearity can affect the output at different orders near initialization.

## Citation

Raghotham Rao PS (2026). *Does adaptive growth improve a recurrent language model?* Research preprint, version 1.0. Zenodo. [https://doi.org/10.5281/zenodo.25744639](https://doi.org/10.5281/zenodo.25744639)

The [checksum](SHA256SUMS) identifies the exact PDF. To verify a downloaded copy against GitHub’s signed release record, use the GitHub CLI in the directory containing the PDF.

~~~sh
gh release verify-asset v1.0.0 Sprout-v1.0.pdf --repo psraghothamrao8/sprout-preprint
~~~

## Scope

This is an independent preprint. It has not undergone peer review. Raghotham Rao PS proposed the problem and directed the investigation. Codex generated code, ran experiments, produced figures and drafted the paper. Claude and Gemini contributed methodological suggestions. The paper describes the comparisons and limitations. The [replication package](https://github.com/psraghothamrao8/sprout-replication/releases/tag/v1.0.0) was published after the PDF. It contains software, measurements, a synthetic example and verification scripts. Original training texts and full checkpoints remain private.

The paper is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [the license notice](LICENSE.md) for credit and reuse.
