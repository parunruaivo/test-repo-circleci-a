# test-repo-circleci-a

Octo Queue **test suite** repo (CircleCI). Part of the four-repo interdependent deploy demo under [`parunruaivo`](https://github.com/parunruaivo).

## CI

- **Provider:** CircleCI (`.circleci/config.yml`)
- **Runs on:** `preprod-*` branches (Octo Queue deployment branches)
- **Deploy job:** clones all four test repos and prints a deploy report (`scripts/oq-deploy-report.sh`)

## Octo Queue

Assign to a queue with **CI provider = CircleCI** together with `test-repo-circleci-b`.

See the [oq-test-repos README](../README.md) for full setup and E2E test flow.


