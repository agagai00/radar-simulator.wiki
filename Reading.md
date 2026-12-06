# Reading Notes

## Organization and review rules

The instructor guide (PDF pages 14–16; slides 19–20) requires Home, Log, Design, Results, Reading, and Appendix. These pages remain in place; the three requested source categories are sections of Reading. Laramee's reading guide (page 3) supplies the contribution, implementation, related-work, and data fields below.

Codex checked access to the original sources on **2026-10-14**, and the reading records and overview summaries were updated on **2026-11-12**. A working link or AI summary does not mean the user has read the source. On 2026-10-14, the user identified five reviewed sources. On 2026-11-12, the user confirmed reading all originally supplied sites; see the confirmed-source table below. Exact reading dates and sections were not supplied. Dates not established on a source are left unspecified. The completed parameter sweeps are documented in [Results](Results.md).

## Sources to read

The user has now confirmed reading all originally supplied source links. This queue contains additional sources suggested by Codex whose reading has not been specifically confirmed. The eleven supplied-source summaries were approved on 2026-11-12; additional-source summaries remain pending. IDs refer to the linked entries below.

| Priority | Sources | Reading purpose |
| --- | --- | --- |
| First | R3 | Modern NumPy Generator interface for Gaussian noise. |
| First | R5, R6 | Accuracy/bias definitions and measurement update timing. |
| Next, with scope caution | P1, P2 | Additional specific paper candidates; their outcomes differ from our position-error baseline. |

The user's confirmation covers the supplied source pages, not every linked lecture, notebook, tutorial, or reference. IEEE Xplore and Google Scholar remain discovery tools; visiting them is not a paper-level reading record.

### Paper discovery and access limits

IEEE Xplore and Google Scholar are discovery tools, not bibliography entries. Their supplied homepages and searches were attempted; IEEE searches failed and its direct document page required JavaScript/robot verification. Scholar searches were inaccessible. Domain-targeted web searches located P2's indexed IEEE record; P1 was found through a general web fallback and verified on its publisher page. No successful Scholar session is claimed.

Continue searches in the user's browser for `radar revisit interval position accuracy`, `measurement noise target tracking position error`, and `sample and hold target speed position error`. Screen whether a paper measures position error, predicts states, measures rainfall, or samples waveforms. Those tasks are different. A directly relevant speed-versus-held-position paper has not yet been verified; do not fill that gap with unrelated studies.

Only specific source pages and verified DOI records below are citation candidates. Search pages, unread references inside another work, and optional sources are not automatically final bibliography entries.

## AI-drafted source summaries awaiting my review

Only the five additional Codex-suggested sources remain here. Their source reading and AI summaries have not been confirmed by the user.

### R3 — numpy.random.Generator.normal

