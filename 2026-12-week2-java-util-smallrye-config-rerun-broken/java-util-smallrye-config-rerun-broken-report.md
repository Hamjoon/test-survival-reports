# Do LLM-generated tests survive at a higher rate than developer tests but cover less of the changed code? java-util and smallrye-config, all classes, 300 commits each, four regeneration policies

## Key findings

1. **The projects differ, but LLM-generated tests tend to survive at a higher rate than developer tests: on java-util and smallrye-config, as on json-io, the highest survival rate at the last evaluated commit belongs to an LLM group (TestPilot), not to Dev.** On java-util all three LLM groups are above Dev at the last evaluated commit, but on smallrye-config only TestPilot is. On java-util 612/1,185 (51.6%) of the Dev tests pass at #293 (586c73d4), against 2,423/3,517 (68.9%) for Ouédraogo, 5,501/7,907 (69.6%) for KTester and 2,678/3,014 (88.9%) for TestPilot. On smallrye-config the values at #300 (98fe01ed) are 355/458 (77.5%), 494/1,094 (45.2%), 1,844/2,507 (73.6%) and 654/792 (82.6%). With json-io, measured the same way (71.3%, 65.3%, 71.2%, 83.8%), TestPilot is above Dev on all three projects, and Ouédraogo and KTester are above Dev on java-util only (Table 2).
2. **The developer tests cover more of the changed lines than every LLM group on both projects, but the gap is 26.5 to 69.3 points on smallrye-config and 1.8 to 13.3 points on java-util.** On smallrye-config Dev executes 81.8% of the changed lines against 12.5%, 38.7%, 55.4%; on java-util 53.6% against 40.3%, 50.4%, 51.8%. Whole-project coverage near the end of the range is also highest for Dev on smallrye-config (77.4%, 20.4%, 45.9%, 58.1%), but on java-util KTester and TestPilot are above Dev (58.6% and 60.2% against 52.9%); 564 of the 1,185 Dev tests do not compile at the last evaluated commit and are not run (Tables 1 and 3).

## Question

A test set generated at a starting commit *t* breaks as the code moves on. On java-util and smallrye-config, with tests generated for every class: (1) how do developer tests and LLM-generated tests compare in survival rate and in coverage of the changed lines, and what does regeneration change; (2) how much of the changed code does a single test execute?

## Setup

- **Projects.** Commit #*n* is the *n*-th first-parent commit after *t*. Commits that change neither production code nor a build file are skipped.

|  | java-util (`jdereg/java-util`) | smallrye-config (`smallrye/smallrye-config`, module `implementation`) |
|---|---|---|
| *t* | 2.18.0 (a85c604f, 2024-10-17) | 3.6.0 (838b091d, 2024-02-28) |
| Range | 300 commits to 2025-06-15 | 300 commits to 2025-08-21 |
| Skipped commits | 58 | 77 |
| Commits that do not build (carry the previous result) | 6 | 0 |
| Evaluated commits | 236 | 223 |
| Last evaluated commit | #293 (586c73d4) | #300 (98fe01ed) |
| Classes given to the generators | all 102 classes with a method to test (1,118 methods) | all 42 classes with a method to test (387 methods) |
| Regeneration releases | 3.0.2, #125 (90f7195e); 3.3.2, first buildable commit #213 (de0b2f91) | 3.9.0, #80 (730e4d33); 3.12.0, #212 (c3a40e41) |

