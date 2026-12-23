# Pulsar plan (M0)

Status: M0.5 is finished and its result is **STOP** (section 13). M1 is not approved. No product code exists.

## 1. Summary

- **Goal:** `pulsar-check` tells a coding agent, within seconds, whether its change works, without false confidence.
- **The original selection design does not work well enough.** A cautious, file-level `ast` import graph selects a median of 99% to 100% of tests in 8 of 12 real projects.
- **Proposed change:** record what each test actually uses during a normal run, and select from that record plus the graph.
- **This only helps some projects.** Under rules safe enough for our main rule, the median edit selects about 2% of tests in networkx, but the full suite in werkzeug and httpx.
- **5x on every ordinary project looks unlikely.** 5x on large projects made of loosely connected parts looks possible.
- **Existing tools cover much of this.** The unfilled gap is honesty about what was not checked, not selection.
- **Recommendation after M0.5:** do not build M1. The original M0 recommendation, M1 as an experiment with a hard stop, is replaced by section 13.

## 2. What exists today

Tried on a 26-test-file fixture project with 12 seeded changes and one no-change case (December 2026).

| Tool | Does well | Falls short of the goal |
|---|---|---|
| pytest-testmon 2.4.2 | Mature. Records executed code per test, so selection is precise. Caught dynamic imports and conftest fixtures. | Exit 0 with "no tests ran" on three real breakages: data file, code run in a subprocess, new file that breaks a source-scanning test. Must be installed in the project's environment. |
| pytest-impacted 0.47.3 | Very close to our original brief: git diff, AST graph, conftest and lockfile rules, branch mode. Active. | Exit 0 with "206 deselected" on five real breakages with default options (four with its strictest graph options). Needs the package name configured. Shares the static-graph limit in section 3. |
| pytest-picked 0.5.1 | Simple. | Runs changed test files only. Ran nothing for a source change (exit 5). |
| fastgate 0.6.2 | Short agent output, distinct "could not run" exit code, machine-wide queue, many languages. | Its README says that after an edit only Rust and Go run just what the edit can reach; a Python target runs again in full. **Not run by us:** it insists on the real home folder, which our sandbox blocks. This row is from its docs. |

pytest-impacted was not in the brief. It is the closest match to it.

Exit codes from the fixture project ("miss" means exit 0 while the full suite failed):

| Breakage | full | testmon | impacted | impacted, strict |
|---|---|---|---|---|
| Transitive source bug | fail | fail | fail | fail |
| Dynamic import, f-string name | fail | fail | **miss** | **miss** |
| JSON data file | fail | **miss** | **miss** | **miss** |
| App code used only by a conftest fixture | fail | fail | **miss** | fail |
| Code run in a subprocess | fail | **miss** | **miss** | **miss** |
| New file breaks a source-scanning test | fail | **miss** | **miss** | **miss** |
| Conftest, syntax error, deleted or renamed module, pytest config | fail | fail | fail | fail |
| Changed file that no test covers | pass | exit 0 | exit 0 | exit 0 |

pytest-impacted documents the data-file and conftest cases and has options for them (`--impacted-invalidate-all`, `--impacted-conftest-imports`). The point is the default: an agent sees exit 0.

**Does one already meet the goal?** No. testmon is close on selection. If you want precise selection only, use testmon. Contributing upstream is a real alternative (section 9, question 1).

## 3. Evidence that changed the design

### Static import graph

We parsed 12 projects and replayed about 100 to 3,600 recent commits each. Cells show the median share of tests selected when one source file changes.

| Project | Names only | + parent `__init__` | + widen for dynamic imports |
|---|---|---|---|
| poetry | 0% | 0% | 0% |
| sqlfluff | 0% | 0% | 100% |
| beets | 2% | 2% | 100% |
| scrapy | 5% | 5% | 100% |
| black | 95% | 99% | 99% |
| werkzeug | 98% | 100% | 100% |
| celery, dask, httpx, networkx, sphinx, xarray | 100% | 100% | 100% |

