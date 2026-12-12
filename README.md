# Analytic continuation at the complex locus of a real-analytic hypersurface

**Zhijian Chen** · Research draft · Version 1 · 12 December 2026

[Read the paper](papers/paper_v1.pdf) · [LaTeX source](papers/src/main.tex) · [Personal website](https://chen-zhijian.github.io/#continuation-complex-locus)

A local biholomorphism takes a strictly pseudoconvex piece of a real-analytic hypersurface into a compact, simply connected, nowhere spherical strictly pseudoconvex boundary. Along every path in that piece approaching the complex locus, the images accumulate on a full circle. Varying the angular speeds gives higher-dimensional tori as cluster sets.

This draft addresses Problem 4.11 in [*Some problems in complex variables*](https://github.com/chen-zhijian/scv-problem-list). The numbering follows the 10 December 2026 version. The arguments are offered for independent verification.

## Build the paper

Run the following command from the repository root with Python 3 and pdfLaTeX installed.

```sh
python verification/scripts/build.py
```

The script runs three LaTeX passes, checks the final log for unresolved references, and writes the compiled PDF to `build/main.pdf`. The [licensing notice](LICENSE-NOTICE.md) records the manuscript’s licensing status.
