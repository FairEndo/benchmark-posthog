# Benchmark: PostHog Docker Build

Cold Docker image builds of PostHog, comparing GitHub Actions vs CircleCI.

**Upstream:** [PostHog/posthog](https://github.com/PostHog/posthog) (pinned via submodule)

- GitHub Actions: `ubuntu-24.04` (x64), `ubuntu-24.04-arm` (ARM)
- CircleCI: `large` (x64), `arm.large` (ARM)