- Tests import a package's front door (`import httpx`), and that imports everything.
- One reachable dynamic import with an unknown target widens almost everything.
- Resolving re-exported names helped networkx (2%) and httpx (53%) but not the others, and is not proven safe.

So "if unsure, run more" and "5x faster" cannot both hold with this graph alone.

### Recorded use

We ran three suites with a throwaway plugin using `sys.monitoring` and an audit hook, then replayed real commits.

| | networkx | werkzeug | httpx |
|---|---|---|---|
| Tests recorded | 9,284 | 987 | 1,418 |
| Median selected, by file | 0.4% | 25% | 28% |
| Median selected, by function | 0.2% | 22% | 21% |
| Body-only edits, by function | 0.1% | 0.7% | 11% |
| Edits touching module or class level | 35% | 85% | 81% |
| Module-level edits run the full suite: median | 0.4% | 100% | 100% |

Recording cost was too small to measure on httpx and werkzeug (4.3 s against 4.8 s; 94.8 s against 94.6 s, dominated by timeouts). It was not measured on networkx.

### Recorded use, with safe rules

The review (section 11) showed that "tests that executed the function" is not enough. We measured again, adding shared import-time work and functions that can call the changed one, and running everything for module-level edits.

| Median share of tests selected | networkx | werkzeug | httpx |
|---|---|---|---|
| Tests that executed the function; full suite for module-level edits | 0.4% | 100% | 100% |
| + shared work + possible callers (**the proposed rules**) | 2.1% | 100% | 100% |
| + narrowing simple module-level edits (not proven safe) | 1.0% | 100% | 100% |
| Edits selecting at most 20% of tests, proposed rules | 59% | 7% | 2% |

The cause is the edits: 85% of werkzeug's and 81% of httpx's touch module or class level (signatures, decorators, constants, new methods). Both suites also finish in about 5 seconds here, so they gain little from selection anyway. We have not yet measured a slow, tightly connected project.

Limits: edits to existing source files only, so new files and data files are not counted. No bugs were seeded. Shares count tests, not time. The record comes from today's code, replayed against older commits. An agent's small edits may differ from whole commits. A few sandbox-related failures occurred, and werkzeug's live-server tests were left out.

## 4. Proposed design

### Flow

1. **changes**: git finds modified, staged, untracked, renamed and deleted files, against `HEAD` or the merge base with `--base <ref>`.
2. **graph**: `ast` parses project files, never importing them. Each edit is classed as comment-only, function body, or module/class level.
3. **selection**: combines the recorded map and graph. Every selected test has a reason, shown by `--explain`.
4. **runner**: runs the project's own pytest and loads our plugin from Pulsar's folder through `PYTHONPATH` and `-p`. Nothing is installed in the project.
5. **report**: text and versioned JSON, from plugin data, never from terminal text.

pytest-specific code stays behind one `Runner` interface.

### The recorded map

- For each test: functions executed, project files opened, and whether it started a subprocess.
- A **shared bucket** holds everything that ran during import, collection, wide fixtures or between tests. A change to anything in it runs the full suite.
- It stores dependencies, never results, so no pass is ever reused. It lives under the git directory, outside the working tree.
- An entry is valid only if every file it depends on has the recorded hash. This also catches branch switches and edited gitignored files that a test used.
- Only a test that ran to completion and passed replaces its entry. Skipped, failed or interrupted tests keep the old entry and always run next time. No pass is reused.
- The map is saved as tests finish, so an interrupted first run resumes.
- **No map yet:** the first run is the full suite, and says so. This breaks "within seconds" once per checkout.
- **Recording needs Python 3.12+ in the project** (`sys.monitoring`). On 3.11 v0.1 runs the full suite with short output and says why. Older versions exit 2.

### Selection rules

Start strict. Each later narrowing needs seeded bugs showing it is safe.

