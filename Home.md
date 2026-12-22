# Automated JUnit Coverage Checks

We built this POC to answer a simple question: **Can GitHub check our JUnit coverage automatically and stop a PR from merging when coverage is too low?**

**Yes.** We tested it with a small Java Maven project, multiple branches, and two GitHub users.

The setup uses GitHub Actions to run tests, JaCoCo to measure coverage, and GitHub Rulesets to control merging. A small Python script checks the percentages.

### What gets checked?
- **Overall line coverage:** all Java code in the project.
- **Changed-line coverage:** executable Java lines added or changed by the PR.

Both must pass. The thresholds live in GitHub settings, so local Maven builds aren't blocked.

### Where to go next
- [How It Works](How-It-Works)
- [Configuration Guide](Configuration-Guide)
- [What We Tested](What-We-Tested)
- [Before Using It in AEM](Before-Using-It-in-AEM)
