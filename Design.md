# Simulation Design

## Status and decisions

This page records the selected scope and proposed implementation. No simulation code has been implemented.

Use Python with NumPy for numerical calculations, Matplotlib for visualization, and pytest for behavior tests. Begin with one fixed sensor and one target moving at constant velocity in 2D. A simplified position-measurement model keeps the initial study focused on noise and stale measurements.

## Target motion

The proposed model is `p(t) = p0 + v * t`, with position in meters, time in seconds, and velocity in meters per second. Known-answer tests should cover initial time, stationary motion, positive and negative velocity components, and rejection of negative elapsed time. For example, `(0, 0)` with velocity `(10, 5)` reaches `(20, 10)` at two seconds. This is a test case, not an experimental result.

## Measurement updates

At scheduled sensor times, produce a measurement from the current true position. Between updates, hold the latest measurement without prediction. The sensor update interval is `1 / update_rate_hz`.

Before implementation, specify the first measurement time, the handling of times exactly on an update boundary, and how simulation samples align with sensor updates. Keep simulation sampling separate from sensor update rate.

## Noise model to finalize

Configurable additive Gaussian position noise is a candidate starting model. Decide and record whether noise is independent in x and y, what its standard deviation means, and its units. Keep random seeds configurable and record them for every run. These details are proposals, not implemented or experimentally validated choices.

## Error and experiment plan

Measure Euclidean distance between true position and held measurement. Report error at updates separately from error between updates. RMSE is a proposed summary metric; record the sampling and averaging convention before using it.

Vary noise, update rate, and speed separately while holding the other factors fixed. Record initial position, direction, duration, sampling interval, sensor rate, noise settings, seeds, and repetition count. Decide parameter ranges and repetition counts before running experiments.

The expectation is that greater speed or longer update gaps increase stale-position error. With position noise independent of speed, speed alone is not expected to change instantaneous measurement error at an update. These are hypotheses to test, not findings.

## Scope choices

An earlier conversation suggested Kalman filtering and missed detections. The user selected the three beginner questions and a held-measurement baseline instead. Filters, hardware, multiple targets, and full radar signal processing are deferred extensions.
