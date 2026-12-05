# STEP-7: Final report, run instructions and demonstration preparation

- Project: SC01 Intelligent Campus Climate and Energy Controller
- Registered team name: **TEAM ALGORITHM**
- Team leader: Vansh Sharma
- Repository: https://github.com/vansh-sharma01/SC01-Intelligent-Campus-Climate-and-Energy-Controller
- Branch for this step: `step-7-final-documentation`
- Code under test: commit `19e5d2c` (branch `step-6-testing`). Step 7 adds documents, a presentation and one evidence file only; no application code, test, dataset or earlier evidence file was changed. The commit that adds this file can be found with `git log -1 --oneline -- docs/STEP-7.md`.
- Nature of the project: a **synthetic simulation and recommendation tool**. It is not connected to real HVAC equipment. No energy savings, comfort improvement or real campus control have been measured or claimed.

## 1. Feedback and action list

Status values: **Closed** (done, with evidence), **Open** (limitation that remains), **Recorded** (nothing further can be done).

| # | Source | Gap or required action | Action and evidence | Status |
|---|---|---|---|---|
| 1 | Steps 1-4 (Provisional Acceptance 8.5/10, recorded in `docs/STEP-5.md` section 13) | Compare the fuzzy controller with the fixed-rule baseline on identical scenarios | Same 10,000 synthetic scenarios for all three controllers: `results/step7/three_controller_comparison.csv`; report section 6 | Closed |
| 2 | Steps 1-4 | Boundary and invalid-input testing | Input validation in `src/product_inference.py`; 95 unit tests; 72 scripted checks including boundary and invalid cases: `docs/STEP-6.md`, `docs/evidence/step6/` | Closed |
| 3 | Steps 1-4 | Independently justified comfort and energy measures, or a validated simulation | Not done. The outputs are simulated control recommendations; this is stated as a limitation in the report (sections 6, 9), the README and the presentation | **Open** |
| 4 | Steps 1-4 | Document team contributions and update the report | Report section 12 lists only contributions that can be substantiated; AI assistance is disclosed in the report and in `docs/STEP-5.md` and `docs/STEP-6.md` | Closed |
| 5a | Step 5 (Accepted 8/10; content 9/10) | The portal branch field contained a folder path. Use `step-5-product-v1` | The Product V1 code is on the branch `step-5-product-v1` (commit `c06d85b`), as `docs/STEP-5.md` and `docs/STEP-6.md` record. The branch name is now stated in this file, in the README and in the report. The portal field of the earlier Step 5 submission is not part of the repository and cannot be changed from it | Closed in the repository; the original portal entry is **Recorded** |
| 5b | Step 5 | Retain the pinned setup and the actual evidence | `requirements.txt` pins `streamlit==1.50.0`; `requirements-product-v1.txt` includes it. Step 5 evidence is kept unchanged in `docs/evidence/step5/` and Step 6 evidence in `docs/evidence/step6/` | Closed |
| 5c | Step 5 | Keep the documented Python rounding tolerance, the humidity-range difference and the simulation limits clear | Rounding: scenario SC07972 gives cooling 85.63 on Python 3.11 and 3.9 and 85.62 on Python 3.13, 1 of 30,000 comparisons (`docs/STEP-5.md` section 14, report section 8). Humidity: the batch validator accepts 0-100 % while Product V1 enforces 20-100 % (report section 3, README). Simulation limits: the app shows a "Simulation only" notice and the limits are in the report, README and slides | Closed (the two differences remain **open limitations**, listed below) |
| 5d | Step 5 | Submit Step 6 separately when ready | Step 6 was submitted separately on branch `step-6-testing` and accepted (8.5/10) | Closed |
| 5e | Step 5 | Late deduction of 1 mark (first submitted 23 Nov 2026, due 08 Nov 2026; content grade 9/10) | Nothing further can be done | Recorded |
| 6 | Step 6 (Accepted 8.5/10; content 9.5/10) | Retain the failure and retest records | Kept unchanged: `docs/evidence/step6/*_BEFORE_FIX*`, `terminal-browser-checks-BEFORE_FIX.txt`, `terminal-resource-tests-BEFORE_FIX.txt`, `terminal-fix-regression-tests.txt`; report section 8.5 | Closed |
| 7 | Step 6 | Proceed to the final report | `report/final_report.md` updated with Product V1 and Step 6 results; `report/final_report.pdf`; 8-slide `presentation/project_presentation.pptx` and `.pdf` | Closed |
| 8 | Step 6 | Results concern a simulated controller, not measured comfort or electricity savings | Stated throughout; cannot be closed without real building data | **Open** |
| 9 | Step 6 | Late deduction of 1 mark (submitted 23 Nov 2026, due 22 Nov 2026) | Nothing further can be done | Recorded |
| 10 | Step 7 evaluation (Needs Revision 8.5/10; first submission on time, no late deduction) | Add the university logo to the deck | The Galgotias University logo is on all 8 slides of `presentation/project_presentation.pptx` and `.pdf` (large on slide 1, small in the top-right corner of slides 2-8). The deck is still 8 slides and the slide text is unchanged | Closed |
| 11 | Step 7 evaluation | Complete a team rehearsal; each member explains their own work | Attendance reported by the team leader (local session, 29 November 2026, all four present, not independently evidenced); no individual explanations provided; see section 4.2 | **Partly done: explanations not recorded** |

