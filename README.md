# Standalone Sprout under a fixed training budget

**Raghotham Rao PS** · Research preprint 2.0 · 1 January 2027

[Read the paper](Sprout-v2.0.pdf) · [Website](https://psraghothamrao8.github.io/sprout-preprint/) · [Replication package](https://github.com/psraghothamrao8/sprout-replication/tree/v2.0.0/solo_prose) · [Source](https://github.com/psraghothamrao8/sprout-replication/tree/v2.0.0/solo_prose/manuscript) · [BibTeX](Sprout.bib) · [Checksums](SHA256SUMS) · [Release](https://github.com/psraghothamrao8/sprout-preprint/releases/tag/v2.0.0)

Standalone Sprout is a 132M-parameter Transformer trained from random weights with its own vocabulary. In a short pretraining comparison it used **9.05% and 9.38% fewer bits per byte** than the SmolLM2-360M architecture freshly trained at the same dense matrix budget. It won on all 24 author groups after averaging the two training seeds within each book.

**The released pretrained SmolLM2-360M won every external comparison.** Its historical training cost was outside the matched experiment. Sprout saw roughly 2.72 times as many target tokens as the fresh control. The comparison measures two complete systems, with different data exposure, on English prose. It does not demonstrate general model superiority or AGI.

Adaptive memory helped relative to unaided Sprout, but continuous allocation saved another 51 and 59 bits per passage on average. The paper separates learned state from the immediate effect of exposing branches, and derives a bound on what an opening can change.

## Citation

Raghotham Rao PS (2027). *Standalone Sprout under a fixed training budget*. Research preprint, version 2.0. [Permanent version record](https://github.com/psraghothamrao8/sprout-preprint/releases/tag/v2.0.0). [CC BY 4.0](LICENSE.md). This author-directed, AI-assisted study has not undergone peer review.

## Earlier study

The 2026 recurrent model is a distinct experiment. Its original paper, citation and DOI remain available.

[Original paper](Sprout-v1.0.pdf) · [Study page](v1.html) · [Original release](https://github.com/psraghothamrao8/sprout-preprint/releases/tag/v1.0.0) · [Version 1 DOI](https://doi.org/10.5281/zenodo.25744639) · [Version 1 BibTeX](Sprout-v1.bib)
