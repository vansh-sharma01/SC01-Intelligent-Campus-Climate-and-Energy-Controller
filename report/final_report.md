# SC01 — Intelligent Campus Climate and Energy Controller
## Final Technical Report

**Project type:** Soft Computing Capstone
**Registered team name:** TEAM ALGORITHM
**Team leader:** Vansh Sharma
**Team:** Vansh Sharma, Manshi Tiwari, Lakshya Sharma, Akash Dubey

## 1. Abstract

This project develops an interactive controller that recommends room cooling intensity, fan level, and an energy-management action using temperature, relative humidity, occupancy, and electricity tariff. It compares three approaches: a deterministic rule-based baseline, a fuzzy controller, and a Genetic Algorithm (GA)-tuned fuzzy controller.

The project includes synthetic-data generation, input validation, controller evaluation, visualizations, and a Streamlit dashboard (Product V1) that was tested and validated in Step 6, including input-validation, fuzzy rule-coverage and missing-resource tests. The three-controller evaluation uses 10,000 common synthetic scenarios.

The system is a software simulation. Its results demonstrate controller behaviour under defined assumptions; they do not establish real-world energy savings, thermal comfort, or HVAC performance.

## 2. Problem Statement and Objectives

Campus facility managers need understandable recommendations for managing room climate while considering occupancy and electricity tariffs.

The project objectives are to:

- Define and validate consistent input and output variables.
- Generate reproducible climate and occupancy scenarios.
- Implement a deterministic baseline controller.
- Implement a fuzzy controller and tune its parameters using a GA.
- Compare all three controllers using the same scenarios.
- Provide an interactive interface and reproducible evaluation results.

## 3. System Inputs and Outputs

### 3.1 Inputs

| Field | Meaning | Valid domain |
|---|---|---|
| `scenario_id` | Unique scenario identifier | Non-empty and unique |
| `temperature_c` | Room temperature | 18–45 °C |
| `humidity_pct` | Relative humidity | 0–100% |
| `occupancy_count` | Number of occupants | Whole number, 0–100 |
| `tariff_level` | Electricity tariff category | `low`, `medium`, `high` |

**Input domains.** This table is the domain accepted by the batch data validator (`src/validate_data.py`), which accepts humidity from 0 to 100%. The Product V1 interface (Section 7) applies a stricter, documented domain before any controller is called: temperature 18–45 °C, humidity 20–100%, and occupancy as a whole number of people from 0 to 100 (a head count, not a percentage). The generated dataset lies inside the stricter domain (humidity 20.01–99.99%).

### 3.2 Outputs

| Field | Meaning | Values |
|---|---|---|
| `cooling_pct` | Recommended cooling intensity | 0–100% |
| `fan_level` | Recommended fan level | `off`, `low`, `medium`, `high` |
| `energy_action` | Energy-management recommendation | `normal`, `save`, `avoid_peak` |

These outputs are recommendations rather than measurements of actual electricity consumption. The value `save` is part of the output schema, but none of the three controllers produced it in the 10,000-scenario evaluation (0 scenarios).

## 4. Dataset and Preparation

The project uses 10,000 synthetically generated scenarios. The data generator uses random seed 42, supporting reproducibility when the code and dependency versions remain unchanged.

The principal data files and scripts are:

- Raw data: `data/raw/generated_scenarios.csv`
- Processed data: `data/processed/cleaned_input.csv`
- Generator: `src/generate_scenarios.py`
- Preparation pipeline: `src/prepare_data.py`
- Validator: `src/validate_data.py`
- Inspection notebook: `notebooks/01_data_inspection.ipynb`
- Quality report: `data/reports/data_quality_report.md`

The recorded data-quality checks report:

- 10,000 rows and five columns.
- Zero missing values.
- Zero duplicate scenario identifiers.
- Zero duplicate complete rows.
- Temperature range: 18.00–44.99 °C.
- Humidity range: 20.01–99.99%.
- Occupancy range: 0–100 people.
- Tariff distribution: 3,519 low, 3,506 medium, and 2,975 high.

The dataset is synthetic and is not collected from a real campus or operational HVAC system.

