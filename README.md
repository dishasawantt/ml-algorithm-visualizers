<div align="center">

# 🎛️ ML Algorithm Visualizers

### Interactive, browser-based explainers for the algorithms behind multi-armed bandits, offline reinforcement learning, and hierarchical clustering — no build step, no dependencies, just open and learn.

[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)
[![React](https://img.shields.io/badge/React_UMD-61DAFB?style=for-the-badge&logo=react&logoColor=black)](#)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![No Build](https://img.shields.io/badge/No_Build-6_demos-4c1?style=for-the-badge)](#)

**[Demos](#-demos) · [Run Locally](#-run-locally) · [Tech](#-technology) · [Standalone Versions](#-standalone-versions)**

</div>

<p align="center">
  <img src=".github/assets/hero.png" alt="A montage of the four visualizers: epsilon-greedy, UCB1, offline RL dataset pipeline, and hierarchical clustering" width="880">
</p>

---

## Overview

Bandit and RL algorithms are easy to write down and hard to *feel*. This repo is a small collection of **interactive explainers** that make the intuition visible — exploration vs. exploitation, confidence bounds, contextual rewards, offline-RL data pipelines, and clustering linkage — each as a single self-contained HTML page you can open in any browser.

## 🎮 Demos

| Demo | Topic | Live |
|---|---|---|
| **ε-Greedy** | Exploration vs. exploitation | [▶ open](https://dishasawantt.github.io/EpsilonGreedy/) |
| **UCB1** | Upper confidence bound | [▶ open](https://dishasawantt.github.io/UCB/) |
| **Linear UCB** | Contextual bandits | [▶ open](https://dishasawantt.github.io/LinearUCB/) |
| **Random Baseline** | Evaluation lower bound | [▶ open](https://dishasawantt.github.io/RandomBaseline/) |
| **Offline RL Dataset Pipeline** | Offline RL from diabetes data | [▶ open](https://dishasawantt.github.io/DatasetRL/) |
| **Hierarchical Clustering** | Linkage methods + quiz | [▶ open](https://dishasawantt.github.io/Intra-cluster-distances-in-hierarchical-clustering/) |

## 📂 Layout

```
bandits/
├── epsilon-greedy/       # ε-Greedy explainer
├── ucb/                  # UCB1 explainer
├── linear-ucb/           # Contextual (Linear UCB)
└── random-baseline/      # Evaluation baseline
reinforcement-learning/
└── dataset-pipeline/     # Offline RL from a diabetes dataset (React UMD)
clustering/
└── hierarchical-linkage/ # Linkage methods + self-grading quiz
index.html                # Hub landing page
```

## 🚀 Run Locally

Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/dishasawantt/ml-algorithm-visualizers.git
cd ml-algorithm-visualizers
python -m http.server 8080   # then open http://localhost:8080
```

## 🧰 Technology

Vanilla **HTML / CSS / JavaScript**, with **React (UMD)** for the offline-RL pipeline demo. No build step, no package install.

## 🔗 Standalone Versions

Each demo is also deployed on its own as a standalone GitHub Pages site:

| Standalone repo | Path in this monorepo |
|---|---|
| [EpsilonGreedy](https://github.com/dishasawantt/EpsilonGreedy) | `bandits/epsilon-greedy/` |
| [UCB](https://github.com/dishasawantt/UCB) | `bandits/ucb/` |
| [LinearUCB](https://github.com/dishasawantt/LinearUCB) | `bandits/linear-ucb/` |
| [RandomBaseline](https://github.com/dishasawantt/RandomBaseline) | `bandits/random-baseline/` |
| [DatasetRL](https://github.com/dishasawantt/DatasetRL) | `reinforcement-learning/dataset-pipeline/` |
| [Intra-cluster…](https://github.com/dishasawantt/Intra-cluster-distances-in-hierarchical-clustering) | `clustering/hierarchical-linkage/` |

---

<div align="center">

### Disha Sawant
**AI Application Engineer** · M.S. Computer Engineering @ SDSU

[![Portfolio](https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dishasawantt.github.io/resume)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/disha-sawant-7877b21b6)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dishasawantt)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dishasawantt@gmail.com)

</div>
