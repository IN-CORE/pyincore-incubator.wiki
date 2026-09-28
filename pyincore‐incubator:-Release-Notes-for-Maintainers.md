Repo-specific companion to **[Release Process](https://github.com/IN-CORE/IN-CORE/wiki/IN%E2%80%90CORE-Release-Process)**, which has the
branch model, squash rules, CHANGELOG format, semver guide and tagging convention. Read that first; this page only records what is different here.

| | |
| --- | --- |
| Branches | `develop` (default), `main` |
| Release branch form | `release-<version>` — e.g. `release-0.1.0` |
| Tag form | `v0.1.0`, RC `v0.1.0rc1` |
| Latest release | v0.1.0 |
| Version source of truth | `pyincore_incubator/globals.py` → `PACKAGE_VERSION` |
| Published as | conda (`IN-CORE` channel) + PyPI |
| CI publish trigger | GitHub release published |

## Versioning

This package is **0.x** on purpose: the interface is not yet stable, and a MINOR bump may
break consumers. Do not move to 1.0.0 without a deliberate decision that the analysis
interface is settled.

## Bumping the version

```bash
./version.sh 0.2.0
```

## Release candidates

Same tag-driven mechanism. `v0.1.0` shipped after `rc1`, `rc2` and `rc3` — that is the
expected pattern here.

## Before releasing

- **CI does not run the tests.** There is no pytest workflow; only black, conda, doc and
  pypi jobs. Run them yourself:
  ```bash
  python -m pytest tests/
  black --check .
  ```
- Dependencies use the shared `./requirements.sh` mechanism — edit `requirements.min`,
  regenerate, rebuild the env, re-run tests, commit everything.
