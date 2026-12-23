# Pulsar plan (M0)

Status: proposed, waiting for approval. No product code exists.

## 1. Summary

- **Goal:** `pulsar-check` tells a coding agent, within seconds, whether its change works, without false confidence.
- **The original selection design does not work well enough.** A cautious, file-level `ast` import graph selects a median of 99% to 100% of tests in 8 of 12 real projects.
- **Proposed change:** record what each test actually uses during a normal run, and select from that record. Use the import graph for what recording cannot see, and as a safety net.
- **Existing tools cover much of this.** The unfilled gap is honesty about what was not checked, not selection.
- **The idea is unproven.** Section 7 has a cheap test that could end the project before M2.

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

- Recording cost was too small to measure on httpx and werkzeug (4.3 s against 4.8 s; 94.8 s against 94.6 s, dominated by timeouts). It was not measured on networkx.
- **The 5x target is at risk on small, tightly connected packages.** 21% to 25% of tests is only about 4x to 5x, before start-up time.

Limits: selection only, with no bugs seeded. Shares count tests, not time. The record comes from today's code, replayed against older commits. A few sandbox-related failures occurred, and werkzeug's live-server tests were left out.

## 4. Proposed design

### Flow

1. **changes**: git finds modified, staged, untracked, renamed and deleted files, against `HEAD` or the merge base with `--base <ref>`.
2. **graph**: `ast` parses project files, never importing them. Each edit is classed as comment-only, function body, or module/class level.
3. **selection**: combines the recorded map and graph. Every selected test has a reason, shown by `--explain`.
4. **runner**: runs the project's own pytest and loads our plugin from Pulsar's folder through `PYTHONPATH` and `-p`. Nothing is installed in the project.
5. **report**: text and versioned JSON, from plugin data, never from terminal text.

pytest-specific code stays behind one `Runner` interface.

### The recorded map

- For each test: functions executed, project files opened, folders listed, and whether it started a subprocess.
- Fixture activity is credited to every test that uses the fixture, not only the first.
- It stores dependencies, never results, so no pass is ever reused. It lives under the git directory, outside the working tree.
- Each check refreshes the tests it ran. Entries carry the content hash they were recorded against.
- **No map yet:** the first run is the full suite, and says so. This breaks "within seconds" once per checkout.
- Python 3.12+ uses `sys.monitoring`. For projects on 3.11, we measure `sys.setprofile`; if it is too slow, 3.11 uses the static graph only.

### Selection rules

| Change | Tests run |
|---|---|
| Function body | Tests that executed it |
| Module or class level (constants, decorators, signatures, new methods) | Tests that executed anything in the file, plus tests that can reach it in the import graph |
| New top-level function or class, no name collision | Tests of whatever now calls it; none on its own account |
| Data file or template | Tests that opened it. If none did: full suite |
| New, deleted or renamed file | Tests that listed that folder, tests that used the old path, and tests that reach either name in the graph |
| `conftest.py` | Every test below it |
| pytest or packaging config, lockfile, plugin, compiled extension, `.pth` | Full suite |
| File that does not parse | Reported as a failure with file and line, plus the tests that used it |
| New or edited test | Always |
| Test that starts a subprocess | Always, on any Python or data change |
| Test with no valid map entry | Always |
| Interpreter or installed packages changed since recording | Full suite |

The module-level row is cautious and, for facade packages, often means the full suite. Narrowing it is the main performance work, and each narrowing needs a mutation test showing it is safe.

### Known holes

- Code run once and cached for later tests (`lru_cache`, lazy globals): only the first test is seen executing it. Plan: treat functions with standard cache decorators as module level. Hand-written lazy globals remain a documented hole.
- Threads or processes that outlive a test, and work done at import time.
- Behaviour that depends on environment, time, network, random values or test order.
- Files read by C extensions, which do not trigger Python's audit hook.

### Result meanings

| Exit | Meaning |
|---|---|
| 0 | At least one related test ran, and all passed |
| 1 | A test failed, or a changed file does not parse |
| 2 | Tool, git, environment or pytest collection error |
| 3 | Nothing verified: no changes, no related tests, or all related tests skipped |

- If some changed files had related tests and others had none, exit is 0 but the report names each uncovered file. This is open question 3.
- Every partial run ends with what was not run.
- Files are hashed before and after. If they change during the run, the result is exit 3.

## 5. Stack

Python 3.11+, uv, pytest, ruff, mypy, MIT. **No runtime dependencies**: the standard library covers `ast`, git calls, JSON and SQLite. The injected plugin must run on the project's Python, so it stays small and dependency-free.

## 6. Milestones

- **M1. Thin version:** changes, map, function-body and file-level selection, full-suite fallback, text report, exit codes, one fixture project. Ends with the early test in section 7.
- **M2. Trustworthy selection:** all fixtures in the brief, plus those in section 2, the cache hole, fixture credit and stale maps. Adversarial review, plus Luna's list.
- **M3. Prove it or drop it:** as in the brief. Needs Docker or another container tool.
- **M4. Ready to share:** only if M3 passes.

`--json`, `--base`, `--all` and `--explain` start in M1 as thin paths and are completed in M2.

## 7. Biggest risk, tested early

**Risk:** rules cautious enough to miss nothing select too much to be fast.

**Test, at the end of M1:** on networkx and werkzeug at pinned commits, seed 30 small bugs each (half in function bodies, half at module or class level). Compare the full suite with `pulsar-check`.

- Any unexplained missed failure: stop and fix before M2.
- Median time under 3x faster on both projects: recommend stopping, or contributing to testmon.
- Between 3x and 5x: show you the numbers and decide together.

## 8. What would prove the idea wrong

- Missed failures that no simple rule can fix.
- Median speed under 5x in M3, or agents no better off. A plain `pytest -q` pass on 206 tests printed only 3 KB, so token savings on passing runs may be small.
- Agents already choosing good tests themselves, leaving little time to save.
- testmon plus a short wrapper doing equally well in M3. That comparison is part of M3.

## 9. Open questions

1. Build this, or contribute the missing cases to testmon? **Recommendation:** build through M1, then decide on the section 7 numbers.
2. Is a stored dependency map acceptable? "Result caching" is out of scope; this stores no results, but it is state. Without it, the 5x target looks out of reach.
3. When some changed files have no related tests but others passed, should the exit code be 0 with a warning, or 3? **Recommendation:** 0 with a warning, because 3 would fire on many ordinary edits.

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
