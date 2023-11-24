# Automated Builds

This project's CICD is executed using GitHub actions.

Automated builds are made upon successful Pull Request merges on the `main` and `next` branches via GitHub Actions. Container images are published to [DockerHub](https://hub.docker.com/r/johnnyknighten/ark-sa-server).

Check the [.github/workflows](https://github.com/Johnny-Knighten/ark-sa-server/tree/main/.github/workflows) folder to see exact implementation details.

## Build Types

We have main releases which are based on the `main` branch and prereleases that are based on the `next` branch.

# Local GitHub Actions For Testing

The [cicd-test](https://github.com/Johnny-Knighten/ark-sa-server/tree/main/cicd-test) directory contains a collection of testing files to help verify this project's GitHub actions are valid. The `README.md` in that directory contains instructions on how they are setup and how to use them. Local execution is carried out using [nektos/act](https://github.com/nektos/act).

If you make any modifications to our CICD pipeline please verify/run/update these tests as needed.
