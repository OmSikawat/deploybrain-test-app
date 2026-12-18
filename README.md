# deploybrain-test-app

A deliberately small Python repo whose CI is broken on purpose. Every push runs
GitHub Actions; a broken push produces a real failed run with a downloadable log.
Those logs are the input for DeployBrain's ingestion tests and classifier fixture set.

`src/calc.py` holds three pure functions. `tests/test_calc.py` covers them and passes
on a clean checkout.

## How to break it

Make one change, push to `main`, then take the `run_id` from the failed run's URL in
the Actions tab. Revert before planting the next one so each run carries a single cause.

| Break | Change | Intended class |
|---|---|---|
| Failing assertion | Change an expected value in `tests/test_calc.py`, e.g. `assert add(2, 3) == 6` | `TEST_FAILURE` |
| Missing dependency | Add `import nonexistentpkg` to the top of `src/calc.py` | `DEPENDENCY_CONFLICT` |
| Syntax error | Remove a colon or close a paren wrongly in `src/calc.py` | `COMPILATION_ERROR` |
| Undefined env var | Add a step to `.github/workflows/ci.yml` that reads an unset variable and fails on it | `ENV_CONFIG_MISMATCH` |

Keep 6–12 failed runs. Save each raw log alongside its intended routing label
(`AGENT` or `HUMAN`) — that pair is the fixture set the classifier is scored against.

## Why the step names are generic

The workflow steps are named only `Setup`, `Install` and `Test`. A step called
"Dependency install" or "Lint" would write the failure category straight into the log,
and the classifier would learn the step name instead of the error. Keep them generic.
