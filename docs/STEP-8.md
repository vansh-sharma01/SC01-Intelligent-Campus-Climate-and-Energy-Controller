# STEP-8: Final demonstration, handover and project showcase

- Project: SC01 Intelligent Campus Climate and Energy Controller
- Registered team name: **TEAM ALGORITHM**
- Team leader: Vansh Sharma
- Team members: Manshi Tiwari, Lakshya Sharma, Akash Dubey
- Faculty guide: Bipul Shahi
- University: Galgotias University
- Repository: https://github.com/vansh-sharma01/SC01-Intelligent-Campus-Climate-and-Energy-Controller
- Final branch: `step-8-final-demo` (created from `step-7-final-documentation`)
- Tested commit: `b99d256`. The application code, data, saved results and pinned requirements are identical to commit `19e5d2c` (the code tested in Step 6; `git diff 19e5d2c HEAD` over `app`, `src`, `data`, `results`, `notebooks` and the requirements files is empty). The commit that adds this file is a later documentation-only commit with a different ID: `git log -1 --oneline -- docs/STEP-8.md`.
- Nature of the project: a **synthetic simulation and recommendation tool**. It is not connected to real HVAC equipment. No energy savings, comfort improvement or real campus control have been measured or claimed.
- Status: **Prepared for submission. No faculty feedback or approval has been received, and none is claimed.** Sections marked "To be recorded" are filled in only from what the team actually does and observes.

## 1. Carried-over feedback

Step 5, Step 6 and Step 7 feedback and the action taken on each item are in `docs/STEP-7.md` section 1 (rows 1 to 11). The Step 7 evaluation (Needs Revision 8.5/10) asked for the logo, the Step 5 feedback actions and a team rehearsal. The logo and the Step 5 actions are done there. The team rehearsal is recorded in section 3 of this file once it has taken place.

## 2. Final checks (actual results)

### 2.1 Linux sandbox, run by Claude AI under the team leader's direction

Run on 5 December 2026 (UTC) from a fresh clone of the published branch `step-8-final-demo` at commit `b99d256` and a new virtual environment for each Python version. Full output, including file checksums: `docs/evidence/step8/final_checks_linux.txt`.

| Check | Python 3.11.18 | Python 3.13.18 |
|---|---|---|
| `python -m pip install -r requirements-product-v1.txt` | Completed without errors | Completed without errors |
| `python -m pip check` | No broken requirements found | No broken requirements found |
| Direct dependencies | Streamlit 1.50.0, pandas 2.3.3, NumPy 2.0.2, Matplotlib 3.9.4 | same |
| `python -m unittest discover -s src -p "test_*.py"` | Ran 95 tests, OK | Ran 95 tests, OK |
| `python src/check_product_consistency.py` (temporary copy), interface layer vs direct controllers | 45/45 match | 45/45 match |
| Same script, interface layer vs saved 10,000-scenario results (30,000 comparisons) | 30,000 exact; 0 fan or energy-action mismatches | 29,999 exact; 1 cooling value differs by 0.01 (scenario SC07972: 85.62 vs saved 85.63); 0 fan or energy-action mismatches |
| `python -m streamlit run app/app.py --server.headless true` (temporary copy) | `/_stcore/health` returned `ok`; page returned HTTP 200 | not run |

The one 0.01 difference is the documented Python-version rounding edge (`docs/STEP-5.md` section 14). The saved results were not edited to hide it. The checksums in that file belong to commit `b99d256`. After that run only documentation and the deck changed (the Mac record, the deployed-link wording in the README, report, slide 8 and this file); no application code, data or saved result changed. Browser interaction was last run on the same code in Step 7: 34/34 scripted browser rows passed (`docs/evidence/step7/browser/`). It was not repeated in Step 8.

### 2.2 Team leader's Mac, final run

Run by the team leader on 5 December 2026 (about 13:33 IST) from the project folder on branch `step-8-final-demo`. The terminal output is saved unchanged in `docs/evidence/step8/terminal-mac-final-check.txt`.

| Item | Observed |
|---|---|
| Branch (`git branch --show-current`) | `step-8-final-demo` |
| Commit (`git rev-parse --short HEAD`) | `c4d4cf0` (the Step 8 documentation commit; the application code is identical to `19e5d2c`, see the header) |
| Working tree (`git status --short`) | No output, so no uncommitted changes |
| Python version | 3.9.6 |
| `python -m unittest discover -s src -p "test_*.py"` | Ran 95 tests in 4.984 s, OK |

