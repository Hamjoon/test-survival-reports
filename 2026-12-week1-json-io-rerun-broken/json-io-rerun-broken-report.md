# When broken tests are run again at every commit, do LLM-generated tests still survive at a higher rate than developer tests, and how many tests execute the changed lines? json-io, all classes, 300 commits, four regeneration policies

## Key findings

1. **When broken tests are run again at every commit, the survival rate of the developer tests at the last commit rises from 42.8% to 71.3%: it is then above Ouédraogo (65.3%), 0.2 points above KTester (71.2%) and below TestPilot (83.8%), but without re-running all three LLM groups are above the developer tests.** At #299 (7ca09df5) 724 of the 1,015 Dev tests pass, against 727 of 1,114 for Ouédraogo, 1,498 of 2,105 for KTester and 919 of 1,097 for TestPilot. Counting only the tests that never failed, as the earlier json-io runs did, the values are 42.8%, 65.3%, 69.1% and 82.2%. Over the 150 evaluated commits the survival rate is above that of Dev at 55 commits for Ouédraogo, 143 for KTester and all 150 for TestPilot. The developer tests still cover more of the code: 53.9% of the changed lines against 26.2%, 38.3% and 38.0% (Table 1).
2. **Measured per test, the developer tests are much further ahead in changed-line coverage than in the union over all tests, because in the LLM groups few tests execute the changed lines.** All tests of a group together execute 53.9% of the changed lines for Dev against 26.2%, 38.3% and 38.0%. One test at one commit executes on average 10.90% of that commit's changed lines for Dev against 0.19%, 0.62% and 2.75%. At a commit a median of 263 Dev tests execute at least one changed line, against 3, 21 and 35, and 61.9%, 45.4% and 32.9% of the LLM tests execute no changed line at any commit, against 11.6% of Dev (Table 4).

## Question

A test set generated at a starting commit *t* breaks as the code moves on. On json-io, with tests generated for every class of the project: (1) when a broken test is run again at every later commit, how do developer tests and LLM-generated tests compare in survival rate and coverage, and what do the regeneration policies change; (2) how much of the changed code does a single test execute, compared with all tests of a group together?

## Setup

- **Project.** json-io (`jdereg/json-io`), *t* = 4.30.0 (a6f9b6bb, 2024-10-13), 300 first-parent commits to 2025-07-14. Commit #*n* is the *n*-th first-parent commit after *t*. 120 commits change neither production code nor a build file and are skipped. Of the other 180, 150 build and are evaluated; 30 do not build and carry the previous result. The last evaluated commit is #299 (7ca09df5).
- **Classes given to the generators.** All 60 production classes that have a method to test (367 methods).
- **Groups** (test methods that passed one run at *t*; the same model, gpt-oss-120b, for the three generators). The generated sets are the ones measured in the two earlier json-io runs; no test was generated again.
  - Dev, 1,015: all developer tests of the project, as they are at *t*.
  - Ouédraogo, 1,114: Ouédraogo et al., EMSE 2026, the five prompt templates, one generation round.
  - KTester, 2,105: Li et al., ICSE 2026, the released tool with three repair rounds.
  - TestPilot, 1,097: Schäfer et al., TSE 2024, implemented for Java inside the experiment tool, because the authors' tool supports JavaScript only.
- **Measurements.**
  - Survival. Every test of a group is judged at each of the 150 evaluated commits: it passes, it fails when run, or it does not compile. The survival rate at a commit is the number of tests that pass at that commit divided by the number of tests at *t*, so it can fall and rise again. In the earlier json-io runs a test survived at a commit only if it had passed at every evaluated commit up to it, and a test was not run again after its first failure; that count is reported here as "never failed".
  - Changed-line coverage. The executable lines changed at each commit that are executed by the tests that run at that commit, passing or failing (4,675 lines over 122 commits). A test that does not compile executes nothing.
  - Per-test changed-line coverage. For every test and each of the 122 commits at which the test runs, the share of that commit's changed lines that this one test executes. One test at one commit is a pair.
  - Whole-project line coverage of the tests that run at *t* (4,236 executable lines) and at #299 (6,395).
- **Regeneration policies.**

