# Development and Evaluation of Convolutional Neural Networks on GPU with CUDA and cuDNN for Computer Vision Applications

**Diploma thesis** — Department of Informatics and Computer Engineering, University of West Attica (2026)

This repository contains the **LaTeX source and the final PDF** of the thesis.
The implementation it describes (C++/CUDA code, benchmarks) is in
**[cuda-cnn-thesis-wip](https://github.com/AchilleasRakovitis/cuda-cnn-thesis-wip)**.

📄 **[Read the thesis (PDF)](main.pdf)**

- **Author:** Achilleas Rakovitis
- **Supervisor:** Prof. Vasileios Mamalis
- **Status:** completed and examined, October 2026

## Build

    latexmk -pdf main.tex

Requires TeX Live 2023+ with biber (biblatex, IEEE style).

## Structure

- `main.tex` — master file: preamble, formatting, chapter includes
- `pages/` — one file per chapter and front-matter page
- `figures/` — images and diagrams
- `references.bib` — bibliography (IEEE style via biblatex/biber)
