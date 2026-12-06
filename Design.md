# Simulation Design

## Status and decisions

The implemented simulator uses Python, NumPy for seeded noise, Matplotlib for plotting and interactive controls, and pytest for verification. The model uses one stationary sensor and one constant-velocity target in 2D.

## Software architecture

```mermaid
flowchart TD
    Core["simulation.py · target positions, measurements, errors"]
    Core --> Sweeps["experiments.py · repeated scenarios and summaries"]
    Core --> View["visualization.py · one configurable scenario"]
    Sweeps --> Output["Per-run CSV, summary CSV, three RMSE plots"]
    View --> UI["Matplotlib figure, slider, and Play/Pause"]
```

Both entry points call the shared simulation functions. The sweep driver aggregates errors across repeated runs. The interactive view precomputes one run and reads its arrays when the user selects a sample.

## Interactive view

The launch options set noise standard deviation, sensor update interval, target speed, duration, and seed. The view defaults to 1 m noise per coordinate, an update every 3 seconds, 5 m/s target speed, 20 seconds of simulated time, and seed 42.

The figure shows the full true path and all scheduled noisy update samples. The orange circle and green diamond show the true and held positions at the selected time. The slider selects whole-second samples and updates those markers, elapsed time, the last update time, and position error. Play/Pause starts or stops the GUI timer, which advances one sample per tick and returns to Play at the end. Pressing Play again at the last sample restarts at time zero. The timer's 250 ms interval controls display playback; the simulation samples once per second.

## Target motion

The model is `p(t) = p0 + v * t`, with position in metres, time in seconds, and velocity in metres per second. The sweeps and visualizer start at the origin and use velocity along the x-axis.

## Measurement updates

At scheduled sensor times, produce a measurement from the current true position. Between updates, hold the latest measurement without prediction. The sensor update interval is `1 / update_rate_hz`.

The first measurement is taken at sample zero. Each subsequent sample whose index is divisible by the update interval receives a new measurement. The update interval in seconds is the interval in steps multiplied by the sample spacing.

## Noise model

At each update the simulator adds independent zero-mean Gaussian draws to x and y with a common standard deviation in metres. Each run initializes NumPy's generator with its configured seed.

## Error and experiments

The code measures Euclidean distance between the true and held positions at each step. The sweeps vary one factor at a time and compute per-run RMSE for all samples, update samples, and samples between updates. The summary reports the mean and sample standard deviation of these RMSE values across seeds. [[Results]] records the settings and measured comparisons.

## Scope choices

An earlier conversation suggested Kalman filtering and missed detections. The user selected the three beginner questions and a held-measurement baseline instead. Filters, hardware, multiple targets, and full radar signal processing are deferred extensions.

## Original design decisions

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
