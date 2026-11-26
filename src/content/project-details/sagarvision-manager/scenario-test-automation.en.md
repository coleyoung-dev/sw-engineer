Checking every surgical stage by hand takes several minutes per run, and the same checks have to be repeated for every new version. I built a Python runner that drives the in-house AR simulator and C++ server through scenarios automatically, and made the WPF tool run it and record the results to Google Sheets.

## Building and Running Scenario Sets

![Simulator scenario test setup](images_videos/sagarvision-manager/scenario-test.png)

- Added scenarios (YAML) to a run list together with a surgical data file, so the same scenario can be queued several times with different data.
- Ran the checked scenarios in order, repeated the set as many times as requested, and cleaned up the simulator and server after each run.
- Before a run, a Validation window checks the run environment, including the Python version, required packages, ports in use, and Claude CLI authentication.

![Scenario run progress](images_videos/sagarvision-manager/scenario-run.png)

While a run is in progress, the screen shows the current step, progress against the total step count, and live OK · WARN · TIMEOUT · FAIL counts.

## Result Recording

When a run ends, its result is written to the sheet as one row, and each failure or anomaly is recorded as its own row on a separate tab linked by Test ID. The verdict criteria are described in the "Automation Layer, Scenario Runner, and Verdict Design" case study.

| Test ID | Mode | Side | Duration | Result | Failure Point | Anomalies |
|---|---|---|---|---|---|---|
| image_full_20261125_165833 | Image | LT | 3:24 | Pass | – | None |
| imageless_20261125_174108 | Imageless | LT | 2:34 | Pass | – | None |
| imageless_20261125_170200 | Imageless | LT | 0:14 | Stopped | Stopped while entering Landmark | None |

The table is an example based on real records, with data file paths and the notes column removed.
