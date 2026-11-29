# Do TestPilot tests also have a higher survival rate than developer tests but cover less code? json-io, all classes, 300 commits, four regeneration policies

## Key findings

1. **TestPilot tests survive at a higher rate than the developer tests but cover less of the code, the same direction as the other two LLM techniques.** At the last commit 82.2% of TestPilot is alive against 42.8% of Dev. TestPilot executes 35.0% of the changed lines against 53.0%, and 63.4% of the project's lines at *t* against 83.1%, although the TestPilot set (1,097 methods) is slightly larger than Dev (1,015) (Table 1).
2. **On json-io TestPilot has the highest survival rate of the three LLM techniques, and it executes nearly as many changed lines as KTester with about half as many methods.** The survival rate is 82.2% for TestPilot against 65.3% for Ouédraogo and 69.1% for KTester. TestPilot executes 1,636 changed lines with 1,097 methods and KTester 1,641 with 2,105. The Ouédraogo and KTester values come from a separate run on the same starting commit and commit range with identical developer-test results (Table 2).

## Question

A test set generated at a starting commit *t* breaks as the code moves on. On json-io, with tests generated for every class of the project: (1) do tests generated with TestPilot show the same direction as the other LLM techniques, a higher survival rate and less code covered than the developer tests; (2) what do the regeneration policies change for them?

## Setup

- **Project.** json-io (`jdereg/json-io`), *t* = 4.30.0 (a6f9b6bb, 2024-10-13), 300 first-parent commits to 2025-07-14. Commit #*n* is the *n*-th first-parent commit after *t*. 120 commits change neither production code nor a build file and are skipped. Of the other 180, 150 build and are evaluated; 30 do not build and carry the previous result. The last evaluated commit is #299 (7ca09df5).
- **Classes given to the generator.** All 60 production classes that have a method to test (367 methods).
- **Groups** (test methods that passed one run at *t*):
  - Dev, 1,015: all developer tests of the project. These results are the same as in the run where Ouédraogo and KTester were measured.
  - TestPilot, 1,097: Schäfer et al., TSE 2024, implemented for Java inside the experiment tool, because the authors' tool, testpilot2, supports JavaScript packages with Mocha only. The differences from testpilot2 are listed below. Of 4,031 generated test classes, 2,211 compiled; 1,106 test methods passed one run at *t*, 9 were duplicates, and 1,097 were kept, 432 of them from prompts that repeat a failed test with its error message.

**TestPilot implementation compared with testpilot2, the authors' tool**

| Status | Item | testpilot2 | This implementation |
|---|---|---|---|
| Implemented | Request type | chat | chat |
| | First prompt | function signature and a test skeleton | method signature and a JUnit 4 test skeleton (with package and imports) |
| | Adding material | one prompt for each combination of body, doc comment and usage examples from the documentation | body, Javadoc and usage examples from the project's `.md` documents, every combination |
| | Retry of a failed test | one more prompt with the failed test and its error message; not applied to a retry | the same |
| | Temperature, duplicates | temperature 0; identical tests counted once | the same |
| To be aligned | Repair of simple syntax errors | missing closing brackets are added before the test is run | not repaired; the test counts as failed |
| | Unit of a request | a few tests per request, split into single tests | one test per request |
| | Linking usage examples | by function name (no overloading in JavaScript) | by method name only, so overloaded methods receive the same examples |
| Intentional difference | Target methods | the API exported by the package | every non-private method (the same list as for the other two techniques) |
| | Number of usage examples | default: all examples in the documentation, up to 20 lines each | up to 3, up to 20 lines each (a value testpilot2 also accepts as an option) |
| | Responses per prompt | default 5 | 2, to limit the size of the run (a setting) |
| | Maximum response length | default 1,000 tokens | 16,384 tokens, to receive a whole Java test class |
| | Model | default llama-3-70b-instruct | gpt-oss-120b, as for the other two techniques |
| | Language and test framework | JavaScript, Mocha | Java, JUnit 4 |

- **Regeneration policies.**

| Policy | When | What |
|---|---|---|
| One-time generation | at *t* only | the set generated at *t* is kept for the whole range |
| Regenerate at each release | 4.51.0, first buildable commit #102 (cc6bf54b); 4.55.0, #231 (32b011eb) | the group is discarded and generated again (TestPilot 983 methods at #102, 1,036 at #231); Dev is re-established from the developer tests of that commit |
| Reset when 50% broken | the first commit where half of the group has broken: Dev at #118 (22dde9cf); never reached by TestPilot | the same |
| Fill when 50% broken | the same commit | new tests are added for the broken ones; Dev stays the set of *t*, so no group changes in this run |