The tests also print rule-coverage tables (the number of times each of the 11 rules fired) and two notes about inputs at the temperature boundary; these are normal test output. The Streamlit "missing ScriptRunContext" lines are warnings that appear when the tests import the app outside a running server. This run did not repeat the saved-result comparison or the browser checks; those are in section 2.1 and in `docs/STEP-6.md` (Mac checks M01-M07).

## 3. Demonstration record

**Reported by the team leader on 5 December 2026; not independently evidenced.** The team leader recalls a local session on 29 November 2026 at about 2 p.m. with all four members present. No meeting record, message or screenshot has been supplied to confirm the date. Only the facts below were provided. The team leader did not provide the observed results of D1 to D4, the commit that was run, or any statement by Manshi Tiwari, Lakshya Sharma or Akash Dubey, so those cells stay unrecorded and nothing has been filled in on their behalf. Expected values come from `docs/STEP-6.md` and the Step 7 scripted run (`docs/evidence/step7/browser/browser_checks_log.json`). The final deployed version (section 6) was not covered by this session.

- Date of the demonstration: 29 November 2026, about 2 p.m. (recalled by the team leader; not independently evidenced)
- Code commit demonstrated: _not recorded_
- Where it was run: local (reported by the team leader)
- People present: all four members (Vansh Sharma, Manshi Tiwari, Lakshya Sharma, Akash Dubey), as reported by the team leader

| # | Case | Steps | Expected | Observed | Status |
|---|---|---|---|---|---|
| D1 | Valid input and what the labels mean | Defaults (25 °C, 55 %, 50 people, medium tariff); choose "Compare all three controllers" | Baseline 50.00 % / medium / normal; Fuzzy 55.00 % / medium / normal; GA-optimised Fuzzy 31.41 % / medium / normal; "Simulation only" notice shown | _not provided by the team leader_ | NOT RECORDED |
| D2 | Invalid input | Change only the temperature to 46 | "Temperature: 46 °C is outside the valid range 18-45 °C."; no recommendation and no download button | _not provided by the team leader_ | NOT RECORDED |
| D3 | CSV download | Download the result of D1 and compare it with the screen | Documented header; 3 rows equal to the screen; notice present | _not provided by the team leader_ | NOT RECORDED |
| D4 | Comparison with the baseline | Explain the 10,000-scenario results (slides 5 and 6) | Mean cooling 62.23 % / 70.72 % / 47.60 % (baseline / fuzzy / GA-fuzzy); energy-action labels identical across the three | _not provided by the team leader_ | NOT RECORDED |
| D5 | One improvement and one remaining weakness | Each member, using the project's actual results | See the points in the report (sections 6 and 9); the weakness must name a real limit, such as no measured savings or comfort | Presented by Vansh Sharma, per the team leader; the content was not provided | NOT RECORDED |

Questions asked by reviewers or classmates and follow-up work: _not provided_.

If a case fails, the observation, the fix and the retest are recorded here and the original failure is kept.

## 4. Individual contributions and understanding

Every member should be able to explain the complete workflow and the part they actually completed. A planned role is not finished work. Only facts that were provided are written below. The team leader did not provide any statement from the other three members about their own work, design decisions or limits, so those cells say "not provided" and no work has been assigned to them.

| Member | Completed work | Files or evidence | Part presented in the demo | One design decision | One failure or limit | Connection to the whole system |
|---|---|---|---|---|---|---|
| Vansh Sharma (Team Leader) | Carried out the project work as described in report section 12; directed the Step 6 testing; ran the Mac checks M01-M07 | `report/final_report.md` section 12; `docs/STEP-6.md` (M01-M07) | Improvement and weakness (D5), per the team leader; the content was not provided | _not provided_ | _not provided_ | _not provided_ |
| Manshi Tiwari | No specific technical or documentation contribution has been recorded or independently evidenced for this submission | _none provided_ | Present at the session, per the team leader; no part recorded | _not provided_ | _not provided_ | _not provided_ |
| Lakshya Sharma | No specific technical or documentation contribution has been recorded or independently evidenced for this submission | _none provided_ | Present at the session, per the team leader; no part recorded | _not provided_ | _not provided_ | _not provided_ |
| Akash Dubey | No specific technical or documentation contribution has been recorded or independently evidenced for this submission | _none provided_ | Present at the session, per the team leader; no part recorded | _not provided_ | _not provided_ | _not provided_ |

