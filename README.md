# Diploma Thesis — UNIWA

**Development and Evaluation of Convolutional Neural Networks on GPU
with CUDA and cuDNN for Computer Vision Applications**

Achilleas Rakovitis · A.M. 19390200
Supervisor: Prof. Vasileios Mamalis
Department of Informatics and Computer Engineering,
University of West Attica

Implementation code: https://github.com/AchilleasRakovitis/cuda-cnn-thesis-wip

## Build

    latexmk -pdf main.tex

Requires TeX Live 2023+, biber, and references.bib.

## Structure

- `main.tex` — master file: preamble, formatting, chapter includes
- `pages/` — one file per chapter and front-matter page
- `figures/` — images and diagrams
- `code/` — source listings included in the appendix
- `references.bib` — bibliography (IEEE style via biblatex/biber)