- **Groups** (test methods that passed one run at *t*; the same model, gpt-oss-120b, for the three generators; all sets were generated for this run): Dev, all developer tests of the project as they are at *t*; Ouédraogo (Ouédraogo et al., EMSE 2026, five prompt templates, one generation round); KTester (Li et al., ICSE 2026, the released tool with three repair rounds); TestPilot (Schäfer et al., TSE 2024, implemented for Java inside the experiment tool).
- **Group size.** The generated groups are larger than Dev: on java-util Dev has 1,185 tests, Ouédraogo 3,517, KTester 7,907 and TestPilot 3,014; on smallrye-config Dev has 458, Ouédraogo 1,094, KTester 2,507 and TestPilot 792. The KTester groups are larger than in the earlier runs because more of its test files compile: on java-util 984 of the 1,118 KTester test files compile (88.0%), against 343 of 1,118 (30.7%) in the earlier java-util run with the same model and settings. In that run the repair stage of KTester stopped with an error after 8 of the 1,118 test classes, so the other files were not repaired; the fault was corrected before this run.
- **Measurements** (the same as in the json-io run compared in Table 2). Survival: every test is judged at every evaluated commit (passes, fails when run, does not compile), and the survival rate at a commit is the number of tests passing there divided by the number of tests at *t*. Changed-line coverage: the executable lines changed at a commit that are executed by the tests that run at that commit, passing or failing. Per-test changed-line coverage: for one test at one commit, the share of that commit's changed lines that this test executes. Whole-project line coverage at *t* and near the end of the range.
- **Regeneration policies.**

| Policy | When | What |
|---|---|---|
| One-time generation | at *t* only | the set generated at *t* is kept for the whole range |
| Regenerate at two releases | the releases nearest to one third and two thirds of the range (table above) | the group is discarded and generated again; Dev is re-established from the developer tests of that commit |
| Reset when 50% broken | the first commit where fewer than half of the group's tests pass: Ouédraogo on smallrye-config at #114 (3bb973af); not reached by any other group | the same |
| Fill when 50% broken | the same commit | new tests are generated for the tests that do not pass at that commit; Dev stays the set of *t* |

## Results

The per-commit series (survival and changed-line coverage under each policy, whole-project coverage, and per-test coverage by commit) are in the shared spreadsheet, one tab per project: https://docs.google.com/spreadsheets/d/1tkDp6eaguvMfd39-ofUQqogh7rlzpV9hkctU5vql7NE/edit.

**Table 1. Survival and coverage, one-time generation.** On java-util the changed lines are those of the 196 commits at which all four groups have a coverage measurement, and the whole-project value near the end is taken at #289 (6b69e7e0), the last evaluated commit at which all four groups have one under both policies of Table 4 (limitation 1).

| Project | Measure | Dev | Ouédraogo | KTester | TestPilot |
|---|---|---:|---:|---:|---:|
| java-util | Tests at *t* | 1,185 | 3,517 | 7,907 | 3,014 |
|  | Survival rate at #293 | 612 (51.6%) | 2,423 (68.9%) | 5,501 (69.6%) | 2,678 (88.9%) |
|  | Evaluated commits (of 236) with a higher survival rate than Dev |  | 229 | 227 | 227 |
|  | Changed lines executed (of 12,718) | 6,819 (53.6%) | 5,123 (40.3%) | 6,408 (50.4%) | 6,588 (51.8%) |
|  | Project lines executed at *t* (of 7,245 executable lines) | 5,851 (80.8%) | 5,387 (74.4%) | 5,768 (79.6%) | 5,627 (77.7%) |
|  | Project lines executed at #289 (of 10,615 executable lines) | 5,614 (52.9%) | 5,247 (49.4%) | 6,220 (58.6%) | 6,390 (60.2%) |
| smallrye-config | Tests at *t* | 458 | 1,094 | 2,507 | 792 |
|  | Survival rate at #300 | 355 (77.5%) | 494 (45.2%) | 1,844 (73.6%) | 654 (82.6%) |
|  | Evaluated commits (of 223) with a higher survival rate than Dev |  | 0 | 0 | 209 |
|  | Changed lines executed (of 2,632) | 2,154 (81.8%) | 330 (12.5%) | 1,019 (38.7%) | 1,457 (55.4%) |
|  | Project lines executed at *t* (of 4,555 executable lines) | 3,806 (83.6%) | 2,313 (50.8%) | 2,429 (53.3%) | 2,743 (60.2%) |
|  | Project lines executed at #300 (of 5,034 executable lines) | 3,897 (77.4%) | 1,025 (20.4%) | 2,310 (45.9%) | 2,927 (58.1%) |

**Table 2. Survival rate at the last evaluated commit and changed-line coverage on json-io, java-util and smallrye-config, one-time generation.** The json-io values are those of the json-io run of December 2026, week 1 (same model, generators and measurements).

