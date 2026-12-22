# Configuration Guide

### Files in the repository
- `.github/workflows/junit-coverage.yml` starts the check and runs Maven.
- `.github/scripts/check-coverage.py` reads JaCoCo XML, checks the two percentages, and writes the Actions summary.
- `pom.xml` configures JUnit and JaCoCo, **not** the coverage thresholds.

### GitHub variables
Go to **Settings → Secrets and variables → Actions → Variables → Repository variables**.

| Name | POC value |
|---|---:|
| `MIN_JUNIT_COVERAGE` | `80` |
| `MIN_CHANGED_LINE_COVERAGE` | `90` |

Changing either value does not require a code commit. Rerun the workflow to evaluate an existing PR against the new value.

### Merge protection
Under **Settings → Rules → Rulesets**, require the check named `core-junit-coverage` for:
- The **default branch** (follows changes to the default branch).
- Branches matching `*-release`.

For this personal-repository POC, we allowed **Repository admin → For pull requests only** to bypass coverage. Keep other review and security rules separate.

### Viewing results
Open the PR → **Checks** → **JUnit Coverage**. The summary shows overall, changed-line, instruction, and branch coverage. On coverage failure, download `jacoco-report` from the workflow run's **Artifacts** section.