| Policy | When | What |
|---|---|---|
| One-time generation | at *t* only | the set generated at *t* is kept for the whole range |
| Regenerate at each release | 4.51.0, first buildable commit #102 (cc6bf54b); 4.55.0, #231 (32b011eb) | the group is discarded and generated again; Dev is re-established from the developer tests of that commit |
| Reset when 50% broken | the first commit where fewer than half of the group's tests pass: Dev at #118 (22dde9cf); not reached by any LLM group | the same |
| Fill when 50% broken | the same commit | new tests are generated for the tests that do not pass at that commit; Dev stays the set of *t*, so no group changes in this run |

## Results

The per-commit series (survival and changed-line coverage under each policy, and per-test coverage by commit) are in the shared spreadsheet: https://docs.google.com/spreadsheets/d/1lUPRY7S8PlGQTBHm_6uN2zpnpE6Pp1Bgqbj3FElBvfo/edit. There, a survival row is shown when three or more tests of a group broke or passed again, and a coverage row when the commit changed ten or more executable lines or a test broke; the remaining commits are aggregated.

**Table 1. Survival and coverage with and without re-running broken tests, one-time generation.** Without re-running, a test was not run again after its first failure, so only the tests that never failed up to #299 survive. That count is taken from this run and equals the value of the earlier json-io runs; the coverage values without re-running come from those runs, on the same test sets, starting commit and range. With re-running at every commit, a test survives at #299 if it passes there, and the coverage rows count the lines executed by the tests that run at a commit, passing or failing. For the three LLM groups the lowest survival rate is the rate at the last commit.

| Measure | Broken tests re-run | Dev | Ouédraogo | KTester | TestPilot |
|---|---|---:|---:|---:|---:|
| Tests at *t* | | 1,015 | 1,114 | 2,105 | 1,097 |
| Survival rate at #299 | No | 434 (42.8%) | 727 (65.3%) | 1,454 (69.1%) | 902 (82.2%) |
| | At every commit | 724 (71.3%) | 727 (65.3%) | 1,498 (71.2%) | 919 (83.8%) |
| Lowest survival rate in the range | At every commit | 437 (43.1%), at #118 | 727 (65.3%) | 1,498 (71.2%) | 919 (83.8%) |
| Evaluated commits (of 150) with a higher survival rate than Dev | At every commit | | 55 | 143 | 150 |
| Changed lines executed (of 4,675) | No (values of the earlier runs) | 2,478 (53.0%) | 1,225 (26.2%) | 1,641 (35.1%) | 1,636 (35.0%) |
| | At every commit | 2,518 (53.9%) | 1,225 (26.2%) | 1,790 (38.3%) | 1,775 (38.0%) |
| Project lines executed at #299 (of 6,395) | No (values of the earlier runs) | 3,562 (55.7%) | 2,227 (34.8%) | 2,930 (45.8%) | 2,951 (46.1%) |
| | At every commit | 3,931 (61.5%) | 2,247 (35.1%) | 3,029 (47.4%) | 3,037 (47.5%) |
| Project lines executed at *t* (of 4,236) | Same either way | 3,518 (83.1%) | 2,501 (59.0%) | 2,797 (66.0%) | 2,687 (63.4%) |

**Table 2. Outcomes of the tests of *t* as the code changes, one-time generation**

| Group | Tests at *t* | Never failed | Broke and pass again at #299 | Do not pass at #299 | of these, do not compile | of these, fail when run |
|---|---:|---:|---:|---:|---:|---:|
| Dev | 1,015 | 434 (42.8%) | 290 (28.6%) | 291 (28.7%) | 254 | 37 |
| Ouédraogo | 1,114 | 727 (65.3%) | 0 (0.0%) | 387 (34.7%) | 334 | 53 |
| KTester | 2,105 | 1,454 (69.1%) | 44 (2.1%) | 607 (28.8%) | 472 | 135 |
| TestPilot | 1,097 | 902 (82.2%) | 17 (1.5%) | 178 (16.2%) | 83 | 95 |