| Measure | Project | Dev | Ouédraogo | KTester | TestPilot | LLM groups above Dev |
|---|---|---:|---:|---:|---:|---:|
| Survival rate at the last evaluated commit | json-io | 71.3% | 65.3% | 71.2% | 83.8% | 1 of 3 |
|  | java-util | 51.6% | 68.9% | 69.6% | 88.9% | 3 of 3 |
|  | smallrye-config | 77.5% | 45.2% | 73.6% | 82.6% | 1 of 3 |
| Changed-line coverage | json-io | 53.9% | 26.2% | 38.3% | 38.0% | 0 of 3 |
|  | java-util | 53.6% | 40.3% | 50.4% | 51.8% | 0 of 3 |
|  | smallrye-config | 81.8% | 12.5% | 38.7% | 55.4% | 0 of 3 |

**Table 3. Outcomes of the tests of *t* as the code changes, one-time generation.**

| Project | Group | Tests at *t* | Broke and pass again at the last evaluated commit | Do not pass at the last evaluated commit | of these, do not compile | of these, fail when run |
|---|---|---:|---:|---:|---:|---:|
| java-util | Dev | 1,185 | 14 (1.2%) | 573 (48.4%) | 564 | 9 |
|  | Ouédraogo | 3,517 | 151 (4.3%) | 1,094 (31.1%) | 999 | 95 |
|  | KTester | 7,907 | 78 (1.0%) | 2,406 (30.4%) | 2,089 | 313 (and 4 not run) |
|  | TestPilot | 3,014 | 65 (2.2%) | 336 (11.1%) | 130 | 206 |
| smallrye-config | Dev | 458 | 0 (0.0%) | 103 (22.5%) | 99 | 4 |
|  | Ouédraogo | 1,094 | 0 (0.0%) | 600 (54.8%) | 569 | 31 |
|  | KTester | 2,507 | 0 (0.0%) | 663 (26.4%) | 628 | 35 |
|  | TestPilot | 792 | 1 (0.1%) | 138 (17.4%) | 129 | 9 |

**Table 4. Regeneration at two releases: one-time generation → regeneration.** Survival is tests passing at the last evaluated commit / size of the last set. Dev is the developer tests of the regeneration commit, so its survival rate under regeneration is not comparable with one-time generation. On java-util the changed lines are those of the 157 commits at which all four groups have a coverage measurement under both policies, so the one-time values differ from Table 1.

| Project | Measure | Dev | Ouédraogo | KTester | TestPilot |
|---|---|---:|---:|---:|---:|
| java-util | Set size (*t* → first release → second release) | 1,185 → 1,406 → 1,678 | 3,517 → 3,060 → 3,165 | 7,907 → 6,957 → 7,593 | 3,014 → 2,902 → 3,083 |
|  | Survival at #293, one-time generation | 612/1,185 (51.6%) | 2,423/3,517 (68.9%) | 5,501/7,907 (69.6%) | 2,678/3,014 (88.9%) |
|  | regeneration | 1,616/1,678 (96.3%) | 2,893/3,165 (91.4%) | 7,395/7,593 (97.4%) | 2,950/3,083 (95.7%) |
|  | Changed lines executed (of 11,094) | 54.3% → 58.2% | 40.2% → 41.1% | 50.9% → 51.7% | 52.9% → 53.5% |
|  | Project lines executed at #289 (of 10,615) | 52.9% → 81.2% | 49.4% → 64.7% | 58.6% → 72.8% | 60.2% → 71.2% |
| smallrye-config | Set size (*t* → first release → second release) | 458 → 469 → 499 | 1,094 → 970 → 905 | 2,507 → 2,610 → 2,652 | 792 → 412 → 396 |
|  | Survival at #300, one-time generation | 355/458 (77.5%) | 494/1,094 (45.2%) | 1,844/2,507 (73.6%) | 654/792 (82.6%) |
|  | regeneration | 499/499 (100.0%) | 861/905 (95.1%) | 2,599/2,652 (98.0%) | 394/396 (99.5%) |
|  | Changed lines executed (of 2,632) | 81.8% → 81.8% | 12.5% → 16.9% | 38.7% → 51.6% | 55.4% → 57.1% |
|  | Project lines executed at #300 (of 5,034) | 77.4% → 84.4% | 20.4% → 46.4% | 45.9% → 65.0% | 58.1% → 57.6% |

