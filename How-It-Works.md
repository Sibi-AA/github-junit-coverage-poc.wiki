# How It Works

1. Someone opens or updates a PR.
2. If it targets the **current default branch** or a branch ending in `-release`, GitHub runs the JUnit tests.
3. The tests run against the **proposed merged code**, not just the feature branch.
4. JaCoCo creates the coverage report. Our script checks both overall and changed-line coverage.
5. If either is below its threshold, the `core-junit-coverage` check fails and the Ruleset blocks merging.
6. The GitHub Actions summary shows the percentages and uncovered changed lines.

For PRs between feature branches, the workflow reports `coverage-not-required` without running Maven.

**Urgent exception:** An authorized repository administrator can bypass the coverage Ruleset through the PR. The failed result is still visible.

**Reports:** We upload the JaCoCo HTML report only when coverage validation fails. GitHub retains it for seven days.
