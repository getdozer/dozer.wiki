1. Update version numbers in following files:

- `dozer-cli/Cargo.toml`
- `dozer-log-js/package.json`
- `dozer-log-python/Cargo.toml`

2. Go to https://github.com/getdozer/dozer/releases/new, create a new tag that starts with `v`, like `v0.3.0`. Fill arbitrary things for the release notes, they'll be overwritten. Create the release.

3. Wait for https://github.com/getdozer/dozer/actions/workflows/release.yaml action run.

4. Go to https://github.com/getdozer/homebrew-dozer, run `python update.py`, double check the updated formula, and `git push`.

5. Trigger https://github.com/getdozer/dozer/actions/workflows/integration.yaml on above tag and input the expected version number.