The two 50% policies were triggered only by Ouédraogo on smallrye-config, at #114 (3bb973af), where 545 of its 1,094 tests pass. Reset: 717 of the 857 regenerated tests pass at the last commit (83.7%) and the changed lines executed rise from 330 to 539 of 2,632 (12.5% to 20.5%). Fill: 715 of 826 pass (86.6%) and the changed lines executed rise to 366 (13.9%).

**Table 5. Changed-line coverage per test, one-time generation.** A pair is one test at one commit with changed lines, where the test runs (passing or failing).

| Project | Measure | Dev | Ouédraogo | KTester | TestPilot |
|---|---|---:|---:|---:|---:|
| java-util | Pairs in which the test executes a changed line | 8,952 (5.5%) | 12,795 (2.1%) | 22,138 (1.6%) | 31,664 (5.5%) |
|  | Share of a commit's changed lines executed by one test, mean over all pairs | 1.18% | 0.43% | 0.30% | 1.33% |
|  | The same, mean over the pairs in which the test executes a changed line | 21.64% | 20.63% | 19.05% | 24.36% |
|  | Tests that execute a changed line at a commit, median over the commits with changed lines | 27.5 | 26 | 44 | 37 |
|  | Tests that execute no changed line at any commit | 401 (33.8%) | 1,765 (50.2%) | 4,681 (59.2%) | 586 (19.4%) |
| smallrye-config | Pairs in which the test executes a changed line | 12,926 (34.4%) | 1,084 (1.7%) | 9,394 (4.8%) | 6,211 (9.2%) |
|  | Share of a commit's changed lines executed by one test, mean over all pairs | 14.69% | 0.55% | 1.02% | 3.43% |
|  | The same, mean over the pairs in which the test executes a changed line | 42.65% | 32.81% | 21.23% | 37.18% |
|  | Tests that execute a changed line at a commit, median over the commits with changed lines | 120.5 | 0 | 16 | 19 |
|  | Tests that execute no changed line at any commit | 66 (14.4%) | 754 (68.9%) | 1,473 (58.8%) | 279 (35.2%) |

## Observations

1. **On both projects most broken tests stop compiling, and they break one class at a time.** Stopping to compile is the first failure of 97/103 (94.2%) for Dev, 569/600 (94.8%) for Ouédraogo, 624/663 (94.1%) for KTester, 129/139 (92.8%) for TestPilot on smallrye-config, and of 556/587 (94.7%) for Dev, 945/1,245 (75.9%) for Ouédraogo, 1,927/2,484 (77.6%) for KTester, 74/401 (18.5%) for TestPilot on java-util. On java-util three developer test classes account for 402 of the 587 Dev tests that broke: 265 tests of `ConverterTest` stop compiling at #18 (b986072f), 76 of `TestCaseInsensitiveMap` at #11 (3df008a7) and 61 of `TestStringUtilities` at #273 (afe8805a). On smallrye-config 569 of the 600 broken Ouédraogo tests stop compiling, among them 129 tests of three classes at #22 (d447b0c3) and all 98 tests of `NameIterator` at #111 (18ea9165). On java-util the tests that broke at #193 (e47d3705) (Dev 14, Ouédraogo 153, KTester 54, TestPilot 28, all failing when run) pass again at #194 (21ed2110); this is the largest group of tests that pass again on either project.
2. **Regeneration at the two releases raises the survival rate of every group to 91.4% or more, but Dev still covers the most changed lines on both projects.** After regeneration Dev executes 58.2% of the changed lines on java-util against 41.1%, 51.7%, 53.5%, and 81.8% on smallrye-config against 16.9%, 51.6%, 57.1%. The gains of Ouédraogo, KTester and TestPilot are 0.9, 0.8, 0.7 points on java-util and 4.4, 12.8, 1.8 points on smallrye-config. Whole-project coverage near the end rises for every group on java-util, by 28.3, 15.3, 14.2, 11.0 points, and on smallrye-config for Dev, Ouédraogo and KTester, but not for TestPilot (58.1% to 57.6%), whose regenerated sets are about half the size of the set of *t* (limitation 2) (Table 4).
3. **Measured per test, the developer tests are far ahead of the LLM tests on smallrye-config, as on json-io, but not on java-util.** One test at one commit executes on average 14.69% of that commit's changed lines for Dev on smallrye-config against 0.55%, 1.02%, 3.43% (json-io: 10.90% against 0.19%, 0.62%, 2.75%). On java-util the values are 1.18% against 0.43%, 0.30%, 1.33%, with TestPilot above Dev. At a commit a median of 120.5 Dev tests execute a changed line on smallrye-config against 0, 16, 19; on java-util 27.5 against 26, 44, 37 (Table 5).

