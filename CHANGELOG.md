# Development history

These dates mark development milestones and local test runs. They do not represent published releases.

## 2026-12-30 · Per-signal assessment

- The desktop interface now shows a rating menu and a field for observations for each signal. An instructor can distinguish an unanswered item from one still awaiting review.
- The public demonstration uses the same fictitious registration number across the numerical report, continuous plots and both discrete exercises.
- A local run of `python -m pytest -q` reported **572 passed in 2.75 seconds**. [View the terminal output](pytest-results.webp).

## 2026-12-21 · End-to-end grading reference

- Verified the workflow from registration number entry to a numerical report containing parameters, equations, indexed sequences and convolution results.
- A local pytest run reported **397 passing tests**.

## 2026-12-18 to 2026-12-20 · Plot readability and reference copying

- Adjusted the horizontal layout and resolved overlapping labels at zero.
- Aligned the sample indices with the input and convolution output ranges.
- Added **Copy Grading Reference** so instructors can reuse the report without retyping values.

## 2026-12-07 to 2026-12-11 · Desktop interface

- Built a PySide6 interface with registration number validation and embedded Matplotlib plots.
- Organized continuous signals and the two discrete exercises into separate views.

## 2026-12-01 to 2026-12-06 · Signal generation

- Implemented registration number normalization and derived assignment parameters from the normalized identifier.
- Generated continuous waveforms and discrete sequences, computed discrete convolutions and plotted the results.

[Explore planned work](ROADMAP.md)
