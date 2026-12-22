# What We Tested

We used separate feature branches and raised PRs to different targets.

| Test | What happened |
|---|---|
| Coverage below either threshold | PR to a protected branch was blocked |
| PR to the current default branch | JUnit coverage ran |
| PR to a `*-release` branch | JUnit coverage ran and was enforced |
| PR between feature branches | Maven did not run; merge was not blocked by coverage |
| Default branch changed | The check followed the new default branch |
| Teammate pushed and opened a PR | Normal collaboration worked |
| Repository admin bypassed a failed check | Emergency merge worked |
| Coverage failed | Report uploaded with seven-day retention |
| Coverage passed | No report uploaded |

### The issue we caught

Initially, we used the **same check name** for both required coverage runs and skipped runs. A skipped check from a feature-to-feature PR appeared to unblock another PR from the same source branch.

We changed the workflow to report **`core-junit-coverage`** only for protected targets and **`coverage-not-required`** elsewhere. We repeated the test: the failed PR to the default branch stayed blocked.

That was the most useful finding from this POC.