## 5. Controller Methods

### 5.1 Rule-Based Baseline Controller

The baseline controller uses fixed decision rules. When occupancy is zero, it recommends zero cooling and turns the fan off. For occupied rooms, cooling intensity is determined by temperature thresholds. High humidity can increase the fan level, and a high electricity tariff triggers the `avoid_peak` action.

This deterministic controller serves as the reference for comparing the other approaches.

### 5.2 Fuzzy Controller

The fuzzy controller provides cooling and fan recommendations based on the scenario inputs. Its implementation is located in `src/fuzzy_controller.py`.

It is a zero-order Sugeno fuzzy system with 11 rules. Temperature, occupancy and humidity are described by low, medium and high membership functions; each rule combines these memberships (using the minimum) and contributes a fixed cooling value of `cool_low`, `cool_medium` or `cool_high`, and the output is the weighted average of the rule contributions. An empty room (occupancy 0) receives 0% cooling with the fan off. Otherwise the fan level follows the cooling value (below 30% low, below 70% medium, otherwise high) and is raised one level when humidity is 80% or higher. If every rule has zero strength, the controller falls back to `cool_low` (or `cool_high` when the temperature is at or above the middle breakpoint); with valid inputs this happens only when the temperature equals the lower temperature breakpoint exactly, so the `cool_low` fallback is the one that is used (see Section 8.4).

The controller's recommendations are evaluated against the baseline using common input scenarios. The implementation and its configured rules determine the actual behaviour of the controller.

### 5.3 Genetic Algorithm-Tuned Fuzzy Controller

The GA-tuned fuzzy controller uses an evolutionary optimization process to search for controller parameters. The current configuration uses a population of 24, 20 generations, and 400 training samples.

The GA tunes six fuzzy-controller parameters: the three temperature breakpoints (`t1`, `t2`, `t3`) and the three cooling values (`cool_low`, `cool_medium`, `cool_high`).

The fitness objective uses error against a synthetic cooling-demand heuristic, with a penalty associated with cooling under high-tariff conditions.

The optimizer and its saved outputs are:

- Optimizer: `src/ga_tune_fuzzy.py`
- Best parameters: `results/step6/ga_best_params.json`
- Fitness history: `results/step6/ga_fitness_history.csv`
- Controller results: `results/step6/ga_fuzzy_results.csv`

The fitness score is a simulated objective, not a direct measurement of electricity consumption, comfort, or safety.

## 6. Experimental Results

The three-controller evaluation covers **10,000 common synthetic scenarios**. All three controllers were evaluated using the same scenario dataset.

### 6.1 Cooling Recommendations

| Metric | Baseline | Fuzzy | GA-tuned fuzzy |
|---|---:|---:|---:|
| Average cooling output | 62.23% | 70.72% | 47.60% |
| Minimum cooling output | 0% | 0% | 0% |
| Maximum cooling output | 90% | 90% | 72.09% |

The GA-tuned fuzzy controller produced the lowest average cooling recommendation in this evaluation. This result reflects the simulated objective and controller configuration, not verified reductions in actual energy consumption.

### 6.2 Comparison Between Controllers

| Comparison | Cooling outputs differ | Fan levels differ | Energy actions differ |
|---|---:|---:|---:|
| Baseline vs. fuzzy | 6,951 | 5,361 | 0 |
| Baseline vs. GA-tuned fuzzy | 9,907 | 4,080 | 0 |
| Fuzzy vs. GA-tuned fuzzy | 9,907 | 2,100 | 0 |

The `avoid_peak` action occurred in 2,975 scenarios for each controller. Energy-action outputs were identical across the three controllers, while cooling and fan recommendations differed in many scenarios.

These results show that the controller methods produce different recommendations for the same simulated conditions. They do not establish which controller would perform best in a real building.

### 6.3 Evaluation Evidence

The primary evaluation files are:

- `results/step7/three_controller_comparison.csv`
- `results/step7/evaluation_summary.csv`

The three-controller comparison file contains 10,000 scenario rows, excluding the header.