| Change | Tests run |
|---|---|
| Function body | Tests that executed it, or any function that mentions it by name, directly or through others. Full suite if one is in the shared bucket |
| Module or class level, decorators, signatures, docstrings | Full suite |
| New undecorated top-level function, no name collision, module not star-imported | Nothing on its own account, but it counts as uncovered unless a selected test executes it |
| Any other new function, method or class | Full suite |
| Comments and formatting only | Tests that opened the file as text |
| Any changed Python file | Also every test that opened it as text |
| New, deleted or renamed file; any data file or template | Full suite |
| Documentation no test opened | Nothing; listed in the report |
| `conftest.py`, pytest or packaging config, lockfile, plugin, compiled extension, `.pth` | Full suite |
| File that does not parse | Reported as a failure with file and line |
| New or edited test, last-failed test, test with no valid entry | Always |
| Test that starts a subprocess | Always, on any Python change |
| Interpreter or installed packages changed since recording | Full suite |

Selected tests run most-relevant first, so a failure shows early even when everything must run.

### Known holes

- Calls that are neither recorded for that test nor visible by name, combined with a hand-written cache.
- Threads or processes that outlive a test.
- Behaviour that depends on environment, time, network, random values or test order.
- Files that are only checked for existence, or read by C extensions: Python's audit hook does not see these. Creating or deleting a file that git sees still runs the full suite.
- Gitignored files that no test was seen opening.

### Result meanings

| Exit | Meaning |
|---|---|
| 0 | Every selected test finished, at least one ran and passed, and every changed file was covered |
| 1 | A test failed, or a changed file does not parse |
| 2 | Tool, git, environment or pytest collection error, or a selected test has no outcome |
| 3 | Nothing verified: no changes, no related tests, or all related tests skipped |
| 4 (**new, needs approval**) | Partly verified: what ran passed, but a changed file had no related test that ran, or the run was cut short |

- A failure always wins over codes 2, 3 and 4.
- The headline counts skipped and expected-failure tests, and names removed or newly skipped ones.
- Every partial run ends with what was not run.
- Failures are described as possibly older than the change, because Pulsar has no baseline.
- Files are hashed before and after. If they change during the run, a pass becomes exit 3.
- Project pytest options need explicit handling: coverage thresholds on a subset, `-m`, `--maxfail` and pytest-xdist.

## 5. Stack

Python 3.11+, uv, pytest, ruff, mypy, MIT. **No runtime dependencies**: the standard library covers `ast`, git calls, JSON and SQLite. The injected plugin must run on the project's Python, so it stays small and dependency-free.

## 6. Milestones

- **M1. Thin version:** changes, map, the strict rules in section 4, text report, exit codes, one fixture project. Includes every case the review reproduced. Ends with the early test in section 7.
- **M2. Trustworthy selection:** all fixtures in the brief, safe narrowing of the strict rules, pytest-xdist and project options. Adversarial review, plus Luna's list.
- **M3. Prove it or drop it:** as in the brief. Needs Docker or another container tool.
- **M4. Ready to share:** only if M3 passes.

`--json`, `--base`, `--all` and `--explain` start in M1 as thin paths and are completed in M2.

## 7. Biggest risk, tested early

**Risk:** rules cautious enough to miss nothing select too much to be fast. Section 3 shows this already happens on two of three projects.

**Test, at the end of M1:** three projects at pinned commits: networkx, one slow and tightly connected project, and one more with a suite over a minute.

- Seed 30 bugs in each: function bodies, module level, data files, dynamic imports, cached values and import-time code. Compare with the full suite.
- Replay at least 50 real commits in each for time, including the slowest tenth and the first-run cost.

**Decision:**

- Any missed failure counts, explained or not. Fix it before going on. Zero misses in 90 bugs still allows a true miss rate of about 3%.
- Under 3x median on two or more projects: stop, and offer our test cases to testmon.
- 5x on only one: continue only if you accept a tool for that kind of project.
- 5x on two or more: continue to M2.

