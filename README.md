# SPNL
 Learning from Negative Priors: Synergistic Positive-Negative Learning for Noisy-Label Remote Sensing Scene Classification

[![Status](https://img.shields.io/badge/Status-Under%20Review-blue.svg)]()
[![License](https://img.shields.io/badge/License-MIT-green.svg)]()

> **Official implementation for the paper "Learning from Negative Priors: Synergistic Positive-Negative Learning for Noisy-Label Remote Sensing Scene Classification"**

## 📖 Introduction

This repository contains the source code for our paper on robust **Remote sensing image (RSI) scene classification**. 

Learning from real-world remote sensing data often means dealing with imperfect, noisy annotations. While many existing robust methods can achieve reasonable in-distribution performance, they tend to overfit the clean subset of the source data, which may bottleneck the out-of-distribution (OOD) transferability of their learned representations.

To address this, we propose the **SPNL** framework. Instead of passively tolerating noise, SPNL actively extracts reliable supervision by reinterpreting a noisy label into a set of high-fidelity negative priors. By introducing a Negative-Prior-Driven Contrastive mechanism, we elevate negative supervision into a direct structuring force on the feature manifold. This establishes a robust "structural anchor" that helps to reconcile the trade-off between noise robustness and fitting capability, yielding markedly improved generalization and transferability.

## 🚀 Code Availability

**The complete source code, pre-trained models, and training scripts will be fully open-sourced here.** 

Currently, the manuscript is under peer review. To comply with the double-blind review process (if applicable) and organizational guidelines, the code repository is temporarily kept private/placeholder. 

Once the paper is accepted or published, we will immediately release:
- Data preprocessing scripts.
- The complete implementation of the SPNL framework.
- Training and evaluation scripts for both in-distribution and cross-dataset transfer protocols.
- Model weights for quick reproduction.

Please `Watch` or `Star` this repository to stay updated!

## 📊 Datasets

Our framework is evaluated on the following remote sensing benchmarks. Instructions for downloading and preparing these datasets will be provided upon code release:
- **Million-AID**
- **AID**
- **NWPU-RESISC45 (NR)**

## 📧 Contact

If you have any questions regarding the paper or the upcoming code release, please feel free to open an issue or contact the authors (contact information will be updated upon publication).