The figures in `results/figures/` provide visual comparisons of cooling recommendations and fan levels. The existing figures cover five scenarios and should be presented as illustrative examples rather than visualizations of all 10,000 scenarios.

### 6.4 Control-Demand Proxy and Environmental Analysis

To provide additional comparative evidence, cooling commands and fan settings were analysed across the same 10,000 test scenarios for all three controllers.

**Comparative control-demand indicators**

| Indicator | Baseline | Fuzzy | GA-tuned fuzzy |
|---|---:|---:|---:|
| Mean cooling command (%) | 62.23 | 70.72 | 47.60 |
| Mean fan-level ordinal index (0–3) | 2.074 | 2.584 | 2.373 |
| High-fan scenarios | 2,438 (24.38%) | 6,253 (62.53%) | 4,365 (43.65%) |
| Fan-off scenarios | 93 | 93 | 93 |
| Avoid-peak scenarios | 2,975 | 2,975 | 2,975 |

The GA-tuned fuzzy controller produced the lowest mean cooling command (47.60%). However, its mean fan-level ordinal index was higher than the baseline controller's index. The fuzzy controller also produced the highest proportion of high-fan scenarios.

The fan-level index assigns ordinal values of 0, 1, 2, and 3 to off, low, medium, and high settings respectively. It is a descriptive comparison of controller outputs, not a measurement of electrical power or energy consumption.

**Environmental conditions in the test dataset**

| Environmental range | Number of scenarios |
|---|---:|
| Temperature below 24°C | 2,264 |
| Temperature between 24°C and 30°C | 2,265 |
| Temperature above 30°C | 5,471 |
| Humidity below 40% | 2,458 |
| Humidity between 40% and 60% | 2,479 |
| Humidity above 60% | 5,063 |

These distributions describe the environmental conditions represented in the synthetic test dataset. They are not thermal-comfort classifications.

**Comfort and energy evaluation limitations**

A validated thermal-comfort score could not be calculated from the available dataset. Methods such as PMV/PPD require additional inputs, including mean radiant temperature, air speed, clothing insulation, and metabolic rate. These measurements were not available.

Similarly, actual energy consumption or energy savings in kWh could not be established because the project does not include HVAC power ratings, operating durations, equipment efficiency data, or a validated physical energy model.

Therefore, cooling commands and fan settings are reported only as control-demand proxies. The lower mean cooling command of the GA-tuned fuzzy controller should not be interpreted as proof of lower total energy consumption or improved thermal comfort.

Further evaluation using measured building data, validated thermal-comfort metrics, and a calibrated HVAC energy model is required before making real-world comfort or energy-saving claims.

## 7. Software Interface

The interactive dashboard is implemented using Streamlit in `app/app.py`. The current version is **Product V1** (Step 5, with the Step 6 testing fixes). It accepts temperature, humidity, occupancy, and tariff inputs, validates them, and presents recommendations from the existing controllers.

The interface does not re-implement any controller. `src/product_inference.py` validates the input and then calls the same baseline and fuzzy functions used in the experiments; the GA-tuned controller is the fuzzy controller run with the saved parameters in `results/step6/ga_best_params.json`. No controller is trained or re-optimised when a button is pressed.

Data flow: user input → input validation → existing controller → output checks → result display and CSV download.

### 7.1 Dashboard features

- Four tabs: Recommendation, Evaluation results (synthetic), Campus energy benchmark, and About & limitations.
- Selection of one controller, or "Compare all three controllers" on identical inputs.
- Cooling percentage, fan level and energy action for each controller, a side-by-side comparison table, a cooling-output chart and the difference from the baseline.
- A "What do these outputs mean?" explanation and an in-app consistency check that compares the interface output with a direct call to the controller.
- A CSV download containing the submitted inputs, the controller, its outputs and a limitation notice.
- A permanent "Simulation only" notice. The evaluation tab shows saved results from the 10,000 synthetic scenarios, and the Galgotias campus benchmark is shown separately as institutional context.

### 7.2 Input validation and error handling

Validation is performed in the inference layer (`validate_inputs`), not only in the interface, so invalid values cannot reach a controller.