## 8. What would prove the idea wrong

- Missed failures that no simple rule can fix.
- Median speed under 5x in M3, or agents no better off. A plain `pytest -q` pass on 206 tests printed only 3 KB, so token savings on passing runs may be small.
- Agents already choosing good tests themselves, leaving little time to save.
- testmon plus a short wrapper doing equally well in M3. That comparison is part of M3.

## 9. Open questions

1. **Go on with M1 as an experiment, or stop now?** Recommendation: M1 only.
2. **Is a stored dependency map acceptable?** "Result caching" is out of scope. This stores no results, but it is state. Without it, we would not continue.
3. **Add exit code 4, "partly verified"?** Recommendation: yes. Exit 0 with a warning is what we criticise in other tools.

## 10. M1 work breakdown

| Task | Who | Depends on |
|---|---|---|
| Project skeleton, data types, `Runner` interface, AGENTS.md | Opus 5.6 | none |
| changes, graph, selection | Opus 5.6 | skeleton |
| Recording plugin and map store | Opus 5.6 | skeleton |
| Runner: environment discovery, process handling, structured results | Sonnet 5.6 | skeleton |
| Report and CLI | Sonnet 5.6 | skeleton |
| Fixture project and seeded-bug scripts | GPT-6 Luna | skeleton |
| Integration, early test, pull request | Opus 5.6 | all |

Sonnet and Luna tasks run in separate worktrees with no shared files. Haiku is not needed.

## 11. Independent review

A separate Claude Opus 5.6 reviewer raised 15 findings and advised revising the plan before M1. We reproduced those marked "yes" ourselves; the others we accepted by reasoning.

| # | Finding | Reproduced | Change |
|---|---|---|---|
| 1 | Work that runs once is credited to one test or none | yes | Shared bucket, possible callers, full suite for data files |
| 2 | Exit 0 with uncovered changed files | no | Exit code 4 proposed |
| 3 | A new decorated function or subclass can break tests | yes | Full suite |
| 4 | Docstring and comment edits can break tests | yes | New rules for both |
| 5 | Existence checks are not recorded | yes | Full suite for new or deleted files |
| 6 | Skipped or failed tests leave incomplete records | no | Only complete passes replace an entry |
| 7 | Git misses ignored files and branch switches | no | Hash every recorded dependency |
| 8 | The go/no-go test could hardly fail | no | New criteria in section 7 |
| 9 | The first run may be cut off by an agent's time limit | no | Save as tests finish, and resume |
| 10 | pytest can exit 0 before all tests ran | yes | Every selected test needs an outcome |
| 11 | Old failures are confused with new ones | no | Rerun last failures, and say so in the report |
| 12 | The 3.11 fallback lost the protections | no | Full suite on 3.11 |
| 13 | Project pytest options distort partial runs | coverage case only | Explicit handling |
| 14 | "Files changed" could hide a failure | no | Failure always wins |
| 15 | Deleting a test can produce a pass | no | Headline names removed tests |

The safer rules removed most of the speed gain on werkzeug and httpx. That result is in section 3.

## 12. M0.5: settle the speed question

Written and committed before any speed or selection measurement for M0.5.

### Owner decisions

- A stored dependency map is allowed. It stays local, is never committed, and holds no results and no source code.
- Exit code 4 is approved. Documentation-only changes must not trigger it. We report how often real edits would.
- M1 waits for the result of this section.

### Project selection rule

1. **Pool:** the 12 projects from section 3, minus networkx, werkzeug and httpx.
2. **Eligible:** the serial suite runs in our sandbox with no outside network, takes over 60 seconds on this machine, and is not dominated by local servers or network waits.
3. **Tightly connected:** a median of at least 90% in the **"Names only"** column (the first) of the static graph table in section 3. At least 3 must qualify. The "+ parent `__init__`" column gives the same grouping. The last column would also call sqlfluff tight.
4. No project is swapped because of its result. If one cannot run, we say why.

