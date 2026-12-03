# Releasing Bridger

## Python package

1. Configure PyPI Trusted Publishing for `usebridger` with repository `thpnt/bridger`, workflow `release.yml`, and GitHub environment `pypi`. Create that environment in GitHub.
2. On the release-ready commit, confirm the version in [pyproject.toml](pyproject.toml) and run `gh skill publish --dry-run` to validate the agent skills in this repository.
3. From the matching commit on `main`, publish a stable GitHub release tagged `vMAJOR.MINOR.PATCH`. The [release workflow](.github/workflows/release.yml) checks the tag against the package version in project metadata, runs the packaging regression test, builds the wheel and source distribution, and uploads them to PyPI.
4. Confirm the workflow succeeded and check the files on [PyPI](https://pypi.org/project/usebridger/#files). In a clean tool environment, run the commands below. Set the version to the release you are verifying.

```sh
version=0.1.0
uv tool install --python 3.11 "usebridger==$version"
bridger --help
```

## Agent skills

GitHub CLI can install skills from any Git tag or commit that contains the skill files. A separate skills release can give changed instructions their own version between Python releases.

1. From the intended commit, run `gh skill publish --dry-run` and review the result.
2. When publishing a skills release, run `gh skill publish --tag skills-vMAJOR.MINOR.PATCH` with the actual version. The `skills-v` prefix keeps it separate from the Python release workflow.
3. Verify that the new tag appears in the [published tags](https://github.com/thpnt/bridger/tags). Install from that tag into a clean test directory with `gh skill install thpnt/bridger bridger-graph --pin TAG --dir DIRECTORY`, replacing `TAG` and `DIRECTORY` with the published tag and test directory.

For installation directly from a checkout, see the [setup guide](docs/setup.md#optional-agent-skills).