| Field | Unit | Accepted values |
|---|---|---|
| Temperature | °C | 18 to 45 |
| Relative humidity | % | 20 to 100 |
| Occupancy | people | whole number, 0 to 100 |
| Electricity tariff | category | `low`, `medium`, `high` (selected from a dropdown; case and surrounding spaces are normalised) |

Blank or missing values, text, booleans, NaN, infinity, out-of-range numbers, non-integer occupancy and unknown tariffs are rejected. Every problem is reported together, with a message that names the field and its valid range. Invalid values are never replaced by defaults, no recommendation is produced, and any earlier result is removed from the screen. The outputs of the controllers are also checked (cooling within 0–100%, valid fan level and energy action) before display.

### 7.3 GA parameter and resource handling

The saved GA parameters are read once per server process and checked (all values finite and `18 < t1 < t2 < t3 < 45`). If the file is missing, unreadable, incomplete or invalid, the GA-tuned option shows an actionable error that names `results/step6/ga_best_params.json` and says to restore it; the application never silently substitutes the ordinary fuzzy controller. Baseline and Fuzzy remain usable, while "Compare all three controllers" shows the same error without partial results. A missing or unreadable evaluation or benchmark CSV produces an error confined to the affected tab. Error messages show repository-relative file names rather than local paths. These behaviours were tested in Step 6 (Section 8).

### 7.4 Running and deployment

To launch the application locally from the repository root, run:

```bash
python -m streamlit run app/app.py
```

Product V1 uses the project's pinned dependencies (`requirements-product-v1.txt` includes `requirements.txt`; Streamlit 1.50.0).

**Product V1 (deployed in Step 8):**

- **Live application:** https://sc01-intelligent-campus-climate-and-energy-controller-j5jq3e8d.streamlit.app/
- **Deployment branch:** `step-8-final-demo`
- **Entry point:** `app/app.py`
- **Dependencies:** `requirements.txt`

The team leader reported on 5 December 2026 that this link opens Product V1 with the "Simulation only" notice and that temperature 46 shows the out-of-range message with no recommendation. The authors of this report did not independently re-check it.

