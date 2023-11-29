# Automated Builds

This project's CICD is executed using GitHub actions.

Automated builds are made upon successful Pull Request merges on the `main` and `next` branches via GitHub Actions. Container images are published to [DockerHub](https://hub.docker.com/r/johnnyknighten/ark-sa-server).

Check the [.github/workflows](https://github.com/Johnny-Knighten/ark-sa-server/tree/main/.github/workflows) folder to see exact implementation details.

## Build Types

We have main releases which are based on the `main` branch and prereleases that are based on the `next` branch.

# Local GitHub Actions For Testing

The [cicd-test](https://github.com/Johnny-Knighten/ark-sa-server/tree/main/cicd-test) directory contains a collection of testing files to help verify this project's GitHub actions are valid. The `README.md` in that directory contains instructions on how they are setup and how to use them. Local execution is carried out using [nektos/act](https://github.com/nektos/act).

If you make any modifications to our CICD pipeline please verify/run/update these tests as needed.

# Linting

Our CICD contains a linting stage that consists of `hadolint`, `shellcheck`, and `black`. The GitHub action workflow files themselves are linted via `actionlint`.

All linters used:
* [hadolint](https://github.com/hadolint/hadolint) for Dockerfiles
* [actionlint](https://github.com/rhysd/actionlint) for GitHub Actions
* [shellcheck](https://github.com/koalaman/shellcheck) for Bash scripts
* [black](https://github.com/psf/black) for Python scripts

# Automated Tests

Every feature added to this project is covered by some form of testing. We are not striving to get 100% coverage, but at the very least, trying to cover the "meat on the bones" of the features.

Because we obviously don't own the ARK SA server files the container doesn't contain them therefore they are downloaded via SteamCMD on the initial container launch. Due to the nature of how this container works, we avoid testing the container without some form of `DRY_RUN`. This is done for multiple reasons, but the two primary ones are to avoid slowing down our tests and to avoid eating through some of the data limitations that free GitHub Actions have. So the typical testing workflow mainly looks like using `docker run` commands on the newly built image that exercises from of the core scripts used in this container image via `DRY_RUN`.

## Test Helper Functions

A small set of test helper functions were created to make our testing output clean and simple. These simply ensure that every test has a name associated to it and we keep track of the pass/fail status of all tests.

See [test_helper_functions.sh](https://github.com/Johnny-Knighten/ark-sa-server/blob/main/tests/test_helper_functions.sh).

## Dependencies

We have a single test script to ensure our container image has all required dependencies installed. These are intended to help cover ourselves if we start experimenting with different base images.

See [dependencies.sh](https://github.com/Johnny-Knighten/ark-sa-server/blob/main/tests/dependencies.sh).

## Bin Scripts

The [bin_scripts]((https://github.com/Johnny-Knighten/ark-sa-server/blob/main/tests/bin_scripts) directory contains all tests that cover the functionality of the scripts contained in the main [bin](https://github.com/Johnny-Knighten/ark-sa-server/tree/main/bin) directory.

These are the tests were you will see tons of `DRY_RUN` environment variables and tons of `docker run` commands.

## config_from_env_vars

This python module is responsible for the generating server config files via environment variables. Since it is developed in python, we test via the `unittest` python module and perform some quasi end-to-end tests via bash scripts.

### Unit Tests

The unit tests are found [here](https://github.com/Johnny-Knighten/ark-sa-server/blob/main/tests/config_from_env_vars).

### End To End Tests

We have two quasi end-to-end tests:
* [config_file_generation_core.sh](https://github.com/Johnny-Knighten/ark-sa-server/blob/main/tests/config_file_generation_core.sh)
* [config_file_generation_adv.sh](https://github.com/Johnny-Knighten/ark-sa-server/blob/main/tests/config_file_generation_adv.sh)

## Missing Testing Needs

We are mainly missing some real end-to-end tests. In the future we might investigate setting up a local GitHub action runner that will run in the ProxMox cluster that was used for performance testing. This would behave as an actual test environment that runs the full blown image and test against it. We may also explore keeping a server running for in game testing which would run the latest pre-release of the container.

