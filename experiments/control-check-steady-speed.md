# Control check: can the test spot steady speed?

- Name of test: Control check, steady speed
- Who is doing it? PaulTiffany, with help from Claude (AI)
- Date and saved version: 2026-12-10. The version is the commit that adds this file.
- My question: If the ball really moved at a steady speed, would the test say so?
- What might this test help me decide? Whether I can trust the test to tell the two ideas apart. The Galileo run picked the speeding-up idea. A good test should pick the steady idea when the numbers are steady.

## What will I do?

- Data: practice numbers, not real measurements. They are made up on purpose to match a ball at steady speed: 10, 20, 30, 40, 50 cm, one reading every 0.25 seconds. No one rolled a ball. Free to share.
- Readings: 5. This is enough to see a pattern and meets the test's minimum of 4.
- Measure: the error for each idea, in cm. Smaller error means a better fit.
- Other explanations: none for the ball, because the numbers are made up. This only checks the computer's math.
- Steps: run **First Phone Science experiment** once. Distances: `10,20,30,40,50`. Time between readings: `0.25`.
- Limits: 1 run, 5-minute limit, free GitHub computer (public project). No paid compute. If a run fails, write down why before trying again.
- Files: this plan here. A results record in `results/`.

## Am I exploring or testing a prediction?

Planned prediction test (of the computer's method, not of nature).

## My planned prediction

- Expect: the steady-speed idea has an error of about 0 and wins. The numbers grow by the same amount each time.
- Against my guess: the time-squared idea wins, or the two ideas tie. That would mean the test cannot tell the ideas apart.
- How judged: by the "Smaller error" line in the run summary and the two error numbers.
- Already seen: the Galileo run (#1). Time-squared won there. I have not run these practice numbers yet.
- Approval: approved by PaulTiffany in chat with Claude on 2026-12-10, before the run.

## Limits

This check uses made-up numbers. It tests the computer's method only. It says nothing new about how real balls roll.