| Project | Kind | Progress when stopped at about 60 s | Pinned commit |
|---|---|---|---|
| celery | tight | 28% done | `e24fb61da5c4` |
| dask | tight | 18% done | `b1e40047e49b` |
| sphinx | tight | 28% done | `456bf308c6fd` |
| xarray | tight | 10% done | `9e82a1087dd7` |
| poetry | loose | 54% done | `2ff8206a5117` |
| sqlfluff | loose | 20% done | `d3fcf2656efa` |

Not eligible: black (46 s) and beets (38 s) are too short. scrapy spends its time starting processes and local servers.

We already knew each project's static-graph result from section 3. We had no recorded, testmon or timing comparison for any of them.

### Method

**Variants**

- **A** full suite, serial. **B** full suite with pytest-xdist, `-n 8` on 8 cores. **C** pytest-testmon. **D** the safe rules in section 4. **E** the full suite, most relevant tests first. **F** E's order with `-n 8`, for information only.

**Edits**

- The 60 most recent non-merge commits before the pinned commit that change package source (at least 50 needed).
- Each edit is classified **forward**, from the commit's parent to the commit. Nothing is undone. The record comes from the pinned commit, which stands in for the record the parent would have had.
- An edit is **not judgeable** if D would depend on a function or file that no longer exists at the pinned commit. These are counted. Results are given with them (as full-suite runs) and without them.
- C cannot be judged forward without a new full baseline per edit. Its simulated selections undo the commit at the pinned commit, and are labelled backward. Its real sample is forward: undo, update testmon, reapply, measure.

**How D reads the section 4 table**

- The table is applied literally to whole commits, test files included. A new method in a test class or a new import in a test file therefore means the full suite.
- Only this literal reading decides. Two looser readings are reported for information: **D-t**, where a test file that nothing imports only reruns its own tests, and **D-src**, which ignores changes to test files.
- Tests that failed, were skipped or were expected to fail in the baseline always run.
- Documentation means files under `doc/` or `docs/`, and `.md`, `.rst` and top-level text files outside test folders.

**Exit code 4** is counted when a changed file that is not documentation was never executed, imported or opened by any test, or a new function is not executed by any test.

**E's order**

1. Edited tests.
2. Tests that executed a changed function. For other changes: tests that executed anything in the changed file, or opened it.
3. Tests that executed a possible caller.
4. Tests whose file reaches the changed file in the static graph.
5. Everything else, in the normal order.

Within groups 1 to 4, the quickest tests go first.

**Times**

- Simulated times add recorded per-test times to measured start-up, collection, selection and recording costs. They are always labelled.
- D's collection cost is the measured cost for one test file, plus the rest in proportion to the share of test files selected.
- At least 5 edits per project are run for real with C and D, unless stage 2 skips D.
- Timed runs run alone on the machine.

**Seeded bugs**

- At least 10 per project, made by a script with a fixed random seed: 4 in function bodies, 2 in module-level values, and 1 each in a data file, a dynamically imported module, a cached value and import-time code. If a project lacks a category, a function-body bug replaces it.
- A bug counts only if the full suite fails with it and still collects. Others are replaced by the next one from the script, and counted.
- The reference is the full suite with `-n 8`. Tests that fail without the bug are excluded and listed. Apparent misses are rerun alone to rule out flaky tests.
- Time to first failure is **measured** for B, E and F, and simulated for A, C and D.

### Stages

Results are committed after each stage. No rule changes once stage 1 starts.

1. Record each project once, and compute what D selects for every edit, with simulated times.
2. If 4 or more projects clearly cannot reach 5x in simulation, GO is impossible: skip the remaining D timing runs and say so. "Clearly" means a simulated median under 4x, both with and without edits that are not judgeable.
3. Always finish the seeded bugs and the time-to-first-failure comparison.

