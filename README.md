<p align="center">
  <img src="assets/easytrace-mark.svg" alt="EasyTrace" width="62" />
</p>

<h1 align="center">EasyTrace</h1>

<p align="center">
  <strong>Test intelligence for every CI run.</strong><br />
  See new failures, flaky tests, and coverage changes — without replacing your test runner.
</p>

<p align="center">
  <a href="https://app.easytrace.dev"><strong>Open EasyTrace</strong></a> ·
  <a href="https://easytrace.dev">Website</a> ·
  <a href="https://easytrace.dev/docs/overview/introduction">Documentation</a> ·
  <a href="../../issues">Feedback</a>
</p>

---

<p align="center">
  <img src="https://easytrace.dev/img/og.png" alt="EasyTrace dashboard preview" width="760" />
</p>

## Test results that explain what changed

EasyTrace collects reports your test runner already writes, from CI and developer
machines. Its CLI uploads those reports and the dashboard separates new failures
from existing ones, flags flaky tests, and tracks coverage against your baseline.

There is no test-runner plugin or custom CI action to maintain. Your test command
keeps its exit code; a problem uploading results never hides a failing test.

```mermaid
flowchart LR
    A[Run tests locally or in CI] --> B[Runner writes JSON or JUnit report]
    B --> C[EasyTrace CLI uploads the report]
    C --> D[EasyTrace groups the build and suite]
    D --> E[Dashboard shows failures, flakes, and coverage]

    classDef action fill:#2e1038,stroke:#c084d5,color:#faf5ff,stroke-width:2px;
    classDef result fill:#32103c,stroke:#e879f9,color:#fdf4ff,stroke-width:2px;
    class A,B,C action;
    class D,E result;
```

## At a glance

| Keep your runner | Understand failures | Catch flaky tests | Follow coverage |
| :-: | :-: | :-: | :-: |
| Upload report files from the tools you already use. | Compare each run with the default-branch baseline. | Find tests that pass and fail across recent runs. | See project and file-level deltas. |

## What you get

| Capability | How it helps |
| --- | --- |
| **Test-run history** | Every uploaded suite gets its own run with counts, duration, branch, commit, pull request, and build context. |
| **New-failure detection** | A failure that passed in the latest finished run on the default branch is labelled as new. |
| **Flaky-test signals** | See tests whose recent outcomes vary, so intermittent failures do not disappear into CI noise. |
| **Coverage tracking** | Upload coverage with a run and compare the total and changed files against the baseline. |
| **CI and local context** | CI metadata is detected automatically; local uploads clearly show their origin and uploader. |
| **Parallel-build support** | Shards from the same suite and build merge into one run, while related suites stay linked together. |

## How it works

```text
1. Your test runner writes a JSON or JUnit XML report.
2. easytrace run executes the tests, reads the report, and uploads it.
3. EasyTrace links suites from the same build and finds the default-branch baseline.
4. The dashboard marks new failures, highlights flaky tests, and shows coverage movement.
5. Your CI remains the source of truth for pass/fail status.
```

### Supported reports

| Format | Common source |
| --- | --- |
| `vitest-json` | Vitest JSON reporter |
| `jest-json` | Jest `--json --outputFile` |
| `playwright-json` | Playwright JSON reporter |
| `mochawesome` | Cypress with Mochawesome |
| `junit` | Most test frameworks via JUnit XML |

The CLI detects the format from the report content. Read [Writing report files](https://easytrace.dev/docs/guides/writing-reports) for runner-specific examples.

## Get started in three steps

1. **Create a project.** Sign in at [EasyTrace](https://app.easytrace.dev), then create a project for the codebase you want to track.
2. **Install and initialize the CLI.** Add `@easytrace/cli`, sign in, and run `easytrace init` to create a committed `easytrace.config.json`.
3. **Run tests through EasyTrace.** Make the runner write a report file, then use `easytrace run -- <test command>` locally or in CI.

```bash
pnpm add -D @easytrace/cli
pnpm exec easytrace login
pnpm exec easytrace init
pnpm exec easytrace run -- vitest run --reporter=json --outputFile.json=.easytrace/vitest.json
```

Read the [Quickstart](QUICKSTART.md) for a complete five-minute setup, or visit the [getting-started documentation](https://easytrace.dev/docs/getting-started/quickstart).

### CI stays simple

Store a project token as `EASYTRACE_TOKEN` in your CI secrets and run the same test command. EasyTrace detects build, branch, commit, pull request, and supported CI links. Upload errors print a warning while preserving your test command's exit status.

```yaml
- run: pnpm test:report
  env:
    EASYTRACE_TOKEN: ${{ secrets.EASYTRACE_TOKEN }}
```

For sharded jobs, uploads with the same build id and suite merge into one run. See the [CI guide](https://easytrace.dev/docs/guides/ci).

## What EasyTrace does not do

| EasyTrace does | EasyTrace does not do |
| --- | --- |
| Collect and organize test-report results | Run, rewrite, or replace your tests |
| Identify new failures relative to a baseline | Change your CI job's pass/fail decision |
| Surface flaky-test patterns and coverage movement | Push commits, open pull requests, or modify source code |
| Keep CI and local test history together | Require a plugin for every test framework |

<p align="center">
  <img src="assets/easytrace-mark.svg" alt="EasyTrace mark" width="110" />
  <br />
  <strong>Ready to understand your test history?</strong><br />
  <a href="https://app.easytrace.dev">Open EasyTrace</a>
</p>

## Documentation and support

- [Product documentation](https://easytrace.dev/docs/overview/introduction) — concepts, installation, and configuration.
- [Quickstart](QUICKSTART.md) — upload a first test run.
- [CLI reference](https://easytrace.dev/docs/reference/cli) — commands and options.
- [Continuous integration](https://easytrace.dev/docs/guides/ci) — tokens, CI detection, and shards.
- [Troubleshooting](https://easytrace.dev/docs/reference/troubleshooting) — common setup and upload problems.
- [GitHub Issues](../../issues) — reproducible bugs and product ideas for this repository.

Please do not include credentials, tokens, private source code, or test artifacts in public issues.

## Releases

Product updates are published in the [EasyTrace changelog](https://easytrace.dev/changelog/).
This repository's [CHANGELOG.md](CHANGELOG.md) points to the public release history.

## Links

[Website](https://easytrace.dev) · [Open the app](https://app.easytrace.dev) · [Documentation](https://easytrace.dev/docs/overview/introduction) · [Changelog](https://easytrace.dev/changelog/)