- **Measurements.** Survival: a method survives at a commit if it passed at every evaluated commit up to it. Changed-line coverage: the share of the executable lines changed at each commit that the surviving methods execute (4,675 lines over the range). Whole-project line coverage of the surviving methods at *t* (4,236 executable lines) and at #299 (6,395).

## Results

The per-commit series (survival and changed-line coverage under each policy) are in the shared spreadsheet: https://docs.google.com/spreadsheets/d/1-n8IbLKV6ZctM9_Ba7m8hHnsljm_jygDrLg5aULfhlY/edit. There, a survival row is shown when a group lost three or more methods, and a coverage row when the commit changed ten or more executable lines or a group lost methods; the remaining commits are aggregated.

**Table 1. Survival and coverage by regeneration policy** (alive / size of the last segment; lines executed and share). At *t* Dev executes 3,518 (83.1%) and TestPilot 2,687 (63.4%) of the 4,236 executable lines. Under "Regenerate at each release" and "Reset when 50% broken" Dev is the developer tests of the regeneration commit (1,015 → 1,213 → 1,384 at the releases; 1,015 → 815 at #118), so its survival rate is not comparable with the one-time-generation row. "Fill when 50% broken" gives the same values as one-time generation for both groups.

| Policy | Group | Alive at the last commit | Changed lines executed (of 4,675) | Project lines executed at #299 (of 6,395) |
|---|---|---:|---:|---:|
| One-time generation | Dev | 434/1,015 (42.8%) | 2,478 (53.0%) | 3,562 (55.7%) |
| | TestPilot | 902/1,097 (82.2%) | 1,636 (35.0%) | 2,951 (46.1%) |
| Regenerate at each release | Dev | 1,359/1,384 (98.2%) | 2,778 (59.4%) | 5,242 (82.0%) |
| | TestPilot | 1,004/1,036 (96.9%) | 1,722 (36.8%) | 3,133 (49.0%) |
| Reset when 50% broken | Dev | 802/815 (98.4%) | 2,622 (56.1%) | 4,275 (66.8%) |
| | TestPilot | not triggered | same as one-time generation | same as one-time generation |

**Table 2. The three LLM techniques on json-io, one-time generation.** The Ouédraogo and KTester values come from a separate run with the same starting commit, range, regeneration commits and developer-test results.

| Measure | Dev | Ouédraogo | KTester | TestPilot |
|---|---:|---:|---:|---:|
| Methods at *t* | 1,015 | 1,114 | 2,105 | 1,097 |
| Alive at the last commit | 434 (42.8%) | 727 (65.3%) | 1,454 (69.1%) | 902 (82.2%) |
| Changed lines executed (of 4,675) | 2,478 (53.0%) | 1,225 (26.2%) | 1,641 (35.1%) | 1,636 (35.0%) |
| Project lines executed at *t* (of 4,236) | 3,518 (83.1%) | 2,501 (59.0%) | 2,797 (66.0%) | 2,687 (63.4%) |
| Project lines executed at #299 (of 6,395) | 3,562 (55.7%) | 2,227 (34.8%) | 2,930 (45.8%) | 2,951 (46.1%) |

**Table 3. How the methods were lost, one-time generation** (first failure of each lost method)

| Group | Lost | Test stopped compiling | Test failed when run | Commit with the most losses |
|---|---:|---:|---:|---|
| Dev | 581 | 247 | 334 | #118 (22dde9cf): 276 |
| TestPilot | 195 | 89 | 106 | #39 (d09f3724): 77 |

## Observations

1. **Compile failures account for less than half of the lost TestPilot tests but for most of the lost tests of the other two techniques, and most TestPilot losses fall at two commits.** 89 of the 195 lost TestPilot methods (45.6%) stopped compiling, against 333 of the 387 lost Ouédraogo methods (86.0%) and 486 of the 651 lost KTester methods (74.7%) in the separate run; the other 106 TestPilot methods compiled but failed when run. At #39 (d09f3724) TestPilot loses 77, 45 that stop compiling and 32 that fail when run; 33 of the 45 are tests of the 15 factory classes that this commit deletes and merges into two new classes. At #96 (fc22e807), where json-io moves to java-util 3.1.1, TestPilot loses 35 that all fail when run; 26 of the 35 failure messages name an internal type or field (`ClassValueMap`, `ClassValueSet`, `injectorsCache`).
2. **With regeneration the survival rate of TestPilot rises, but its coverage hardly rises.** With regeneration at the two releases the survival rate at the last commit is 96.9%, 1,004 of the 1,036 methods generated at #231 (32b011eb), against 82.2%, 902 of the 1,097 methods generated at *t*, under one-time generation. The changed lines executed go from 1,636 (35.0%) to 1,722 (36.8%) of 4,675, a rise of 86 lines against 300 for Dev, and the project lines executed at #299 (7ca09df5) from 2,951 (46.1%) to 3,133 (49.0%) of 6,395 (Table 1). The executable lines of the project grow from 4,236 at *t* to 6,395 at #299. The TestPilot set generated at #231 (32b011eb) executes 3,133 lines at #299 against 2,687 at *t*; the Dev set re-established at #231 executes 5,242 against 3,518. For reference, Dev leads in whole-project coverage by 19.6 points at *t* and by 33.0 points at #299.
3. **TestPilot executes more lines than Dev in small classes, but Dev executes more in large classes.** At *t*, of the 60 classes given to the generator, TestPilot executes more lines than Dev in 19 (788 executable lines in total, 179 lines more) and Dev executes more than TestPilot in 18 (3,177 lines in total, 939 lines more); in the other 23 (102 lines in total) the two execute the same number of lines. For example, TestPilot executes all 161 lines of `SingletonList`, `SingletonMap` and `SingletonSet`, of which Dev executes 31, and Dev executes 765 of the 808 lines of `JsonWriter`, of which TestPilot executes 361.

## Limitations

1. The TestPilot implementation differs from testpilot2 in the points marked "To be aligned" and "Intentional difference" in the table above, and these can change what is generated. In particular it targets every non-private method, a wider set than the exported API that testpilot2 explores.
2. A method that fails once is not run again, so a method lost at a defect that is later repaired stays lost. Running the lost methods again at later commits was not applied in this experiment and will be applied from the next experiment.
3. 30 commits do not build, carry the previous result and are left out of changed-line coverage. One project, one model and one generation run per generation point; the 50% policies were not triggered for TestPilot (its lowest survival rate is 82.2%).

## Repository

Report: https://github.com/Hamjoon/test-survival-reports, `2026-11-week4-json-io-testpilot/json-io-testpilot-report.md` (this file). Experiment branch: https://github.com/Hamjoon/json-io/tree/experiment/2026-11-week4-json-io-testpilot, with the one-time-generation run in `experiments/commit-survival/` and the policy run in `experiments/regen-policies/`.

- Table 1: `experiments/regen-policies/results/policy/summary.csv`; whole-project coverage in `experiments/regen-policies/results/policy/<policy>/coverage-total.md`; segment sizes in `experiments/regen-policies/results/policy/release-reset/table1-survival-by-event.md` and `half-reset/table1-survival-by-event.md`.
- Table 2: the TestPilot and Dev columns from Table 1 and `experiments/commit-survival/results/control-at-t.md`; the Ouédraogo and KTester columns from https://github.com/Hamjoon/json-io/tree/experiment/2026-11-week3-json-io-all-classes, `experiments/regen-policies/results/policy/summary.csv`, `none/coverage-total.csv` and `experiments/commit-survival/results/control-at-t.md`.
- Generation counts (Setup): `experiments/commit-survival/generated/testpilot/round1/funnel.md`; regenerated sets in `experiments/regen-policies/results/policy/pools/testpilot/<commit>/funnel.json`.
- Table 3 and losses per commit: `experiments/commit-survival/results/first-failures.csv`, `table2-breaking-commits.md`, `table1-survival-by-event.md`. The Ouédraogo and KTester losses in observation 1: `experiments/commit-survival/results/first-failures.csv` of the week-3 branch.
- Observation 3: `experiments/commit-survival/results/coverage-t.md`.
- Classes given to the generator: `experiments/commit-survival/population/scope.md`. Regeneration commits: `experiments/regen-policies/results/policy/plan.md`. Commits that do not build: `experiments/commit-survival/results/consistency.md`.
