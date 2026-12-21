# Computational Verification of Stabilizer-Restricted Data Hiding

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/subhransudey/stabilizer-state-discrimination/blob/main/Computational%20Verification%20of%20Stabilizer-Restricted%20Data%20Hiding.ipynb)

This repository contains the computational implementation for the eight-state, three-qubit stabilizer-basis example used to study stabilizer-restricted state discrimination and binary data hiding.

The eight basis states are divided into two disjoint groups,
\[
\mathcal B=\mathcal G_0\sqcup\mathcal G_1,
\]
and are sampled uniformly. The encoded bit is the membership of the state in \(\mathcal G_0\) or \(\mathcal G_1\).

## Mathematical framework

Three-qubit Pauli operators are represented by binary labels
\[
p=(x_1,x_2,x_3\mid z_1,z_2,z_3)\in\mathbb F_2^6.
\]
The binary symplectic product is
\[
[p,r]_{\mathrm s}=x\cdot z'+z\cdot x'\pmod 2.
\]

For every pair of stabilizer states, the notebook constructs the common stabilizer subspace, relative-sign information, and pairwise obstruction set. It then checks the cross-pair covering condition for all 127 unordered nontrivial bipartitions. For each 4+4 partition, it also tests the internal pairwise-covering condition of each four-state group.

## Primary five-class classification

| Partition class | Number of partitions | Covered nonzero Pauli labels | Cross-pair covering | Reference optimal success probability |
|---|---:|---:|:---:|---:|
| 1+7 | 8 | 56/63 | No | 1 |
| 2+6 | 28 | 62/63 | No | 1 |
| 3+5 | 56 | 63/63 | Yes | 7/8 |
| 4+4 (a) | 28 | 63/63 | Yes | 13/16 |
| 4+4 (b) | 7 | 63/63 | Yes | 3/4 |

The two 4+4 subclasses are distinguished by the internal covering status of their two groups: in class (a), both groups satisfy pairwise covering; in class (b), neither does. The cross-pair covering calculation is exhaustive over all 127 unordered nontrivial bipartitions.

The success probabilities in the table are reference values from the mathematical analysis. The notebook's adaptive Pauli-measurement search is finite-depth and therefore returns achievable lower bounds unless a separate completeness argument establishes that the chosen search depth is sufficient. Finite-depth numerical agreement must not be presented as a proof of unrestricted optimality.

## Repository structure

```text
stabilizer-state-discrimination/
├── Computational Verification of Stabilizer-Restricted Data Hiding.ipynb
├── results/
│   ├── README.md
│   ├── all_partition_results.csv
│   ├── covering_summary.csv
│   └── primary_five_class_table.csv
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Installation and execution

```bash
git clone https://github.com/subhransudey/stabilizer-state-discrimination.git
cd stabilizer-state-discrimination
pip install -r requirements.txt
jupyter notebook
```

Open the notebook and execute its cells from top to bottom. It uses Python, NumPy, Pandas, and Matplotlib.

## Reproducibility and scope

Pauli labels and symplectic calculations use binary arithmetic. State vectors and Pauli matrices are represented with complex-valued NumPy arrays, with numerical tolerances used for state-vector checks.

The exhaustive enumeration concerns the specified eight-state, three-qubit basis. It supplements, but does not replace, analytical proofs of the covering criterion and optimal-success statements. The adaptive measurement-tree search is explicitly depth-limited; its output is an achievable lower bound unless protocol-search completeness is independently established.

## License

Released under the MIT License. See [LICENSE](LICENSE).
