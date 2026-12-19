# CI pipelines

Generated from `.github/workflows/` on `main`; the workflow files are the source of truth. Standards: `~/projects/docs/standards/ci-pipelines.md` and `runners.md`.

## Workflows

| File | Triggers | Notes |
|---|---|---|
| `binaries.yml` | workflow_call | Build `gradebook` for teachers' own computers, run the tests on that same |
| `ci.yml` | pull_request (main), push (main), workflow_dispatch | Every PR: format, lint and test on Linux, and check the image builds. |
| `image.yml` | workflow_call | Build the Docker image. |
| `release.yml` | push tags, workflow_call | Publish the downloads and the image for a version tag. |
| `test.yml` | workflow_call | Format, lint and test on Linux: the quick check for every PR (one compile, |

## Jobs

| Workflow | Job | Runner | Timeout (min) |
|---|---|---|---|
| `binaries.yml` | Build ${{ matrix.name }} | matrix (hosted) | 45 |
| `ci.yml` | Next version | hosted (`ubuntu-latest`) | 30 |
| `ci.yml` | test | reusable workflow | - |
| `ci.yml` | binaries | reusable workflow | - |
| `ci.yml` | image | reusable workflow | - |
| `ci.yml` | Tag image as latest | hosted (`ubuntu-latest`) | 30 |
| `ci.yml` | Tag the release | hosted (`ubuntu-latest`) | 5 |
| `ci.yml` | Release | reusable workflow | - |
| `image.yml` | Build image | hosted (`ubuntu-latest`) | 45 |
| `release.yml` | Find the CI run for this commit | hosted (`ubuntu-latest`) | 60 |
| `release.yml` | binaries | reusable workflow | - |
| `release.yml` | image | reusable workflow | - |
| `release.yml` | Add version tags to the image | hosted (`ubuntu-latest`) | 5 |
| `release.yml` | Publish the release | hosted (`ubuntu-latest`) | 45 |
| `test.yml` | Test (Linux) | hosted (`ubuntu-latest`) | 30 |

## Runners

This repository is public: every job runs on GitHub-hosted runners. The homelab pools never run public repositories.

## Rules

- Every action is pinned by commit SHA (version in a comment); Dependabot keeps them current.
- Token permissions are restricted (workflow-level or per job).
- Every job has `timeout-minutes`.
- Every workflow has a `concurrency` group (PR runs cancel when superseded; publishing is never cancelled).

## Release

Releases are cut by pushing a `v*.*.*` tag, or by running `release.yml` with the tag of an already-pushed release; it reuses the images and binaries from the CI run.
