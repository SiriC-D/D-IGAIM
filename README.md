# D-IGAIM: A Diversity-Aware Improved Genetic Algorithm for Scalable Influence Maximization in Social Networks

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1JMrsKw0xO93lOovFRyzRYdZjqUKi2hG3?usp=sharing)

This repository contains the official implementation and research paper for **D-IGAIM**, a hybrid evolutionary approach designed to maximize information propagation across social network structures while explicitly preserving community diversity.

📄 **[Read the Full Research Paper (PDF)](./D-IGAIM%20Research%20Paper.pdf)**

---

## 🚀 Key Contributions
* **Community-Aware Initialization:** Integrates Louvain community detection to ensure structural variety in early populations, improving global exploration[cite: 1].
* **Adaptive Local Search (D-NALS):** Features a specialized neighborhood-adaptive refinement step that prunes redundant cluster-heavy nodes to optimize computational convergence[cite: 1].
* **Performance Milestones:** Attains an average **18.2% increase in unique community penetration** and up to a **78x runtime speed-up factor** compared to standard greedy baselines (like CELF++)[cite: 1].

---

## 📂 Repository Structure
* `D_IGAIM.ipynb`: Complete interactive Python code implementation including graph loading, metaheuristic operators, and benchmarking suites.
* `D-IGAIM Research Paper.pdf`: Formal, IEEE-formatted technical research paper outlining the mathematical methodology and empirical analysis[cite: 1].
* `Datasets/`: Network graph topologies used for algorithmic validation (sourced from Network Repository)[cite: 1].

---

## 🛠️ Tech Stack & Requirements
* **Language:** Python 3.x
* **Core Libraries:** `networkx`, `python-louvain`, `numpy`, `matplotlib`
