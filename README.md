# Intelligent Campus Climate and Energy Controller

## Quick Start for Reviewers

**Review branch:** `step-7-final-documentation`. Its code is unchanged from `step-6-testing` (commit `19e5d2c`); it adds the Step 7 documents and presentation only.

**Environment:** tested with Python 3.11.18 (Linux, new virtual environment). The unit tests also passed on Python 3.13.18 (Linux) and Python 3.9.6 (Mac). Dependencies are pinned in `requirements.txt` and included by `requirements-product-v1.txt`: Streamlit 1.50.0, pandas 2.3.3, NumPy 2.0.2 and Matplotlib 3.9.4.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-product-v1.txt
python -m pip check
python -m streamlit run app/app.py
```

Open http://localhost:8501.

**First action and expected result:** the form opens with the example room (temperature 25 °C, humidity 55 %, occupancy 50 people, tariff medium). Choose **Compare all three controllers** and press **Compare Controllers**. Expected: Baseline 50.00 % cooling / medium fan / normal; Fuzzy 55.00 % / medium / normal; GA-optimised Fuzzy 31.41 % / medium / normal. The "Simulation only" notice is shown. **Invalid example:** enter temperature 46; the app shows "Temperature: 46 °C is outside the valid range 18-45 °C." and no recommendation.

**Run the tests:**

```bash
python -m unittest discover -s src -p "test_*.py" -v
python src/check_product_consistency.py
```

The first command runs 95 tests. The second rewrites the files in `results/product_v1/`; run it in a temporary copy of the repository if you want to keep the saved evidence unchanged.

**Evidence and documents:**

| What | Where |
|---|---|
| Final report | `report/final_report.md` (and `report/final_report.pdf`) |
| Presentation (8 slides) | `presentation/project_presentation.pptx` and `.pdf` |
| Step 7 record | `docs/STEP-7.md` |
| Fresh-environment check (Linux) | `docs/evidence/step7/fresh_check_linux.txt` |
| Step 6 test plan, results and failures | `docs/STEP-6.md`, `docs/evidence/step6/` |

This is a synthetic simulation and recommendation tool. It is not connected to real HVAC equipment, and no energy savings or comfort improvement have been measured. Product V1 is deployed publicly from the branch `step-8-final-demo` (link in section 13). The older public Streamlit link still runs the earlier dashboard from `step-6-evaluation`.

## 1. Project Overview

The Intelligent Campus Climate and Energy Controller is a Soft Computing project that simulates climate-control decisions for campus rooms using temperature, humidity, occupancy, and electricity-tariff information.

The project implements and compares three approaches:

1. **Rule-based baseline controller** — uses fixed thresholds and deterministic rules.
2. **Fuzzy-logic controller** — uses fuzzy membership functions and weighted fuzzy-rule inference to determine cooling output.
3. **GA-tuned fuzzy controller** — uses a genetic algorithm to optimize fuzzy-controller parameters against a documented synthetic design objective.

The repository also contains synthetic data-generation and validation tools, controller comparison and evaluation scripts, visualizations, and a Streamlit dashboard.

**Data limitation:** The scenarios are synthetic. They are not real campus HVAC measurements. Cooling outputs and fitness scores are simulation results, not verified energy savings or measured comfort outcomes.

## 2. Project Objectives

- Generate reproducible climate and occupancy scenarios.
- Validate input data before controller execution.
- Implement a deterministic baseline controller.
- Implement fuzzy inference for cooling decisions.
- Tune fuzzy-controller parameters with a genetic algorithm.
- Compare the three controllers on consistent scenarios.
- Evaluate differences in cooling outputs, fan levels, and tariff actions.
- Provide visualizations and an interactive dashboard.
- Document limitations and preserve reproducible results.

## 3. Input Data Specification

Each scenario contains the following fields:

| Field | Description | Expected range or values |
|---|---|---|
| `scenario_id` | Unique scenario identifier | Non-empty and unique |
| `temperature_c` | Room temperature in Celsius | 18–45 |
| `humidity_pct` | Relative humidity percentage | 0–100 |
| `occupancy_count` | Number of occupants | Integer from 0–100 |
| `tariff_level` | Electricity tariff category | `low`, `medium`, `high` |

The temperature and humidity ranges define the simulation input domain. They do not imply that the generated scenarios are measurements from real rooms.

## 4. Dataset Generation and Preparation

The scenario generator is located at:

`src/generate_scenarios.py`

The data-preparation script is:

`src/prepare_data.py`

The input validator is:

`src/validate_data.py`

The project generates 10,000 reproducible synthetic scenarios using a fixed random seed. Raw and processed datasets are stored separately.

Expected data locations:

- `data/raw/generated_scenarios.csv`
- `data/processed/cleaned_input.csv`
- `data/sample_input.csv`
- `data/test/`
- `data/reports/data_quality_report.md`

The generated dataset is intended for development and simulation. The cleaning and validation workflow checks schema requirements, numeric fields, valid ranges, tariff categories, missing values, and duplicate identifiers.

Run the data pipeline from the repository root:

```bash
python3 src/generate_scenarios.py
python3 src/prepare_data.py
python3 src/validate_data.py data/processed/cleaned_input.csv
```

To validate the sample dataset:

```bash
python3 src/validate_data.py data/sample_input.csv
```

## 5. Data Inspection Notebook

The notebook is located at:

`notebooks/01_data_inspection.ipynb`

It supports inspection of the processed dataset, including:

- Dataset shape and column types.
- Sample records.
- Missing-value checks.
- Duplicate-identifier checks.
- Descriptive statistics and value ranges.
- Tariff-category counts.
- Assertions for expected dataset properties.

Open the notebook in Jupyter and execute its cells to review the saved analysis and outputs.

## 6. Baseline Controller

The deterministic baseline implementation is located at:

`src/baseline_controller.py`

The baseline applies fixed rules to temperature and occupancy, adjusts the fan level according to humidity, and uses the tariff category to select an energy action.

The baseline is included as a reference against which the fuzzy and GA-tuned controllers can be compared.

The main baseline results are stored at:

`results/step3/baseline_results.csv`

## 7. Fuzzy-Logic Controller

The fuzzy controller is implemented in:

`src/fuzzy_controller.py`

It uses fuzzy membership values for temperature, humidity, and occupancy. Rule firing strengths are combined to calculate a weighted cooling output.

The controller returns:

- `cooling_pct`
- `fan_level`
- `energy_action`

The implementation retains the `fuzzy_controller(row, params=None)` interface so other project scripts can supply scenario rows and, where appropriate, tuned parameters.

An unoccupied room receives zero cooling and an `off` fan setting. Tariff-based actions are selected separately from the cooling inference.

Run the fuzzy controller:

```bash
python3 src/fuzzy_controller.py
```

The output is saved to:

`results/step4/fuzzy_results.csv`

## 8. Genetic-Algorithm Tuning

The genetic-algorithm optimizer is implemented in:

`src/ga_tune_fuzzy.py`

It tunes six parameters used by the fuzzy controller:

- Three temperature membership thresholds.
- Three cooling-output parameters.

The implementation uses a fixed random seed, a population of 24 candidates, and 20 generations. It includes tournament selection, crossover, mutation, and elitism.

### Fitness objective

The optimizer uses a synthetic cooling-demand heuristic as a reference target. Its fitness combines:

1. Root mean squared error between the controller output and the synthetic target.
2. A small penalty for cooling output in high-tariff scenarios.

This objective is a design assumption for simulation. It is not a validated thermal-comfort model and does not measure actual HVAC electricity consumption.

A lower fitness score indicates a better fit to this particular synthetic objective; it does not by itself demonstrate that a controller is safer, more comfortable, or more energy-efficient in a real building.

Run the optimizer:

```bash
python3 src/ga_tune_fuzzy.py
```

Generated outputs:

- `results/step6/ga_best_params.json` — best parameters, configuration, seed, and fitness definition.
- `results/step6/ga_fitness_history.csv` — fitness statistics for each generation.
- `results/step6/ga_fuzzy_results.csv` — GA-tuned controller outputs.

## 9. Three-Controller Comparison

The comparison script is:

`src/compare_controllers.py`

It evaluates the following approaches on the same sample scenarios:

- Rule-based baseline.
- Fuzzy-logic controller.
- GA-tuned fuzzy controller.

Run the comparison after running the GA optimizer:

```bash
python3 src/compare_controllers.py
```

The output is saved to:

`results/step7/three_controller_comparison.csv`

The comparison file includes each controller's cooling output, fan level, and energy action for each scenario.

## 10. Controller Evaluation

The evaluation script is:

`src/evaluate_controllers.py`

Run it after generating the three-controller comparison:

```bash
python3 src/evaluate_controllers.py
```

The summary is saved to:

`results/step7/evaluation_summary.csv`

The evaluation reports:

- Number of scenarios compared.
- Average, minimum, and maximum cooling outputs.
- Fan-level distributions.
- Number of high-tariff `avoid_peak` actions.
- Cooling-output differences between controller pairs.
- Fan-level differences between controller pairs.
- Energy-action differences between controller pairs.

These metrics describe simulated controller behavior. They do not establish actual energy savings or equivalent indoor comfort.

## 11. Scenario Coverage and Invalid Inputs

Test scenarios are stored under:

`data/test/`

The test fixtures include normal, boundary, stress, and invalid input examples. They are intended to exercise input validation and controller behavior across a range of conditions.

Run the scenario-coverage script if it is present in the repository:

```bash
python3 src/run_scenario_coverage.py
```

Validate an input file using:

```bash
python3 src/validate_data.py data/sample_input.csv
```

Invalid data should be rejected rather than silently accepted as a valid scenario. Review the generated test outputs and error messages when extending the input domain or changing validation rules.

## 12. Visualizations

Comparison visualizations are generated by:

`src/generate_visuals.py`

Run:

```bash
python3 src/generate_visuals.py
```

The current visualization outputs include:

- `results/figures/cooling_comparison.png`
- `results/figures/fan_level_comparison.png`

Regenerate the visualizations after updating the relevant controller results. Confirm that the charts represent the current data and accurately identify which controllers are being compared.

## 13. Streamlit Dashboard

The interactive application is located at:

`app/app.py`

Start the dashboard from the repository root:

```bash
streamlit run app/app.py
```

The dashboard provides interactive scenario inputs, including temperature, humidity, occupancy, and tariff level, and displays controller recommendations.

On the branches `step-5-product-v1` and `step-6-testing`, `app/app.py` is the **Product V1** dashboard, which adds validated inputs, a comparison of all three controllers, a consistency check and CSV download. It is described in section 22 and tested in section 23. The version on branch `step-6-evaluation` is the earlier dashboard.

### Public Deployment

**Product V1 (Step 8).** Deployed on Streamlit Community Cloud from the branch `step-8-final-demo`.

- **Live app (Product V1):** https://sc01-intelligent-campus-climate-and-energy-controller-j5jq3e8d.streamlit.app/
- **Deployment branch:** `step-8-final-demo`
- **Entry-point file:** `app/app.py`
- **Dependencies:** Installed from the repository's `requirements.txt` (Streamlit 1.50.0).

The team leader reported on 5 December 2026 that this link opens Product V1 with the "Simulation only" notice, and that temperature 46 gives the out-of-range message and no recommendation. This was not independently re-checked by the authors of this README. Streamlit can put an unused app to sleep, so the first visit may show a wake-up button; open the link before any presentation.

**Earlier dashboard (not Product V1).** The earlier dashboard (branch `step-6-evaluation`) is deployed separately and was opened and tested through its public URL on 12 October 2026. That check was not repeated.

- **Earlier app:** https://sc01-intelligent-campus-climate-and-energy-controller-bguednbl.streamlit.app/
- **Deployment branch:** `step-6-evaluation`

`step-6-evaluation` does not contain Product V1 (commit `c06d85b`, branch `step-5-product-v1`) or the Step 6 testing work (commit `0194a7e`, branch `step-6-testing`). Use the Product V1 link above for the demonstration. Product V1 was also demonstrated locally (section 22).

The dashboard is a simulation interface. It is not connected to physical HVAC equipment and does not directly control a real building.

## 14. Environment Setup

Use a supported Python 3 environment. Run the following commands from the repository root.

Create and activate a virtual environment on macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the declared dependencies:

```bash
python3 -m pip install -r requirements.txt
```

If a required package is missing, update `requirements.txt` to include the dependency actually used by the implementation, then reinstall and verify the environment.

## 15. Recommended Execution Order

Run the project workflow in this order:

```bash
python3 src/generate_scenarios.py
python3 src/prepare_data.py
python3 src/validate_data.py data/processed/cleaned_input.csv
python3 src/fuzzy_controller.py
python3 src/ga_tune_fuzzy.py
python3 src/compare_controllers.py
python3 src/evaluate_controllers.py
python3 src/generate_visuals.py
```

The dashboard can be started separately:

```bash
streamlit run app/app.py
```

Run commands from the repository root. The comparison and evaluation scripts depend on the outputs produced by earlier stages.

## 16. Repository Structure

The principal project files are organized as follows:

```text
SC01-Intelligent-Campus-Climate-and-Energy-Controller/
├── app/
│   └── app.py
├── data/
│   ├── raw/
│   ├── processed/
│   ├── test/
│   ├── reports/
│   └── sample_input.csv
├── docs/
├── notebooks/
│   └── 01_data_inspection.ipynb
├── results/
│   ├── figures/
│   ├── step3/
│   ├── step4/
│   ├── step5/
│   ├── step6/
│   └── step7/
├── src/
│   ├── baseline_controller.py
│   ├── compare_controllers.py
│   ├── evaluate_controllers.py
│   ├── fuzzy_controller.py
│   ├── ga_tune_fuzzy.py
│   ├── generate_scenarios.py
│   ├── generate_visuals.py
│   ├── prepare_data.py
│   ├── run_scenario_coverage.py
│   └── validate_data.py
├── requirements.txt
└── README.md
```

The exact files present may vary as the project evolves. Generated outputs should be retained when required by the submission rubric and should be reproducible from their source scripts.

## 17. Current Implementation Status

Implemented in the repository:

- Project inputs and output schema.
- Synthetic scenario generation and data preparation.
- Input-data validation and data-quality reporting.
- Deterministic baseline controller.
- Fuzzy-inference controller.
- Genetic-algorithm parameter tuning.
- Three-controller comparison.
- Comparative evaluation metrics.
- Scenario-coverage artifacts.
- Visualization generation.
- Streamlit dashboard (earlier version, deployed from `step-6-evaluation`).
- Product V1: validated Streamlit dashboard and inference layer (section 22; branch `step-5-product-v1`, included in `step-6-testing`). It has been run locally; no public deployment of Product V1 is recorded.
- Step 6 testing and validation of Product V1: 95 unit tests, scripted Linux checks, manual Mac checks and failure/retest records (section 23; branch `step-6-testing`).

The implementation status above describes repository components. It does not mean every academic requirement has been verified or every submission deliverable has been completed.

## 18. Final Submission Checklist

The following items have been completed based on the repository artifacts and checks performed during development:

- [x] Data pipeline and input validation implemented and checked.
- [x] Baseline controller and fuzzy-controller workflow implemented.
- [x] Genetic-algorithm tuning, fitness-history repeatability, and saved best parameters reviewed.
- [x] Three-controller comparison and evaluation artifacts generated and reviewed.
- [x] Boundary and input-validation checks performed; relevant automated tests passed.
- [x] Product V1 sketch and Streamlit dashboard artifacts included in the repository.
- [x] Earlier dashboard (branch `step-6-evaluation`) deployed publicly and browser-tested on 12 October 2026; not re-verified for this update.
- [x] Product V1 implemented, validated and tested (Steps 5 and 6) on branch `step-6-testing`.
- [x] Product V1 deployed publicly from branch `step-8-final-demo` and reported working by the team leader on 5 December 2026 (not independently re-checked).
- [x] Final report, presentation, and dashboard evidence committed and pushed.

Before final submission, confirm the following requirements with the official SC01 roadmap and faculty instructions:

- [ ] Confirm whether additional Product V1 demonstration evidence is required.
- [ ] Decide whether Product V1 must be deployed publicly; the repository has no evidence that it is.
- [x] Step 6 updates to the final report, presentation and README committed and pushed (commit `19e5d2c`, branch `step-6-testing`).
- [ ] Confirm whether a demonstration video, viva materials, or any other deliverable is explicitly required.
- [ ] Check that the final submission follows the prescribed naming, format, and submission procedure.

Do not claim real-world energy savings or HVAC suitability: the project uses synthetic scenarios and a heuristic optimization objective.

## 19. Limitations

- Scenario data is synthetic rather than collected from real buildings.
- The cooling-demand reference used for GA optimization is heuristic.
- Fitness scores are not measurements of real energy consumption.
- Lower cooling commands do not automatically mean lower energy use or acceptable comfort.
- The controller has not been established as suitable for direct control of real HVAC equipment.
- Further validation with real data, a defensible comfort model, and measured energy outcomes would be required for real-world performance claims.

## 20. Project Summary

This project demonstrates a reproducible simulation workflow for comparing rule-based, fuzzy-inference, and genetic-algorithm-tuned fuzzy controllers. It includes data preparation, validation, optimization, comparison, evaluation, and an interactive interface.

The results should be interpreted within the limits of the synthetic dataset and stated optimization objective. Final project completion depends on verification of the official roadmap, testing requirements, and submission evidence.

## 21. Real-World Campus Energy Benchmark

To provide institutional energy context for the project, a separate campus-level energy benchmark from Galgotias University has been included.

### Data coverage

The benchmark covers three academic years:

| Academic year | Electricity consumed (kWh) | Renewable capacity (kWp) | Renewable generation (kWh) | Built-up area (sq. ft.) |
|---|---:|---:|---:|---:|
| 2022-23 | 5,464,721 | 40 | 46,481 | 741,668 |
| 2023-24 | 6,196,605 | 60 | 75,055 | 741,668 |
| 2024-25 | 6,929,172 | 200 | 205,052 | 1,091,668 |

### Observations

- Total electricity consumption increased by approximately 26.8% between 2022-23 and 2024-25.
- Renewable energy generation increased by approximately 341.1% over the same period.
- Renewable generation as a percentage of electricity consumption increased from 0.851% to 2.959%.
- Electricity consumption per square foot decreased from 7.368 to 6.347 kWh.

### Dataset location

`data/external/galgotias/campus_energy_benchmark.csv`

Supporting documentation:

`data/external/galgotias/README.md`

### Primary source

Galgotias University, NIRF 2026 submission:

https://www.galgotiasuniversity.edu.in/public/uploads/media/hPCbMYYPBCpGctNFiHjaDSfa0wPYd5Vbh3ihvSc6.pdf

### Scope and limitations

- The benchmark represents institution-wide energy consumption and renewable generation.
- It does not provide classroom-level or HVAC-specific electricity measurements.
- It is used as real-world institutional context, not as direct input to the synthetic controller experiments.
- It does not establish actual energy savings or validate SC01 controller performance.
- The three-controller comparison continues to use the project's 10,000 synthetic scenarios.

The real-world benchmark and simulated controller evaluation are maintained as separate evidence sources to preserve transparency and reproducibility.

## 22. Product V1 (Step 5)

Product V1 turns the dashboard into a validated, tested input-to-output application. Full report with test evidence: docs/STEP-5.md. Development branch: step-5-product-v1.

**Keep these three things separate:**

| Evidence | What it is |
|---|---|
| Synthetic controller evaluation | Saved results of the 10,000 generated scenarios (`results/step7/`). Historical; not produced by the interface. |
| Interactive recommendations | What a user gets from the app for one entered room scenario. Simulated; not an HVAC command. |
| Galgotias campus energy benchmark | External, institution-wide context (`data/external/galgotias/`). Not a controller input and not a validation of the controllers. |

### Features

- Room input form with units and valid ranges beside each field.
- Choice of Baseline, Fuzzy or GA-optimised Fuzzy, or comparison of all three on identical inputs.
- Validation in the inference layer (`src/product_inference.py`): blank, text, NaN, infinity, out-of-range, non-integer occupancy and unknown tariff are rejected with field-specific messages; invalid values are never replaced by defaults.
- Results use the existing controllers and the saved GA parameters (`results/step6/ga_best_params.json`); nothing is trained or re-optimised in the app.
- Live "interface vs direct controller call" consistency check, and CSV download of the submitted inputs, outputs and limitation notice.
- Separate tabs for the saved evaluation results, the campus benchmark, and limitations.

### Inputs and outputs

| Input | Unit | Valid values |
|---|---|---|
| Temperature | °C | 18-45 |
| Relative humidity | % | 20-100 |
| Occupancy | people (whole number) | 0-100 |
| Electricity tariff | category | low, medium, high |

| Output | Values |
|---|---|
| Cooling recommendation | 0-100 % (simulated control demand, not measured consumption) |
| Fan level | off, low, medium, high |
| Energy action | normal, avoid_peak (`save` is defined but never produced) |

### Setup and launch

Run from the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-product-v1.txt
python -m streamlit run app/app.py
```

