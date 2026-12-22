# Network Intrusion Detection — Decision Tree From Scratch (KDD Cup 1999)

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![From Scratch](https://img.shields.io/badge/Implementation-Pure%20NumPy%20%2F%20Pandas-informational.svg)]()

From-scratch Python implementation of a pruned decision tree classifier (`TreeNode`, entropy/information gain, Gini impurity, and Graphviz export) trained and evaluated on the **KDD Cup 1999** network intrusion detection dataset. Built as the final project for Advanced Programming at IUST (Spring 2025).

## Problem & Dataset

- **Dataset:** KDD Cup 1999 network connection records, categorized by attack family (`normal`, `dos`, `probe`, `r2l`, `u2r`).
- **Preprocessed Artifacts Included:** `kdd_selected.csv`, raw and discretized splits (`kdd_train*.csv`, `kdd_val*.csv`, `kdd_test*.csv`), and rendered tree visualization (`kdd_decision_tree.pdf`).

## Methodology & Pipeline (`KDD.py`)

1. **Ingestion & Preprocessing:** Downloads/decompresses KDD Cup 1999 (`requests`, `gzip`), maps attack subtypes to attack families, selects top features, and discretizes continuous numerical features.
2. **Splitting:** Partitions data into train, validation, and test CSVs.
3. **Tree Construction & Pruning:** Implements custom `TreeNode`, class-weighted entropy/information gain, Gini impurity, recursive splitting, validation-based pruning, and Graphviz `Digraph` rendering (`kdd_decision_tree.pdf`).

## Evaluation & Results

Rendered pruned decision tree graph: `kdd_decision_tree.pdf`.

<!-- TODO: Add final test-set classification accuracy and per-class precision/recall/F1 metrics from running KDD.py -->

## Tech Stack & Reproducibility

- `pandas`, `numpy`, `requests`, `graphviz` (plus system Graphviz binary for PDF rendering)

```bash
git clone https://github.com/AlirezasDev/KDD-desiciontree.git
cd KDD-desiciontree
pip install pandas numpy requests graphviz

python KDD.py
```

## Project Structure

```text
KDD-desiciontree/
├── KDD.py                        # Complete preprocessing, from-scratch tree, pruning & evaluation
├── kdd_decision_tree.pdf         # Rendered Graphviz visualization of the pruned tree
├── kdd_selected.csv              # Feature-selected dataset
├── kdd_train*.csv                # Training split (raw & discretized)
├── kdd_val*.csv                  # Validation split (raw & discretized)
├── kdd_test*.csv                 # Test split (raw & discretized)
└── README.md
```

## License & Contact

- **License:** See repository `LICENSE` file (if present); otherwise all rights reserved for educational/portfolio viewing.
- **Author:** [Alireza Sepehri](https://github.com/AlirezasDev) · [LinkedIn](https://www.linkedin.com/in/alsep/) · [alsep.ir](https://alsep.ir)
