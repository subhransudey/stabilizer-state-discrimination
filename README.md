# Computational Verification of Stabilizer-Restricted Data Hiding
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/subhransudey/stabilizer-state-discrimination/blob/main/Computational%20Verification%20of%20Stabilizer-Restricted%20Data%20Hiding.ipynb)

This repository contains the computational implementation and numerical verification of the cross-pair covering results for an eight-state, three-qubit stabilizer basis.

The project accompanies research on **stabilizer-state discrimination**, focusing on pairwise obstruction sets and their role in stabilizer-restricted data hiding.

## Mathematical Framework

Three-qubit Pauli operators are represented by binary vectors

$$
p=(x_1,x_2,x_3\mid z_1,z_2,z_3)\in\mathbb{F}_2^6.
$$

The binary symplectic product is defined as

$$
[p,r]_s=x\cdot z'+z\cdot x'\pmod{2}.
$$

For each pair of stabilizer states, the notebook constructs the common stabilizer subspace and the corresponding pairwise obstruction set. It then evaluates the cross-pair covering condition for every unordered nontrivial bipartition of the eight-state basis.

## Main Computational Results

A total of 127 unordered bipartitions are examined.

| Partition type | Number of partitions | Covered Pauli labels | Covering |
|---|---:|---:|---|
| 1+7 | 8 | 56/63 | No |
| 2+6 | 28 | 62/63 | No |
| 3+5 | 56 | 63/63 | Yes |
| 4+4 | 35 | 63/63 | Yes |

All 91 partitions of types 3+5 and 4+4 satisfy the cross-pair covering condition.

## Repository Structure

```text
stabilizer-state-discrimination/
│
├── Computational Verification of Stabilizer-Restricted Data Hiding.ipynb
│
├── results/
│   ├── all_partition_results.csv
│   └── covering_summary.csv
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/subhransudey/stabilizer-state-discrimination.git
cd stabilizer-state-discrimination
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the computational verification notebook and execute all cells to reproduce the results.

## Reproducibility

The notebook uses:

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

The CSV files in the `results/` directory contain the complete partition-level results and the aggregated summary.

The state-vector calculations use floating-point complex arrays, with numerical tolerances for normalization, orthogonality, and stabilizer-eigenvalue checks. Pauli labels and symplectic calculations are evaluated using binary vectors.

## Scope and Limitations

This repository verifies the finite computational enumeration for the specified eight-state, three-qubit stabilizer basis.

It supplements, but does not replace, the analytical proofs of the mathematical results established in the accompanying research work.

The computational verification is restricted to the stated finite-dimensional example and does not independently establish the general mathematical covering criterion.

## License

Released under the MIT License. See [LICENSE](LICENSE) for details.
