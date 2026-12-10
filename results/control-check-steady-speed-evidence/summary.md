# Galileo's rolling-ball experiment

Question: Does the ball move at a steady speed, or does it pick up speed as it rolls downhill?

Input: Participant-supplied measurements; not independently authenticated. Time: seconds. Distance: centimetres.

## Readings

Each line gives the recorded distance and both models' guesses.

- **Time 0.25:** recorded 10; steady 10.00; accelerating 2.30.
- **Time 0.5:** recorded 20; steady 20.00; accelerating 9.19.
- **Time 0.75:** recorded 30; steady 30.00; accelerating 20.68.
- **Time 1:** recorded 40; steady 40.00; accelerating 36.77.
- **Time 1.25:** recorded 50; steady 50.00; accelerating 57.46.

How far off were the two guesses? (Error in centimetres; smaller is better.)

- Steady-speed model: 0
- Time-squared model: 8.11057

**Smaller error: time. This idea fits these numbers better.** The computer used these same numbers to fit both ideas. It did not test them on new data. The test can finish even if the results go against your guess.

If you used Galileo's numbers, you studied old data. You did not do a new physical test. If you entered your own numbers, the computer cannot check how you measured them.

Method note: error is root-mean-square error on the fitted data, not a test on new observations. The tie limit only handles numerical rounding; it is not a scientific cutoff.

Code revision: d6ae8875ca27dd27ef047c78ad16a2a1fb565547
