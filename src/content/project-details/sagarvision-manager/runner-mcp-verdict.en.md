I built the Python runner that executes simulator scenarios and the MCP server that lets Claude call the same functions as tools. The WPF tool is the screen that runs both and records their results.

## Structure

- Scenarios are written in YAML, with shared sections such as setup, landmarks, gap, and resection split into blocks reused across scenarios.
- The runner starts the simulator and C++ server, executes the steps, and leaves the results in `report.json` and a step-by-step record (`trace.jsonl`).
- The runner makes the verdict and the WPF tool only copies the report to the sheet. Criteria such as expected values and tolerances live only in the scenario YAML, so the sheet and the runner never disagree.
- The MCP server collects versions and detects anomalies with the same modules as the runner, so scenario tests and LLM tests are judged by the same standard.

## Flow Test Criteria

The purpose of this test is not accuracy but whether the app runs all the way through a scenario. I defined the verdict so every result answers five questions.

- Which versions ran?
- How far did it get?
- Where and why did it stop?
- How smoothly did it run?
- Did it end cleanly?

- Grouped steps into Setup, Landmark, Planning, Gap, FA, Resection, and Post-op sections to show the sections reached and the failure point.
- Classified a run as an "environment issue" when every failed step belonged to environment setup, such as a port in use or a simulator that failed to start, and as an "app failure" when any other step failed. The app pass rate excludes environment issues and stopped runs.
- Recorded anomalies as slow response when the server state took more than 2 seconds to change after a command, no response when it did not change, and retry when a step was attempted again.
- Read versions from the server, client, and simulator that actually ran, not from git or config files.

## Problems Found by Recalculating Past Runs

After defining the criteria, I recalculated 152 earlier runs from their local reports: 118 passes, 30 stopped, 3 environment issues, and 1 app failure.

This showed that 29 of the 30 runs recorded as "stopped" had actually completed the whole flow. The runner process had not exited after writing its report and was stopped by hand, which exposed an exit problem in the runner.

## Removing Slow-Response False Positives

Almost every image-mode run flagged one tab-switch command as taking about 4.4 seconds. The records showed the command itself took effect within 5 ms, but every state change until the next server command was being counted as its response, including the result of the simulator action that followed.

After excluding changes that come after a simulator command from the response window, I re-judged 244 past run records. Slow responses dropped from 393 to 0, while the 6 real no-response cases remained.

## MCP Server Design for LLM Tests

- Exposed functions such as moving between surgical stages, acquiring landmarks, reading state, and starting and cleaning up the environment as MCP tools, so Claude can split a sentence-based scenario into tool calls.
- Had Claude finish each run by reporting, through `report_result`, how scenario sentences map to call numbers. The server checks the report against the actual call record and returns it with corrections if a failed call is missing or a successful call is listed as failed.
- In one run, Claude misspelled a state field name and the query failed, so the test was recorded as a failure even though the previous 52 calls had all succeeded. I changed the state query to suggest similar names instead of failing on unknown ones, and had tool-calling mistakes reported separately as `tool_errors` so they no longer mix with app failures.
