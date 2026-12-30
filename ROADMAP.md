# Roadmap

The current application generates a grading reference. The instructor compares the submission with that reference and records an assessment. The next question is how much of the comparison can be assisted reliably.

## In exploration

### Extract plots from PDF submissions

Identify candidate plots and retain the source page so an instructor can inspect the original. Check extraction on synthetic PDFs containing multiple plots, text and scanned pages.

### Compare discrete plots with OpenCV

Start with a controlled pair of plots containing identical amplitudes. Shift one sequence by a single sample. A useful comparison should flag the shift and show which indices differ, even when the two plots look similar.

## Proposed next steps

- Test whether changes in resolution, line width and axis scaling trigger false mismatches.
- Flag unreadable axes for manual review and preserve the instructor’s ability to record an independent assessment.
- Evaluate machine learning on complete worksheets only after establishing a baseline with conventional image processing. Measure missed errors and false alarms separately.

These are research goals. The public demo does not perform automatic grading of submitted worksheets.

[View development history](CHANGELOG.md)