**Table 3. Survival and coverage by regeneration policy** (tests passing at #299 / size of the last set; lines executed by the tests that run, and share). Under "Regenerate at each release" and "Reset when 50% broken" Dev is the developer tests of the regeneration commit (1,015 → 1,213 → 1,384 at the releases; 1,015 → 815 at #118), so its survival rate is not comparable with the one-time-generation row. The regenerated LLM sets have 1,165 and 1,158 tests (Ouédraogo), 1,841 and 1,975 (KTester), 983 and 1,036 (TestPilot). "Fill when 50% broken" gives the same values as one-time generation for all four groups.

| Policy | Group | Passing at #299 | Changed lines executed (of 4,675) | Project lines executed at #299 (of 6,395) |
|---|---|---:|---:|---:|
| One-time generation | Dev | 724/1,015 (71.3%) | 2,518 (53.9%) | 3,931 (61.5%) |
| | Ouédraogo | 727/1,114 (65.3%) | 1,225 (26.2%) | 2,247 (35.1%) |
| | KTester | 1,498/2,105 (71.2%) | 1,790 (38.3%) | 3,029 (47.4%) |
| | TestPilot | 919/1,097 (83.8%) | 1,775 (38.0%) | 3,037 (47.5%) |
| Regenerate at each release | Dev | 1,359/1,384 (98.2%) | 2,800 (59.9%) | 5,243 (82.0%) |
| | Ouédraogo | 1,037/1,158 (89.6%) | 1,332 (28.5%) | 2,686 (42.0%) |
| | KTester | 1,854/1,975 (93.9%) | 1,765 (37.8%) | 3,242 (50.7%) |
| | TestPilot | 1,005/1,036 (97.0%) | 1,727 (36.9%) | 3,147 (49.2%) |
| Reset when 50% broken | Dev | 803/815 (98.5%) | 2,641 (56.5%) | 4,280 (66.9%) |
| | Ouédraogo, KTester, TestPilot | not triggered | same as one-time generation | same as one-time generation |

**Table 4. Changed-line coverage per test, one-time generation.** A pair is one test at one of the 122 commits with changed lines, where the test runs (passing or failing). Shares in the last row are shares of the first row.

| Measure | Dev | Ouédraogo | KTester | TestPilot |
|---|---:|---:|---:|---:|
| Changed lines executed by all tests together (of 4,675) | 2,518 (53.9%) | 1,225 (26.2%) | 1,790 (38.3%) | 1,775 (38.0%) |
| Pairs | 96,469 | 102,018 | 207,324 | 125,454 |
| Pairs in which the test executes a changed line | 37,147 (38.5%) | 1,295 (1.3%) | 8,198 (4.0%) | 13,257 (10.6%) |
| Share of a commit's changed lines executed by one test, mean over all pairs | 10.90% | 0.19% | 0.62% | 2.75% |
| The same, mean over the pairs in which the test executes a changed line | 28.32% | 14.84% | 15.56% | 26.03% |
| Tests that execute a changed line at a commit, median over the 122 commits | 263 | 3 | 21 | 35 |
| Tests that execute no changed line at any commit | 118 (11.6%) | 690 (61.9%) | 956 (45.4%) | 361 (32.9%) |
| Smallest number of tests that account for half of the pairs in row 3 | 276 (27.2%) | 38 (3.4%) | 163 (7.7%) | 211 (19.2%) |
| Changed lines executed by the single best test of each commit, summed | 1,853 (73.6%) | 921 (75.2%) | 1,261 (70.4%) | 1,445 (81.4%) |

## Observations

1. **Most of the tests that pass again are developer tests broken by one defect, and a test that stops compiling rarely passes again.** 351 tests broke and pass again at #299 (Dev 290, Ouédraogo 0, KTester 44, TestPilot 17). 287 of the 290 Dev tests broke at #118 (22dde9cf), the merge of upstream pull request #316, all of them by failing when run; 95 pass again at #119 (9c5cef3f) and the other 192 at #120 (3266953f), the merge of upstream pull request #318, titled as fixing the root cause of 174 test errors. Over the four groups 1,156 tests stopped compiling at some commit and 32 of them pass at #299, none in Dev or Ouédraogo. Stopping to compile is the first failure of 333 of the 387 broken Ouédraogo tests (86.0%) and 486 of the 651 broken KTester tests (74.7%), against 89 of 195 for TestPilot (45.6%) and 247 of 581 for Dev (42.5%).
2. **Regeneration at the releases raises the survival rate of every group, but for KTester and TestPilot it does not raise changed-line coverage.** The sets generated at #231 (32b011eb) pass at 98.2%, 89.6%, 93.9% and 97.0% at the last commit. Against one-time generation the changed lines executed rise by 282 for Dev and by 107 for Ouédraogo, but fall by 25 for KTester (1,790 to 1,765) and by 48 for TestPilot (1,775 to 1,727). In the earlier runs, where a test was not run again after its first failure, the same comparison gave a rise of 115 for KTester (1,641 to 1,756) and of 86 for TestPilot (1,636 to 1,722). The project lines executed at #299 rise for every group, by 1,312, 439, 213 and 110 lines (Table 3).
3. **In the LLM groups a small part of the tests executes the changed lines.** Half of all pairs in which a test executes a changed line come from 38 of the 1,114 Ouédraogo tests (3.4%), 163 of the 2,105 KTester tests (7.7%) and 211 of the 1,097 TestPilot tests (19.2%), against 276 of the 1,015 Dev tests (27.2%). In the pairs in which the test executes a changed line, a Dev test executes on average 28.32% of the commit's changed lines and a TestPilot test 26.03%, but an Ouédraogo test 14.84% and a KTester test 15.56%.
4. **In every group, Dev included, one test alone executes most of the changed lines that all tests of the group execute together.** Taking at each commit only the test that executes the most changed lines gives 1,853 of the 2,518 lines of the Dev union (73.6%), 921 of 1,225 for Ouédraogo (75.2%), 1,261 of 1,790 for KTester (70.4%) and 1,445 of 1,775 for TestPilot (81.4%). The union therefore does not show how many tests execute a changed line: at a commit that is a median of 263 Dev tests against 3, 21 and 35 tests of the LLM groups.

## Limitations

1. The survival rate is now the share of tests passing at a commit, so it is not comparable with the survival rates of the earlier reports. The runs on the other projects were measured without re-running and have not been measured again, so it is not known whether the survival rates of developer and LLM tests move closer there as well.
2. Per-test changed-line coverage counts only the lines changed within the 300 commits. A test of code that does not change in the range executes no changed line, so the values depend on the range and say nothing about code that did not change. A line on which an exception is thrown can be recorded as not executed, which affects failing tests.
3. Tests whose result changes back and forth are not treated separately. 42 tests broke more than once (Dev 12, Ouédraogo 1, KTester 25, TestPilot 4); one Ouédraogo test fails at #1, #46, #106, #292 and #295 and passes in between, and is counted as not passing at #299.
4. 30 commits do not build, carry the previous result and are left out of both coverage measurements. One project, one model and one generation run per generation point; the 50% policies were exercised only by Dev (the lowest survival rate of an LLM group is 65.3%).

## Repository

Report: https://github.com/Hamjoon/test-survival-reports, `2026-12-week1-json-io-rerun-broken/json-io-rerun-broken-report.md` (this file). Experiment branch: https://github.com/Hamjoon/json-io/tree/experiment/2026-12-week1-json-io-rerun-broken, with the one-time-generation run in `experiments/commit-survival/` and the policy run in `experiments/regen-policies/`.

- Table 1: the survival count without re-running and Table 2 from `experiments/commit-survival/results/table5-test-outcomes.md`; passing and lowest values and the comparison with Dev at each evaluated commit from `survival.csv` and `table1-survival-by-event.md`; changed lines from `experiments/regen-policies/results/policy/summary.csv`; project lines from `coverage-total.md`. The coverage rows without re-running: `experiments/regen-policies/results/policy/summary.csv` and `none/coverage-total.csv` of https://github.com/Hamjoon/json-io/tree/experiment/2026-11-week3-json-io-all-classes (Ouédraogo, KTester) and https://github.com/Hamjoon/json-io/tree/experiment/2026-11-week4-json-io-testpilot (TestPilot, Dev).
- Table 3: `experiments/regen-policies/results/policy/summary.csv`; whole-project coverage in `<policy>/coverage-total.md`; set sizes and the values at #118 to #120 in `<policy>/survival.csv` and `<policy>/table1-survival-by-event.md`; regeneration commits in `plan.md`.
- Table 4: rows 1 to 5 and 7 from `experiments/commit-survival/results/table6-per-test-changed-line-coverage.md`; rows 6 and 9 from the columns `touching` and `max_covered` of `per-test-changed-lines-commits.csv`; row 8 from the column `commits_touching` of `per-test-changed-lines-tests.csv`.
- Observation 1 and limitation 3: `experiments/commit-survival/results/state-changes.csv`, `test-outcomes.csv`, `table2-breaking-commits.md`; commit subjects in `survival.csv`.
- Classes given to the generators: `experiments/commit-survival/population/scope.md`. Commits that do not build: `experiments/commit-survival/results/consistency.md`.