- **Source:** [numpy.random.Generator.normal](https://numpy.org/doc/2.4/reference/random/generated/numpy.random.Generator.normal.html). NumPy Developers, v2.4 documentation.
- **Priority:** High: measurement noise. **AI access date:** 2026-10-14.
- **Access scope:** Full API documentation; supplements supplied v2.2 link.
- **Concept/contribution:** Documents Gaussian sampling through a Generator.
- **Implementation and data:** Mean, standard deviation, and sample shape are inputs; examples generate synthetic arrays.
- **Related work:** Modern counterpart of R2; probability references are not automatically project sources.
- **Project relevance and limitations:** Use this interface with a configurable seeded generator when implementing noise. Independent x/y noise and its units still need an explicit design decision. This documents software behavior, not realistic radar-noise statistics.
- **User read/review date and notes:** Not yet supplied.

### R5 — Measurement Accuracy, Bias, and Resolution

- **Source:** [Measurement Accuracy, Bias, and Resolution](https://www.mathworks.com/help/radar/ug/measurement-accuracy-bias-and-resolution.html). MathWorks, Radar Toolbox documentation, R2026b.
- **Priority:** High: measurement noise and position error. **AI access date:** 2026-10-14.
- **Access scope:** Definition of Terms, Accuracy, Bias, and References.
- **Concept/contribution:** Separates closeness to truth, ability to resolve objects, and systematic offset.
- **Implementation and data:** Explains parameter accuracy using SNR and resolution, with analytic equations and illustrative plots.
- **Related work:** Lists Richards, Fundamentals of Radar Signal Processing (2nd ed., 2014) and Skolnik, Radar Handbook (3rd ed., 2008); these books are not claimed as read.
- **Project relevance and limitations:** Useful terminology for the background and noise-model limitations. The physical SNR model differs from adding fixed Cartesian noise. Do not present its accuracy bounds as measured performance of our simulator.
- **User read/review date and notes:** Not yet supplied.

### R6 — radarDataGenerator — Generate radar detections or track reports

- **Source:** [radarDataGenerator — Generate radar detections or track reports](https://www.mathworks.com/help/radar/ref/radardatagenerator-system-object.html). MathWorks, Radar Toolbox documentation, R2026b.
- **Priority:** High: update timing; medium: speed/noise. **AI access date:** 2026-10-14.
- **Access scope:** Description and update/scan example; API not executed.
- **Concept/contribution:** Provides a configurable measurement-level radar generator.
- **Implementation and data:** The scan example advances simulation time by 1/sensor.UpdateRate and uses target positions; scenarios can contain multiple targets.
- **Related work:** Linked from R4; this is API documentation, not an independent research paper.
- **Project relevance and limitations:** Helps motivate separating simulation time, sensor reports, and scanning. Its UpdateRate must not automatically be equated with per-target revisit rate; our fixed sensor explicitly measures the target at scheduled times.
- **User read/review date and notes:** Not yet supplied.

### P1 — Sampling errors in rainfall measurements by weather radar

- **Source:** [Sampling errors in rainfall measurements by weather radar](https://adgeo.copernicus.org/articles/2/151/2005/index.html). F. Piccolo and G. B. Chirico, 2005; Advances in Geosciences 2, 151–155; DOI 10.5194/adgeo-2-151-2005.
- **Priority:** Medium: temporal sampling analogy. **AI access date:** 2026-10-14.
- **Access scope:** Publisher metadata and abstract; full paper awaits reading.
- **Concept/contribution:** Examines how scan spacing affects accumulated rainfall estimates.
- **Implementation and data:** Uses real C-band reflectivity maps, compares temporal/spatial sampling choices, and validates rainfall conversion against rain gauges.
- **Related work:** References and predecessor methods need full-text reading.
- **Project relevance and limitations:** Relevant to explaining why timing matters, but the output is rainfall, not target position. Its reported sampling effects cannot be transferred quantitatively to our model. Found through general web fallback after Scholar access failed, not verified as a Scholar discovery.
- **User read/review date and notes:** Not yet supplied.

### P2 — A Priority-Based Scheduling Scheme for Search, Track, and Communications in MPARs

- **Source:** [A Priority-Based Scheduling Scheme for Search, Track, and Communications in MPARs](https://ieeexplore.ieee.org/document/10510313/). Augusto Aubry, Antonio De Maio, Luca Pallotta, 2024; IEEE Transactions on Radar Systems 2, 471–481; DOI 10.1109/TRS.2024.3394896.
- **Priority:** Medium: update/revisit context; advanced background. **AI access date:** 2026-10-14.
- **Access scope:** Indexed IEEE abstract/excerpts and author repository record; direct IEEE page requires JavaScript and repository PDF returned 403.
- **Concept/contribution:** Proposes scheduling radar and communication tasks under resource constraints.
- **Implementation and data:** The abstract describes rule-based allocation and simulations with multiple maneuvering targets.
- **Related work:** Detailed predecessor claims and reference list await full-text review.
- **Project relevance and limitations:** An IEEE-specific candidate rather than a search-page citation. Much more complex than our held-position baseline; cannot supply its error formula or reproduce its results from this access. Author metadata cross-check: https://iris.unibas.it/handle/11563/178855 .
- **User read/review date and notes:** Not yet supplied.

## Sources I have read and reviewed

The user confirmed reading all originally supplied source links on **2026-11-12**. Five were previously confirmed reviewed on 2026-10-14. These are confirmation dates, not invented reading dates. Specific lecture parts, subsections, and completion of linked exercises were not supplied. Personal source connections were added on 2026-11-13 under My research notes.

The confirmed reading record includes 22 distinct sources. The table covers the original eleven. The five December 1 sweep sources and six visualization sources reviewed on December 3 are recorded in the subsections below.

| ID | Source read by the user | Latest confirmation | AI summary status |
| --- | --- | --- | --- |
| R1 | [ROOT MEAN SQUARE ERROR](https://itl.nist.gov/div898/software/dataplot/refman2/auxillar/rms.htm) | 2026-11-12 | Approved 2026-11-12 |
| R2 | [numpy.random.normal](https://numpy.org/doc/2.2/reference/random/generated/numpy.random.normal.html) | 2026-11-12 | Approved 2026-11-12 |
| R4 | [Measurement-Level Simulations](https://www.mathworks.com/help/radar/measurement-level-simulations.html) | 2026-11-12 | Approved 2026-11-12 |
| R7 | [Web-based Course - Radar: Introduction to Radar Systems](https://www.ll.mit.edu/outreach/web-based-course-radar-introduction-radar-systems) | 2026-11-12 | Approved 2026-11-12 |
| R8 | [radar-intro — Interactive lectures for MIT LL Introduction to Radar course](https://github.com/mit-ll/radar-intro) | 2026-11-12 | Approved 2026-11-12 |
| R9 | [NWS Radar: How Does the Radar Work?](https://www.weather.gov/bmx/radar_aboutnwsradar_howdoesitwork) | 2026-11-12 | Approved 2026-11-12 |
| R10 | [Remote Sensing](https://science.nasa.gov/earth/earth-observatory/remote-sensing/) | 2026-11-12 | Approved 2026-11-12 |
| R11 | [Radar Short Course](https://science.nasa.gov/mission/nisar/radar-short-course/) | 2026-11-12 | Approved 2026-11-12 |
| R12 | [Tutorials](https://stonesoup.readthedocs.io/en/latest/auto_tutorials/) | 2026-11-12 | Approved 2026-11-12 |
| R13 | [An Elementary Introduction to Kalman Filtering](https://arxiv.org/abs/1710.04055) | 2026-11-12 | Approved 2026-11-12 |
| R14 | [2.5. Uncertainty analysis](https://www.itl.nist.gov/div898/handbook/mpc/section5/mpc5.htm) | 2026-11-12 | Approved 2026-11-12 |

The user's original IEEE Xplore and Google Scholar links identify search services, not particular papers. They are excluded from this bibliography-candidate table. R3, R5, R6, P1, and P2 were added by Codex and remain in Sources to read until individually confirmed.

On 2026-11-12, the user confirmed reading all eleven summaries and approved them. The approved AI-drafted summaries appear below; authorship and source-access limits remain documented. Personal notes and precise lecture/section coverage can be added when available.

### R1 — ROOT MEAN SQUARE ERROR

- **Source:** [ROOT MEAN SQUARE ERROR](https://itl.nist.gov/div898/software/dataplot/refman2/auxillar/rms.htm). NIST, Dataplot documentation; created 2010, updated 2016.
- **Priority:** High: position error. **AI access date:** 2026-10-14.
- **Access scope:** Full short documentation page; formula and syntax.
- **Summary (AI-drafted, user-approved 2026-11-12):** This NIST page defines RMS by squaring numerical samples, averaging them, and taking the square root. For this project, the proposed input is the distance between the true and reported positions. That gives a position-error summary in meters; it is different from averaging the distances without squaring them.
- **Concept/contribution:** Defines root mean square as sqrt(mean(X_i squared)).
- **Implementation and data:** Dataplot command over numerical samples; not a target-tracking experiment.
- **Related work:** Related commands include mean, variance, and standard deviation; this is documentation rather than a literature review.
- **Project relevance and limitations:** Project application: feed position-error magnitudes into the RMS calculation. In 2D, proposed position RMSE is sqrt(mean(dx squared + dy squared)). Do not RMS the positions themselves or confuse a difference of two RMS values with RMS of paired errors. This adaptation is our proposed metric, not a NIST radar result.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R2 — numpy.random.normal

- **Source:** [numpy.random.normal](https://numpy.org/doc/2.2/reference/random/generated/numpy.random.normal.html). NumPy Developers, v2.2 documentation; release version rather than article date.
- **Priority:** High: measurement noise. **AI access date:** 2026-10-14.
- **Access scope:** Full API documentation, Parameters and Note.
- **Summary (AI-drafted, user-approved 2026-11-12):** This documentation explains Gaussian sampling through a mean, standard deviation, and output size. It supports making measurement noise configurable. A larger standard deviation spreads the generated samples more widely, but the decision to model radar position errors this way remains an assumption of our simplified simulation.
- **Concept/contribution:** Generates Gaussian samples with configurable mean and standard deviation.
- **Implementation and data:** loc is the mean, scale is nonnegative standard deviation, and size sets output shape; examples use synthetic samples.
- **Related work:** The page references probability literature, but those references have not been independently read here.
- **Project relevance and limitations:** The supplied page is valid but documents the legacy interface and recommends Generator.normal for new code. Choosing Gaussian noise for radar positions is a project assumption; this page does not validate it.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R4 — Measurement-Level Simulations

- **Source:** [Measurement-Level Simulations](https://www.mathworks.com/help/radar/measurement-level-simulations.html). MathWorks, Radar Toolbox documentation, R2026b.
- **Priority:** High: model scope and measurements. **AI access date:** 2026-10-14.
- **Access scope:** Topic overview and linked-example descriptions; examples not executed.
- **Summary (AI-drafted, user-approved 2026-11-12):** This page presents tools and examples that generate radar measurements and tracks in moving scenarios. It provides context for studying measurement errors without first building a full waveform simulation. Its more advanced capabilities are background references, not features we have implemented.
- **Concept/contribution:** Organizes measurement-level radar models and examples.
- **Implementation and data:** Links to detection/track generators and dynamic scenarios, including clutter and measurement error. It is a documentation catalogue, not a single study.
- **Related work:** Links to Measurement Accuracy, Bias, and Resolution and radarDataGenerator; these are summarized separately below.
- **Project relevance and limitations:** Supports distinguishing measurement simulation from waveform simulation. The toolbox covers far more realism than our initial one-target model; MATLAB examples are conceptual references, not Python implementation or project results.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R7 — Web-based Course - Radar: Introduction to Radar Systems

- **Source:** [Web-based Course - Radar: Introduction to Radar Systems](https://www.ll.mit.edu/outreach/web-based-course-radar-introduction-radar-systems). MIT Lincoln Laboratory; presenter Robert M. O'Donnell; page publication date not established.
- **Priority:** High: radar background; medium: noise and tracking. **AI access date:** 2026-10-14.
- **Access scope:** Course overview and lecture titles only; videos/viewgraphs not fully reviewed.
- **Summary (AI-drafted, user-approved 2026-11-12):** The course overview introduces radar terminology and points to lessons on noise, tracking, and parameter estimation. It provides background for explaining the sensor in the report. The selected simulation is narrower than the course: it begins with noisy position reports rather than implementing the complete signal-processing chain.
- **Concept/contribution:** Introduces radar concepts, detection, and parameter estimation.
- **Implementation and data:** Ten lectures with videos and viewgraphs; no project dataset or experiment is established by the overview.
- **Related work:** Educational background, not a specific research paper.
- **Project relevance and limitations:** Lecture 1 is Introduction, Lecture 5 covers Detection of Signals in Noise and Pulse Compression, and Lecture 9 is Tracking and Parameter Estimation. Record actual lecture parts and timestamps after reading/watching; the catalogue cannot support detailed lecture findings.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R8 — radar-intro — Interactive lectures for MIT LL Introduction to Radar course

- **Source:** [radar-intro — Interactive lectures for MIT LL Introduction to Radar course](https://github.com/mit-ll/radar-intro). MIT Lincoln Laboratory repository; evolving source, no publication date established.
- **Priority:** Medium: radar background and interactive examples. **AI access date:** 2026-10-14.
- **Access scope:** README and notebook filenames; notebooks not executed or fully reviewed.
- **Summary (AI-drafted, user-approved 2026-11-12):** The repository supplies interactive radar lessons as Jupyter notebooks. The notebooks offer a way to explore radar concepts with Python, while our project will have its own smaller simulation and tests. Reading the repository does not establish that its notebooks have been executed or their outputs reproduced.
- **Concept/contribution:** Provides interactive Jupyter course materials.
- **Implementation and data:** Lists introductory radar, detection, parameter-estimation, and tracking notebooks; Python-based local setup and Binder are described.
- **Related work:** Companion educational materials; do not treat code examples as a peer-reviewed experimental study.
- **Project relevance and limitations:** Start with 1_2_Introduction_to_Radar.ipynb. Record a repository commit and specific notebook when using material. No installation or execution is claimed.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R9 — NWS Radar: How Does the Radar Work?

- **Source:** [NWS Radar: How Does the Radar Work?](https://www.weather.gov/bmx/radar_aboutnwsradar_howdoesitwork). National Weather Service, Birmingham; publication date not established.
- **Priority:** Medium: update-rate context and radar background. **AI access date:** 2026-10-14.
- **Access scope:** Radar operation, Doppler Advantage, and Volume Coverage Patterns.
- **Summary (AI-drafted, user-approved 2026-11-12):** The NWS explanation describes how echoes provide range and direction, how Doppler measurements relate to radial motion, and how weather radar scans its surroundings. For our update-rate question, a useful distinction is the time between pulses versus the time between completed updates of a scene. Its weather-radar rates are not defaults for our simulation.
- **Concept/contribution:** Explains pulse echoes, direction, radial motion, and weather-radar scanning.
- **Implementation and data:** Educational description of WSR-88D operation; no single-target position-error experiment.
- **Related work:** Operational background; no paper-level predecessors identified on this page.
- **Project relevance and limitations:** Pulse repetition and completed scan updates are different quantities. The weather-radar examples help explain timing but do not establish numerical rates appropriate for our simulator; radial velocity is also different from total 2D target speed.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R10 — Remote Sensing

- **Source:** [Remote Sensing](https://science.nasa.gov/earth/earth-observatory/remote-sensing/). NASA Science; publication date not established.
- **Priority:** Medium: introduction only. **AI access date:** 2026-10-14.
- **Access scope:** Remote Sensing Methods, active sensors, and Radar subsection.
- **Summary (AI-drafted, user-approved 2026-11-12):** NASA explains active sensors as instruments that supply energy and detect its return. Radar is one example, using reflected electromagnetic energy to estimate distance. This supports the introductory explanation of radar, while the project uses a simplified measurement model rather than simulating those waves.
- **Concept/contribution:** Distinguishes passive sensing from instruments that transmit their own energy.
- **Implementation and data:** Describes radar estimating distance from returned electromagnetic pulses; Earth-observation examples provide context.
- **Related work:** General educational background, not a literature review of tracking methods.
- **Project relevance and limitations:** Useful for a concise explanation of radar. It does not specify our Gaussian position model, held measurements, or error experiments.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R11 — Radar Short Course

- **Source:** [Radar Short Course](https://science.nasa.gov/mission/nisar/radar-short-course/). NASA/NISAR; syllabus by Howard Zebker and Paul Rosen; course dates Oct. 23–Nov. 3, 2023.
- **Priority:** Low for initial scope: deeper background. **AI access date:** 2026-10-14.
- **Access scope:** Course syllabus/description only; linked lectures not fully reviewed.
- **Summary (AI-drafted, user-approved 2026-11-12):** This syllabus focuses on imaging radar, including image formation, scattering, and advanced Earth-observation products. It offers broader radar background but is less directly relevant to one moving target and held position measurements. Its imaging methods remain outside the initial project scope.
- **Concept/contribution:** Fundamentals and Geophysical Application of Imaging Radar Systems.
- **Implementation and data:** Describes image formation, scattering, interferometry, polarimetry, and computer exercises.
- **Related work:** Advanced imaging-radar educational material rather than a one-target tracking study.
- **Project relevance and limitations:** The supplied description is broadly valid but the main emphasis is radar imaging and geophysical applications. Defer detailed study unless needed for background; it does not directly answer our three questions.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R12 — Tutorials

- **Source:** [Tutorials](https://stonesoup.readthedocs.io/en/latest/auto_tutorials/). Stone Soup documentation; latest page observed as 1.9.2.dev99+g56f711c50.
- **Priority:** Optional future work: filtering. **AI access date:** 2026-10-14.
- **Access scope:** Tutorial index only; linked tutorials not run or fully reviewed.
- **Summary (AI-drafted, user-approved 2026-11-12):** The Stone Soup tutorial index introduces state-estimation methods, filters, and data association. It provides possible future directions for comparing estimated positions with the unfiltered baseline. Kalman filtering and multi-target association are optional extensions, not current project requirements or completed work.
- **Concept/contribution:** Introduces state estimation and tracking through tutorials.
- **Implementation and data:** Lists Kalman, extended/unscented Kalman, particle-filter, and data-association tutorials.
- **Related work:** Tracking-framework education, not a completed literature review.
- **Project relevance and limitations:** Keep optional until the held-measurement baseline works. The supplied version label is outdated; latest changes over time. Cite a fixed version and specific tutorial if eventually used.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R13 — An Elementary Introduction to Kalman Filtering

- **Source:** [An Elementary Introduction to Kalman Filtering](https://arxiv.org/abs/1710.04055). Yan Pei, Swarnendu Biswas, Donald S. Fussell, Keshav Pingali; submitted 2017, version 5 revised 2019; DOI 10.48550/arXiv.1710.04055.
- **Priority:** Optional future work: filtering. **AI access date:** 2026-10-14.
- **Access scope:** Metadata and abstract only; full paper not read in this task.
- **Summary (AI-drafted, user-approved 2026-11-12):** The paper abstract presents Kalman filtering through general estimation ideas and then linear-system applications. It may support a later comparison of raw measurements and filtered estimates. The present draft is limited to the abstract and metadata Codex inspected; it does not claim a full-paper analysis or implementation.
- **Concept/contribution:** Explains general Kalman-filter ideas before applying them to linear-system state estimation.
- **Implementation and data:** The abstract describes a conceptual treatment and linear-system application; data and experimental details are not verified from the abstract.
- **Related work:** Paper-level predecessors require full-text review; none are invented here.
- **Project relevance and limitations:** A specific preprint, not a search page. Useful only if a later task compares filtered estimates with raw measurements; no filtering has been implemented.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### R14 — 2.5. Uncertainty analysis

- **Source:** [2.5. Uncertainty analysis](https://www.itl.nist.gov/div898/handbook/mpc/section5/mpc5.htm). NIST/SEMATECH e-Handbook of Statistical Methods, Measurement Process Characterization. Publication date not established on this overview.
- **Priority:** High: measurement noise, bias, and uncertainty. **AI access date:** 2026-10-14.
- **Access scope:** Overview and contents; linked subsections were not fully reviewed by Codex.
- **Summary (AI-drafted, user-approved 2026-11-12):** The NIST overview organizes uncertainty analysis around random error, bias, assumed distributions, and error propagation. It helps frame why a measurement needs an uncertainty description. In our proposed study, the chosen noise spread and the measured position RMSE have different roles: one is an input assumption and the other is an evaluation metric.
- **Concept/contribution:** Introduces uncertainty as information needed to judge the usefulness of a measurement result.
- **Implementation and data:** Organizes statistical evaluations of random error and bias, assumed distributions, propagation of error, error budgets, and standard/expanded uncertainty. The overview itself contains no target dataset or radar experiment.
- **Related work:** Links to uncertainty-analysis subsections in the handbook; those links do not imply completed reading of their contents.
- **Project relevance and limitations:** Helps distinguish random measurement noise, systematic bias, and uncertainty from position-error metrics. The simulated noise standard deviation is an input assumption; observed RMSE is a computed metric. This distinction is proposed project interpretation, not a radar finding reported by the overview.
- **User reading status:** Read, confirmed by the user on 2026-11-12 (all originally supplied sites). Actual reading dates and detailed coverage not supplied; personal source connections appear below where provided; AI summary reviewed and approved by the user on 2026-11-12.

### Experimental design, random generation, and plotting

The user confirmed reading and reviewing these five sources and approved them for project use on **2026-12-01**. The summaries describe their relevance to the completed sweeps.

- **NIST**. Explains how to choose controlled factors and measured responses. The sweeps varied noise, update interval, or target speed one at a time and measured position error. [What Is Experimental Design?](https://www.itl.nist.gov/div898/handbook/pri/section1/pri11.htm)
- **NIST**. Illustrates replication at each level of a factor. The sweeps used seeds 0–29 at every condition, running the levels and seeds in their configured order. [Completely Randomized Designs](https://www.itl.nist.gov/div898/handbook/pri/section3/pri331.htm)
- **NumPy**. Documents the seed argument to `default_rng`. Each run used its recorded seed to initialize the generator for Gaussian coordinate noise. [Random Generator](https://numpy.org/doc/stable/reference/random/generator.html)
- **Matplotlib**. Shows how to display multiple labelled series on the same axes. Each sweep plot shows mean per-run RMSE in metres for all steps, update steps, and between-update steps, with error bars showing sample standard deviation across seeds. [Quick Start Guide](https://matplotlib.org/stable/users/explain/quick_start.html)
- **Matplotlib**. Documents `Figure.savefig`, which the sweep script used to export `noise_sweep.png`, `update_interval_sweep.png`, and `target_speed_sweep.png` to `paper/figures/`. [Saving figures](https://matplotlib.org/stable/api/_as_gen/matplotlib.figure.Figure.savefig.html)

### Interactive visualization

The user reported reading and reviewing all six Matplotlib pages on **December 3, 2026**, and sharing the links on December 4. The notes relate them to the Issue #10 visualizer.

- **Widgets API.** Provides the widget reference for the visualizer's time slider and play/pause button. [Matplotlib widgets](https://matplotlib.org/stable/api/widgets_api.html)
- **Slider example.** Demonstrates registering a change callback and redrawing a plot. The visualizer uses that pattern to update the true and held position markers and the error readout. [Slider example](https://matplotlib.org/stable/gallery/widgets/slider_demo.html)
- **Interactive figures and event loops.** Explains how the GUI event loop handles input and redraws. The visualizer calls `plt.show()` to display the window and `draw_idle()` to request a redraw after a frame update. [Interactive figures and asynchronous programming](https://matplotlib.org/stable/users/explain/figure/interactive_guide.html)
- **Timer API.** Documents timer intervals, callbacks, and start/stop controls. The visualizer registers a callback that advances the slider during playback. [TimerBase](https://matplotlib.org/stable/api/backend_bases_api.html#matplotlib.backend_bases.TimerBase)
- **Button API.** Documents `on_clicked`, which the visualizer uses to toggle playback. [Matplotlib Button](https://matplotlib.org/stable/api/_as_gen/matplotlib.widgets.Button.html)
- **Slider API.** Documents `valstep` and `on_changed`. The visualizer uses one-second increments and updates the displayed frame when the selected time changes. [Matplotlib Slider](https://matplotlib.org/stable/api/_as_gen/matplotlib.widgets.Slider.html)

## Course materials reviewed by Codex

- **CSC/CTC 492 Senior Design syllabus, Fall 2026**: implementation, progress presentations, final demo, report, and assessment requirements. Pages 1–2 describe deliverables; page 5 gives a tentative schedule.
- **Using a Coding Agent for Independent Research — guide and slides, CSC/CTC 492**: project management, review, testing, AI disclosure, milestones, and the six wiki pages. The guide discusses wiki organization on PDF pages 14–16; slides 19–20 cover the notebook and sandbox. These are course workflow materials, not radar background research.
- **Robert S. Laramee, How to Read a Visualization Research Paper: Extracting the Essentials**: page 3 recommends extracting the concept/contribution, implementation, related work, and data characteristics. This informs the reading-note format.
- **Robert S. Laramee, How to Write a Visualization Research Paper: A Starting Point (2010)**: guidance on motivation, related work, method overview, parameters, evidence, captions, and references. This is general writing guidance, not a requirement to invent a novel radar technique.
- **Generic Computer Science Thesis Template, PDF and source ZIP**: inspected as a formatting and bibliography example. It contains unrelated sample references and placeholder details, which are not project sources.

The supplied PDFs and ZIP remain local reference files; they are not uploaded to this wiki.

## My research notes

### Research Reading Notes

These sources are connected to the project’s research questions. Notes below describe their intended use in the project; add specific claims, page/lecture numbers, and quotations only after checking the source itself. Record only sources and sections actually read.

### Research questions

1. How does measurement noise affect target-position accuracy?
2. How does sensor update rate affect position accuracy?
3. How does target speed affect position accuracy?

### Radar background

#### National Weather Service — How Radar Works

How Radar Works

Connection to the project: Provides accessible background on radar transmitting energy, receiving returns, and scanning. Use it to explain how a sensor obtains observations and why observations arrive over time. This is introductory context rather than direct evidence for the simulation’s numerical results.

Useful section: The page’s explanation of the radar transmit/receive cycle and scanning. Record the exact section heading and access date after reviewing it.

#### MIT Lincoln Laboratory — Introduction to Radar Systems

Web-Based Course: Introduction to Radar Systems

Connection to the project: Use the introductory material for radar terminology and measurement background. The course’s tracking and parameter-estimation material may help explain how repeated observations relate to estimating a target’s position.

Useful material: Lecture 1, “Introduction,” for basic concepts; Lecture 9, “Tracking and Parameter Estimation,” for tracking context. Verify the lecture titles and relevant sections while taking notes.

### Measurement models and uncertainty

#### MathWorks — Measurement-Level Simulations

Measurement-Level Simulations

Connection to the project: Closely related to representing sensor observations of moving targets. Use the model ideas to inform how the simulation separates a target’s true state from its measurements; the project implementation will be in Python rather than MATLAB.

Useful material: Review the page’s measurement-level simulation examples and note which assumptions are relevant to the simplified 2D model.

#### NIST — Measurement Uncertainty

Measurement Process Characterization Handbook: Measurement Uncertainty

Connection to the project: Provides background for describing uncertainty and random measurement error. It can support the explanation of why simulated measurements differ from the known target position.

Useful material: Review the section’s definitions and discussion of uncertainty. Note the specific concepts used; do not treat this general measurement source as a radar-specific model.

#### NumPy — Normal Distribution

NumPy random.normal

Connection to the project: Documents a Python method for generating normally distributed random values. It can support implementation details if Gaussian noise is selected for the simulated measurement error.

Useful material: Parameters loc and scale, plus the examples. Explain how the selected scale maps to the simulation’s noise level.

### Position-error metric

#### NIST — Root Mean Square

NIST Dataplot: Root Mean Square

Connection to the project: Provides a reference for the root-mean-square calculation used to summarize error magnitudes. For this project, define the input values explicitly as differences between measured and actual positions, and state whether the reported value is RMS error or RMSE.

Useful material: The formula and definition. Confirm the exact metric and units before reporting results.

### Research-paper search tools

#### Google Scholar


Use it to locate papers on radar tracking, noisy position measurements, sampling/update rate, and target motion. Cite the individual paper you read, not the Scholar search page.

#### IEEE Xplore


Use it to locate peer-reviewed radar and tracking papers. Save the citation details for each actual paper consulted; access to some full texts may depend on the university.

### Optional future work

#### Stone Soup — Tracking Tutorials

Stone Soup Tutorials

Personal notes for this optional future-work source have not yet been added; see the reviewed R12 summary above.
