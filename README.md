# Sorting Algorithms Performance Comparison

A Python benchmarking project comparing Merge Sort, Quick Sort, Radix Sort, and Python's built-in sorting algorithm (Timsort) using execution time and memory usage.

## Research question

How do Merge Sort, Quick Sort, Radix Sort, and Python's built-in sorting algorithm compare in terms of execution time and memory usage across different input sizes and data distributions?

## Algorithms

- Merge Sort
- Quick Sort (middle-pivot implementation)
- Radix Sort (for non-negative integers)
- Python `sorted()` (Timsort)

## Experimental setup

- Input sizes: 100, 500, 1,000, 5,000, and 10,000
- Input distributions: Random, Sorted, Reverse, and Duplicates
- Repetitions: 5 runs per condition; median and IQR reported for timing
- Timing: `time.perf_counter()`
- Memory: `tracemalloc`
- Correctness: outputs checked against Python's sorted result
- Statistical analysis: Friedman test and Holm-adjusted Wilcoxon signed-rank comparisons
- Quick Sort ablation: middle pivot compared with random pivot

## Main findings

- Python's built-in `sorted()` was the fastest and used the least memory overall in the tested conditions.
- Among the custom implementations, Radix Sort was fastest in 14 of the 20 size/distribution conditions; Quick Sort was fastest in the other 6.
- Radix Sort generally had the lowest memory use among the custom algorithms.
- Quick Sort's partition-list allocations often increased its memory use.
- The Friedman test indicated a statistically significant difference among the algorithms (p ≈ 7.17 × 10⁻¹¹).
- In the pivot ablation, the middle-pivot version was faster in 17 of 20 conditions.

## Repository structure

- `notebooks/`: experimental notebook
- `reports/`: final project report
- `presentation/`: presentation slides and PDF
- `results/`: exported benchmark results and figures, if included

## How to run

1. Open the notebook in Google Colab or Jupyter.
2. Run the cells from top to bottom.
3. Install any missing Python packages if prompted.

## Scope and limitations

The experiments use synthetic non-negative integer datasets and Python implementations. Results describe these implementations and test conditions; they should not be interpreted as a universal ranking of the algorithms or as a cross-language comparison.

## Reproducibility

The experiment sets a random seed (42) and reports repeated measurements using medians and interquartile ranges. Runtime and memory measurements can vary with hardware, operating system, Python version, and background activity.

## Team

This project was completed as a six-member team. Individual contributions are documented in the final report.