Open http://localhost:8501 and stop the app with `Ctrl+C`. Tested with Python 3.11.18 and 3.13.18, Streamlit 1.50.0, pandas 2.3.3, numpy 2.0.2.

### Testing

```bash
python -m unittest discover -s src -p "test_*.py" -v
python src/check_product_consistency.py
```

The suite had 62 tests at the end of Step 5 (11 existing, 39 inference-layer, 12 interface); on `step-6-testing` it has 95 (section 23). Results and consistency checks are recorded in `docs/STEP-5.md`. Note: on Python 3.12+ one fuzzy cooling value (scenario SC07972) rounds to 85.62 instead of 85.63; see the report.

### Screenshots

[Overview](docs/evidence/step5/01-home-overview.png) · [Input form](docs/evidence/step5/02-input-form.png) · [Recommendation](docs/evidence/step5/03-recommendation-baseline.png) · [Controller comparison](docs/evidence/step5/04-controller-comparison.png) · [Invalid input](docs/evidence/step5/05-invalid-temperature-46.png) · [Boundary](docs/evidence/step5/06-boundary-temperature-45.png) · [Evaluation tab](docs/evidence/step5/08-evaluation-tab.png) · [Campus benchmark tab](docs/evidence/step5/09-campus-benchmark-tab.png) · [Missing-resource handling](docs/evidence/step5/11-missing-ga-parameters.png)