If something breaks, it is recorded and the other projects continue.

### Decision rules, fixed

- **GO** to M1: D is at least 5x faster than A at the median on 3 or more of the 6, clearly beats B on those, and has no unexplained misses. "Clearly beats" means at most half of B's median time.
- **RETHINK:** D fails, but on 4 or more projects both hold at the median across seeded bugs: E shows the first failure in under 10% of full-suite time (A), and E takes at most half of B's time to first failure. Then propose a smaller tool.
- **STOP** otherwise, and draft what could be contributed to pytest-testmon, without posting it.
- F does not change the decision.
- The safety rules are not weakened to reach a target.
- Agent sessions wait for a new approval, and only after GO or RETHINK.

## 13. M0.5 results

### Stage 1: what D would select

60 recent real commits per project, judged forward. Python 3.14, Apple M1 Pro (6 fast and 2 slow cores), on mains power, one run at a time.

| Project | Tests | A, full suite (measured) | First run with recording (measured) | D median (simulated) | D slowest tenth (simulated) | Speed against A | Edits needing the full suite |
|---|---|---|---|---|---|---|---|
| celery | 5,951 | 232 s | 230 s | 233 s | 233 s | 1.0x | 100% |
| dask | 18,270 | 838 s | 861 s | 865 s | 865 s | 1.0x | 100% |
| sphinx | 2,430 | 92 s | 93 s | 96 s | 96 s | 1.0x | 97% |
| xarray | 23,035 | 255 s | 272 s | 277 s | 277 s | 0.9x | 100% |
| poetry | 3,413 | 90 s | 91 s | 92 s | 92 s | 1.0x | 95% |
| sqlfluff | 25,423 | 557 s | 585 s | 588 s | 588 s | 0.9x | 100% |

- No edit's outcome depended on a function or file missing at the pinned commit, so none was marked "not judgeable". Results with and without such edits are the same.
- Recording cost 0% to 7% of the full run.

**Does this depend on how strictly the table is read?** No.

| Share of edits needing the full suite | celery | dask | sphinx | xarray | poetry | sqlfluff |
|---|---|---|---|---|---|---|
| D, literal rules | 100% | 100% | 97% | 100% | 95% | 100% |
| D-t, looser rule for test files | 97% | 98% | 97% | 98% | 85% | 100% |
| D-src, test files ignored | 97% | 98% | 97% | 98% | 85% | 100% |
| D-src, also ignoring shared code and text reads (not safe) | 53% | 85% | 87% | 68% | 62% | 88% |

Even the last, unsafe reading leaves the median edit at a full run on every project. The main cause is ordinary: most real commits touch an import, a decorator, a signature or a constant somewhere.

**Exit code 4** would appear on this share of edits: celery 43%, dask 40%, sphinx 28%, xarray 10%, poetry 13%, sqlfluff 8%. Many cases are configuration, lock files or separate integration tests that the unit tests never read. At the higher rates, agents would learn to ignore it.

### Stage 2: is GO still possible?

**No.** All 6 projects have a simulated median of about 1x, far under the 4x line. GO needs 3 projects at 5x. The remaining D timing runs are skipped.

### Stage 3: seeded bugs and time to first failure

10 accepted bugs per project, 60 in total. Times are medians in seconds. `*` means simulated.

| Project | A* | B | C, testmon | D* | E, test run only | E, with working out the order | F, with working out the order |
|---|---|---|---|---|---|---|---|
| celery | 132 | 16.8 | 2.7 | 134 | 8.5 | 10.6 | 15.0 |
| dask | 163 | 38.7 | 4.8 | 167 | 9.5 | 13.7 | 21.2 |
| sphinx | 52 | 12.2 | 2.9 | 54 | 3.9 | 5.8 | 8.3 |
| xarray | 64 | 19.2 | 6.4 | 68 | 9.2 | 13.1 | 19.5 |
| poetry | 12 | 10.6 | 3.2 | 13 | 4.1 | 5.0 | 8.4 |
| sqlfluff | 35 | 19.1 | 6.2 | 38 | 7.9 | 11.0 | 17.4 |

