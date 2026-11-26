The simulator itself is an existing in-house app. I built the automation layer that drives it together with the C++ AR server, and both the scenario runner and the MCP server for LLM tests run on top of that layer.

## Automation Layer

- Attached a remote control server to the simulator so an acquisition step, placing the probe on a point and pressing the pedal, runs from a single command. The only change to the simulator itself was a recording feature that saves imageless acquisition coordinates.
- Ported the Unity client's network code to Python with the same file layout, so the automation talks to the C++ server directly over TCP and UDP. The server only sends values that changed, so the wait function checks the current value and every later update in order and never misses a state that appears only briefly.
- Fetched registration coordinates from the server on every run instead of keeping them in files, split them into steps the same way the client does, and passed them to the simulator.
- The runner and the MCP server share this layer along with the version collection and anomaly detection modules, so scenario tests and LLM tests are judged by the same standard.

## Scenario Runner

- Split the flow (YAML) from the actions (Python primitives), so a new scenario only needs a new YAML file. Shared sections such as setup, landmarks, gap, and resection are reusable blocks, and values such as the leg side are parameters.
- Required a reason for every fixed delay and let each step decide whether a failure warns and continues or stops the run.
- Before a run, checked that ports are free, the server executable exists, and the server's mode and leg-side settings match the scenario, and refused to start otherwise.
- Saved each run as a step report (`report.json`) and a millisecond-level record of every packet exchanged with the server, every state change, and every simulator command (`trace.jsonl`).
- Replaced the six PowerShell scripts used before with this runner.

## Flow Test Criteria

The purpose of this test is not accuracy but whether the app runs all the way through a scenario. I defined the verdict so every result answers five questions.

- Which versions ran?
- How far did it get?
- Where and why did it stop?
- How smoothly did it run?
- Did it end cleanly?

A run is an "environment issue" when every failed step belongs to environment setup, such as a port in use or a simulator that failed to start, and an "app failure" when any other step fails. A state change that takes more than 2 seconds after a command is recorded as a slow response, and no change at all as no response.

## Problems Found by Recalculating Past Runs

After defining the criteria, I recalculated 152 earlier runs from their local reports: 118 passes, 30 stopped, 3 environment issues, and 1 app failure.

This showed that 29 of the 30 runs recorded as "stopped" had actually completed the whole flow. The runner process had not exited after writing its report and was stopped by hand, which exposed an exit problem in the runner.

## Removing Slow-Response False Positives

Almost every image-mode run flagged one tab-switch command as taking about 4.4 seconds. The records showed the command itself took effect within 5 ms, but every state change until the next server command was being counted as its response, including the result of the simulator action that followed.

After excluding changes that come after a simulator command from the response window, I re-judged 244 past run records. Slow responses dropped from 393 to 0, while the 6 real no-response cases remained.
