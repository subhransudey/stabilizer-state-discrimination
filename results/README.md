# Computational results

This directory stores the partition-level outputs and the primary five-class summary.

- `all_partition_results.csv`: existing partition-level output from the original covering calculation.
- `covering_summary.csv`: aggregated covering summary, now organized by the five partition classes.
- `primary_five_class_table.csv`: primary five-class classification, including the reference optimal-success values.

The probabilities in the primary table are marked as reference values. A finite-depth adaptive Pauli-measurement search produces achievable lower bounds; it does not establish unrestricted optimality without a completeness argument. Regenerate partition-level outputs by executing the notebook from top to bottom.
