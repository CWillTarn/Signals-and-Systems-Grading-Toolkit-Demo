# Signals and Systems Grading Toolkit

**Developed by Camila Carvalho de Moura, PhD**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![PySide6](https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

![Local tests](https://img.shields.io/badge/Local%20tests-572%20passed-success)
![Status](https://img.shields.io/badge/Status-Active%20Development-blue)
![Source](https://img.shields.io/badge/Source%20Code-Private-red)

Each student in my Signals and Systems assignments works with a different set of parameters. I built this Python desktop application to reconstruct the assigned signals from a registration number (RU), so I can compare a submission with its own reference and record observations for each signal.

![Interface tour showing continuous signals, the numerical report and both discrete exercises](Signals-Tour.gif)

## Continuous Signals

All four application screenshots use the same fictitious RU, **1234567**. Select **Generate grading reference** to calculate the parameters. The five plots share a time axis, making it easier to trace how changes in the first four signals affect the combined signal.

$$p(t) = x(t) - y(t) + v(t) - w(t)$$

![Five aligned waveforms with individual evaluation and observation fields](continuous.webp)

For example, at t = −7 s, w(t) switches on. Its upward jump appears as a downward jump in p(t) because the combination subtracts w(t).

## Discrete Signals

### Exercise A

Select **Exercise A** or **Exercise B** to review the corresponding sequences. In Exercise A below, the three input plots span indices −4 through 4. The convolution output spans −8 through 8. Its first nonzero sample occurs at −3, so checking amplitudes alone would miss a shift in the submitted plot.

![Exercise A showing x, h1, h2 and the output ya on indexed stem plots](exercise-a.webp)

### Exercise B

The open menu shows how I assess each signal separately. For example, if a submission has the right amplitudes but shifted indices, I can select **Partially correct** and explain the shift in the observation field. **Missing** distinguishes an omitted answer from one I have yet to review.

![Exercise B with the evaluation menu open for x[n] and the output yb[n] at bottom right](exercise-b.webp)

## Numerical Reference

The report lists the original and normalized RU, parameters, equations, sample indices and signal values. **Copy Grading Reference** copies the report for use during review. The instructor makes the grading decision.

![Numerical report for the same example with equations and indexed sequences](reference.webp)

## Local test history

| Date | Passing pytest tests | Run time |
| --- | ---: | ---: |
| 2026-12-30 | 572 | 2.75 s |
| 2026-12-21 | 397 | — |

The latest local run used `python -m pytest -q`. The badge records that run and is updated manually.

![PyCharm terminal showing 572 tests passed in 2.75 seconds](pytest-results.webp)

## Development and access

I am exploring OpenCV for comparing submitted plots with reference plots. This work is experimental.

This repository contains documentation and screenshots only. The source code and test suite remain private.
