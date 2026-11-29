# D3KM automated releases

Every push to `main` that changes a file under this directory (`d3km/**`) starts the D3KM desktop release workflow. Changes elsewhere in the repository do not trigger it.

The workflow builds and publishes four assets to a GitHub Release:

- Windows: MSI installer and NSIS setup executable
- Linux: AppImage and Debian package

## Release versioning

The source version is read from `package.json` and must match the versions in the Tauri and Rust project files. For each successful workflow run, CI adds the workflow's unique run number to the source patch version.

For example, with a source version of `0.2.0`, release run 1 is `0.2.1`, run 2 is `0.2.2`, and so on. CI updates the package, Tauri, and Cargo version files in the runner workspace only; generated versions are not committed back to the repository.

Each release is tagged `d3km-v<version>`. Re-running a failed GitHub Actions run reuses that run's version and tag.
