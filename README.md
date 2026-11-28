# Development and Evaluation of Convolutional Neural Networks on GPU with CUDA and cuDNN for Computer Vision Applications

**Diploma thesis** — Department of Informatics and Computer Engineering, University of West Attica (2026)

This repository contains the **LaTeX source and the final PDF** of the thesis.
The implementation it describes (C++/CUDA code, benchmarks) is in
**[cuda-cnn-thesis-wip](https://github.com/AchilleasRakovitis/cuda-cnn-thesis-wip)**.

📄 **[Read the thesis (PDF)](main.pdf)**

- **Author:** Achilleas Rakovitis
- **Supervisor:** Prof. Vasileios Mamalis
- **Status:** completed and examined, October 2026

## In short

- **Phase 1:** a complete Mini-VGG CNN for CIFAR-10 written in C++/CUDA directly on cuDNN and cuBLAS, with no deep-learning framework. It was verified with a gradient check and an overfit test and reaches 66.87% test accuracy.
- **Phase 2:** cuDNN's forward convolution replaced by four custom CUDA kernels following the tile hierarchy of Lopes (2026): naive, shared-memory tiled, register-tiled and outer-product. All four reproduce the cuDNN output exactly.
- **Result:** on an NVIDIA TITAN RTX, the outer-product kernel was the fastest implementation on all three layers. It was 3.2× faster than the pinned cuDNN baseline at layer 1 and 1.1–1.4× faster than the best measured cuDNN algorithm on the deeper layers, on these small CIFAR-10 layers.

## Chapters

1. Introduction
2. Convolutional Neural Networks
3. GPU Computing with CUDA, cuDNN, and cuBLAS
4. Phase 1 Implementation: A cuDNN Baseline CNN
5. Phase 2 Implementation: Custom Convolution Kernels
6. Results and Evaluation
7. Conclusions and Future Work

## Build

    latexmk -pdf main.tex

Requires TeX Live 2023+ with biber (biblatex, IEEE style).

## Structure

- `main.tex` — master file: preamble, formatting, chapter includes
- `pages/` — one file per chapter and front-matter page
- `figures/` — images and diagrams
- `references.bib` — bibliography (IEEE style via biblatex/biber)
