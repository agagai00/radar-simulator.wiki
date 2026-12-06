# Progress Log

Entries distinguish completed work from plans. Historical summaries are recorded when written, rather than presented as contemporaneous weekly entries.

## 2026-10-14 — Wiki setup and initial notebook draft — Issue #3

The user cloned the initialized GitHub wiki beside the code repository. Codex verified that the checkout contained the default Home page and drafted the six course-required notebook pages from project files and the previously reviewed conversation and course materials. These pages describe completed setup and planned simulation work; no experiments or measurements are reported. The user reviewed the six wiki pages in VS Code and approved committing the draft. The initial notebook was subsequently merged and published in wiki commit `5dd1cdf` (Issue #3).

### Retrospective setup summary

The conversation and repository history record Python environment setup, dependency recording, starter folders, project instructions, README documentation, and an AI assistance log. Six setup commits were merged through PR #2; the merge is `d27772b`. The earlier statement in AGENT-LOG.md that Issue #1 remained open reflects the pre-merge stage, not a fresh check of GitHub issue status.

### Next planned work

Review this wiki draft, confirm course deadlines and paper expectations, and implement constant-velocity target motion with known-answer tests. Sensor updates, noise, error calculation, visualization, and controlled experiments follow as separate tasks.


## 2026-10-14 — Verified source links and drafted reading notes — Issue #4

Codex checked the instructor's notebook and reading-note requirements, verified the supplied source pages at the access scope recorded in Reading, and drafted notes with contribution, method/data, related work, relevance, and limitations. IEEE Xplore and Scholar search access was limited; specific paper candidates were checked through indexed IEEE and accessible primary-source records. At the initial drafting stage, the user had not identified the sources they reviewed; the subsequent confirmation is recorded below. The new notes remain a local draft awaiting review; no experiments were run and no project results are reported.


### Source-review confirmation — 2026-10-14

The user confirmed reviewing the NWS radar page, MIT Lincoln Laboratory radar course, MathWorks Measurement-Level Simulations, NIST Uncertainty analysis, and NumPy normal-distribution documentation. Reading now records these five sources separately from the remaining queue. Specific reading dates, lecture parts, personal notes, and approval of the AI-written summaries were not supplied. The user plans to review the remaining links and add more later.


## 2026-11-12 — Reading confirmation and summary update — Issue #4

The user reported reading all originally supplied sites and requested summaries and related documentation updates. Codex added short overview summaries to the eleven supplied source entries, alongside the existing contribution, method/data, related-work, relevance, and limitation fields. Reading now records the confirmation date without inventing exact reading dates, completion of every linked resource, or user approval of AI prose. Additional Codex-suggested sources remain pending; IEEE Xplore and Scholar are discovery tools rather than bibliography references. No experiments were run or results added.


### Summary approval — 2026-11-12

The user confirmed reading and approving all eleven supplied-source summaries. Codex moved these entries into Sources I have read and reviewed, preserving AI authorship and source-access limits. Five additional Codex-suggested sources remain pending. This approval does not record experiments, new personal reading notes, or permission to commit and publish.

## 2026-11-13 — Reading and project planning

### What I tried

I reviewed the radar and measurement research websites I collected and considered how they connect to my three project questions: how measurement noise, sensor update rate, and target speed affect position accuracy. I also began organizing the research notes in the project Wiki. When I first tried to use Codex in VS Code, its sidebar would not start, so I could not use it to help with the Wiki at that time.

### What happened

The research gave me background for describing radar measurements, measurement uncertainty, moving-target simulations, Gaussian noise, and position-error calculations. I also identified that I need to distinguish general background sources from sources that directly inform the simulator design. The Codex sidebar is now working, so I can continue editing the Wiki and project files in VS Code.

### What I decided

I will keep the project focused on a simple 2D simulation with one stationary sensor and one moving target. I will study noise, update rate, and target speed as separate conditions and compare measured positions with the target’s actual positions. I will record the specific sources and sections I actually use in the Reading page. I will keep filtering, such as a Kalman filter, as possible future work until the basic simulator and measurements are complete.

### Next step

Finish checking the source notes, then implement and test the basic target and measurement model on a task branch. I will record actual experiment settings and results only after running the code.


### Final documentation review — 2026-11-13

The user reviewed the wiki pages, source summaries, and personal notes in VS Code and authorized publishing the reviewed changes. The next planned task is the baseline simulation model, with further research as needed. No baseline implementation or experiments are completed by this documentation change.

## Completed implementation and reading audit

- **Issue #5 and PR #6.** The baseline model was integrated at project commit `6da0f70`.
- **Issue #7 and PR #9.** The sweep driver, tests, CSVs, and RMSE plots were integrated at `7f6bd87`. [[Results]] records the verified run and its code revision.
- **Issue #10 and PR #11.** The interactive Matplotlib view was integrated at `95323af`. Abdullah implemented the view and tests with AI guidance and reported checking the GUI controls. Codex reviewed the implementation and contributed the CLI seed validation and regression test. The prior verification recorded 24 passing tests.
- **PR #12.** The project reading-audit log was integrated at `d24ae86`. [[Reading]] records the six Matplotlib visualization sources Abdullah reviewed on December 3, 2026, and shared on December 4.
