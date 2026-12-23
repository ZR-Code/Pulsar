# Pulsar plan (M0)

Status: M1 not approved. M0.5 (section 12) comes first. No product code exists.

## 1. Summary

- **Goal:** `pulsar-check` tells a coding agent, within seconds, whether its change works, without false confidence.
- **The original selection design does not work well enough.** A cautious, file-level `ast` import graph selects a median of 99% to 100% of tests in 8 of 12 real projects.
- **Proposed change:** record what each test actually uses during a normal run, and select from that record plus the graph.
- **This only helps some projects.** Under rules safe enough for our main rule, the median edit selects about 2% of tests in networkx, but the full suite in werkzeug and httpx.
- **5x on every ordinary project looks unlikely.** 5x on large projects made of loosely connected parts looks possible.
- **Existing tools cover much of this.** The unfilled gap is honesty about what was not checked, not selection.
- **Recommendation:** build M1 only, as an experiment with a hard stop (section 7).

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
3. **Tightly connected:** the static graph in section 3 selects a median of at least 90% of tests. At least 3 must qualify.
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

- **Edits:** at least 50 recent real commits per project that change source files, applied to the pinned commit (by undoing them) so one recorded baseline serves all. Commits that no longer apply cleanly are skipped and counted.
- **A** full suite, serial. **B** full suite with pytest-xdist, `-n 8` on 8 cores. **C** pytest-testmon. **D** the safe rules in section 4. **E** D's order, running everything.
- **Simulated times** add measured per-test times to measured start-up, collection and recording costs. They are always labelled. At least 5 edits per project are also run for real with C and D.
- **Bugs:** at least 10 per project, spread over function bodies, module level, data files, dynamic imports, cached values and import-time code where the project has them. The full suite is the reference. Tests that already fail are excluded and listed.
- **Reported:** median, slowest tenth, first-run cost, time to first failure, missed failures, and how often exit code 4 would appear.

### Decision rules, fixed

- **GO** to M1: D is at least 5x faster than A at the median on 3 or more of the 6, clearly beats B on those, and has no unexplained misses. "Clearly beats" means at most half of B's median time.
- **RETHINK:** D fails, but E shows the first failure in under 10% of full-suite time on 4 or more. Then propose a smaller tool.
- **STOP** otherwise, and draft what could be contributed to pytest-testmon, without posting it.
- The safety rules are not weakened to reach a target.