- C is measured for 45 of the 60 bugs. The other 15 selected too many tests (13) or passed a 400 s limit (2), and are simulated. A bug that testmon never shows counts as infinitely slow in C's median.
- A's simulated time was checked with one real run per project: within 11% on all six.
- F is slower than E everywhere, because starting 8 workers costs more than it saves.

**The RETHINK test.** It needs both conditions on 4 projects.

| Project | E as a share of A (under 10%) | E / B, test run only | E / B, with working out the order (at most 0.50) | Passes |
|---|---|---|---|---|
| celery | 4.6% | 0.51 | 0.63 | no |
| dask | 1.6% | 0.25 | 0.35 | **yes** |
| sphinx | 6.3% | 0.32 | 0.48 | **yes** |
| xarray | 5.1% | 0.48 | 0.68 | no |
| poetry | 5.6% | 0.39 | 0.48 | **yes** |
| sqlfluff | 2.0% | 0.41 | 0.58 | no |

The first column includes working out the order.

### Decision: STOP

- **GO fails:** D is about 1x on all 6 projects.
- **RETHINK fails, 3 of the 4 projects needed,** when E includes the time to work out its order.
- **This depends on one reading.** Section 12 says E's time is measured, but not whether working out the order counts. Without it, 5 projects pass and the result would be RETHINK. We count it because a user always waits for it.
- **It is close.** Resampling the 10 bugs per project gives 4 or more passes in about 22% of draws with the order counted, and 93% without. A faster ordering step (sqlfluff: about 1.6 s instead of 3.1 s) could tip it. We have not shown that this is possible.
- **What makes STOP the better call anyway:** testmon already shows the first failure sooner than E on all 6 projects, when it shows one. It also already has an option that reorders without skipping anything (`--testmon-noselect`). We did not measure that option.

### testmon on real edits

Undoing recent commits at the pinned commit (backward, simulated), plus 5 real forward edits per project.

| Project | A | B | First run | Edits that could be undone | Median* | Slowest tenth* | Speed against A* | Real sample, median (max) |
|---|---|---|---|---|---|---|---|---|
| celery | 232 s | 60 s | 272 s | 44 of 60 | 24 s | 131 s | 9.7x | 22 s (108 s) |
| dask | 838 s | 261 s | 1,214 s | 23 of 60 | 65 s | 770 s | 13x | 51 s (1,123 s) |
| sphinx | 92 s | 26 s | 151 s | 9 of 60 | 50 s | 115 s | 1.8x | 55 s (126 s) |
| xarray | 255 s | 83 s | 436 s | 18 of 60 | 27 s | 345 s | 9.4x | 40 s (435 s) |
| poetry | 90 s | 27 s | 107 s | 35 of 60 | 37 s | 93 s | 2.5x | 38 s (110 s) |
| sqlfluff | 557 s | 113 s | 1,292 s | 46 of 60 | 3 s | 526 s | over 100x | 169 s (416 s) |

- testmon is fast at the median, but in the real sample its slowest edit took longer than the full suite on 4 of 6 projects.
- Real times were 0.5 to 1.8 times the simulated ones. sqlfluff's sample happened to contain large edits, so its speed is very uncertain.
- poetry's own settings use `-m`, which makes testmon switch its selection off and run everything. Our poetry figures use `--testmon-forceselect`.

### Missed failures

**D:** none on 60 bugs. This proves little, because D ran the full suite for 59 of them.

**testmon:** failures missed on 15 of 60 bugs. On 5 of them it showed no new failure at all.

