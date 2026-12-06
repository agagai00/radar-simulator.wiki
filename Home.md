# Radar Simulator Research Notebook

How do measurement noise, sensor update rate, and target speed affect position accuracy in a simplified 2D radar measurement simulation?

## Scope

The Python simulator models one stationary sensor and one target at constant velocity. It records true and measured positions separately, holds each measurement until the next sensor update, and distinguishes error at and between updates.

This first version models position measurements rather than electromagnetic signals. Hardware, multiple targets, missed detections, and Kalman filtering are outside the initial scope.

## Research questions

1. How does measurement noise affect position accuracy?
2. How does sensor update rate affect position accuracy?
3. How does target speed affect position accuracy?

## Current progress

The baseline model, reproducible parameter sweeps, and interactive Matplotlib view are implemented. The default sweep produced 360 seeded runs across 12 conditions. [[Results]] contains the RMSE table, three sweep graphs, and screenshots of the interactive view. [[Design]] explains how the two entry points share the simulation model.

## Reading progress

On 2026-11-12, the user confirmed reading the originally supplied source links. Then later, the user reviewed and approved all eleven supplied-source summaries. [[Reading]] contains the approved AI-drafted notes and their source-access limits. Additional suggested papers and documentation remain in the reading queue.

## Notebook pages

- [[Log]]: dated progress, observations, and decisions.
- [[Design]]: model, software architecture, and visualization controls.
- [[Results]]: verified measurements and reproduction details.
- [[Reading]]: sources to read, AI-drafted summaries awaiting review, and user-confirmed reviewed sources.
- [[Appendix]]: side investigations and unresolved course questions.

The [code repository](https://github.com/agagai00/radar-simulator) holds the implementation, tests, sweep artifacts, and LaTeX report. The paper bibliography is in `paper/bib/references.bib`. This wiki has its own Git history.