Other open issues, recorded in `docs/STEP-5.md` section 14: (a) one fuzzy cooling value (scenario SC07972) is 85.62 instead of 85.63 on Python 3.12+; (b) `src/validate_data.py` accepts humidity 0-100 while Product V1 enforces 20-100; (c) `save` is never produced; (d) the baseline ignores occupancy except when it is 0; (e) the public Streamlit link runs the earlier dashboard from `step-6-evaluation`, not Product V1.

## 2. Final files

| File | Purpose |
|---|---|
| `report/final_report.md` and `report/final_report.pdf` | Final technical report |
| `presentation/project_presentation.pptx` and `.pdf` | 8-slide presentation with the Galgotias University logo (slides: title, problem, data and inputs/outputs, method, mean cooling, fan levels, app and tests, conclusion and contributions) |
| `README.md` ("Quick Start for Reviewers") | Environment, install, launch, example input and expected output, tests, evidence paths |
| `docs/STEP-6.md`, `docs/evidence/step6/` | Step 6 test plan, results, failures, fixes and evidence |
| `docs/evidence/step7/fresh_check_linux.txt` | Fresh-environment check recorded for this step |
| `docs/evidence/step7/browser/`, `terminal-browser-checks.txt`, `terminal-csv-comparison.txt` | Scripted browser re-run on the Step 7 code (screenshots, JSON log, downloaded CSVs, terminal output) |
| `docs/SC01_Final_Presentation_Updated.pptx` | Earlier 13-slide deck, kept for reference; the 8-slide deck above is the one to submit |

## 3. Fresh-environment check (actual results)

Run by Claude AI on a Linux sandbox, under the team leader's direction, from a fresh clone of commit `19e5d2c` and a new virtual environment. Full output: `docs/evidence/step7/fresh_check_linux.txt`.

| Check | Result |
|---|---|
| Python | 3.11.18 |
| `python -m pip install -r requirements-product-v1.txt` | Completed without errors |
| `python -m pip check` | No broken requirements found |
| Direct dependencies | Streamlit 1.50.0, pandas 2.3.3, NumPy 2.0.2, Matplotlib 3.9.4 |
| `python -m unittest discover -s src -p "test_*.py"` | Ran 95 tests, OK |
| `python src/check_product_consistency.py` (temporary copy) | 45/45 interface vs direct controller matches; 30,000/30,000 saved-prediction matches (0 fan or energy-action mismatches) |
| `python -m streamlit run app/app.py --server.headless true` (temporary copy) | `/_stcore/health` returned `ok`; page returned HTTP 200 |

| Scripted browser re-run in real Chrome (`src/run_step6_browser_checks.py`; Chrome for Testing 153.0.8010.12, Playwright 1.63.0) | 34/34 rows PASS (launch, normal use, boundaries, invalid inputs); `docs/evidence/step7/browser/browser_checks_log.json`, `terminal-browser-checks.txt` |
| Downloaded CSVs from that run vs `results/step6_testing/reference_predictions.csv` | 10 files, 30 rows, all match (fan level and energy action exactly; cooling within 0.01); `terminal-csv-comparison.txt` |

The browser re-run is a scripted run by Claude AI, not a person clicking by hand. Not repeated in Step 7: the Mac run (the Mac results are M01-M07 in `docs/STEP-6.md`).

## 4. Demonstration readings and rehearsal record