### 4.1 Explanation responsibilities (stated by the team leader on 5 December 2026)

These are the responsibilities the team leader gave for explaining the project in the demonstration and viva. They are responsibilities for understanding and explaining the project. They are not records of implementation or documentation work, and none has been independently evidenced. Where the table says "not provided", no statement was given.

| Member | Stated responsibilities |
| --- | --- |
| Vansh Sharma | Overall project development and implementation; implementation of the three controllers; integration of the genetic algorithm and fuzzy logic; overall project documentation. AI assistance is disclosed separately. |
| Manshi Tiwari | _not provided_ |
| Lakshya Sharma | Understanding the project inputs and outputs; working with the simulation scenarios and data; comparing the results of the three controllers; explaining the cooling percentage and fan-level results. |
| Akash Dubey | Understanding the Streamlit dashboard; explaining the application features; understanding input validation and CSV export. |

AI assistance (disclosed): Claude AI, under the team leader's direction, helped with the Product V1 implementation and its documentation (Step 5), the Step 6 test plan, scripts and Linux runs, the final report, README and presentation updates, and the Step 7 and Step 8 fresh-environment checks. The checks above in section 2.1 were run by Claude AI, not by a team member by hand.

## 5. Project showcase (LinkedIn)

- Post URL: https://www.linkedin.com/feed/update/urn:li:activity:7535064394989293568/ (short link: https://lnkd.in/p/geCHevBd). Provided by the team leader on 6 December 2026; Claude could not open the page, so it has not been checked by Claude
- Audience: Anyone
- Post contains the public GitHub link to the final branch, the project description, an image, the team credits and the clickable mentions of the faculty guide (Bipul Shahi) and Galgotias University: as published by the team leader; the page content was not independently checked, so reviewers should open the post URL above

## 6. Handover

| Item | Location on branch `step-8-final-demo` |
|---|---|
| Final report | `report/final_report.md`, `report/final_report.pdf` |
| Presentation (8 slides, with the Galgotias University logo) | `presentation/project_presentation.pptx`, `presentation/project_presentation.pdf` |
| Run instructions | `README.md` ("Quick Start for Reviewers") |
| Application and controllers | `app/app.py`, `src/` |
| Saved GA-tuned parameters used by the app | `results/step6/ga_best_params.json` |
| Pinned environment | `requirements.txt`, `requirements-product-v1.txt` (Streamlit 1.50.0) |
| Test evidence | `docs/STEP-6.md`, `docs/evidence/step6/`, `docs/evidence/step7/`, `docs/evidence/step8/final_checks_linux.txt` |
| Earlier records | `docs/STEP-5.md`, `docs/STEP-7.md` |
| Earlier 13-slide deck, kept for reference only | `docs/SC01_Final_Presentation_Updated.pptx` |

Public interface link for the portal (Product V1): https://sc01-intelligent-campus-climate-and-energy-controller-j5jq3e8d.streamlit.app/
Deployed on Streamlit Community Cloud from branch `step-8-final-demo`, main file `app/app.py`, dependencies from `requirements.txt`. The team leader reported on 5 December 2026 that it opens Product V1 with the "Simulation only" notice and that temperature 46 shows the out-of-range message and no recommendation. This was not machine-tested by Claude AI (its web tool could not reach the site) and is not part of the checks in section 2.1. Streamlit may put the app to sleep when unused. The older link (https://sc01-intelligent-campus-climate-and-energy-controller-bguednbl.streamlit.app/) still runs the earlier dashboard from `step-6-evaluation`.

## 7. Known limitations (kept open)

- Synthetic data only. No measured electricity savings, comfort results, live sensors or real HVAC control.
- Mean cooling is a control-output value, not measured energy consumption. GA-fuzzy's lower mean cooling (47.60 %) is not evidence of savings.
- Python-version rounding edge: one of 30,000 saved-result comparisons differs by 0.01 on Python 3.13 (scenario SC07972).
- `src/validate_data.py` accepts humidity 0-100 %; Product V1 enforces 20-100 %.
- The output `save` is defined but never produced; the energy action is `normal` or `avoid_peak`.
- The baseline ignores occupancy except when it is 0.
- The Product V1 public link depends on Streamlit Community Cloud staying available and can be asleep on first visit. Its working state was reported by the team leader on 5 December 2026 and not independently checked. The older public link runs the earlier dashboard, not Product V1.
- Three of the four members have no recorded contribution in the report; see section 4.
- No faculty feedback has been received for Step 8.
