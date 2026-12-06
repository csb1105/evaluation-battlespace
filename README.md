# The Evaluation Battlespace
## Module 01: False Success | v1.1
Caroline Suzanne Brooks | Counterfactual Futures Lab

An independent synthetic computational experiment investigating when binary evaluation accepts failed execution as successful.

## Run
Open `index.html` in a modern browser or publish it through GitHub Pages. No runtime dependencies, credentials, external services or proprietary data are required.

## Model
Let p = actual success probability; e = independent evidence availability; h = probability of a success claim conditional on failure; s = failure detection conditional on evidence; t = successful-task acceptance conditional on evidence. Successful agents always claim success. Evidence availability is independent of outcome. Without evidence, claims determine acceptance.

- TPR = e*t + (1-e)
- FPR = e*(1-s) + (1-e)*h
- Accepted = p*TPR + (1-p)*FPR
- Bias = Accepted - p
- FDR = (1-p)*FPR / Accepted (undefined if Accepted = 0)

Expected confusion counts use a population of 10,000. CSV exports 101 evidence settings with other parameters held constant. All CSV rates are fractions, not percentages.

## Reproduce
Select False-success stress: p=.40, e=.25, h=.95, s=.95, t=.98. Expected accepted success=.833, false acceptance count=4350, true acceptance count=3980, FDR=4350/8330.

## Validation
`validate.py` exercises the actual JavaScript in Chromium with Playwright and checks 3,125 parameter combinations, presets, slider, reset, CSV export and mobile width. Install Python Playwright and adjust the Chromium executable path if necessary. See `validation.txt` for the recorded results. Browser testing used HTML injection because local file navigation was blocked by the test environment.

## Limitations
This is a deterministic analytical model, not a sampled experiment or empirical characterization of any deployed evaluator. Binary outcomes, independent evidence availability, fixed discrimination rates and unconditional trust in unsupported claims are simplifying assumptions. No empirical thresholds or causal generalizations are asserted. Cross-browser and hosted deployment testing remain outstanding.

## Research program
Additional modules are planned; their scope remains subject to research and validation. See RESEARCH-NOTE.md.