| Project | Changed file | Missed | Likely cause |
|---|---|---|---|
| sphinx | `tests/roots/test-domain-py/abbr.rst` | **2 of 2** | data file |
| poetry | `tests/installation/fixtures/extras-with-dependencies.test` | **64 of 64** | data file |
| sqlfluff | `test/fixtures/dialects/snowflake/create_clone.yml` | **1 of 1** | data file |
| sqlfluff | `dialects/dialect_bigquery.py`, module level | **39 of 39** | module imported once, on first use |
| sqlfluff | `dialects/dialect_exasol.py`, module level | **12 of 12** | module imported once, on first use |
| sqlfluff | `dialects/dialect_starrocks.py`, module level | 35 of 36 | module imported once, on first use |
| xarray | `core/formatting_html.py`, cached function | 24 of 25 | cached result |
| sphinx | `environment/__init__.py`, cached value | 88 of 292 | shared build |
| sphinx | `util/i18n.py` | 45 of 59 | shared build |
| xarray | `computation/rolling.py`, module level | 127 of 4,293 | not investigated |
| xarray | `backends/netCDF4_.py` | 40 of 784 | not investigated |
| dask | `array/overlap.py` | 14 of 51 | not investigated |
| dask | `dataframe/dask_expr/_expr.py`, cached value | 1 of 1,915 | not investigated |
| poetry | `utils/env/base_env.py`, import time | 14 of 1,890 | not investigated |
| celery | `result.py` | 5 of 128 | not investigated |

- Causes are read from the code and the bug type, not proven one by one.
- On the sphinx data file, testmon exited 0 with no tests run. On the other four silent bugs it exited 1, but only because of tests that already failed before the bug.

### Reasons to doubt these numbers

1. **The decision rests on one reading of the rule,** described above.
2. **10 small bugs per project.** They are one-line changes made by a script. Real mistakes are usually larger.
3. **E can invent failures.** Running sphinx in E's order with no bug at all gave 15 failures. In 2 of 10 sphinx bugs and 1 celery bug, E's first failure was not caused by the bug. All three were slower than their project's median, so the medians are not flattered. We checked an order with no bug for only three orders, in sphinx and celery.
4. **The ordering step is an unoptimised prototype.** Its time was measured separately, on 4 bugs for each large project and 10 for poetry and sphinx.
5. **testmon's simulated edits are a biased sample.** Only commits that could be undone cleanly count: 9 of 60 in sphinx.
6. **One machine.** B is noisy: the same three dask bugs gave 29, 52 and 26 s, then 45, 98 and 20 s.
7. **Only 60 bugs found by the full suite count.** 61 others were replaced: 50 not detected by any test, 10 broke collection and 1 hung.

### What went wrong during the measurement

- The Mac ran on battery for part of one night. Those timings were discarded and redone on mains power.
- Our script blocked Ctrl-C signals at first, which made one dask test fail wrongly. Three "bugs" were rejected because of it, and three accepted ones were run again.
- celery fails randomly with 8 workers. From the start of stage 3, every bug's failures (up to 100) were rerun on their own, and only repeating ones counted. This extends the flaky-test rule in section 12.
- The first timings of the ordering step were taken on a busy machine and replaced.

## 14. Draft: what we could offer pytest-testmon

**Not posted.** testmon's issue tracker has not been checked for these yet. That comes first.

1. **Say what was not checked.** When a changed file is one testmon does not track, such as a data file, print it instead of a plain "no tests ran". This is the smallest change and the most useful to an agent.
2. **Optionally track data files.** Record the project files each test opens, and select those tests when the files change. Our recorder did this at 0% to 7% extra time in total.
3. **Handle code that runs only once.** Imports on first use, cached results and shared fixtures are credited to the first test that triggers them. Later tests that depend on them are then skipped.
4. **Make "selection switched off" visible.** With `-m` in a project's settings and `-q`, everything runs with no explanation.
5. **Small test cases** for each point, rewritten from scratch, plus the three M0 cases: a data file, code run in a subprocess, and a new file that breaks a source-scanning test.
