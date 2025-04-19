# CI pipelines

## CI pipeline for new releases

The CI pipeline that handles releases `.github/workflows/release.yml` is generated automatically using [cargo dist](https://github.com/axodotdev/cargo-dist?tab=readme-ov-file).
To create a new release, simply add a tag on the main branch with the version, like `v0.2.1`.
The CI pipeline will trigger, compile the code into binaries for each platform, and create a new release.

### Useful commands for local testing

build for the current platform (`cargo dist build`)
check what CI will build (`cargo dist plan`)
check the release process on pull-requests

## CI pipeline for unit tests

When a change is pushed to `main`, or PR is made targetting `main`, the `.github/workflows/rust.yml` pipeline will run.
This simply runs the unit-tests.