**Earlier dashboard:** a separate, earlier deployment (https://sc01-intelligent-campus-climate-and-energy-controller-bguednbl.streamlit.app/, branch `step-6-evaluation`) was reported as deployed and browser-tested on 12 October 2026. That branch does not contain Product V1 (commit `c06d85b`, on `step-5-product-v1`) or the Step 6 testing work (commit `0194a7e`, on `step-6-testing`), and its availability was not re-verified for this report.

## 8. Validation and Reproducibility

### 8.1 Scope of the Step 6 validation

Step 6 tested and validated the Product V1 application and the controllers it calls. The test plan, with the expected behaviour of every check, was written before testing (`docs/STEP-6.md`), and each check was then marked as passed or failed only after it had been executed. The work covers three layers: automated unit tests, scripted validation checks on Linux (with Playwright and Chrome used for the browser checks), and manual checks on the team leader's Mac. All of these tests use synthetic data and show how the software behaves in simulation; they do not measure the performance of a real building.

### 8.2 Test results

The counts below come from different kinds of check and are reported separately; they must not be added together. Three environments are distinguished: Linux with Python 3.11.18, Linux with Python 3.13.18, and the team Mac with Python 3.9.6.

| Check | Environment | Result |
|---|---|---|
| Automated unit-test suite (`python -m unittest discover -s src -p "test_*.py" -v`): 95 tests = 11 Step 4 + 39 inference-layer + 12 interface + 28 fuzzy rule-coverage + 5 resource-message tests | Linux, Python 3.11.18 | 95/95 passed |
| Same suite | Linux, Python 3.13.18 | 95/95 passed |
| Same suite | Team Mac, Python 3.9.6 | 95/95 passed |
| Fuzzy rule-coverage tests (included in the 95) | Linux and Mac | 28/28 passed |
| Total scripted validation checks (72 planned rows: launch, normal use, reference comparison, boundaries, invalid inputs, resource failures, automated runs, rule coverage) | Linux; scripted validation checks, with Playwright and Chrome used for browser checks | 72/72 passed; 3 rows passed only after fixes (Section 8.5) |
| Subset of the 72: scripted browser rows (launch, normal, boundary and invalid input) | Linux; Playwright and Chrome | 34/34 passed |
| Subset of the 72: resource-failure and recovery rows | Linux; Playwright and Chrome, on temporary project copies | 8/8 passed after fixes (5/8 before the fixes) |
| Manual checks M01–M07 (environment, unit suite, consistency and rule coverage, normal comparison with CSV download, temperature boundary, invalid inputs, missing-GA-file recovery) | Team Mac | 7/7 passed |
| Interface layer vs. direct controller calls (15 inputs × 3 controllers) | Linux and Mac | 45/45 matched |
| Interface layer vs. saved Step 7 results (10,000 scenarios × 3 controllers) | Linux Python 3.11.18 and Team Mac Python 3.9.6 | 30,000/30,000 matched exactly |
| Same comparison, recorded in the Product V1 evidence (`docs/STEP-5.md`) | Linux Python 3.13.18 | 29,999 matched exactly; 1 cooling value (scenario SC07972) differs by 0.01; 0 fan-level or energy-action mismatches |
| Downloaded CSV rows vs. independent reference (10 files, direct controller calls) | Linux; Mac for the normal case | 30/30 rows matched; Mac 3/3 |

The 28 rule-coverage tests are included in the 95 unit tests. The 34 browser rows and the 8 resource rows are subsets of the 72 scripted validation checks, so they are not additional checks and are not added to the 72. The comparison with the saved Step 7 results requires identical fan levels and energy actions and cooling values within 0.01 percentage points. On Python 3.9.6 and 3.11.18 all 30,000 comparisons matched exactly. On Python 3.12 and later, one cooling value (scenario SC07972: 85.62 instead of 85.63) differs by 0.01 because Python 3.12 changed how floating-point numbers are summed; this was observed on Python 3.13.18 and is documented in `docs/STEP-5.md`. The controller code was not changed.

### 8.3 Input-validation and recovery coverage

The tests covered:

- **Valid scenarios** for each controller, including a normal case, a hot and humid crowded room on a high tariff, an empty room and a cool lightly used room.
- **CSV download validation**: the downloaded file has the documented file name and header, one row per controller, values equal to those on screen, and the limitation notice; every downloaded row (30 rows in 10 files on Linux, 3 rows on the Mac) matched an independent reference produced by calling the existing controllers directly.
- **Boundary values**, tested separately: temperature 18 and 45 °C, humidity 20 and 100%, occupancy 0 and 100, and just-outside values such as 17.99 and 45.01 °C.
- **Missing and blank inputs**, **malformed text** (for example `abc`), **non-finite values** (NaN and infinity) and **out-of-range values**, with a field-specific message and no recommendation.
- **Non-integer occupancy** (20.5) and **several simultaneous errors**, which are all reported together.
- **Invalid tariff values**, tested at the inference layer because the tariff is a dropdown in the interface.
- **Prevention of recommendations for invalid input**: invalid values never reach a controller and no result or CSV button is shown.
- **Stale-result clearing**: a valid result is removed from the screen when a later submission is invalid.
- **Recovery**: correcting the input afterwards produces the normal recommendation.

### 8.4 Fuzzy rule coverage and limits

Without changing the controller, the rule-coverage tests read the strength of each of the 11 rules from the running controller. Each rule has a hand-calculated witness input that fires it with the expected strength, and across the 9,907 occupied scenarios of the 10,000-scenario dataset, all 11 fuzzy rules were activated at least once (a rule is activated when its strength is above zero; the 93 empty rooms bypass the rules). The least-activated rule fired in 407 of those scenarios. All 11 rules were also activated at least once under the saved GA parameters, over a grid of 8,700 points covering the valid input range. The tests also cover the exact membership breakpoints, the fan thresholds at 30% and 70% cooling, the humidity rule at 80%, the empty-room rule, the output range (cooling within 0–100%, valid fan levels) and the validation of the temperature parameters. The tests were shown to fail when the controller was deliberately broken in a throwaway copy.

Two limits were identified. The zero-strength fallback is reached only when the temperature equals the first temperature breakpoint exactly (24.0 °C with the default parameters, 27.0 °C with the GA parameters), and its alternative branch is unreachable for valid inputs. In addition, the ten hand-made coverage scenarios in `data/test/scenario_coverage.csv` exercise only 5 of the 11 rules, so rule coverage rests on the dedicated tests, not on those scenarios.

### 8.5 Resource-failure testing and fixes

Missing and damaged resources were tested on temporary copies of the project, so the real repository files were not changed. The cases were a missing GA parameter file (with the GA, Compare and Baseline/Fuzzy options), recovery after restoring it without restarting the application, a corrupt (invalid JSON) GA file and recovery, a missing Step 7 evaluation file, and a missing campus benchmark file. In each case the application showed an error instead of a traceback, Baseline and Fuzzy stayed usable, and the Recommendation tab was unaffected by a missing evaluation or benchmark file.

The first run found two defects, which were fixed and retested:

1. A corrupt GA file produced an error with raw exception text and no instruction. The message now names the file and says to restore it.
2. A missing evaluation or benchmark CSV showed the full local file path in the error. The messages now name the repository-relative file or folder.

Both changes affected message text only (in `src/product_inference.py` and `app/app.py`). Regression tests that fail on the original code and pass on the fixed code were added, and the whole validation was re-run afterwards. The resource rows went from 5/8 passed to 8/8, and no other result changed. One limitation was also recorded: the GA parameters are cached for the life of a server process, so the application should be restarted after changing resource files.

### 8.6 Evidence retained

The initial failures, the corrective fixes and the successful retests are all kept, not overwritten: the logs and screenshots from before the fixes (`*_BEFORE_FIX.*`), the regression-test record and the deliberate-fault check are in `docs/evidence/step6/`, together with the terminal captures, the scripted-browser and resource logs, the downloaded CSV files and the Mac records in `docs/evidence/step6/mac/`. The Mac manual checks M04–M07 are the operator's written observations, not screenshots. The full plan, results, failures and known limits are in `docs/STEP-6.md`, and the Product V1 evidence is in `docs/STEP-5.md` and `docs/evidence/step5/`.

### 8.7 Earlier validation evidence

The earlier Step 4 suite `src/test_step4_requirements.py` (11 tests) is retained as historical evidence and is part of the current 95-test suite, which supersedes it as the latest automated record. Other earlier evidence includes valid and intentionally invalid input fixtures, the data-quality report, the data-inspection notebook, saved GA parameters and fitness history, and the three-controller evaluation CSV files. The Step 4 file `results/step4/scenario_coverage_results.csv` was generated by an earlier version of the fuzzy controller: 5 of its 10 rows no longer match the current controller, so it is not used as current evidence. The current outputs are in `results/step6_testing/scenario_coverage_current.csv`.

### 8.8 Reproducibility

The data generator uses seed 42, the dependencies are pinned, and the reference results are produced by calling the existing controllers directly. The main commands, run from the repository root, are:

```bash
python -m unittest discover -s src -p "test_*.py" -v
python src/check_product_consistency.py
python src/make_step6_reference.py
python src/compare_step6_predictions.py --reference results/step6_testing/reference_predictions.csv docs/evidence/step6/downloads/*.csv
```

### 8.9 What the validation shows

The 10,000-scenario comparison of the three controllers uses synthetic scenarios, and the tests above check the correctness, input handling and failure handling of the software. They show simulated controller behaviour. They do not show measured electricity savings, a reduction in kWh, validated thermal comfort or real building performance, and they are not tests of any physical HVAC equipment. Re-run the relevant checks if the source code, configuration or dependencies change.

## 9. Limitations and Future Work

The project has several limitations:

1. The input scenarios and cooling-demand target are synthetic.
2. No measured electricity consumption or live HVAC sensor data is used.
3. The GA optimizes a heuristic objective rather than a validated physical energy model.
4. Lower cooling recommendations alone do not prove energy savings or acceptable thermal comfort.
5. Evaluation results depend on the implemented controller logic, generated scenarios, and selected objective.
6. Real-world deployment would require validation against building data, safety constraints, and suitable comfort and energy metrics.
7. The Galgotias campus benchmark gives institutional context only. It is not evidence that any controller reduced energy use.
8. Differences in cooling commands and fan settings show differences in simulated controller behaviour, not real-world performance. The application is a recommendation tool and does not operate HVAC equipment.
9. The Step 6 tests check software correctness, input handling and failure handling on synthetic data. They do not measure energy, cost or comfort.
10. The Linux browser checks are scripted (Playwright and Chrome). The Mac browser checks were performed by hand and are recorded as written observations, not screenshots.
11. The saved GA parameters are read once per server process, so the application must be restarted after resource files are changed. "Compare all three controllers" fails as a whole, without partial results, when the GA file is missing or invalid.
12. The `save` energy action is defined in the schema but is not produced by any controller, and the batch validator (`src/validate_data.py`) accepts humidity from 0 to 100% while Product V1 enforces 20 to 100%.
13. Product V1 is deployed from the branch `step-8-final-demo`; its availability was reported by the team leader on 5 December 2026 and not independently re-checked. The older public link runs the earlier dashboard from `step-6-evaluation`, which does not contain Product V1 or the Step 6 work.

Future work could include collecting measured building data, validating the controller against established comfort standards, developing a physical energy-consumption model, expanding stress testing, and conducting systematic user evaluation.

## 10. Conclusion

The Intelligent Campus Climate and Energy Controller combines synthetic-data preparation, input validation, a rule-based baseline, fuzzy-controller recommendations, GA-based parameter tuning, comparative evaluation, and a Streamlit dashboard (Product V1) that was tested and validated in Step 6.

The evaluation of 10,000 common scenarios shows that the three approaches can produce different cooling and fan recommendations. The GA-tuned fuzzy controller produced the lowest average cooling recommendation in the recorded simulation, while all three controllers produced identical energy-action outputs.

The Step 6 testing showed that the dashboard validates its inputs, matches the existing controllers (45/45 direct comparisons and 30,000/30,000 saved-result comparisons), activates all 11 fuzzy rules at least once, and handles missing or corrupt resource files with actionable errors; the two defects found during testing were fixed and retested, and the failure and retest records are retained.

These findings demonstrate differences in simulated controller behaviour. Further validation using measured building data is necessary before drawing conclusions about actual energy efficiency, operating costs, or thermal comfort.

## 11. Repository Evidence

**Project documents and data**

- Project requirements: `docs/STEP-1.md`
- Baseline pseudocode: `docs/baseline-pseudocode.md`
- Product V1 sketch: `docs/product-v1-sketch.png`
- Data documentation: `data/README.md`
- Data-quality report: `data/reports/data_quality_report.md`
- Data-inspection notebook: `notebooks/01_data_inspection.ipynb`

**Controller and evaluation results**

- Baseline results: `results/step3/baseline_results.csv`
- Fuzzy-controller results: `results/step4/fuzzy_results.csv`
- Controller comparison: `results/step5/controller_comparison.csv`
- GA outputs: `results/step6/`
- Three-controller evaluation: `results/step7/`
- Visualizations: `results/figures/`
- Historical scenario-coverage results (Step 4, generated by an earlier version of the fuzzy controller and not used as current evidence): `results/step4/scenario_coverage_results.csv`

**Product V1 (Step 5)**

- Interactive application: `app/app.py`
- Inference and validation layer: `src/product_inference.py`
- Product V1 report: `docs/STEP-5.md`
- Product V1 evidence (screenshots, browser log, downloaded CSV, terminal captures): `docs/evidence/step5/`
- Interface-consistency results: `results/product_v1/` (produced by `src/check_product_consistency.py`)
- Dependencies: `requirements.txt` and `requirements-product-v1.txt`

**Testing and validation (Step 6)**

- Step 6 test plan, results, failures, fixes and limits: `docs/STEP-6.md`
- Step 6 evidence, including the retained before-fix logs and screenshots, the downloaded CSV files, and the Mac records in `mac/`: `docs/evidence/step6/`
- Step 6 reference cases: `data/test/step6_cases.csv`
- Step 6 results (reference predictions, current scenario-coverage results, comparison with the stale Step 4 file, rule coverage per scenario): `results/step6_testing/`
- Unit-test suite (95 tests):
  - `src/test_step4_requirements.py` (11 tests, historical Step 4 suite)
  - `src/test_product_v1.py` (39 tests, inference layer)
  - `src/test_product_v1_app.py` (12 tests, Streamlit interface)
  - `src/test_fuzzy_rule_coverage.py` (28 tests, fuzzy rules, fallback and limits)
  - `src/test_step6_resource_messages.py` (5 tests, resource-error messages)
- Reference generation and comparison: `src/make_step6_reference.py` and `src/compare_step6_predictions.py`
- Scenario coverage with the current controller: `src/run_step6_scenario_coverage.py`
- Scripted checks of the running application (Playwright and Chrome): `src/run_step6_browser_checks.py` and `src/run_step6_resource_tests.py`

**Final documentation (Step 7)**

- Step 7 milestone record: `docs/STEP-7.md`
- Presentation (8 slides): `presentation/project_presentation.pptx` and `presentation/project_presentation.pdf`
- Fresh-environment check on Linux (new virtual environment, Python 3.11.18): `docs/evidence/step7/fresh_check_linux.txt`
- Quick-start run instructions: the "Quick Start for Reviewers" section of `README.md`

## 12. Team Member Contributions

The project was completed under the leadership and primary implementation responsibility of the team leader. The responsibilities and contributions of each team member are documented below.

| Team Member | Role and Contribution |
|---|---|
| **Vansh Sharma (Team Leader)** | Led and independently carried out the major project activities, including project planning, data preprocessing, development of the baseline and fuzzy controllers, genetic algorithm optimization, comparative evaluation, testing, result analysis, documentation, and final submission. |
| **Manshi Tiwari** | Assigned team member. No direct technical implementation or documentation contribution was recorded during the project development period. |
| **Lakshya Sharma** | Assigned team member. No direct technical implementation or documentation contribution was recorded during the project development period. |
| **Akash Dubey** | Assigned team member. No direct technical implementation or documentation contribution was recorded during the project development period. |

**Contribution Statement:** The project implementation, technical development, testing, evaluation, and final documentation were primarily completed independently by the team leader. The contribution details above represent the actual participation recorded during the project.

**Explanation responsibilities (stated by the team leader on 5 December 2026):** These are the responsibilities the team leader gave for explaining the project in the demonstration and viva. They are responsibilities for understanding and explaining the project. They are not records of implementation or documentation work, and none has been independently evidenced. They do not change the contribution record above. Where the table says "not provided", no statement was given.

| Member | Stated responsibilities |
| --- | --- |
| Vansh Sharma | Overall project development and implementation; implementation of the three controllers; integration of the genetic algorithm and fuzzy logic; overall project documentation. AI assistance is disclosed separately. |
| Manshi Tiwari | _not provided_ |
| Lakshya Sharma | Understanding the project inputs and outputs; working with the simulation scenarios and data; comparing the results of the three controllers; explaining the cooling percentage and fan-level results. |
| Akash Dubey | Understanding the Streamlit dashboard; explaining the application features; understanding input validation and CSV export. |

**AI Assistance Disclosure:** Claude, an AI assistant developed by Anthropic, was used under the team leader's direction for the Product V1 work (Step 5) and the Step 6 testing work. It assisted with implementing and documenting Product V1, preparing the Step 6 test plan, test scripts and unit tests, running the scripted Linux and browser checks, and drafting the Step 6 documentation and the final report and presentation updates. The Mac checks recorded in `docs/STEP-6.md` (M01–M07) were run by the team leader. Project decisions, review of the code and results, and verification of the recorded evidence remained under the team leader's direction. This disclosure covers only the work listed here; it is not a contribution by any team member and does not change the individual contributions in the table above, and where those contributions describe work carried out independently by the team leader, that means without contributions from other team members, not without the AI assistance disclosed here.
