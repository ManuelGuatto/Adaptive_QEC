# Real-time Adaptive Quantum Error Correction by Model-free Multi-agent Learning

[![arXiv](https://img.shields.io/badge/arXiv-2509.03974v1-b31b1b.svg)](https://arxiv.org/abs/2509.03974)

This repository contains the code and resources accompanying the paper:

**Real-time adaptive quantum error correction by model-free multi-agent learning**  
*Manuel Guatto, Francesco Preti, Michael Schilling, Tommaso Calarco, F. A. Cárdenas-López, Felix Motzoi*  

📄 [Read the full paper on arXiv](https://arxiv.org/abs/2509.03974)

---

## Overview

Quantum error correction (QEC) is essential for building scalable quantum computers, but conventional schemes assume **stationary noise**. This work introduces a **two-level adaptive framework** that overcomes this limitation:

1. **Multi-Agent Reinforcement Learning (MARL)**  
   - Discovers full QEC cycles (encoding, stabilizer measurement, recovery) from scratch.  
   - Requires no prior knowledge of the noise model.  
   - Can generate **novel QEC codes** tailored to multi-level (qudit) architectures.  

2. **BRAVE: Bandit Retraining for Adaptive Variational Error correction**  
   - Continuously adapts QEC performance to **time-varying noise**.  
   - Uses a lightweight reinforcement learning bandit to decide when retraining is necessary.  
   - Maintains high logical fidelity with **minimal retraining overhead**.  

Together, MARL and BRAVE improve logical fidelity by **more than an order of magnitude** under non-stationary noise compared to conventional QEC approaches.

---

## Main Framework

<div align="center">
  <!-- Replace with actual path to your figure -->
  <img width="1625" height="1264" alt="Figure_1-1" src="https://github.com/user-attachments/assets/fcce2f3b-e104-4c8f-97d0-25b130dfa32a" />
  <br/>
  <em>Fig. 1: Multi-agent RL for QEC code discovery and BRAVE for adaptive retraining.</em>
</div>

---

## Installation

We recommend using [conda](https://docs.conda.io/) with the provided environment file:

```bash
# Create and activate environment
conda env create -f environment.yml
conda activate base
