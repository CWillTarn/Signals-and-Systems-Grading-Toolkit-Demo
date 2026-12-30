# Signals and Systems Grading Toolkit

**Developed by Camila Carvalho de Moura, PhD**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![PySide6](https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

![Tests](https://img.shields.io/badge/Tests-397%20Passed-success)
![Status](https://img.shields.io/badge/Status-Active%20Development-blue)
![Source](https://img.shields.io/badge/Source%20Code-Private-red)

In my Signals and Systems assignments, each student works with a different set of signal parameters. Checking a solution starts with reconstructing that particular problem. I built this desktop application to generate the corresponding equations, plots and numerical results from a single registration number (RU).

## Instructor workflow

1. Enter an RU. The application validates and normalizes the identifier, then derives the assignment parameters.
2. Open **Continuous** to inspect the time-domain signals and their numerical convolution.
3. Switch to **Discrete A** or **Discrete B** to compare sample values and indices with the submitted solution.
4. Select **Copy Grading Reference** to copy the numerical reference for review.

The instructor reviews the student's reasoning and assigns the grade.

## Why the sample indices matter

A student can calculate every convolution value correctly and still place the output at the wrong indices. Consider this short, hand-calculated example illustrating what an instructor checks.

| Sequence | First index | Values in order | Last index |
| --- | ---: | --- | ---: |
| Input x | −1 | 1, 2, 1 | 1 |
| Input h | 0 | 1, −1 | 1 |
| Convolution x ∗ h | −1 | 1, 1, −1, −1 | 2 |

The output starts at −1 + 0 = −1. Plotting the same four values from 0 to 3 shifts the entire result one sample to the right. The discrete plots and numerical reference let me check both the values and their positions.

## Development status

The desktop workflow is functional. A local pytest run on December 21, 2026 reported **397 passing tests**. This historical result applies to the version tested that day.

I am exploring image processing with OpenCV to help compare submitted plots with the generated reference. This work is experimental.

## Repository scope

This repository documents the application. The implementation and test suite are private. The example above uses synthetic data and contains no student records.
