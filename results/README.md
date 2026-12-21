# Computational results

This directory contains the committed data supporting the five-class partition analysis.

- `all_partition_results.csv`: all 127 unordered nontrivial bipartitions, including the two group-internal covering tests for the 4+4 partitions and the cross-pair covering result.
- `covering_summary.csv`: the five-class aggregate covering summary.
- `primary_five_class_table.csv`: the primary five-class table, including the reference success probabilities.

The success probabilities are reference values from the mathematical analysis. The notebook's adaptive Pauli-measurement search is finite-depth and reports achievable lower bounds unless a completeness proof establishes that the selected depth is sufficient.

Execute the notebook from top to bottom to regenerate `all_partition_results.csv`, `primary_five_class_table.csv`, and `finite_horizon_measurement_search.csv`.