## Limitations

1. On java-util the lines executed by each test were not recorded at some commits, and no coverage could be computed there: at 6 commits for TestPilot under one-time generation, and at 40 commits for TestPilot, 15 for KTester and 6 for Ouédraogo under regeneration at two releases. Under regeneration at two releases, one test JVM ended with a StackOverflowError at these commits; its tests were run again for their verdict, but the lines they execute were not recorded. Which test causes the error was not determined. Changed-line coverage is summed over the commits at which all four groups were measured (12,718 of 12,884 lines in Table 1, 11,094 in Table 4), and the whole-project value is taken at #289 instead of the last evaluated commit #293. Survival is not affected.
2. At the regeneration commits TestPilot received one model answer per method instead of two, to shorten the run, so the regenerated TestPilot sets are smaller and their coverage can be lower than with the setting of *t*. On smallrye-config TestPilot has 792 tests at *t*, 412 after the first regeneration and 396 after the second.

## Repository

Report: https://github.com/Hamjoon/test-survival-reports, `2026-12-week2-java-util-smallrye-config-rerun-broken/java-util-smallrye-config-rerun-broken-report.md` (this file). Experiment branches: https://github.com/Hamjoon/java-util/tree/experiment/2026-12-week2-java-util-rerun-broken and https://github.com/Hamjoon/smallrye-config/tree/experiment/2026-12-week2-smallrye-config-rerun-broken, each with the one-time-generation run in `experiments/commit-survival/` and the policy run in `experiments/regen-policies/`.

- Tables 1 and 4: `experiments/commit-survival/results/survival.csv`, `changed-lines.csv`, `coverage-total.md`; `experiments/regen-policies/results/policy/summary.csv`, `release-reset/survival.csv`, `release-reset/coverage-commits.csv`, `release-reset/coverage-total.md`. Commits without a coverage measurement: `experiments/regen-policies/results/policy/<policy>/coverage-missing.csv`. Whole-project coverage of java-util at #289: the shared spreadsheet, tab java-util, Table 5 (counted from the per-test line records of the full results; the branch files give the values at *t* and at #293).
- Table 2: Table 1 of this report; json-io row from `2026-12-week1-json-io-rerun-broken/json-io-rerun-broken-report.md`, Table 1.
- Table 3 and observation 1: `experiments/commit-survival/results/table5-test-outcomes.md`, `test-outcomes.csv`, `state-changes.csv`, `table2-breaking-commits.md`.
- Table 5: `experiments/commit-survival/results/table6-per-test-changed-line-coverage.md`; the median from the column `touching` of `per-test-changed-lines-commits.csv`.
- 50% policies: `experiments/regen-policies/results/policy/summary.csv`, `half-reset/survival.csv`, `half-fill/survival.csv`, `plan.md`.
- KTester files that compile: `experiments/commit-survival/generated/ktester/round1/funnel.md`; the earlier run: the same file in https://github.com/Hamjoon/java-util/tree/experiment/2026-11-week2-java-util-all-classes.
- Classes given to the generators: `experiments/commit-survival/population/scope.md`. Skipped commits: `experiments/commit-survival/results/skipped-commits.csv`. Commits that do not build: `experiments/commit-survival/results/consistency.md`.