### 4.1 Readings taken from the running app (scripted browser run, Linux, real Chrome)

These are actual observations from the re-run in section 3 (`docs/evidence/step7/browser/browser_checks_log.json`). They are not a rehearsal by a team member.

| Case | Steps | Expected (from Step 6) | Observed | Status |
|---|---|---|---|---|
| Normal use (N04) | Defaults (25 °C, 55 %, 50 people, medium); Compare all three controllers | Baseline 50.00 % / medium / normal; Fuzzy 55.00 % / medium / normal; GA-optimised Fuzzy 31.41 % / medium / normal | Baseline 50.00 % / Medium / Normal; Fuzzy 55.00 % / Medium / Normal; GA-optimised Fuzzy 31.41 % / Medium / Normal; download button shown; no traceback | PASS |
| CSV download (N05) | Download the result | Documented header; 3 rows equal to the screen; notice present | Header as documented; controllers baseline, fuzzy, ga_fuzzy; cooling in file 50.00 / 55.00 / 31.41 equals the screen; notice present | PASS |
| Invalid input (I01) | Temperature 46 | "Temperature: 46 °C is outside the valid range 18-45 °C." and no recommendation | Message shown exactly as expected; no result, no download button, no traceback | PASS |
| Stale result cleared (I17) | Valid result, then temperature 46 | Old result removed | After the invalid submit no metrics and no download button were shown | PASS |

### 4.2 Team rehearsal by a person (presenting the slides and explaining limits)

**Reported by the team leader on 5 December 2026; not independently evidenced.** The team leader recalls a local session on 29 November 2026 at about 2 p.m. with all four members present, in which the team leader presented an improvement and a weakness of the project. No meeting record, message or screenshot has been supplied to confirm the date. The observed results and each member's own explanation of their work were not provided, so they are not recorded here and the two cases below stay NOT RECORDED.

| Case | Steps | Expected | Observed | Status |
|---|---|---|---|---|
| Baseline comparison | Explain the 10,000-scenario results (slides 5-6) | Mean cooling 62.23 % / 70.72 % / 47.60 %; energy-action labels identical | _not provided_ | NOT RECORDED |
| Limitation | Explain what is not shown | No measured savings or comfort; synthetic data only | _not provided_ | NOT RECORDED |

## 5. Contributions

These statements repeat report section 12 and add no new claims.

| Person or tool | Contribution |
|---|---|
| Vansh Sharma (Team Leader) | Carried out the project work as described in report section 12; directed the Step 6 testing and ran the Mac checks M01-M07 |
| Manshi Tiwari, Lakshya Sharma, Akash Dubey | No specific technical or documentation contribution was recorded or could be independently evidenced for this submission |
| Claude AI (disclosed AI assistance) | Under the team leader's direction: Product V1 implementation and documentation (Step 5), Step 6 test plan, scripts and Linux runs, the final report, README and presentation updates, and the Step 7 fresh-environment check. Review and verification of results remained with the team leader |

### 5.1 Explanation responsibilities (stated by the team leader on 5 December 2026)

These are the responsibilities the team leader gave for explaining the project in the demonstration and viva. They are responsibilities for understanding and explaining the project. They are not records of implementation or documentation work, and none has been independently evidenced. Where the table says "not provided", no statement was given.

| Member | Stated responsibilities |
| --- | --- |
| Vansh Sharma | Overall project development and implementation; implementation of the three controllers; integration of the genetic algorithm and fuzzy logic; overall project documentation. AI assistance is disclosed separately. |
| Manshi Tiwari | _not provided_ |
| Lakshya Sharma | Understanding the project inputs and outputs; working with the simulation scenarios and data; comparing the results of the three controllers; explaining the cooling percentage and fan-level results. |
| Akash Dubey | Understanding the Streamlit dashboard; explaining the application features; understanding input validation and CSV export. |

## 6. Remaining limitations and actions

- The rehearsal (section 4.2) is recorded only as reported by the team leader. The individual explanations by Manshi Tiwari, Lakshya Sharma and Akash Dubey were not provided and are not recorded.
- The public Streamlit link runs the earlier dashboard, not Product V1. The report, README and presentation say so.
- Mac M04-M07 are written notes, not screenshots.
- Each member's ability to explain the whole workflow has not been assessed in this record.
- Portal submission and any faculty comments are to be recorded by the team leader after they exist. No faculty approval is claimed.
