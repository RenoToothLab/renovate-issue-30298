# Release notes of another package are shown (renovatebot/renovate#30298)

Minimal reproduction for [renovatebot/renovate#30298](https://github.com/renovatebot/renovate/issues/30298), with the Helm chart from the original report.

## Setup

Two dependencies come from [`actions/actions-runner-controller`](https://github.com/actions/actions-runner-controller) and update from `0.9.1` to `0.9.3`:

- the image `ghcr.io/actions/gha-runner-scale-set-controller` in [`Dockerfile`](Dockerfile)
- the Helm chart `gha-runner-scale-set` in [`Chart.yaml`](Chart.yaml)

The source repository has `gha-runner-scale-set-0.9.x` releases from 2024, and unrelated `v0.9.x` releases from 2020.

[`renovate.json`](renovate.json) sets two options for the image:

- `sourceUrl`, because the image does not declare its source repository
- `prPriority`, so that the image is always updated before the chart

## Current behavior

Renovate matches the image to the `v0.9.x` releases and caches those release notes by repository and version, without the package name.
The chart has the same repository and versions, so it gets the cached release notes of the image.

## Expected behavior

The chart gets the release notes of its own `gha-runner-scale-set-0.9.x` releases.

## Verification results

All pull requests were created by self-hosted Renovate runs on this repository, each starting with an empty cache.

| Renovate version | Chart pull request | Release notes shown for the chart | Image pull request |
| --- | --- | --- | --- |
| `main` at [`6b01abe61d`](https://github.com/renovatebot/renovate/commit/6b01abe61d) | [#3](https://github.com/RenoToothLab/renovate-issue-30298/pull/3) | Wrong: `v0.9.2`, `v0.9.3` | [#1](https://github.com/RenoToothLab/renovate-issue-30298/pull/1) |
| The same commit with the fix | [#4](https://github.com/RenoToothLab/renovate-issue-30298/pull/4) | Correct: `gha-runner-scale-set-0.9.2`, `gha-runner-scale-set-0.9.3` | [#2](https://github.com/RenoToothLab/renovate-issue-30298/pull/2) |

The image still gets the `v0.9.x` release notes, because its name does not match the `gha-runner-scale-set-` tags.
