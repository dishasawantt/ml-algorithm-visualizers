# ML Algorithm Visualizers

> Interactive educational demos for multi-armed bandits, offline RL datasets, and hierarchical clustering.

## Demos

| Demo | Path | Topic |
|---|---|---|
| ε-Greedy | `bandits/epsilon-greedy/` | Exploration vs exploitation |
| UCB1 | `bandits/ucb/` | Upper confidence bound |
| Linear UCB | `bandits/linear-ucb/` | Contextual bandits |
| Random Baseline | `bandits/random-baseline/` | Evaluation baseline |
| Dataset Pipeline | `reinforcement-learning/dataset-pipeline/` | Offline RL from diabetes data |
| Hierarchical Clustering | `clustering/hierarchical-linkage/` | Linkage methods + quiz |

## Run Locally

Open `index.html` in a browser, or serve with any static file server:

```bash
python -m http.server 8080
```

## Deploy

Host on GitHub Pages — push to `main` and enable Pages from root.

## Technology

Vanilla HTML/CSS/JavaScript and React (UMD) for the RL pipeline demo. No build step required.

## Consolidated From

These standalone repos are archived; demos live in this monorepo:

| Archived repo | Path in this repo |
|---|---|
| EpsilonGreedy | `bandits/epsilon-greedy/` |
| UCB | `bandits/ucb/` |
| LinearUCB | `bandits/linear-ucb/` |
| RandomBaseline | `bandits/random-baseline/` |
| DatasetRL | `reinforcement-learning/dataset-pipeline/` |
| Intra-cluster-distances-in-hierarchical-clustering | `clustering/hierarchical-linkage/` |

## Author

**Disha Sawant** — [GitHub](https://github.com/dishasawantt)
