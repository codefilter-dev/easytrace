# Quickstart

## 1. Create a project

Sign in at [EasyTrace](https://app.easytrace.dev) with GitHub, open **Projects → New project**, and name the codebase. The project's **Setup** tab has a project token for CI; you can skip it for a local first run.

## 2. Install and sign in

```bash
pnpm add -D @easytrace/cli
pnpm exec easytrace login
```

The CLI prints a code and opens the browser. Check the code matches, authorize it, and return to your terminal.

## 3. Initialize and upload a run

```bash
pnpm exec easytrace init
pnpm exec easytrace run -- vitest run --reporter=default --reporter=json --outputFile.json=.easytrace/vitest.json
```

`init` writes `easytrace.config.json`; commit it because it has no secret. Add `.easytrace/` to `.gitignore` because it contains generated reports.

The test command keeps its normal exit code. After it finishes, EasyTrace uploads the report and prints a dashboard link.

## Example

```text
1. Create project: storefront
2. pnpm add -D @easytrace/cli
3. pnpm exec easytrace login && pnpm exec easytrace init
4. Run the test command through easytrace run
5. Open the linked run to inspect new failures, flakes, and coverage
```

For CI setup, report formats, and the full walkthrough, see the [EasyTrace documentation](https://easytrace.dev/docs/getting-started/quickstart).
