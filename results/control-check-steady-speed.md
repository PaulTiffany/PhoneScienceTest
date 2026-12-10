# Test record: control check, steady speed

- Test name and date: Control check, steady speed. 2026-12-10.
- Link to the run: [Run #2](https://github.com/PaulTiffany/PhoneScienceTest/actions/runs/48649655276)
- Plan and code: [the saved plan](../experiments/control-check-steady-speed.md), commit `d6ae8875ca27dd27ef047c78ad16a2a1fb565547`. The plan was saved before the run.
- Data: practice numbers made up on purpose for a ball at steady speed: 10, 20, 30, 40, 50 cm, every 0.25 seconds. No ball was rolled. The numbers are in the plan and in the [evidence files](control-check-steady-speed-evidence/).
- What the computer finished: all three stages passed (input, analysis, validation).
- What was measured: the average error of each idea, in cm.
  - Steady-speed idea: 0
  - Speeding-up (time-squared) idea: 8.11
- Checks: the evidence checksums matched (SHA256SUMS: OK). The run used the same commit as the saved plan.
- Changes from the plan: none.
- Things to note:
  - The run summary's title says "Galileo's rolling-ball experiment." That is the test's fixed title, not a sign that Galileo's data was used.
  - The run labels the input as "participant-supplied measurements." These were made-up practice numbers, not measurements.
  - The computer calls the result an "exploratory finding." This record treats it as a planned check of the method, as the plan says.
- Did AI help? Yes. Claude drafted the plan and this record, saved the files, started the run and read the evidence. PaulTiffany approved the prediction before the run and approved each change. The numbers above were copied from the run's evidence files.
- Result files: [control-check-steady-speed-evidence](control-check-steady-speed-evidence/), copied from the run's download (it expires after 14 days on GitHub).

## What did I learn?

Supports my planned prediction.

- What the results tell me: the steady idea won with zero error, as predicted. When the numbers really are steady, the test picks steady. So the test is not stuck always choosing "speeding up," and its Galileo answer (run #1) is more believable.
- What they do not tell me: anything new about real balls. The numbers were perfect and made up, with no wobble. Real measurements are messier. One check does not prove the test works for every kind of data.
- Who reviewed them, and when: PaulTiffany, 2026-12-10.
- What might I test next? Roll a real ball at home and test my own measurements.
