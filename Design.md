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

## Design Decisions

The project is a Python-based 2D radar measurement simulation. The initial model uses one stationary sensor and one moving target. It will show the target’s actual position separately from the sensor’s measured position, include measurement noise, and update measurements at a chosen sensor rate.

### Main design choices

#### Use a simplified 2D model

A 2D model makes it possible to visualize the target path and compare actual and measured positions clearly. It keeps the first version small enough to run repeatable experiments for a senior project.

#### Start with one sensor and one target

One stationary sensor and one moving target provide a controlled baseline. Adding more sensors or targets would introduce extra variables before the basic measurement behavior has been checked.

#### Vary one factor at a time

The experiments will vary measurement-noise level, sensor update interval, or target speed while holding the other settings fixed. This makes it easier to attribute changes in position error to the factor being tested.

#### Track actual and measured positions separately

The simulation needs a known target path as a reference. Comparing it with noisy sensor measurements makes position error measurable rather than relying only on how a plot looks.

#### Keep the latest measurement between sensor updates

When the sensor does not produce a new measurement, the display will hold the latest measurement until the next update. This lets the project examine how update rate and target motion affect the displayed position between measurements.

#### Report error at and between updates

The project will distinguish error at measurement times from error between updates. Faster targets or slower updates may increase the gap between the displayed measurement and the target’s current position.

### Alternatives considered

- Campus route planner: considered earlier, but the radar simulation better matches the selected research questions about sensor measurements and position accuracy.
- Full radar waveform or hardware simulation: not part of the initial scope. The first version uses a simplified measurement model so the experiments remain understandable and repeatable.
- Multiple sensors or multiple targets: deferred because they add complexity and make it harder to isolate the three selected factors.
- Kalman filtering or other tracking filters: deferred until a working baseline exists. Filtering could become a later comparison, but it is not needed to answer the initial questions.

### Scope boundary

The initial work will focus on a simplified sensor measurement simulation and repeatable position-error experiments. It will not claim to model every physical radar effect or real radar hardware.