### Limitations

The controllers use synthetic simulation data. Recommendations are not actual HVAC commands, and there is no physical HVAC or live-sensor integration. No real electricity savings and no measured indoor comfort have been established, and the energy-action labels are tariff-driven. The campus benchmark does not validate the controllers. The tool is for educational demonstration and decision-support exploration only.

## 23. Testing and Validation (Step 6)

Step 6 tests the Product V1 application. The full plan, the real results, the failures found and fixed, and the known limits are in `docs/STEP-6.md`; evidence is in `docs/evidence/step6/` and `results/step6_testing/`.

```bash
python -m unittest discover -s src -p "test_*.py" -v                       # all tests (95 on this branch)
python -m unittest discover -s src -p "test_fuzzy_rule_coverage.py" -v     # all 11 fuzzy rules, fallback, limits
python src/make_step6_reference.py                                         # reference result from the controllers
python src/compare_step6_predictions.py --reference results/step6_testing/reference_predictions.csv docs/evidence/step6/downloads/*.csv
```

The comparison script checks CSV files downloaded from the application against the reference: fan level and energy action exactly, cooling within 0.01. The Mac manual checks M01-M07 were completed and passed; their contemporaneous test notes and command outputs are recorded in `docs/evidence/step6/mac/`, with the full results in `docs/STEP-6.md`. Linux scripted browser checks and automated test results are also documented there. Test results describe software behaviour on synthetic data only; they do not show real energy savings or measured comfort.
