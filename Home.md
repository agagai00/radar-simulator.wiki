# Radar Simulator Research Notebook

How do measurement noise, sensor update rate, and target speed affect position accuracy in a simplified 2D radar measurement simulation?

## Scope

Build a Python simulation with one stationary sensor and one target moving at constant velocity. Display the true position and latest measured position separately. Hold the latest measurement until the next sensor update, and measure position error at updates and between updates.

This first version models position measurements rather than electromagnetic signals. Hardware, multiple targets, missed detections, and Kalman filtering are outside the initial scope.

## Research questions

1. How does measurement noise affect position accuracy?
2. How does sensor update rate affect position accuracy?
3. How does target speed affect position accuracy?

## Current progress

The project setup was merged through PR #2 (commit `d27772b`). The repository has dependency records, project instructions, an AI assistance log, and starter folders. Simulation code, automated tests, and experiments have not been implemented. No research results are available.

## Reading progress

On 2026-11-12, the user confirmed reading the originally supplied source links. Then later, the user reviewed and approved all eleven supplied-source summaries. [[Reading]] contains the approved AI-drafted notes and their source-access limits. Additional suggested papers and documentation remain in the reading queue.

## Notebook pages

- [[Log]]: dated progress, observations, and decisions.
- [[Design]]: model, planned evaluation, and design reasoning.
- [[Results]]: verified measurements and reproduction details.
- [[Reading]]: sources to read, AI-drafted summaries awaiting review, and user-confirmed reviewed sources.
- [[Appendix]]: side investigations and unresolved course questions.

The [code repository](https://github.com/agagai00/radar-simulator) holds implementation, tests, and the LaTeX report. This wiki has its own Git history. Bibliography entries will live in `paper/bib/references.bib` when the supplied template is imported; the template is not yet in the project.
