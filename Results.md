# Results

## Parameter sweeps

The default run produced 360 rows across 12 sweep conditions. Each condition used seeds 0–29 and 101 sample times from 0 to 100 s at 1 s intervals. The target started at the origin and moved along the positive x-axis at the specified speed. Each sweep varied one factor and held the other two at the reference setting of 1 m noise standard deviation per coordinate, a 5-step update interval, and 10 m/s target speed. The reference setting appears once in each sweep.

From the project root, the run command is `PYTHONPATH=src python -m radar_simulator.experiments` (set `$env:PYTHONPATH = 'src'` first in PowerShell). The command generates both CSVs in `results/` and the plots in `paper/figures/`. These results were verified against the local working copy of the experiment code.

The verified sweep implementation, tests, CSVs, and plots are recorded in project commit `7793ada7788b25e70b87cfcc72cebc6e6655a05c`.

## Measured position error

Each entry is the mean of 30 per-run RMSEs in metres. Each per-run RMSE is the root mean square of the Euclidean distances between true and held measured positions for the indicated steps.

| Swept factor | Level | All steps | At updates | Between updates |
| --- | ---: | ---: | ---: | ---: |
| Noise SD (m) | 0 | 24.37 | 0.00 | 27.39 |
| Noise SD (m) | 1 | 24.45 | 1.42 | 27.46 |
| Noise SD (m) | 2 | 24.61 | 2.85 | 27.61 |
| Noise SD (m) | 5 | 25.57 | 7.12 | 28.49 |
| Update interval (steps) | 1 | 1.41 | 1.41 | — |
| Update interval (steps) | 2 | 7.19 | 1.41 | 10.12 |
| Update interval (steps) | 5 | 24.45 | 1.42 | 27.46 |
| Update interval (steps) | 10 | 53.13 | 1.40 | 56.28 |
| Target speed (m/s) | 0 | 1.43 | 1.42 | 1.43 |
| Target speed (m/s) | 5 | 12.31 | 1.42 | 13.81 |
| Target speed (m/s) | 10 | 24.45 | 1.42 | 27.46 |
| Target speed (m/s) | 20 | 48.80 | 1.42 | 54.83 |

- **Noise:** Increasing noise standard deviation from 0 to 5 m raised update-step RMSE from 0.00 to 7.12 m. At the tested speed and interval, between-update RMSE was already 27.39 m with zero noise.
- **Update interval:** Increasing the interval from 1 to 10 steps (1 to 0.1 Hz) raised all-step RMSE from 1.41 to 53.13 m. Update-step RMSE stayed near 1.4 m. The 1-step interval has no between-update samples.
- **Target speed:** Increasing speed from 0 to 20 m/s raised between-update RMSE from 1.43 to 54.83 m. Update-step RMSE was 1.42 m to two decimal places at every tested speed.

## Plots

Error bars show one sample standard deviation of per-run RMSE across seeds.

![RMSE by measurement noise standard deviation with a 5-step update interval and a target speed of 10 m/s.](figures/noise_sweep.png)

![RMSE by sensor update interval with 1 m noise standard deviation and a target speed of 10 m/s. Every step is an update at an interval of one step.](figures/update_interval_sweep.png)

![RMSE by target speed with 1 m noise standard deviation and a 5-step update interval.](figures/target_speed_sweep.png)

## Interactive visualizer

These screenshots show the existing Matplotlib interface using the default scenario of 1 m noise standard deviation per coordinate, a 3-second update interval, 5 m/s target speed, a 20-second duration, and seed 42.

![At 6 seconds the sensor updates and the readout shows 2.35 m of position error.](figures/interactive-6s.png)

At 6 seconds, the green diamond marks the noisy sample from that update. The orange dot shows the true position.

![At 8 seconds the figure still holds the 6-second measurement and shows 12.02 m of error.](figures/interactive-8s.png)

At 8 seconds, the target has moved another 10 m, while the diamond stays at the 6-second sample. The slider selects the displayed time, and the readout identifies the last update and current error. These are two frames from one seeded demonstration.

## Verification and limits

The sweep verification rerun reproduced the raw and summary CSVs byte-for-byte and all three plots pixel-for-pixel. All 15 tests in the suite at the time passed. The sweeps describe this single-target, constant-velocity simulation over the tested levels. Each sweep held the other factors fixed, so the results do not estimate factor interactions or physical radar accuracy.

The later Issue #10 verification recorded 24 passing headless tests. Abdullah also reported checking the slider, Play/Pause, visible noisy and held measurements, and the return to Play at the end in the GUI.
